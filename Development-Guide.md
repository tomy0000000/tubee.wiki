# Setup

- Start Containers

```bash
docker-compose \
	--file docker-compose.dev.yml \
	up --detach --build
```

- Run Migration

```bash
docker-compose \
	--file docker-compose.dev.yml \
	exec tubee flask deploy
```

# Accessing appication and backends

| Service        | Endpoint                                    |
| -------------- | ------------------------------------------- |
| Postgres       | postgres://tubee:tubee@localhost:5432/tubee |
| RabbitMQ       | ampq://guest@localhost:5672//               |
| RabbitMQ (Web) | http://localhost:15672                      |
| Flask          | http://localhost:5000                       |

# Build Image for development

```bash
docker build --build-arg INSTALL_DEV=true --tag tomy0000000/tubee .
```

# Build Image for release

```bash
docker build --tag tomy0000000/tubee .
```
