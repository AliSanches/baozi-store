# Baozi Store - API REST

Trabalho da disciplina **Desenvolvimento Web Back-End**.

API REST simples para a Baozi Store (loja de paozinho chines).
- Cadastro de clientes
- Cadastro de produtos
- Cadastro de pedidos

## Tecnologias

- Java 21
- Spring Boot 4.1.2 (Spring MVC, JSON)
- Spring Data JPA (Hibernate)
- Banco relacional H2 (gravado em arquivo `./data/baozistore`)
- Maven (via Maven Wrapper `mvnw`)
- Postman para testes

## Arquitetura (padrão MVC do Spring)

```
src/main/java/com/baozistore
├── BaoziStoreApplication.java   -> classe principal
├── model        -> entidades JPA (Cliente, Produto, Pedido)
├── repository   -> interfaces Spring Data JPA (JpaRepository)
└── controller   -> controllers REST (@RestController)
```

## Entidades

| Entidade | Campos                                                              |
|----------|---------------------------------------------------------------------|
| Cliente  | id (Long), nome (String), clienteDesde (LocalDate)                  |
| Produto  | id (Long), nome (String), preco (BigDecimal), estoque (Boolean)     |
| Pedido   | id (Long), clienteId (Long), produtoId (Long), quantidade (Integer) |

## Endpoints

| Método | Rota           | Descrição                                            |
|--------|----------------|------------------------------------------------------|
| POST   | /clientes      | Cria cliente                                         |
| GET    | /clientes      | Lista todos os clientes                              |
| GET    | /clientes/{id} | Consulta cliente por ID                              |
| PUT    | /clientes/{id} | Atualiza cliente (opcional)                          |
| DELETE | /clientes/{id} | Apaga cliente                                        |
| POST   | /produtos      | Cria produto                                         |
| GET    | /produtos      | Lista todos os produtos                              |
| GET    | /produtos/{id} | Consulta produto por ID                              |
| PUT    | /produtos/{id} | Atualiza produto (opcional)                          |
| DELETE | /produtos/{id} | Apaga produto                                        |
| POST   | /pedidos       | Registra pedido                                      |
| GET    | /pedidos       | Lista todos os pedidos                               |
| GET    | /pedidos/{id}  | Consulta pedido por ID                               |
| PUT    | /pedidos/{id}  | Atualiza pedido (opcional)                           |
| DELETE | /pedidos/{id}  | Apaga pedido                                         |

### Exemplos de JSON

```json
POST /clientes
{ "nome": "Fulano1234567", "clienteDesde": "2026-12-13" }

POST /produtos
{ "nome": "Baozi de Porco", "preco": 8.50, "estoque": true }

POST /pedidos
{ "clienteId": 1, "produtoId": 1, "quantidade": 6 }
```

## Como executar

Pré-requisito: JDK 21 instalado.

Windows:
```
mvnw.cmd spring-boot:run
```

Linux/Mac:
```
./mvnw spring-boot:run
```

A API sobe em `http://localhost:8080`.
Console do banco H2: `http://localhost:8080/h2-console` (JDBC URL `jdbc:h2:file:./data/baozistore`, usuário `sa`, senha vazia).