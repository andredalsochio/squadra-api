# ![](docs/squadra.svg) Squadra API

This REST API powers [Squadra Web](https://github.com/andredalsochio/squadra-web). It manages players and events, generates fixtures based on the number of teams and advances semifinal winners to the final in four-team tournaments.

**NestJS 11 · TypeScript · MongoDB · Mongoose**

## Architecture

```mermaid
flowchart LR
  Web[Squadra Web] --> C[REST controllers]
  C --> S[Domain services]
  S --> M[Mongoose models]
  M --> DB[(MongoDB)]
```

The [root module](src/app.module.ts) loads four feature modules. Each has its own controller and service. The [tournament service](src/tournaments/tournaments.service.ts) generates fixtures from the number of teams. The [group service](src/patotas/patotas.service.ts) stores monthly fees as MongoDB Decimal128 values and returns numbers in its response DTO.

## Tournament formats

| Teams | Generated matches |
| --- | --- |
| 2 | One final |
| 3 | Three round-robin matches |
| 4 | Two semifinals and a final |
| 5 or more | Each pair of teams meets once |

For four teams, finishing a semifinal with a decisive score fills the corresponding slot in the final. A tied semifinal leaves that slot undecided.

## Getting started

Use Node.js 22.13+, npm and a local MongoDB instance. To start MongoDB with Docker Compose, run the following from the repository root.

```bash
docker compose up -d patota-db
npm ci
```

Create a local `.env` file. For the [Compose service](docker-compose.yml), replace the placeholders with its local MongoDB credentials. For an existing database, use its connection string instead.

```dotenv
DB_STRING=mongodb://<username>:<password>@localhost:27017/patota?authSource=admin
PORT=3000
```

`DB_STRING` is required. `PORT` defaults to 3000. Keep local credentials out of Git.

```bash
npm run start:dev
```

Use a local test database. The public API has no login endpoint. The web client’s regular sign-in flow requires a separate service.

## Create a group and add a player

```bash
BASE=http://localhost:3000
curl -i "$BASE/patotas" -H 'Content-Type: application/json' -d '{
  "title": "Futebol de Quinta",
  "patotaOwner": "Bruno Lima",
  "patotaDate": "2026-09-10T18:00:00.000Z",
  "amountPlayers": 18,
  "monthlyValue": 80
}'
```

The API returns `201 Created` and the new group. Copy its `id` into the next command.

```bash
GROUP_ID='<id from the response>'
curl -i "$BASE/patotas/$GROUP_ID/players" -H 'Content-Type: application/json' -d '{"name":"Ana Silva"}'
curl "$BASE/patotas/$GROUP_ID/players"
```

## Try a four-team tournament

Use the same group ID to create a bracket with two semifinals and a final.

```bash
curl "$BASE/patotas/$GROUP_ID/tournaments" -H 'Content-Type: application/json' -d '{
  "title": "Copa de Verão",
  "teamNames": ["Horizonte", "Atlético", "União", "Estrela"],
  "teams": [["Ana","Bruno"], ["Clara","Diego"], ["Elisa","Felipe"], ["Gabi","Hugo"]]
}'
```

Copy the tournament’s `_id` and record the first semifinal.

```bash
TOURNAMENT_ID='<tournament _id>'
curl -X PUT "$BASE/patotas/$GROUP_ID/tournaments/$TOURNAMENT_ID/matches/s1" \
  -H 'Content-Type: application/json' \
  -d '{"homeScore":3,"awayScore":1,"isFinished":true}'
```

In the returned `matches` array, the final’s `homeTeamIndex` should now be `0` (Horizonte).

## Endpoint reference

| Resource | Methods | Path |
| --- | --- | --- |
| Groups | GET, POST | `/patotas` |
| One group | GET, PUT, DELETE | `/patotas/:id` |
| Players | GET, POST | `/patotas/:patotaId/players` |
| Remove player | DELETE | `/patotas/:patotaId/players/:playerId` |
| Events | GET, POST | `/patotas/:patotaId/events` |
| Remove event | DELETE | `/patotas/:patotaId/events/:eventId` |
| Tournaments | GET, POST | `/patotas/:patotaId/tournaments` |
| Match result | PUT | `/patotas/:patotaId/tournaments/:tournamentId/matches/:matchId` |

To update a match, send `homeScore`, `awayScore` and `isFinished` in the JSON body.

## Build and test

```bash
npm run build
npm run start:prod
```

Use `npm run start` for a standard start. Run Jest and Supertest against a separate test database.

```bash
npm run test
npm run test:cov
npm run test:e2e
```

The current unit test modules need provider mocks before the suites can run successfully. The [starter end-to-end test](test/app.e2e-spec.ts) still expects a greeting at `GET /`. The current controllers expose routes under `/patotas`.

## Next steps

- Replace the starter test with a group, player and tournament lifecycle test.
- Add an OpenAPI specification with request schemas and example responses.
