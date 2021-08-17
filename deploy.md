# Fazendo deploy

1. Ao fazer deploy pela primeira vez, as seguintes variáveis de ambiente devem ser configuradas:

    ```sh
    DJANGO_SECRET_KEY
    LOGGING_LEVEL
    TWITTER_ON
    TWITTER_ACCESS_TOKEN
    TWITTER_ACCESS_TOKEN_SECRET
    TWITTER_API_KEY
    TWITTER_API_SECRET_KEY
    ```

2. Após configurar, ou verificar, as variáveis, executar os seguintes comandos.

   1. Migração do Django:

       ```sh
       heroku run python manage.py migrate --app invoca-piroto-backend
       ```

   2. Entrar no site /admin e configurar o registro 1, do modelo Sites, mudando o Nome de domínio e o Nome de exibição para o host do site.

       ```sh
       invoca-piroto-backend.herokuapp.com
       ```
