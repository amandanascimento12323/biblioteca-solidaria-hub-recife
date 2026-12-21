# 📚 Biblioteca Solidária Hub Recife

Esse projeto nasceu de uma iniciativa que já havia sido implementada no escritório da NTT DATA de Recife, troca de livros entre os colaboradores, seu objetivo era estimular a leitura e a troca de ideias entre eles. 

No entanto, por se tratar de modelo de trabalho remoto, muitos colaboradores frequentam pouco o espaço, tornando a dinâmica de trocas mais lenta e pouco acessível. A partir dessa dificuldade tive a ideia de tornar essa biblioteca virtual para que todos pudessem ver em tempo real os títulos disponíveis, se cadastrar para doações e retiradas, bem como poderem comentar sobre obras já lidas. Assim, sem sair de casa os colaboradores podem verificar e já dar início às suas trocas. 

## 🔄 Como funciona

A regra para troca consiste em **Doe 2 livros e retire 1 para manter o acervo sempre crescendo**. 
O processo é bem simples:

- O colaborador entra na aplicação web pelo celular ou desktop;
- Verifica os títulos disponíveis;
- Dentro da própria aplicação tem um link para que ele preencha um formulário (Microsoft Forms) com as suas informações, como e-mail corporativo, área em que atua e os títulos que serão doados, logo abaixo ele escreve o título da obra de seu interesse;
- Caso esteja presencialmente no hub, pode ler o QR Code com a câmera do celular que se encontra junto aos livros que estão na estante de amostra física, dessa forma ele vai direto para o formulário e preenche os dados citados acima;
- O responsável pela biblioteca recebe o pedido, faz a baixa do título escolhido e já faz o cadastro dos livros doados.

## 🛠️ Tecnologias e Ferramentas

- **HTML/CSS/JS (`index.html`):** estrutura e visual da página web.
- **Supabase:** banco de dados onde os títulos ficam salvos.
- **Microsoft Forms:** formulário para registro de doações e retiradas.
- **Netlify Drop:** hospedagem para colocar o site no ar.
- **Inteligência Artificial (Gemini):** apoio no desenvolvimento do código, estruturação e estudos.

## 💡 Aprendizado e Transparência

A ferramenta de inteligência artificial utilizada no projeto serviu como apoio para que eu pudesse desenvolver a ideia, testar e resolver o problema. Como estudante de Análise e Desenvolvimento de Sistemas, estou em processo de construção do meu arcabouço teórico e por meio dele uso projetos assim para que possa treinar as habilidades necessárias para me tornar uma profissional com desenvoltura em resolver problemas de rotina no ambiente de trabalho. 

## 🚀 Acesse o projeto

Você pode visualizar a aplicação no ar clicando [aqui](https://biblioteca-ntt-data.netlify.app/).

## 🧪 Qualidade e Testes (QA)

Este projeto também é utilizado como laboratório prático para meus estudos em **Quality Assurance (QA)**, onde aplico testes manuais, elaboração de cenários (funcionais, negativos e de segurança) e registro de defeitos em uma aplicação real.

- [Ver Casos de Teste](qa/casos-de-teste.md)