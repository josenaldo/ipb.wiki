# Comandos Django

- Depurar a pesquisa por arquivos estáticos, para ver em quais diretórios o Django está buscando esses arquivos

    ```shell
    python manage.py findstatic --verbosity 2 assets/js/modules/PageNomes.js
    ```

- Ver, no terminal, as configurações do Django

    ```shell
    python manage.py diffsettings --all
    ```
    