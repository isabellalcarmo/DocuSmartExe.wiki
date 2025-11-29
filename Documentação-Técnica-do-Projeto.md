Esta seção destina-se a desenvolvedores e colaboradores que desejam entender a estrutura interna, reutilizar componentes ou evoluir o **DocuSmart**. O software opera sob uma arquitetura modular híbrida (Desktop + Nuvem), centralizando configurações sensíveis e garantindo compatibilidade entre diferentes sistemas operacionais.

### 1. Especificação de Requisitos

Abaixo estão listados os requisitos que guiaram o desenvolvimento do software, divididos entre o que o sistema *faz* (Funcionais) e *como* ele deve operar (Não-Funcionais).

#### Requisitos Funcionais (RF)
* **RF01 - Distribuição Controlada e Autenticação:**
    * O acesso ao software é restrito. O usuário interessado deve realizar um cadastro prévio (via formulário web ou contato direto).
    * Após a validação cadastral e aprovação pelo administrador no banco de dados (tabela `profiles`, campo `is_approved` = true), o usuário receberá o executável (`DocuSmartApp.exe`) oficialmente por e-mail.
    * Ao abrir o executável, o usuário deve realizar o login com as credenciais cadastradas. O sistema validará se a conta existe e se o status de aprovação está ativo antes de liberar o acesso às funcionalidades.
* **RF02 - Inicialização e Conectividade:** O sistema deve verificar a conexão com a internet (pingando `google.com`) antes de iniciar a interface gráfica e carregar variáveis de ambiente seguras (`.env`) para conectar ao backend.
* **RF03 - Autenticação e Sessão:** O sistema deve permitir login e cadastro de usuário utilizando o cliente Supabase inicializado globalmente, mantendo o estado da sessão (usuário atual e token) acessível para todos os módulos.
* **RF04 - Seleção e Gestão de Diretórios:** O usuário deve poder selecionar uma pasta local para organização, sendo o sistema capaz de listar e filtrar arquivos suportados.
* **RF05 - Classificação Híbrida (Estratégia de Fallback):**
    * **Nível 1 (Nuvem):** Uso de Edge Functions e IA Generativa (Google Gemini) para classificação semântica de alta precisão, consumindo créditos do usuário.
    * **Nível 2 (Local):** Uso de modelo SBERT (`paraphrase-multilingual-mpnet-base-v2`) e Regex para classificação offline e gratuita quando não houver créditos ou internet.
* **RF06 - Extração de Texto (OCR/Parsing):** Extração de texto de múltiplos formatos (`.pdf`, `.docx`, imagens, planilhas) com integração de OCR (Tesseract/Poppler) para documentos digitalizados.
* **RF07 - Visualização e Auditoria:** Apresentar uma prévia da estrutura de pastas proposta, permitindo ao usuário modificar manualmente a categoria de qualquer arquivo antes da execução.
* **RF08 - Cache de Processamento:** Armazenar o hash SHA-256 dos arquivos já processados para evitar consumo duplicado de recursos (tempo/créditos).

#### Requisitos Não-Funcionais (RNF)
* **RNF01 - Compatibilidade com Windows:** O sistema deve implementar políticas de *Event Loop* específicas (`WindowsSelectorEventLoopPolicy`) para evitar erros de concorrência da biblioteca `asyncio` em ambientes Windows.
* **RNF02 - Segurança de Configuração:** As credenciais de API (`SUPABASE_URL`, `SUPABASE_KEY`) não devem estar "chumbadas" no código fonte, mas carregadas dinamicamente via variáveis de ambiente usando `python-dotenv`.
* **RNF03 - Gerenciamento de Estado Global (Singleton):** A instância do cliente de banco de dados (`supabase`) deve ser um Singleton acessível globalmente para evitar múltiplas conexões e garantir consistência de dados.
* **RNF04 - Interface Gráfica Responsiva:** A interface deve ser construída em `CustomTkinter` e executar tarefas pesadas em *threads* separadas para não congelar a janela principal.

### 2. Descrição da Arquitetura e Dados

O DocuSmart utiliza uma arquitetura modular onde a configuração e o estado são desacoplados da interface e da lógica de negócio.

#### Módulos Principais
1.  **Módulo de Configuração (`config.py`):**
    * Atua como o ponto central de verdade ("Single Source of Truth") para o estado da aplicação.
    * Responsável por carregar o arquivo `.env` usando `dotenv`.
    * Inicializa e armazena a instância global do cliente `supabase`.
    * Mantém variáveis globais de sessão como `current_user` e `gemini_api_key` e fornece utilitários de infraestrutura (`check_internet_connection`).
2.  **Patch de Compatibilidade (`fix_asyncio.py`):**
    * Módulo isolado responsável por corrigir o comportamento do loop de eventos do Python no Windows, prevenindo erros de *Runtime* (como `Event loop is closed`) ao usar bibliotecas assíncronas de terceiros.
3.  **Cliente Desktop (`docusmart_app.py`):** Camada de Interface (View/Controller) que gerencia a interação com o usuário.
4.  **Motor de Processamento (`organizer.py`):** Camada de Lógica (Model) que executa a manipulação de arquivos, extração de texto e chamadas de API.

#### Fluxo de Inicialização
1.  O sistema carrega `fix_asyncio.py` para ajustar o ambiente de execução.
2.  O módulo `config.py` é importado, carregando as variáveis de ambiente e testando a conectividade via `requests.head`.
3.  A função `init_supabase()` tenta criar a conexão com o backend. Falhas aqui são tratadas silenciosamente para permitir depuração, mas logadas no console.
4.  A interface gráfica `docusmart_app.py` é iniciada, consumindo o objeto `supabase` já instanciado.

#### Modelo de Dados Local
* **Cache (`cache_{user_id}.json`):** Armazenamento chave-valor local (JSON) onde a chave é o Hash SHA-256 do arquivo e o valor é a categoria atribuída. Isso permite persistência de decisões entre sessões.

### 3. Configuração do Backend e Infraestrutura (Supabase)

O backend do DocuSmart foi construído sobre a plataforma **Supabase**, utilizando uma arquitetura *serverless* para garantir escalabilidade e segurança. Abaixo estão detalhadas as configurações realizadas nos principais módulos do serviço.

#### Banco de Dados e Tabelas (PostgreSQL)
O banco de dados foi estruturado para gerenciar os dados complementares dos usuários que não são nativos do módulo de autenticação.

* **Tabela `profiles`:** Criada para estender as informações do usuário. Esta tabela possui uma relação *um-para-um* com a tabela interna `auth.users`.
    * **Colunas Principais:** `id` (chave estrangeira ligada ao auth.uid), `full_name`, `credits_remaining` (saldo para uso da IA) e `is_approved` (booleano para controle de acesso).
* **Triggers e Functions (PL/pgSQL):** Foi configurada uma *Trigger* automática no banco de dados (`on_auth_user_created`) para que, sempre que um novo usuário se cadastre no sistema, uma entrada correspondente seja criada automaticamente na tabela `profiles` com os valores padrão (créditos zerados e aprovação pendente).

#### Autenticação (Auth)
O módulo de autenticação foi configurado para suportar o fluxo de entrada via E-mail e Senha.

* **Provedor:** Habilitado o provedor "Email" nativo.
* **Confirmação de E-mail:** A opção "Enable Email Confirmations" foi mantida ativa para garantir a veracidade dos cadastros. O usuário só consegue efetuar login após clicar no link enviado.
* **Templates de E-mail:** Os modelos de e-mail ("Confirm Your Signup" e "Reset Password") foram personalizados para refletir a identidade visual do DocuSmart e redirecionar o usuário para as páginas de feedback corretas (ex: Landing Page do Lovable).

#### Edge Functions (Lógica Serverless)
Para integrar a Inteligência Artificial sem expor chaves de API no cliente Desktop, foram desenvolvidas e implantadas duas **Supabase Edge Functions** utilizando Deno e TypeScript.

* **Função `classify-document-file`:**
    * **Objetivo:** Receber arquivos binários (PDFs/Imagens) codificados em Base64 e enviá-los para a API do Google Gemini.
    * **Configuração:** Ajustada para utilizar o modelo `gemini-2.0-flash` na versão `v1` da API, garantindo maior estabilidade e suporte a arquivos.
    * **Segurança:** Validação de token JWT ativa para garantir que apenas usuários logados possam invocá-la.
* **Função `classify-document-gemini`:**
    * **Objetivo:** Receber texto puro extraído localmente e classificá-lo semanticamente.
    * **Configuração:** Possui lógica de *fallback* robusta para interpretar respostas da IA e convertê-las em categorias JSON válidas.
* **Deploy:** As funções foram implantadas via Supabase CLI (`supabase functions deploy`), garantindo versionamento e atualização rápida sem necessidade de redistribuir o executável do cliente.

#### Gerenciamento de Segredos (Secrets)
A segurança das chaves de API foi priorizada através do uso de variáveis de ambiente em dois níveis:

* **No Cliente (Desktop):** As credenciais de conexão com o Supabase (`SUPABASE_URL` e `SUPABASE_KEY`) são injetadas via arquivo `.env` e carregadas pela biblioteca `python-dotenv` durante a inicialização, evitando que fiquem expostas diretamente no código fonte.
* **No Servidor (Edge Functions):** A chave da API do Google Gemini (`GEMINI_API_KEY_EDGE`) não trafega pela rede. Ela foi configurada diretamente no cofre de segredos do Supabase via CLI (`supabase secrets set`), sendo acessível apenas pelo ambiente de execução do servidor (Deno).

#### Políticas de Segurança (RLS)
Foi ativado o **Row Level Security (RLS)** na tabela `profiles`.
* **Política de Leitura:** Usuários só podem ler ("SELECT") os dados da sua própria linha (onde `auth.uid() == id`).
* **Política de Atualização:** O campo de créditos (`credits_remaining`) é gerenciado pelo sistema, garantindo que usuários não possam alterar seu próprio saldo arbitrariamente.

### 4. Descrição Funcional (O Pipeline de Organização)

O pipeline de organização implementado em `organizer.py` segue o fluxo lógico abaixo:

1.  **Identificação e Hash:** O arquivo é lido e seu hash único é calculado.
2.  **Verificação de Cache:** Se o hash existe no JSON local, a categoria é recuperada imediatamente.
3.  **Verificação de Créditos:** O sistema consulta o objeto `config.current_user` para validar se há saldo para uso da IA.
4.  **Decisão de Roteamento (Strategy Pattern):**
    * *Com Créditos + Internet:* Tenta classificação via Edge Function (Google Gemini). Se falhar (erro 503/timeout), faz fallback automático.
    * *Sem Créditos/Internet:* Usa modelo local SBERT.
5.  **Execução:** Move os arquivos fisicamente para a estrutura de pastas aprovada, resolvendo conflitos de nomes.

### 5. Sobre o Código

Esta seção detalha as técnicas de programação, bibliotecas e padrões de projeto utilizados.

* **Linguagem:** Python 3.10+ (Cliente) e TypeScript/Deno (Edge Functions).
* **Bibliotecas e Dependências Chave:**
    * `python-dotenv`: Utilizado para separar configurações sensíveis do código fonte, facilitando a segurança em repositórios públicos.
    * `requests`: Utilizado para verificações de conectividade síncronas (`check_internet_connection`) com timeout definido.
    * `supabase`: SDK oficial para comunicação com o BaaS.
    * `customtkinter`: Framework de UI moderno.
* **Estratégia de Asyncio (Windows):**
    * O código utiliza `asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())` explicitamente. Isso é necessário porque o padrão `ProactorEventLoop` no Windows (padrão no Python 3.8+) causa falhas ao fechar conexões SSL/Sockets em subprocessos, o que afetaria a biblioteca do Supabase.
* **Padrão Singleton (Config):**
    * O arquivo `config.py` implementa um padrão Singleton implícito. A variável `supabase` é inicializada como `None` e instanciada apenas uma vez na função `init_supabase`, sendo depois importada por outros módulos sem re-instanciação, garantindo uma única conexão ativa.
* **Tratamento de Exceções:**
    * O módulo de configuração captura exceções genéricas na inicialização do Supabase e na verificação de internet (`requests.ConnectionError`, `requests.Timeout`) para garantir que a aplicação não encerre abruptamente durante o *boot*, permitindo tratamento de erro gracioso na UI.

### 6. Compilação e Geração do Executável (Build)

Para distribuir a aplicação aos usuários finais, o código fonte Python deve ser "congelado" em um executável autônomo (`.exe`) que contenha todas as dependências (bibliotecas, interpretador Python, arquivos de modelo e ícones).

**Pré-requisitos de Build:**
* Ambiente Python configurado com todas as dependências do `requirements.txt` instaladas.
* Biblioteca `PyInstaller` instalada.
* Arquivo de especificação `DocuSmartApp.spec` configurado corretamente na raiz do projeto.
* Arquivo de ícone `robot-head.ico` presente na raiz.

**Comando de Geração:**
Para gerar uma nova versão do executável, execute o seguinte comando no terminal, na raiz do projeto:

```bash
pyinstaller DocuSmartApp.spec
```