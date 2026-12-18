# BackEnd-SyncIT

API REST em Java com Spring Boot para o **cadastro de usuários**, desenvolvida para o projeto SyncIT. A aplicação segue uma arquitetura em camadas com o padrão **Gateway**, separando as regras de negócio do acesso aos dados, e persiste as informações em um banco MySQL.

Para quem ainda não conhece: a API permite criar, listar, consultar e excluir usuários. As senhas são armazenadas de forma criptografada com BCrypt, e os dados enviados no cadastro são validados antes de serem gravados.

## Funcionalidades

- Cadastro de usuário com validação dos campos.
- Listagem de todos os usuários.
- Consulta de usuário por ID.
- Exclusão de usuário por ID.
- Criptografia da senha com BCrypt.

## Validações do cadastro

| Campo | Regra |
| :--- | :--- |
| Nome | Obrigatório, com pelo menos 2 caracteres |
| Sobrenome | Obrigatório, com pelo menos 2 caracteres |
| E-mail | Obrigatório e em formato válido |
| Senha | Obrigatória, com pelo menos 6 caracteres |
| Telefone | Obrigatório, com pelo menos 14 caracteres |
| Empresa | Opcional, com pelo menos 2 caracteres quando informada |

## Tecnologias

- Java 17
- Spring Boot 3.3.4
- Spring Web
- Spring Data JPA / Hibernate
- Bean Validation (Spring Boot Starter Validation)
- Spring Security Crypto (BCrypt)
- MySQL (driver MySQL Connector/J)
- Maven (com Maven Wrapper)

## Arquitetura

- **Controller** (\`UserController\`): expõe os endpoints HTTP.
- **Service** (\`UserService\`): concentra as regras de negócio.
- **Gateway** (\`UserGatewayInterface\`, \`UserGatewayJPA\`, \`UserGatewayRepository\`): abstrai o acesso ao banco de dados.
- **Entity** (\`UserEntity\`): mapeamento da tabela de usuários.
- **DTOs** (\`CreateUserDTO\`, \`UpdateUserDTO\`): objetos de entrada das requisições.
- **Util** (\`BcryptUtil\`): geração do hash das senhas.

## Estrutura do projeto

\`\`\`text
.
├── .mvn/wrapper/
├── src/
│   ├── main/
│   │   ├── java/com/backend/SyncIT/
│   │   │   ├── user/
│   │   │   │   ├── dto/              # CreateUserDTO e UpdateUserDTO
│   │   │   │   ├── entity/           # UserEntity
│   │   │   │   ├── gateways/         # Interface e implementações do gateway
│   │   │   │   ├── UserController.java
│   │   │   │   └── UserService.java
│   │   │   ├── util/BcryptUtil.java
│   │   │   └── SyncItApplication.java
│   │   └── resources/application.properties
│   └── test/
├── mvnw
├── mvnw.cmd
└── pom.xml
\`\`\`

## Endpoints

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| \`POST\` | \`/usuario\` | Cadastra um usuário |
| \`GET\` | \`/usuario\` | Lista todos os usuários |
| \`GET\` | \`/usuario/{id}\` | Busca um usuário por ID |
| \`DELETE\` | \`/usuario/{id}\` | Exclui um usuário por ID |

## Como executar

### Pré-requisitos

- JDK 17
- MySQL em execução local
- Não é necessário instalar o Maven: o projeto inclui o Maven Wrapper

### Configuração do banco

Em \`src/main/resources/application.properties\`, a aplicação está configurada para o banco \`syncit\` em \`localhost:3306\`, com o usuário \`root\`. Ajuste a URL, o usuário e a senha conforme o seu ambiente e crie o banco antes de iniciar:

\`\`\`sql
CREATE DATABASE syncit;
\`\`\`

Com \`spring.jpa.hibernate.ddl-auto=update\`, as tabelas são criadas ou atualizadas automaticamente.

### Passos

\`\`\`bash
git clone https://github.com/MyNameIsGustavo/BackEnd-SyncIT.git
cd BackEnd-SyncIT

# Linux/macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
\`\`\`

A API fica disponível em http://localhost:8080.

## Autor

Gustavo Rocha.
