# TagarelasApp

Backend de uma plataforma de comunicação em tempo real inspirada no Discord, projetada com foco em desacoplamento arquitetural, comunicação orientada a eventos e segurança.

---

## Visão Geral

O **TagarelasApp** é construído seguindo **Arquitetura Hexagonal (Ports & Adapters)** e princípios de **Domain-Driven Design (DDD)** em uma estrutura **Maven multi-módulo**, mantendo o domínio e os casos de uso isolados de frameworks, banco de dados e mensageria.

### Principais recursos

- **Usuários & Presença:** cadastro, ativação de conta por código OTP (gerado com `SecureRandom`), edição de perfil, troca de senha, banimento/exclusão de conta e atualização de status de presença (`online`, `ausente`, `ocupado`, `offline`).
- **Autenticação & Segurança:** login por e-mail ou username, autenticação stateless via **JWT (HMAC-SHA256 / OAuth2 Resource Server)**, emissão, rotação e revogação de **Refresh Tokens** (logout), além de **Rate Limiting por IP** com **Resilience4j** em rotas públicas.
- **Amizades:** envio, aceite, recusa, bloqueio, remoção e listagem de amizades e solicitações pendentes, com notificações em tempo real.
- **Canais, Grupos & Servidores (Guilds):** suporte a canais de mensagens diretas (DM), canais de servidor (texto e voz) com ordenação por posição, grupos de conversa, convites, mensagens com anexos e controle granular de cargos e permissões (**RBAC**).
- **Eventos & Tempo Real:** publicação e consumo assíncrono de eventos de domínio via **Apache Kafka**, integrados a entregas em tempo real via **WebSocket (STOMP)** autenticado com JWT.
- **Documentação & Observabilidade:** documentação interativa da API REST com **OpenAPI / Swagger UI**, tratamento global padronizado de exceções e endpoints de monitoramento via **Spring Boot Actuator**.

---

## Arquitetura

O projeto é dividido em três módulos Maven com direção de dependência controlada:

```mermaid
flowchart LR
    APP[application\nSpring Boot, REST, WebSocket,\nKafka, RethinkDB, Security] --> SVC[service\nCasos de Uso, DTOs,\nPortas e Eventos]
    APP --> CORE[core\nEntidades, Enums,\nExceções e Regras de Domínio]
    SVC --> CORE
```

| Módulo | Responsabilidade |
| :--- | :--- |
| **`core`** | Domínio puro em Java (zero dependências de frameworks). Contém entidades ricas (`User`, `Guild`, `Role`, `Channel`, `DmChannel`, `GuildChannel`, `GroupChannel`, `Message`, `Friendship`, `GuildInvite`, `RefreshToken`, `Attachment`), enums tipados e catálogo de códigos e exceções de domínio (`ErrorCode`). |
| **`service`** | Camada de aplicação com serviços/casos de uso (`AuthService`, `UserService`, `FriendshipService`, `ChannelService`, `GuildService`, `GroupService`, `RoleService`, `MessageService`), DTOs imutáveis (`records`), eventos de domínio e interfaces de portas (repositórios, encoder de senha, provedor de tokens e publicador de eventos). |
| **`application`** | Camada de entrada e infraestrutura em Spring Boot: controllers REST, configuração de segurança e rate limiting, WebSocket (STOMP), adaptadores de persistência (RethinkDB), adaptadores de mensageria (Apache Kafka), documentação OpenAPI e testes. |

---

## Tecnologias

- **Linguagem:** Java 25
- **Framework:** Spring Boot 4 (WebMVC, Security, OAuth2 Resource Server, Validation, WebSocket, Actuator)
- **Mensageria:** Apache Kafka (modo KRaft) + Kafka UI
- **Banco de Dados:** RethinkDB
- **Resiliência:** Resilience4j (Rate Limiter)
- **Documentação da API:** Springdoc OpenAPI (Swagger UI)
- **Build & Infraestrutura:** Maven (multi-módulo) e Docker Compose

---

## Endpoints Principais (API REST v1)

Prefixo base: `/api/v1`

### Autenticação (`/api/v1/auth`)
| Método | Rota | Descrição | Auth |
| :--- | :--- | :--- | :---: |
| `POST` | `/login` | Autentica o usuário e retorna Access Token JWT + Refresh Token | Pública |
| `POST` | `/refresh` | Valida e rotaciona o Refresh Token, retornando um novo par de tokens | Pública |
| `POST` | `/logout` | Revoga o Refresh Token informado | Pública |

### Usuários (`/api/v1/user`)
| Método | Rota | Descrição | Auth |
| :--- | :--- | :--- | :---: |
| `POST` | `/register` | Registra um novo usuário e dispara código OTP | Pública |
| `POST` | `/activate/{id}` | Ativa a conta validando o código OTP | Pública |
| `POST` | `/resend/code/{id}` | Reenvia o código OTP pelo método de entrega escolhido | Pública |
| `GET` | `/me` | Retorna os dados do usuário autenticado | JWT |
| `PATCH` | `/me` | Atualiza dados do perfil do usuário autenticado | JWT |
| `DELETE` | `/me` | Exclui/desativa a conta do usuário autenticado | JWT |
| `PUT` | `/changePassword` | Altera a senha do usuário autenticado | JWT |
| `PUT` | `/updatePresence` | Atualiza o status de presença | JWT |
| `GET` | `/{id}` | Busca perfil público por ID | JWT |
| `GET` | `/username/{username}` | Busca perfil público por username | JWT |
| `GET` | `/email/{email}` | Busca perfil público por e-mail | JWT |
| `PUT` | `/ban/{id}` | Bane um usuário | JWT |

### Amizades (`/api/v1/friendship`)
| Método | Rota | Descrição | Auth |
| :--- | :--- | :--- | :---: |
| `POST` | `/sendFriendRequest` | Envia uma solicitação de amizade | JWT |
| `PATCH` | `/accept/{friendshipId}` | Aceita uma solicitação pendente | JWT |
| `PATCH` | `/decline/{friendshipId}` | Recusa uma solicitação pendente | JWT |
| `PUT` | `/block/{friendshipId}` | Bloqueia o vínculo de amizade | JWT |
| `GET` | `/accepted` | Lista amizades aceitas | JWT |
| `GET` | `/pending` | Lista solicitações pendentes | JWT |
| `GET` | `/` | Lista todos os vínculos de amizade do usuário | JWT |
| `DELETE` | `/remove/{friendshipId}` | Remove uma amizade | JWT |

### Canais (`/api/v1/channels`)
| Método | Rota | Descrição | Auth |
| :--- | :--- | :--- | :---: |
| `POST` | `/dm/{userTwoId}` | Obtém ou cria um canal de DM entre dois usuários | JWT |
| `GET` | `/dm/{channelId}` | Busca canal de DM por ID | JWT |
| `GET` | `/dm/listAll` | Lista todos os canais de DM do usuário autenticado | JWT |
| `POST` | `/guild` | Cria um canal (texto ou voz) em uma guilda | JWT |
| `PUT` | `/guild/rename/{channelId}` | Renomeia um canal de guilda | JWT |
| `PUT` | `/guild/changePosition/{channelId}` | Altera a posição de um canal na guilda | JWT |
| `GET` | `/guild/list/{guildId}` | Lista todos os canais de uma guilda | JWT |
| `DELETE` | `/guild/{channelId}` | Remove um canal de guilda | JWT |

### WebSocket (STOMP)

- **Endpoint:** `/ws`
- **Autenticação:** header `Authorization: Bearer <token>` no frame `CONNECT`
- **Broker:** prefixos `/topic` e `/queue`, destino de aplicação `/app` e destino por usuário `/user` (ex.: `/user/queue/friendships`)

### Documentação Interativa (Swagger UI)

Com a aplicação em execução (porta padrão `8081`), a especificação OpenAPI e a interface Swagger ficam disponíveis em:
- `http://localhost:8081/swagger-ui.html`
- `http://localhost:8081/v3/api-docs`

---

## Como Executar Localmente

### Pré-requisitos

- **Java 25**
- **Maven 3.9+** (ou o wrapper incluído em `application/mvnw`)
- **Docker** e **Docker Compose**

### Passos

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/GarotoCowboy/tagarelasApp.git
   cd tagarelasApp
   ```

2. **Crie o arquivo `.env` na raiz do projeto** (valores fictícios de exemplo para ambiente local — substitua conforme necessário):
   ```dotenv
   # RethinkDB
   RETHINK_HOST=localhost
   RETHINK_DATABASE=tagarelas_db
   RETHINK_WEB_PORT=8080
   RETHINK_CLIENT_DRIVER_PORT=28015
   RETHINK_CLUSTER_COMMUNICATION_PORT=29015

   # Apache Kafka & Kafka UI
   KAFKA_HOST=localhost
   KAFKA_PORT=9092
   KAFKA_UI_PORT=8089

   # Segurança (mínimo de 32 caracteres para HS256)
   JWT_SECRET=substitua-por-uma-chave-secreta-segura-com-32-ou-mais-chars
   ```
   > **Nota:** O arquivo `.env` já está no `.gitignore` e é carregado automaticamente tanto pelo Docker Compose quanto pelo Spring Boot (`application.properties`). Na inicialização, o banco e as tabelas necessárias no RethinkDB são criados automaticamente.

3. **Suba a infraestrutura (RethinkDB, Apache Kafka e Kafka UI):**
   ```bash
   docker compose up -d
   ```

4. **Compile o projeto multi-módulo:**
   ```bash
   mvn clean install
   ```

5. **Execute a aplicação:**
   ```bash
   mvn -pl application spring-boot:run
   ```

### Testes

Para executar a suíte de testes automatizados:

```bash
mvn test
```

---

## Estrutura do Repositório

```text
tagarelasApp/
├── core/               # Entidades de domínio, enums e exceções
├── service/            # Casos de uso, DTOs (input/output), portas e eventos
├── application/        # Módulo Spring Boot (REST, WebSocket, segurança e adaptadores)
├── docker-compose.yml  # Orquestração local (RethinkDB, Kafka e Kafka UI)
└── pom.xml             # POM agregador multi-módulo
```
