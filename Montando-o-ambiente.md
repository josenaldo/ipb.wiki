# Montando o ambiente de desenvolvimento

Ao executar o projeto a primeira vez:

1. Clonar projeto no github

2. Instalar Python 3.9.2

3. Instalar Anaconda

   - Após instalar o Anaconda, executar , no terminal, o comando

   ```shell
   conda init
   ```

4. Criar e ativar ambiente virtual

   - É muito importante que o ambiente virtual seja salvo em uma pasta com um nome DIFERENTE de `.env`. Uma sugestção é `.venv`.

    ```shell
    conda create  -p .venv python=3.9.2
    conda activate ./.venv
    ```

5. Instalar os pré-requisitos do projeto

    ```shell
    pip install -r requirements.txt
    ```

6. Configurar o acesso ao banco de dados

   - No arquivo `settings.py`, configurar a variável DATABASES['default']

    ```python
    DATABASES['default'] = dj_database_url.config(default='postgres://USER:PASS@HOST/DATABASE_NAME')
    ```

7. Executar os migrations

   ```shell
   python manage.py migrate
   ```

8. Criar super usuário

   - Por padrão, sempre uso usuário `admin` e senha `123mudar`
   - Pode ser usado qualquer email

   ``` shell
   python manage.py createsuperuser
   ```

9. Executar o projeto pela primeira vez, conforme descrito no item 'Executar o projeto localmente'

10. Configurar usuários padrão

    - Entrar no [http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin)
    - Logar com super usuário
    - Adicionar grupo sumonadores
    - Dar, ao grupo sumonadores, as seguintes permissões
      - "namelist | Nome | Can add Nome do Capeta"
      - "namelist | Nome | Can change Nome do Capeta"
      - "namelist | Nome | Can delete Nome do Capeta"
      - "namelist | Nome | Can view Nome do Capeta"
    - Adicionar usuário `sumonador`
      - senha `123mudar@` ou outra qualquer
      - email qualquer (mas diferente do super usuário admin)
      - adicionar grupo sumonadores
      - NÃO marcar como super usuário
    - Se quiser, adicione outro usuário, mas sem grupo
