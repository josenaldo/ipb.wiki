# Alterando o projeto

Abriu a IDE pra começar a trabalhar, lembre-se dos seguintes passos:

1. Ativar o ambiente virtual do conda, no terminal da IDE a ser usado.

    ```shell
    conda activate ./.venv
    ```

2. Executar o projeto localmente
    - Com o Django:

    ```shell
    python manage.py runserver
    ```

    - Com o Heroku, no Windows:

    ```shell
    heroku local web -f Procfile.windows
    ```

    - Com o Heroku, no Linux:

    ```shell
    heroku local web
    ```
