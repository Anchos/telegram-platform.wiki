## Transports

### Client WebSocket Handler (API)

    Client API is a websocket handler designed to provide real-time, event driven, two-way notice system acting 
    as an intermediate between a pool of workers (Telegram Bots) and the Client (browser web app).

    The API is used to authenticate Clients and fetch information about Telegram Channels, Groups and Users.
    All clients have an ID (Telegram ID) and a session which consists of an ID and an expiration timeout in seconds.
    Clients and their sessions are stored in PostgreSQL. All access to DB is facilitated by PeeWee (ORM).

    Rate Limiting as well as Task validation is yet to be implemented.

### Bot WebSocket Handler (API)

    Pool is a system consisting of a message broker, task scheduler and a connection pooler.

## Scheduler

## Bot Workers
### Pool of bot workers
### Tasks overview
### Tasks persistence caching

## Database
### Connected databases and tables overview
### Migrating databases