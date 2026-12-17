<p align="center">
  <img src="https://cdn.simpleicons.org/react/8B5CF6" width="96" alt="App Delivery">
</p>

<h1 align="center">App Delivery</h1>

<p align="center">

![linguagem](https://img.shields.io/badge/linguagem-TypeScript-3178C6?logo=typescript&logoColor=white)
![stack](https://img.shields.io/badge/stack-React-087EA4?logo=react&logoColor=white)
![stack](https://img.shields.io/badge/stack-Vite-646CFF?logo=vite&logoColor=white)
![stack](https://img.shields.io/badge/stack-Spring%20Boot-6DB33F?logo=springboot&logoColor=white)
![status](https://img.shields.io/badge/status-parado-6E7781)

</p>

> Nova versão de um aplicativo de delivery: front-end em React, Vite e TypeScript e API em Spring Boot com autenticação JWT.

> [!NOTE]
> Projeto de estudo interrompido em fase inicial: há a página de login no front-end e o cadastro e login de clientes na API. A versão original, completa, está em [project-app-delivery](https://github.com/antonioclp/project-app-delivery).

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Front-end | React 18, TypeScript, Vite, React Router, Axios |
| Back-end | Java 17, Spring Boot 3, Spring Security, Spring Data JPA, JWT |
| Banco de dados | MySQL 8 (via Docker Compose) |

## Estrutura

| Pasta | Conteúdo |
| --- | --- |
| `frontend/` | Aplicação React com Vite |
| `backend/` | API Spring Boot |

## Rotas da API

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/customer/create` | Cadastra um cliente |
| `POST` | `/auth/login` | Autentica o cliente e retorna o token |

## Requisitos

- Node.js 18 ou superior e npm
- Java 17 e Maven
- Docker e Docker Compose (para o MySQL)

## Como executar

```bash
git clone https://github.com/antonioclp/app-delivery.git
cd app-delivery
```

Banco de dados e API (porta `8080`):

```bash
cd backend
docker compose up -d
mvn spring-boot:run
```

Front-end (porta `5173`), em outro terminal:

```bash
cd frontend
npm install
npm run dev
```

## Autoria

Desenvolvido por **Antonio Santana**.

[LinkedIn](https://www.linkedin.com/in/antoniosgn/) · [GitHub](https://github.com/antonioclp)
