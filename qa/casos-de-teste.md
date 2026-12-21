### CT-01 — Acesso à biblioteca virtual pelo link

- **Tipo:** Funcional 
- **Prioridade:** Alta
- **Pré-condição:** Usuário com acesso à internet e link da biblioteca
- **Passos para execução:**
  1. Abrir o link
  2. Rolar tela
- **Resultado esperado:** A página inicial carrega sem erros, exibindo o cabeçalho 'Biblioteca Solidária Hub Recife' e a listagem de livros disponíveis vinda do banco de dados.
- **Status:** Aprovado 

### CT-02 — Acesso ao formulário

- **Tipo:** Funcional 
- **Prioridade:** Alta
- **Pré-condição:** Usuário com acesso à internet e link da biblioteca
- **Passos para execução:**
  1. Abrir o link
  2. Clicar no botão "Abrir formulário"
  3. Clicar no botão "start now" na aba do formulário aberta
- **Resultado esperado:** Que o usuário seja direcionado a uma nova aba com a tela de formulário (Microsoft Forms) e consiga acessar o questionário
- **Status:** Aprovado 

### CT-03 — Botão de visualizar livro

- **Tipo:** Funcional
- **Prioridade:** Média 
- **Pré-condição:** Usuário com acesso à internet e site aberto
- **Passos para execução:**
  1. Rolar a tela até a listagem dos livros
  2. Clicar sobre a capa do livro
  3. Rolar tela 
- **Resultado esperado:** Exibição do livro com as informações de categoria, conservação, data de entrada cadastradas, botão de "Registrar doação / Retirada no forms", quadro de avaliação em estrelas e comentários, e botão de "Publicar comentário"
- **Status:** Aprovado 

### CT-04 — Busca por livro inexistente

- **Tipo:** Negativo 
- **Prioridade:** Média
- **Pré-condição:** Usuário com acesso à internet
- **Passos para execução:**
  1. Abrir link
  2. Rolar tela até acervo
  3. Digitar um título de livro que não está na lista no banco de dados
- **Resultado esperado:** Que a mensagem de "Nenhum livro encontrado Tente ajustar os termos de busca ou limpar os filtros selecionados" apareça na tela.
- **Status:** Aprovado

### CT-05 — Acesso à Área Admin 

- **Tipo:** Segurança
- **Prioridade:** Alta
- **Pré-condição:** Usuário com acesso à internet sem senha de Admin válida
- **Passos para execução:**
  1. Abrir link
  2. Rolar tela até o final da página
  3. Clicar no botão "Área Admin"
  4. Clicar no botão da senha e digitar uma senha inválida e pressiona "Entrar"
- **Resultado esperado:** Que a mensagem "Senha inválida, Tente novamente" apareça em vermelho abaixo da caixinha de senha
- **Status:** A testar

