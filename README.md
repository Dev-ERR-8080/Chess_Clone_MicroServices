# ♟️ Chess Clone Microservices

A real-time, distributed chess backend built with Java and Spring Boot. Players register or sign in with Google, join a rating-based queue and play timed matches with server-side move handling over WebSockets.

> **Status:** completed V1.0 development.

## Architecture

```mermaid
flowchart LR
    C[Client :3000] --> G[API Gateway :8080]
    G --> IAM[IAM]
    G --> MM[Matchmaking]
    G --> GE[Game Engine]
    G --> UP[User Profile]
    IAM -- user registered --> MQ[(RabbitMQ)]
    MQ --> UP
    MM -- Feign: rating --> UP
    MM -- match found --> MQ
    MQ --> GE
    GE -- Feign: start / switch --> T[Timer Referee]
    T -- clock ticks --> R[(Redis)]
    R -- pub/sub --> GE
    T -- timeout --> MQ
    GE <--> R
    MM <--> R
```

Services register with a Eureka server.

## Services

| Module | Responsibility |
| --- | --- |
| `AG_service` | API gateway, CORS, JWT cookie validation |
| `IC_service` | Eureka service discovery |
| `IAM_service` | Registration, login, Google OAuth2, JWT issuing |
| `user_profile_service` | Player profiles and ratings |
| `matchmaking_service` | Rating-based queues |
| `game_engine_service` | Match state, move validation, results, WebSockets |
| `timer_referee_service` | Game clocks and timeouts |
| `common_events` | Shared DTOs and events |

## Tech Stack

Java 17, Spring Boot, Spring Cloud (Gateway, Eureka, OpenFeign), Spring Security, JWT, OAuth2, RabbitMQ, Redis, MySQL, STOMP over SockJS, chesslib, Maven.

## How It Works

- **Matchmaking:** players are stored in Redis sorted sets by rating. The allowed rating gap starts at 50. Unmatched players are removed after 90 seconds.
- **Clocks:** Bullet 1 min, Blitz 3 min, Rapid 10 min, Classic 30 min.
- **Sessions:** the JWT is stored in an HttpOnly cookie and expires after 1 hour.

## API

All requests go through the gateway. Protected routes need the `JWT` cookie.

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/auth/register` | Create an account |
| POST | `/auth/login` | Log in |
| POST | `/auth/logout` | Clear the session cookie |
| GET | `/oauth2/authorization/google` | Sign in with Google |
| GET | `/user/profile` | Current player's profile |
| POST | `/matchmaking/start` | Join a queue |
| POST | `/matchmaking/cancel` | Leave the queue |
| GET | `/game/match/{matchId}/metadata` | Players, status and mode |

Register:

```json
{
  "userName": "player1",
  "userEmailId": "player1@example.com",
  "userFullName": "Player One",
  "country": "India",
  "password": "your-password"
}
```

Join a queue (`CLASSIC`, `RAPID`, `BLITZ` or `BULLET`):

```json
{ "mode": "BLITZ" }
```

### WebSocket (SockJS + STOMP)

Endpoint: `/game/ws`

| Type | Destination | Purpose |
| --- | --- | --- |
| Send | `/app/move` | Submit a move (`matchId`, `uci`) |
| Send | `/app/match/sync` | Request the match state |
| Subscribe | `/topic/match/{matchId}` | Live match updates |
| Subscribe | `/user/queue/match-found` | Match notification |
| Subscribe | `/user/queue/sync` | Sync response |
| Subscribe | `/user/queue/errors` | Errors |

## Getting Started

### Prerequisites

JDK 17+, Maven, Redis, RabbitMQ and MySQL.

### Configuration

Each service needs its own `src/main/resources/application.yml` (not included in the repository). Set the service name, port, Eureka URL and the relevant Redis, RabbitMQ, database and Google OAuth2 settings. The gateway also needs its routes and `jwt.secret`, which must match the IAM signing key.

### Run

```bash
git clone https://github.com/Dev-ERR-8080/Chess_Clone_MicroServices.git
cd Chess_Clone_MicroServices

# install the shared module first
mvn clean install

# then, in separate terminals
cd IC_service && ./mvnw spring-boot:run
```

Repeat the last command for `IAM_service`, `user_profile_service`, `timer_referee_service`, `game_engine_service`, `matchmaking_service` and `AG_service`.

## Roadmap

- [ ] Commit example configuration files
- [ ] Update ratings after each game
- [ ] Docker Compose setup
- [ ] Automated tests for game and matchmaking logic
