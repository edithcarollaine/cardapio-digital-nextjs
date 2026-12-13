# Cardápio digital

Cardápio digital para restaurantes, em que o cliente escolhe se vai comer no local ou levar e navega pelos produtos separados por categoria. Cada restaurante tem a própria página, acessada pelo seu endereço (*slug*).

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

<!-- Coloque aqui um print da tela inicial e do cardápio:
<p align="center">
  <img src="docs/tela-inicial.png" alt="Tela inicial" width="260">
  <img src="docs/cardapio.png" alt="Cardápio" width="260">
</p>
-->

## Funcionalidades

- Página própria para cada restaurante, com logo e nome
- Escolha da forma de consumo: **para comer aqui** ou **para levar**
- Cardápio com produtos organizados por **categoria**, com rolagem horizontal entre elas
- Preço de cada produto formatado em reais

**Em desenvolvimento:** carrinho e pedidos. O banco de dados já tem as tabelas de pedidos, itens e status (pendente, em preparo, finalizado).

## Modelo de dados

```
Restaurant ──< MenuCategory ──< Product
     │                              │
     └──────< Order ──< OrderProduct ┘
```

Feito com **Prisma** sobre **PostgreSQL**, com exclusão em cascata e *slug* único por restaurante.

## Como rodar

### Pré-requisitos

- Node.js 18 ou mais recente
- Um banco PostgreSQL

### Passo a passo

```bash
git clone https://github.com/edithcarollaine/cardapio-digital-nextjs.git
cd cardapio-digital-nextjs
npm install
```

Crie um arquivo `.env` na raiz com o endereço do banco:

```
DATABASE_URL="postgresql://usuario:senha@localhost:5432/cardapio"
```

Crie as tabelas, popule com dados de exemplo e suba o projeto:

```bash
npx prisma migrate dev
npx prisma db seed
npm run dev
```

Acesse `http://localhost:3000/fsw-donalds`, o restaurante de exemplo criado pelo seed.

## Tecnologias

Next.js 15 · React · TypeScript · Prisma · PostgreSQL · Tailwind CSS · shadcn/ui

## Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).
