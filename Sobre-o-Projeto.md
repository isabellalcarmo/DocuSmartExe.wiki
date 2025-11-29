## 📖 Sobre o Projeto

O **DocuSmart** é uma aplicação de desktop projetada para a **organização e classificação automática de arquivos digitais** com base em seu conteúdo. O projeto visa solucionar a desordem digital enfrentada por profissionais e usuários domésticos, automatizando o processo de triagem e arquivamento de documentos.

### Principais Funcionalidades

* **Classificação com IA**: Utiliza tanto um modelo de IA local para garantir privacidade e rapidez quanto a API do Google Gemini para análises de maior complexidade e acurácia.
* **Suporte a Múltiplos Formatos**: Realiza a extração de conteúdo de arquivos PDF, documentos do Office e imagens.
* **Gestão de Categorias**: Permite ao usuário criar, editar e gerenciar suas próprias categorias de organização, adaptando o software ao seu fluxo de trabalho.
* **Fluxo de Revisão Interativo**: Antes de qualquer arquivo ser movido, o sistema apresenta uma pré-visualização completa, permitindo que o usuário valide ou corrija as sugestões da IA, garantindo total controle sobre o resultado final.

Desenvolvido como uma ferramenta utilitária funcional, o DocuSmart serve como uma prova de conceito para um sistema de organização documental assistido por IA. Foi concebido para atender a **profissionais, pesquisadores e usuários domésticos** que necessitam gerenciar e organizar seus documentos digitais locais de forma eficiente.

### ⚠️ Ressalvas Importantes

* A aplicação depende de uma infraestrutura de backend externa (**Supabase**) para autenticação e execução de funções de nuvem.
* A funcionalidade completa requer a instalação de software de terceiros no sistema do usuário (**Tesseract** e **Poppler**).
* A classificação avançada (via Gemini) exige a configuração de chaves de API para serviços externos, o que pode incorrer em custos.