[[Home]] > Como Executar

# Como Executar o Projeto

## Pre-requisitos

- Node.js 20+

## Setup

```bash
# Clonar e instalar
git clone https://github.com/HenriquePatti/provus-finance.git
cd provus-finance/api
npm install

# Configurar ambiente
# Mac/Linux:
cp .env.example .env
# Windows (cmd):
# copy .env.example .env

# Criar banco e aplicar migrations (inclui 13 categorias padrao)
npm run db:migrate

# Iniciar a API
npm start
```

## URLs

| Recurso | URL |
|---|---|
| API | http://localhost:3000 |
| Swagger | http://localhost:3000/api-docs |

## Comandos Disponiveis

| Comando | Descricao |
|---|---|
| `npm start` | Inicia a API |
| `npm run dev` | Inicia com hot-reload |
| `npm test` | Roda testes (159 passing + 5 pending) |
| `npm run test:report` | Gera relatorio HTML (Mochawesome) |
| `npm run test:setup` | Aplica migrations no banco de teste |
| `npm run db:migrate` | Aplica migrations |
| `npm run db:seed` | Roda seeds |
| `npm run db:reset` | Reseta banco e recria |

## Variaveis de Ambiente (.env)

| Variavel | Descricao | Padrao |
|---|---|---|
| PORT | Porta da API | 3000 |
| NODE_ENV | Ambiente | development |
| JWT_SECRET | Chave para assinar tokens JWT | (obrigatorio) |
| JWT_EXPIRES_IN | Duracao do token | 24h |
| DB_PATH | Caminho do banco SQLite | ./database/provus.db |
| BCRYPT_ROUNDS | Custo do hash bcrypt | 10 |

## Rodar Testes

```bash
# Suite completa
npm test

# Relatorio HTML interativo
npm run test:report
open reports/mochawesome/provus-finance.html
```

---

[[Home]]
