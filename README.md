# RecoMix

RecoMix é uma **plataforma web de entretenimento** onde os usuários podem explorar, remixar e compartilhar conteúdos como filmes, séries, animes e jogos, recebendo **recomendações personalizadas** com base nos seus gostos.

---

## Funcionalidades

* Criar e gerir uma **watchlist pessoal** de filmes, séries, animes e jogos.
* Marcar conteúdos como:

  * A ver
  * Em andamento
  * Concluído
* Dar **notas e reviews pessoais**.
* **Explorar, remixar e compartilhar conteúdos** com outros usuários.
* Receber **recomendações automáticas** baseadas nos interesses do usuário.
* Consultar **estatísticas e histórico de consumo**.

---

## Tecnologias

* **Backend:** Java + Spring Boot (REST API, Spring Data JPA, Spring Security)
* **Banco de dados:** PostgreSQL
* **Frontend:** React.js
* **Autenticação:** JWT (JSON Web Tokens)
* **Controle de versão:** Git + GitHub
* **Gerenciamento de dependências:** Maven

---

## Extras futuros

* Dashboard com **estatísticas detalhadas**
* Integração com **APIs externas** (IMDB, RAWG)
* **Recomendações avançadas** baseadas em preferências complexas
* Sistema de **compartilhamento e remixagem de conteúdos**

---

## Estrutura do Projeto

```
recomix/
├─ backend/       # Código do Spring Boot
├─ frontend/      # Código do React.js
├─ README.md      # Este arquivo
└─ pom.xml        # Configuração Maven
```

---

## Como Rodar o Projeto

### Backend

```bash
cd backend
mvn clean install
mvn spring-boot:run
```

### Frontend (React.js)

```bash
cd frontend
npm install
npm start
```

O backend estará disponível em `http://localhost:8080` e o frontend em `http://localhost:3000`.

---

## Contribuição

Contribuições são bem-vindas! Faça um fork do repositório, crie sua feature branch, e depois abra um Pull Request.

---
