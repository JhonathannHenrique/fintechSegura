# Fintech Segura

Sistema web de controle de finanças pessoais (receitas, despesas e comprovantes em PDF), construído com foco em práticas de segurança na API.

## Sobre o projeto

O usuário cria uma conta, registra receitas e despesas por categoria, anexa o cupom fiscal em PDF e acompanha saldo, total de receitas e total de despesas em um painel. O back-end em Node.js/Express concentra as proteções: validação e sanitização de entrada, lista de campos permitidos, limite de requisições, cabeçalhos de segurança e consultas SQL parametrizadas.

## Funcionalidades

- Cadastro e login de usuário (senha com hash bcrypt e token JWT emitido no login).
- Registro de receitas e despesas com descrição, valor, data e categoria.
  - Receitas: Salário, Freelance, Investimentos, Vendas, Bônus, Outros.
  - Despesas: Alimentação, Transporte, Moradia, Lazer, Saúde, Educação, Compras, Impostos, Outros.
- Upload de cupom fiscal em PDF (até 5 MB) e link para abrir o arquivo no histórico.
- Painel com saldo, total de receitas e total de despesas, calculados no banco.
- Histórico de transações ordenado por data, com exclusão mediante confirmação.

## Segurança implementada

| Ameaça | O que o código faz |
| --- | --- |
| SQL Injection | Todas as consultas usam placeholders (`?`) do `mysql2`, sem concatenação de strings |
| XSS | `xss-clean`, middleware próprio que remove tags HTML do corpo, `escape()` do express-validator e `helmet` com Content Security Policy |
| Força bruta | `express-rate-limit`: 5 tentativas de login a cada 15 minutos por IP e 100 requisições gerais a cada 15 minutos em `/api` |
| Mass Assignment | Middleware `allowFields` descarta qualquer campo fora da lista permitida em cada rota |
| HTTP Parameter Pollution | `hpp` |
| Requisições de outras origens | CORS restrito à URL do front-end (`FRONTEND_URL`) |
| Senhas expostas | Hash bcrypt com custo 12; a senha nunca volta nas respostas |
| Upload malicioso | `multer` aceita apenas `application/pdf` e limita o tamanho a 5 MB |
| Dados inválidos | `express-validator`: nome de 3 a 100 caracteres, e-mail válido, senha com no mínimo 6 caracteres, maiúscula, minúscula e número, valor maior que zero, data ISO 8601 |

O repositório também roda o **Horusec** (análise estática de segurança) via GitHub Actions a cada push.

## Tecnologias

**Back-end:** Node.js, Express 4, MySQL (mysql2/promise), bcrypt, jsonwebtoken, express-validator, helmet, express-rate-limit, xss-clean, hpp, multer, cors, dotenv.

**Front-end:** React 19 (Create React App), Tailwind CSS 3, lucide-react.

**Banco de dados:** MySQL (script em `database.sql`).

## API

| Método | Rota | Descrição |
| --- | --- | --- |
| POST | `/api/register` | Cadastra usuário (`name`, `email`, `password`) |
| POST | `/api/login` | Autentica e retorna token JWT e dados do usuário |
| POST | `/api/transactions` | Cria transação (`multipart/form-data`, arquivo no campo `receipt`) |
| GET | `/api/transactions/:userId` | Lista as transações do usuário |
| DELETE | `/api/transactions/:id` | Exclui uma transação |
| GET | `/api/stats/:userId` | Retorna saldo, total de receitas e total de despesas |

## Como rodar localmente

Pré-requisitos: Node.js 18 ou superior e MySQL (pode ser o do XAMPP).

### 1. Banco de dados

Execute o script `database.sql`. Ele cria o banco `db_fintech`, as tabelas `usuarios` e `transacoes` (com chave estrangeira e exclusão em cascata) e os índices.

### 2. Back-end

```bash
cd backend
npm install
mkdir uploads        # pasta onde os PDFs são gravados
```

Crie um arquivo `backend/.env` com as variáveis:

- `DB_HOST`
- `DB_USER`
- `DB_PASSWORD`
- `DB_NAME`
- `JWT_SECRET`
- `FRONTEND_URL` (opcional, padrão `http://localhost:3000`)
- `PORT` (opcional, padrão `3001`)

```bash
npm start            # ou npm run dev (nodemon)
# API em http://localhost:3001
```

### 3. Front-end

```bash
cd frontend
npm install
npm start            # http://localhost:3000
```

O front-end chama a API em `http://localhost:3001/api`.

## Estrutura de pastas

```
├── backend/
│   ├── server.js                  # sobe o servidor
│   └── src/
│       ├── app.js                 # Express, helmet, CORS, xss, hpp, rate limit e rotas
│       ├── config/database.js     # pool do MySQL (lê o .env)
│       ├── controllers/           # authController e transactionController
│       ├── middleware/            # segurança, validação e upload
│       └── routes/                # rotas de autenticação e de transações
├── frontend/
│   └── src/App.js                 # telas de início, login, cadastro e painel
├── database.sql                   # criação do banco, tabelas e índices
└── .github/workflows/main.yml     # Horusec
```

## Próximos passos

- Exigir o token JWT nas rotas de transação e usar o id do usuário do token, em vez do id enviado pelo cliente.
- Aplicar o limite de tentativas também na rota de cadastro.
- Adicionar testes automatizados da API.

## Autor

**Jhonathan Henrique** · [jhonathanhenrique.com.br](https://jhonathanhenrique.com.br) · [LinkedIn](https://www.linkedin.com/in/jhonathannhenrique/)
