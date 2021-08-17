# Comandos Heroku - Banco de dados

- Ver dados sobre o banco de dados usado pelo app, no Heroku

  ```shell
  heroku pg --app invoca-piroto-backend
  ```

- Reseta o banco de dados no heroku

  ```shell
  heroku pg:reset DATABASE --app invoca-piroto-backend
  ```

- Abre o shell do Postgres, no Heroku

  ```shell
  heroku pg:psql --app invoca-piroto-backend
  ```