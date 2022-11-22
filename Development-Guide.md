# Setup

- Install specific python interpreter

```bash
pyenv install $(cat .python-version)
```

- Setup virtual environment

```bash
pyenv shell $(cat .python-version)
poetry env use $(pyenv which python)
```

- Install dependencies and generate lock file

```bash
poetry install
```

- Build image

```bash
docker compose --file docker-compose.dev.yml build
```

# Start Development Server

```bash
docker compose --file docker-compose.dev.yml up
```

## Create migration script

```bash
docker compose --file docker-compose.dev.yml exec tubee flask db migrate -m 'MESSAGE'
```

# Run Test

```bash
poetry run flask test --coverage
```

# Run Migration

```bash
docker compose --file docker-compose.dev.yml exec tubee flask deploy
```

# Accessing appication and backends

| Service        | Endpoint                                    |
| -------------- | ------------------------------------------- |
| Postgres       | postgres://tubee:tubee@localhost:5432/tubee |
| RabbitMQ       | ampq://guest@localhost:5672//               |
| RabbitMQ (Web) | http://localhost:15672                      |
| Flask          | http://localhost:5000                       |
