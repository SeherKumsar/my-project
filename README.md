# My Project

A small microservices playground built with **Node.js (Express)**, **RabbitMQ** and **PostgreSQL**, orchestrated with **Docker Compose**.

The goal of the project is to show how independent services can talk to each other through a message broker:

- **Producers** (`provider-app` and `client-app`) publish messages to a RabbitMQ queue called `task_queue`.
- **`database-app`** exposes an HTTP endpoint that runs a query against PostgreSQL.
- **RabbitMQ Management UI** lets you watch the messages arrive in the queue.

## Architecture

```mermaid
flowchart LR
    user([User / curl]) -- "GET or POST /send" --> provider["provider-app<br/>Express · port 6001"]
    client["client-app<br/>one-shot script"]
    provider -- "Hello World!" --> queue[("RabbitMQ<br/>task_queue")]
    client -- "Hello World!" --> queue
    user -- "GET /query" --> dbapp["database-app<br/>Express · port 2000"]
    dbapp -- "SELECT NOW()" --> pg[("PostgreSQL")]
    user -.->|"Management UI :15672"| queue
```

## Services

| Service | Source | What it does | Port(s) |
|---|---|---|---|
| `provider-app` | `./provider-app` | Express server. `GET /send` and `POST /send` publish a `Hello World!` message to `task_queue`. | `6001` |
| `client-app` | `./client1` | Script that connects to RabbitMQ, publishes one `Hello World!` message to `task_queue` and exits. | `9229` (published, not used by the app) |
| `database-app` | `./database-app` | Express server. `GET /query` runs `SELECT NOW()` on PostgreSQL and returns the result. | listens on `2000` |
| `postgresql-db` | `postgres:10` image | PostgreSQL database. | `5436` → `5432` |
| `rabbitmq` | `rabbitmq:3-management-alpine` image | Message broker with the Management UI. | `5672` (AMQP), `15672` (UI) |

All services share the `my-network2` Docker network, so containers reach each other by service name (for example `amqp://rabbitmq`).

## Getting Started

**Requirements:** Docker and Docker Compose. Node.js is only needed for the `database-app` example below.

```bash
git clone https://github.com/SeherKumsar/my-project.git
cd my-project
docker compose up -d --build
```

Wait about 20 seconds for RabbitMQ to finish starting, then check the containers:

```bash
docker compose ps
```

`client-app` exits on its own after sending its message. That is expected (see [Known issues](#known-issues) if it exits with an error).

## Example scenario

### 1. Send messages through `provider-app`

Call the `/send` endpoint a few times:

```bash
curl http://localhost:6001/send
curl -X POST http://localhost:6001/send
```

```text
Message sent!
Message sent!
```

The container logs confirm that each message was published:

```bash
docker compose logs provider-app
```

```text
provider-app  | App listening at http://localhost:6001
provider-app  |  [x] Sent Hello World!
provider-app  |  [x] Sent Hello World!
```

### 2. Send a message from `client-app`

`client-app` sends one message every time it starts:

```bash
docker compose start client-app
docker compose logs client-app
```

```text
my-project-app  |  [x] Sent Hello World!
```

### 3. Watch the queue in the RabbitMQ Management UI

Open <http://localhost:15672> and log in with RabbitMQ's default local account (`guest` / `guest`).

**Overview:** the *Queued messages* chart grows each time a service publishes a message.

![RabbitMQ overview with queued messages](docs/screenshots/rabbitmq-overview.png)

**Queues and Streams:** all messages go to `task_queue`.

![task_queue in the RabbitMQ queues list](docs/screenshots/rabbitmq-queue.png)

**Inspect a message:** open `task_queue`, expand **Get messages** and click **Get Message(s)**. With the default *Nack message requeue true* mode, the message is only previewed and stays in the queue.

![Payload of a message in task_queue](docs/screenshots/rabbitmq-message.png)

> **Note:** the project has no consumer yet, so messages stay in `task_queue` (*Consumers: 0*). This is a good next step to add: a service that reads and processes them.

### 4. Query PostgreSQL through `database-app`

`database-app` connects to PostgreSQL at `localhost:5436`, so run it on your machine while the Docker containers are up:

```bash
cd database-app
npm install
node db-app.js
```

In another terminal:

```bash
curl http://localhost:2000/query
```

```text
Query result: [{"now":"2026-12-16T21:36:42.824Z"}]
```

### 5. Clean up

```bash
docker compose down -v
```

## Known issues

- **`client-app` may crash on the first start** with `ECONNREFUSED ...:5672`. It tries to connect before RabbitMQ is ready. Run `docker compose start client-app` again once RabbitMQ is up.
- **`database-app` does not work inside Docker yet:**
  - the app listens on port `2000`, but `docker-compose.yaml` publishes `6002`;
  - `helper/postgresql-connection.js` uses `localhost:5436`, which only works from the host. Inside Docker it should be `postgresql-db:5432`.

  Until this is fixed, run `database-app` on the host as shown in step 4.
- The database credentials are hard-coded in `docker-compose.yaml` and `database-app/helper/postgresql-connection.js`. They are meant for local development only.
- `postgres:10` no longer receives security updates.
