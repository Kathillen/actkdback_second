# ACTKD Backend

API backend da aplicação **ACTKD**, responsável pelo gerenciamento de dados da aplicação e comunicação com o banco de dados através de uma **API REST**.

Este projeto foi desenvolvido com foco em aprendizado prático de **desenvolvimento backend com JavaScript**, criação de APIs e integração com banco de dados.

O sistema fornece endpoints para gerenciamento de dados e serve como base para integração com aplicações **frontend**.

---

# Tecnologias Utilizadas

* **Node.js**
* **Express.js**
* **JavaScript**
* **Supabase**
* **PostgreSQL**
* **REST API**
* **Git & GitHub**

---

# Funcionalidades

* Criação de registros no banco de dados
* Listagem de dados armazenados
* Atualização de registros
* Exclusão de dados
* Integração com banco de dados remoto
* API preparada para consumo por aplicações frontend

Essas operações seguem o padrão **CRUD (Create, Read, Update, Delete)** comum em APIs REST. ([GitHub][1])

---

# Estrutura do Projeto

```
actkdback
│
├── src
│   ├── controllers
│   ├── routes
│   ├── services
│   ├── database
│   └── server.js
│
├── package.json
└── README.md
```

**controllers**
Responsáveis por lidar com as requisições e respostas da API.

**routes**
Definem os endpoints disponíveis no sistema.

**services / database**
Camada responsável pela comunicação com o banco de dados.

---

# Instalação

Clone o repositório:

```bash
git clone https://github.com/Kathillen/actkdback.git
```

Entre na pasta do projeto:

```bash
cd actkdback
```

Instale as dependências:

```bash
npm install
```

---

# Configuração do Ambiente

Crie um arquivo `.env` na raiz do projeto.

Exemplo:

```
PORT=3000
DATABASE_URL=your_database_url
SUPABASE_KEY=your_key
SUPABASE_URL=your_url
```

---

# Executando o Projeto

Modo desenvolvimento:

```bash
npm run dev
```

Modo produção:

```bash
npm start
```

Servidor disponível em:

```
http://localhost:3000
```

---

# Exemplos de Endpoints

| Método | Endpoint      | Descrição                 |
| ------ | ------------- | ------------------------- |
| GET    | /students     | Lista todos os estudantes |
| GET    | /students/:id | Busca um estudante        |
| POST   | /students     | Cria um novo estudante    |
| PUT    | /students/:id | Atualiza um estudante     |
| DELETE | /students/:id | Remove um estudante       |

---

# Integração com Frontend

Esta API foi desenvolvida para ser consumida por aplicações frontend através de requisições HTTP.

Exemplo usando **fetch**:

```javascript
fetch("http://localhost:3000/students")
  .then(res => res.json())
  .then(data => console.log(data))
```

---

# Objetivo do Projeto

Este projeto faz parte do meu processo de aprendizado em **desenvolvimento backend com JavaScript**, com foco em:

* construção de APIs REST
* integração com banco de dados
* organização de código backend
* boas práticas de desenvolvimento

---
