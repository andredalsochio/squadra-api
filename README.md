# Patota API

API REST modular para o ecossistema Patota, centralizando patotas, jogadores, eventos e torneios.

## Visão geral

Este backend organiza os domínios principais da aplicação Patota em módulos independentes. A estrutura favorece evolução incremental, separação de responsabilidades e integração com diferentes clientes, como aplicações web e mobile.

## Destaques

- Módulos separados para patotas, jogadores, eventos e torneios.
- Persistência de dados com MongoDB e Mongoose.
- Configuração por ambiente e suporte a CORS.
- Estrutura preparada para evolução de regras e endpoints.
- Testes unitários e de integração com Jest e Supertest.
- `docker-compose.yml` incluído para apoiar o ambiente local.

## Stack

- NestJS 11
- TypeScript
- Node.js
- MongoDB
- Mongoose
- Jest e Supertest

## Como executar

```bash
npm install
npm run start:dev
```

Outros comandos úteis:

```bash
# execução padrão
npm run start

# build
npm run build

# produção
npm run start:prod

# testes
npm run test
npm run test:e2e
npm run test:cov
```

Antes de iniciar, configure o MongoDB e as variáveis de ambiente esperadas pela aplicação.

## Estrutura

```text
src/
├── events/        # Eventos
├── patotas/       # Patotas
├── players/       # Jogadores
├── tournaments/   # Torneios
├── app.module.ts   # Módulo raiz
└── main.ts         # Inicialização da API
```

## Contexto

Projeto público de portfólio voltado a arquitetura backend modular, modelagem de domínios e construção de APIs com NestJS.
