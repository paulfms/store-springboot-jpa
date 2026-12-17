# Store • Users and Orders API

[English](./README.md) · **Português**

## Sobre

Explore a relação entre clientes e pedidos por meio de endpoints de consulta. Os pedidos de exemplo têm data, status e referência ao cliente que os fez.

## Exemplo de uso

Consulte a coleção de pedidos e abra o primeiro item para examinar o cliente e o status.

```sh
curl -fsS http://localhost:8080/orders
curl -fsS http://localhost:8080/orders/1
```

## Tecnologias e estrutura

| Local | Responsabilidade |
| --- | --- |
| [`src/main/java/com/educandoweb/course`](./src/main/java/com/educandoweb/course) | Os recursos REST delegam aos serviços e repositórios JPA. Cada pedido referencia um usuário por uma associação muitos-para-um. |
| [`src/main/java/com/educandoweb/course/config/TestConfig.java`](./src/main/java/com/educandoweb/course/config/TestConfig.java) | Insere dois usuários e três pedidos no perfil test. O H2 permite repetir o exemplo após reiniciar. |

## Como testar localmente

Use JDK 17. Inicie o Spring Boot com o perfil test padrão e execute as consultas acima em outro terminal.

```sh
sh ./mvnw spring-boot:run
```
