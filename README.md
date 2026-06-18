# 🛒 Product API

API REST desenvolvida com Spring Boot para gerenciamento de produtos.

Este projeto foi criado com o objetivo de praticar conceitos fundamentais de desenvolvimento backend, incluindo criação de APIs REST, persistência de dados com JPA, validação de dados, migrations e implementação de Soft Delete.

---

## 🚀 Tecnologias Utilizadas

* Java
* Spring Boot
* Spring Web
* Spring Data JPA
* Hibernate
* Jakarta Validation
* Lombok
* Banco de Dados Relacional
* Flyway (Migrations)
* Maven

---

## 📚 Conceitos Praticados

* Arquitetura em camadas
* API REST
* CRUD de Produtos
* DTO (Data Transfer Object)
* Java Records
* Persistência com JPA
* Repository Pattern
* Validação de dados
* UUID como identificador
* Soft Delete
* Versionamento de banco de dados com migrations

---

## 📁 Estrutura do Projeto

```text
src
└── main
    ├── java
    │   └── br.com.larissa.product_api
    │       ├── controller
    │       │   └── ProductController
    │       │
    │       └── domain
    │           └── product
    │               ├── Product
    │               ├── ProductRepository
    │               └── RequestProduct
    │
    └── resources
        └── db
            └── migration
```

---

## 📌 Funcionalidades

### ✅ Cadastrar Produto

Permite cadastrar um novo produto.

### ✅ Listar Produtos

Retorna apenas produtos ativos.

### ✅ Atualizar Produto

Permite atualizar nome e preço de um produto existente.

### ✅ Excluir Produto

Realiza exclusão lógica (Soft Delete), mantendo o registro no banco de dados.

---

## 🔗 Endpoints

### Listar Produtos

```http
GET /product
```

#### Resposta

```json
[
  {
    "id": "9d3e0d65-6bca-4af0-8e18-1e4e0c26e7d7",
    "name": "Notebook",
    "price_in_cents": 350000,
    "active": true
  }
]
```

---

### Cadastrar Produto

```http
POST /product
```

#### Body

```json
{
  "name": "Mouse Gamer",
  "price_in_cents": 12000
}
```

#### Resposta

```http
200 OK
```

---

### Atualizar Produto

```http
PUT /product
```

#### Body

```json
{
  "id": "9d3e0d65-6bca-4af0-8e18-1e4e0c26e7d7",
  "name": "Mouse Gamer RGB",
  "price_in_cents": 15000
}
```

#### Resposta

```http
200 OK
```

---

### Excluir Produto

```http
DELETE /product/{id}
```

#### Exemplo

```http
DELETE /product/9d3e0d65-6bca-4af0-8e18-1e4e0c26e7d7
```

#### Resposta

```http
204 No Content
```

---

## ✔️ Validações

### Nome

Obrigatório.

```java
@NotBlank
String name
```

### Preço

Obrigatório.

```java
@NotNull
Integer price_in_cents
```

---

## 🗄️ Estrutura da Tabela

```sql
CREATE TABLE product (
    id TEXT PRIMARY KEY UNIQUE NOT NULL,
    name TEXT NOT NULL,
    price_in_cents INTEGER NOT NULL
);
```

---

## 🔄 Migrations

### V1 - Criação da tabela

```sql
CREATE TABLE product (
    id TEXT PRIMARY KEY UNIQUE NOT NULL,
    name TEXT NOT NULL,
    price_in_cents INTEGER NOT NULL
);
```

### V2 - Implementação do Soft Delete

```sql
ALTER TABLE product ADD active BOOLEAN;

UPDATE product SET active = true;
```

---

## 🧠 Regra de Negócio

A aplicação utiliza Soft Delete.

Ao excluir um produto, o registro não é removido fisicamente do banco de dados.

Em vez disso, o campo:

```java
active
```

é alterado para:

```java
false
```

Dessa forma:

* O histórico é preservado.
* Os dados não são perdidos.
* Apenas produtos ativos são exibidos na listagem.

---

## ▶️ Como Executar o Projeto

### Clonar o repositório

```bash
git clone https://github.com/seu-usuario/product-api.git
```

### Entrar na pasta

```bash
cd product-api
```

### Executar o projeto

```bash
mvn spring-boot:run
```

Ou executar diretamente pela IDE.


---

Projeto desenvolvido para fins de estudo e prática de desenvolvimento Backend com Spring Boot.
