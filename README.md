# Events API

API REST desenvolvida com **Spring Boot** para gerenciamento de **eventos** e **cidades**.

## 📊 Modelo de Domínio

![Modelo de Domínio](docs/domain-model.png)

Relacionamento:

* Uma **City (Cidade)** pode possuir vários **Events (Eventos)**.
* Um **Event (Evento)** pertence a apenas uma **City (Cidade)**.

---

## 🚀 Tecnologias utilizadas

* Java 21
* Spring Boot
* Spring Data JPA
* H2 Database
* Maven
* JUnit
* MockMvc

---

## 📌 Requisitos do desafio

**Mínimo para aprovação: 6 de 7 critérios**

### Cities

* `DELETE /cities/{id}` deve retornar **404 Not Found** quando o id não existir
* `DELETE /cities/{id}` deve retornar **204 No Content** quando o id for independente
* `DELETE /cities/{id}` deve retornar **400 Bad Request** quando o id for dependente
* `POST /cities` deve inserir um novo recurso
* `GET /cities` deve retornar os recursos **ordenados por nome**

### Events

* `PUT /events/{id}` deve atualizar o recurso quando o id existir
* `PUT /events/{id}` deve retornar **404 Not Found** quando o id não existir

---

## ▶️ Como executar o projeto

Clone o repositório:

```bash
git clone https://github.com/thiagosohsa/spring-events-api.git
```

Acesse a pasta do projeto:

```bash
cd spring-events-api
```

Execute a aplicação:

```bash
mvn spring-boot:run
```

---

## 🧪 Executando os testes

```bash
mvn test
```

---

## 📂 Estrutura do projeto

```
src/main/java
├─ controllers
│  └─ handlers
├─ dto
├─ entities
├─ repositories
├─ services
│  └─ exceptions
```

---
