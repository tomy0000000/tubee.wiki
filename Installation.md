It is strongly recommended to host this app on a 24/7 accessible environment (e.g. AWS, GCP, Azure,...), to make sure you won't miss any new video notification.

1. Install [Docker](https://docs.docker.com/engine/install/) + [Docker Compose](https://docs.docker.com/compose/install/)

2. Clone this project

```shell
git clone https://github.com/tomy0000000/Tubee.git
```

3. (Optional) Disable built-in Postgres by activate `docker-compose.override.yml`

Skip if you prefer the built-in database solution. Be aware that even though any database support by [SQLAlchemy](https://docs.sqlalchemy.org/en/14/dialects/) would allow you to launch the app, but not all of them functions as expected to Postgres, try at your own risk.

```shell
cp instance/docker-compose.override.yml .
```

4. Generate config and place the `client_secret.json` from YouTube Data API in `instance/`

```shell
cp instance/production.template.env instance/production.env
```

and then manually fill in each field.

5. Launch Service

```shell
docker-compose up --detach
```

6. Tubee should now be accessible at http://127.0.0.1:5000