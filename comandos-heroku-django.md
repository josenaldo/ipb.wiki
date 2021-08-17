# Comandos Heroku - Django

- Roda o migrate do Django no Heroku

  ```shell
  heroku run python manage.py migrate --app invoca-piroto-backend
  ```

- Configurar super usuário no Heroku

  ```shell
  heroku run python manage.py createsuperuser --app invoca-piroto-backend
  ```