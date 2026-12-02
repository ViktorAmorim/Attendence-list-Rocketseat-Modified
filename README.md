# Lista de Presença (Rocketseat Modified)

Aplicação web simples de lista de presença desenvolvida com **React**, **TypeScript** e **Vite**, baseada no projeto da Rocketseat com modificações personalizadas.

## Funcionalidades

- **Perfil via GitHub API**: carrega automaticamente o nome e a foto de perfil do usuário configurado (`https://api.github.com/users/viktoramorim`) no cabeçalho da aplicação.
- **Adição de participantes**: permite digitar o nome no campo de texto (com pré-visualização em tempo real) e adicioná-lo à lista com o horário exato do registro (`HH:mm:ss` no formato `pt-br`).
- **Validação de campo obrigatório**: exibe a mensagem `"Campo Obrigatório."` ao tentar adicionar um item com o campo vazio.
- **Limpeza de erro**: botão `"Limpar erro"` para ocultar a mensagem de validação.

## Tecnologias Utilizadas

- [React](https://react.dev/) (`^18.2.0`)
- [TypeScript](https://www.typescriptlang.org/) (`^5.0.3`)
- [Vite](https://vitejs.dev/) (`^7.3.1`)
- [ESLint](https://eslint.org/) & [Prettier](https://prettier.io/) para padronização e formatação de código

## Estrutura do Projeto

```text
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.js
└── src/
    ├── main.jsx
    ├── Components/
    │   └── Card/
    │       ├── index.tsx
    │       └── styles.css
    ├── pages/
    │   └── Home/
    │       ├── index.tsx
    │       └── style.css
    └── styles/
        └── global.css
```

## Como Executar o Projeto

### Pré-requisitos

- [Node.js](https://nodejs.org/) e `npm` instalados.

### Instalação e execução

1. Clone o repositório:
   ```bash
   git clone https://github.com/ViktorAmorim/Attendence-list-Rocketseat-Modified.git
   ```

2. Acesse a pasta do projeto:
   ```bash
   cd Attendence-list-Rocketseat-Modified
   ```

3. Instale as dependências:
   ```bash
   npm install
   ```

4. Inicie o servidor de desenvolvimento:
   ```bash
   npm run dev
   ```

## Scripts Disponíveis

| Script            | Comando        | Descrição                                           |
| ----------------- | -------------- | --------------------------------------------------- |
| `npm run dev`     | `vite`         | Inicia o servidor local de desenvolvimento          |
| `npm run build`   | `vite build`   | Gera a build de produção                            |
| `npm run preview` | `vite preview` | Visualiza localmente a build gerada para produção   |
