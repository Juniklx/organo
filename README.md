# 📚 Organo

Aplicação web desenvolvida com **Angular**, criada durante o curso de **Formação Angular** da [Alura](https://www.alura.com.br/), como projeto prático para consolidar conceitos de componentização, comunicação entre componentes, diretivas de controle de fluxo e boas práticas com Angular CLI.

O Organo é um catálogo para **organizar uma estante pessoal de livros**, agrupando o acervo por gênero literário e permitindo marcar títulos como favoritos.

## ✨ Funcionalidades

- Listagem de livros organizados por gênero literário (Romance, Mistério, Fantasia, Ficção Científica, Técnicos)
- Marcação de livros como favoritos, com atualização visual instantânea
- Mensagem ilustrada exibida quando um gênero ainda não possui livros cadastrados
- Interface totalmente componentizada, com cabeçalho, rodapé e cards reutilizáveis

## 🛠️ Tecnologias utilizadas

- [Angular](https://angular.dev/) 20 (standalone components, `input()` signals)
- TypeScript
- HTML5 & CSS3

## 🚀 Como executar o projeto

Pré-requisitos: [Node.js](https://nodejs.org/) e o [Angular CLI](https://angular.dev/tools/cli) instalados.

\`\`\`
# Clone o repositório
git clone https://github.com/Juniklx/organo.git

# Acesse a pasta do projeto
cd organo

# Instale as dependências
npm install

# Rode o servidor de desenvolvimento
npm start
\`\`\`

Depois, abra o navegador em `http://localhost:4200/`. A aplicação recarrega automaticamente a cada alteração nos arquivos-fonte.

## 🧪 Testes

\`\`\`bash
npm test
\`\`\`

Executa os testes unitários via [Karma](https://karma-runner.github.io).

## 📚 Sobre o projeto

Este projeto foi desenvolvido como parte do curso de Angular da Alura, com foco no aprendizado prático de:

- Componentes standalone e `input()` signals do Angular 20
- Comunicação e reaproveitamento de componentes (`LivroComponent` dentro de `GeneroLiterarioComponent`)
- Diretivas de controle de fluxo (`@for`, `@if`/`@else`)
- Organização de dados com `Map` para agrupar livros por gênero
- Estilização condicional com `[ngClass]`
