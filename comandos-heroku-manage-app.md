# Comandos Heroku - Gerenciamento da Aplicação

- Abre, no navegador, a aplicação rodando no heroku

  ```shell
  heroku open --app invoca-piroto-backend
  ```

- Reinicia aplicação no Heroku

  ```shell
  heroku restart --app invoca-piroto-backend
  ```

- Mostra os logs da aplicação

  ```shell
  heroku logs --tail --app invoca-piroto-backend
  ```

- Executa um comando no Heroku

  ```shell
  heroku run COMANDO --app invoca-piroto-backend
  ```

- Roda o bash no Heroku

  ```shell
  heroku run bash --app invoca-piroto-backend
  ```

- Configurar variáveis de configuração no heroku

  ```shell
  heroku config:set --app invoca-piroto-backend NOME=VALOR
  ```

- Ver as configurações do Heroku

  ```shell
  heroku config --app invoca-piroto-backend
  ```

- Copia toas as configurações de produção e as coloca no arquivo .env

  ```shell
  heroku config:get CONFIG-VAR-NAME --app invoca-piroto-backend -s  >> .env
  ```

- Ver a lista de addons usados no Heroku

  ```shell
  heroku addons --app invoca-piroto-backend
  ```
