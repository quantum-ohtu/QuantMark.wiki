Copy of the docker-compose.yml on the HY server (passwords and secrets are hidden, replace those with your own!)

```yml

version: "3.7"

services:
  qleader-db:
    image: postgres:13.1
    environment:
      - POSTGRES_DB=quantdb
      - POSTGRES_USER=quantuser
      - POSTGRES_PASSWORD=--MAKE YOUR OWN PASSWORD--
    container_name: qleader-db
    restart: unless-stopped

  qleader-web:
    image: --YOUR DOCKERHUB USERNAME--/qleader:latest # There must be qleader in your account
    environment:
      - DATABASE_NAME=quantdb
      - DATABASE_USER=quantuser
      - DATABASE_PASSWORD=--MAKE YOUR OWN PASSWORD--
      - DATABASE_HOST=qleader-db
      - DATABASE_PORT=5432
      - ROOT_DIR=qleader/
      - SECRET_KEY=--MAKE YOUR OWN SECRET KEY--
      - DEBUG=True
    command: sh -c "
      python manage.py makemigrations qleader --noinput &&
      python manage.py migrate --noinput &&
      gunicorn -b 0.0.0.0:8000 webmark2.wsgi"
#      python manage.py runserver 0.0.0.0:8000"
    volumes:
      - .:/home/ohtup_user/qleader/code
    ports:
      - "8000:8000"
    depends_on:
      - qleader-db

networks:
  default:
    external:
      name: ohtup

```