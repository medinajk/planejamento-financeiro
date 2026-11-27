# Sistema Web de Planejamento Financeiro

Projeto desenvolvido para a disciplina **Desenvolvimento Web II** — Engenharia de
Software, UNAERP. Implementa integralmente o escopo, os requisitos funcionais e
não funcionais e as regras de negócio descritos na documentação (ABNT) do
projeto.

## Tecnologias utilizadas

| Camada         | Tecnologia                                              |
|----------------|----------------------------------------------------------|
| Front-end      | HTML5, CSS3, JavaScript puro (ES6+), Chart.js (via CDN)  |
| Back-end       | Node.js + Express                                        |
| Banco de dados | SQLite (via `better-sqlite3`)                             |
| Autenticação   | JWT (JSON Web Token) + `bcryptjs` para hash de senha      |
| Ferramentas    | Git/GitHub, VS Code                                       |


## Estrutura de pastas

```
planejamento-financeiro/
├── backend/
│   ├── db/
│   │   └── database.js       # conexão e schema do SQLite (modelo de dados)
│   ├── middleware/
│   │   └── auth.js           # middleware de autenticação JWT
│   ├── routes/
│   │   ├── auth.js           # cadastro, login, logout, perfil (RF01-RF03)
│   │   ├── categorias.js      # categorias (RF08)
│   │   ├── lancamentos.js     # receitas/despesas (RF04-RF10)
│   │   ├── dashboard.js       # saldo, resumo, gráficos (RF11-RF13)
│   │   ├── metas.js          # metas financeiras e aportes (RF14-RF18)
│   │   ├── orcamentos.js      # limites de gastos (RF19-RF20)
│   │   └── relatorios.js      # relatórios e alertas (seções 20-21)
│   ├── utils/
│   │   └── regrasNegocio.js  # RN01 a RN09
│   ├── server.js
│   ├── package.json
│   └── .env.example
└── frontend/
    ├── index.html            # tela de login
    ├── cadastro.html
    ├── dashboard.html
    ├── lancamentos.html
    ├── metas.html
    ├── orcamento.html
    ├── relatorios.html
    ├── perfil.html
    ├── css/style.css
    └── js/ (api.js, nav.js e um script por tela)
```

## Como executar

Pré-requisito: Node.js 18 ou superior.

```bash
cd backend
npm install
cp .env.example .env
npm start
```

O servidor sobe em `http://localhost:3000` e já serve o front-end estático
(a pasta `frontend/`) — basta abrir `http://localhost:3000` no navegador
para acessar a tela de login. Não é necessário nenhum servidor separado
para o front-end.

O banco de dados SQLite (`backend/db/planejamento.db`) é criado
automaticamente na primeira execução, com todas as tabelas do modelo de
dados da seção 14 da documentação.
