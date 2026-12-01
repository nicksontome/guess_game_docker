# Jogo de Adivinhação com Flask

Este é um simples jogo de adivinhação desenvolvido utilizando o framework Flask. O jogador deve adivinhar uma senha criada aleatoriamente, e o sistema fornecerá feedback sobre o número de letras corretas e suas respectivas posições.

## Funcionalidades

- Criação de um novo jogo com uma senha fornecida pelo usuário.
- Adivinhe a senha e receba feedback se as letras estão corretas e/ou em posições corretas.
- As senhas são armazenadas  utilizando base64.
- As adivinhações incorretas retornam uma mensagem com dicas.
  
## Requisitos

- Python 3.8+ - 3.12
- Flask
- Um banco de dados local (ou um mecanismo de armazenamento configurado em `current_app.db`)
- node 18.17.0

## Instalação

1. Clone o repositório:

   ```bash
   git clone https://github.com/fams/guess_game.git
   cd guess-game
   ```

2. Crie um ambiente virtual e ative-o:

   ```bash
   python3 -m venv venv
   source venv/bin/activate  # Linux/Mac
   venv\Scripts\activate  # Windows
   ```

3. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

4. Configure o banco de dados com as variáveis de ambiente no arquivo start-backend.sh
    1. Para sqlite

        ```bash
            export FLASK_APP="run.py"
            export FLASK_DB_TYPE="sqlite"            # Use SQLITE
            export FLASK_DB_PATH="caminho/db.sqlite" # caminho do banco
        ```

    2. Para Postgres

        ```bash
            export FLASK_APP="run.py"
            export FLASK_DB_TYPE="postgres"       # Use postgres
            export FLASK_DB_USER="postgres"       # Usuário do banco
            export FLASK_DB_NAME="postgres"       # Nome do Banco
            export FLASK_DB_PASSWORD="secretpass" # Senha do banco
            export FLASK_DB_HOST="localhost"      # Hostname
            export FLASK_DB_PORT="5432"           # Porta
        ```

    3. Para DynamoDB

        ```bash
        export FLASK_APP="run.py"
        export FLASK_DB_TYPE="dynamodb"       # Use postgres
        export AWS_DEFAULT_REGION="us-east-1" # AWS region
        export AWS_ACCESS_KEY_ID="FAKEACCESSKEY123456" 
        export AWS_SECRET_ACCESS_KEY="FakeSecretAccessKey987654321"
        export AWS_SESSION_TOKEN="FakeSessionTokenABCDEFGHIJKLMNOPQRSTUVXYZ1234567890"
        ```

5. Execute o backend

   ```bash
   ./start-backend.sh &
   ```

6. Cuidado! verifique se o seu linux está lendo o arquivo .sh com fim de linha do windows CRLF. Para verificar utilize o vim -b start-backend.sh

## Frontend
No diretorio de frontend

1. Instale o node com o nvm. Se não tiver o nvm instalado, siga o [tutorial](https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating)

    ```bash
    nvm install 18.17.0
    nvm use 18.17.0
    # Habilite o yarn
    corepack enable
    ```

2. Instale as dependências do node com o npm:

    ```bash
    npm install
    ```

3. Exporte a url onde está executando o backend e execute o backend.

   ```bash
    export REACT_APP_BACKEND_URL=http://localhost:5000
    yarn start
   ```

## Como Jogar

### 1. Criar um novo jogo

Acesse a url do frontend http://localhost:3000

Digite uma frase secreta

Envie

Salve o game-id


### 2. Adivinhar a senha

Acesse a url do frontend http://localhost:3000

Vá para o endponint breaker

entre com o game_id que foi gerado pelo Creator

Tente adivinhar

## Estrutura do Código

### Rotas:

- **`/create`**: Cria um novo jogo. Armazena a senha codificada em base64 e retorna um `game_id`.
- **`/guess/<game_id>`**: Permite ao usuário adivinhar a senha. Compara a adivinhação com a senha armazenada e retorna o resultado.

### Classes Importantes:

- **`Guess`**: Classe responsável por gerenciar a lógica de comparação entre a senha e a tentativa do jogador.
- **`WrongAttempt`**: Exceção personalizada que é levantada quando a tentativa está incorreta.



## Melhorias Futuras

- Implementar autenticação de usuário para salvar e carregar jogos.
- Adicionar limite de tentativas.
- Melhorar a interface de feedback para as tentativas de adivinhação.

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).


---

# Execução com Docker Compose (Trabalho Prático - Unidade 1)

## Como rodar

Pré-requisitos: Docker e Docker Compose v2.

```bash
git clone <URL-DO-SEU-REPOSITORIO>
cd guess_game
docker compose up -d --build
```

**URL de acesso: http://localhost:8080** (a porta pode ser alterada em `HOST_PORT` no arquivo `.env`).

Para parar: `docker compose down` (os dados são mantidos). Para apagar também os dados: `docker compose down -v`.

## Arquitetura

```
Navegador ──> NGINX (frontend, :8080) ──/──────> arquivos estáticos React
                     │
                     └──/api/──> upstream round-robin ──> backend1 ┐
                                                          backend2 ├──> Postgres (volume pgdata)
                                                          backend3 ┘
```

| Serviço | Imagem | Função |
|---|---|---|
| `frontend` | build de `frontend/Dockerfile` (node:18 + nginx) | Serve o React e faz proxy reverso de `/api/` |
| `backend1..3` | build de `Dockerfile.backend` (python:3.12 + gunicorn) | Três instâncias da API Flask |
| `db` | `postgres:16-alpine` | Banco de dados |

Arquivos principais: `docker-compose.yml`, `Dockerfile.backend`, `frontend/Dockerfile`, `frontend/nginx.conf`, `.env`.

## Decisões de design

- **Um único NGINX** serve o frontend e atua como proxy reverso. O React é compilado com `REACT_APP_BACKEND_URL=/api` (caminho relativo), então o navegador só fala com o NGINX, sem CORS nem portas expostas do backend. O NGINX remove o prefixo `/api/` ao encaminhar (`/api/create` vira `/create`).
- **Balanceamento de carga:** bloco `upstream` com 3 instâncias do backend em round-robin. `max_fails`/`fail_timeout` retiram do pool uma instância que falha e `proxy_next_upstream` repete a requisição em outra instância. A diretiva `zone` compartilha o estado entre os workers do NGINX, para o round-robin ser realmente uniforme. O backend é stateless (o estado fica no Postgres), então qualquer instância atende qualquer requisição.
- **Resiliência:** todos os serviços têm `restart: unless-stopped`. O backend só sobe depois que o Postgres está saudável (`healthcheck` com `pg_isready` + `depends_on: condition: service_healthy`).
- **Persistência:** o Postgres usa o volume nomeado `pgdata`, separado do ciclo de vida dos containers. Recriar ou atualizar o container não apaga os dados.
- **Rede:** uma rede bridge `app-net`; só o NGINX publica porta no host. Backend e banco ficam inacessíveis de fora.
- **Backend em produção:** o Flask roda com `gunicorn` (instalado no Dockerfile), como usuário não-root. O código da aplicação não foi alterado; a configuração do banco vem de variáveis `FLASK_DB_*`, que o app já suportava.

## Como atualizar um componente

As versões ficam no arquivo `.env`. Basta alterar e rodar `docker compose up -d --build`; apenas o serviço afetado é recriado.

| Componente | Variável | Exemplo |
|---|---|---|
| Postgres | `POSTGRES_VERSION` | `16-alpine` -> `17-alpine` |
| NGINX | `NGINX_VERSION` | `1.27-alpine` -> `1.28-alpine` |
| Node (build do front) | `NODE_VERSION` | `18-alpine` |
| Python (backend) | `PYTHON_VERSION` | `3.12-slim` |
| Tag da imagem do backend | `BACKEND_TAG` | `1.0` -> `1.1` |
| Tag da imagem do frontend | `FRONTEND_TAG` | `1.0` -> `1.1` |

Exemplo, atualizando só o backend:

```bash
# edite BACKEND_TAG=1.1 no .env (ou PYTHON_VERSION)
docker compose up -d --build backend1 backend2 backend3
```

Observação: trocar a versão *major* do Postgres exige migração dos dados (dump/restore), prática padrão do Postgres. Para versões *minor* basta trocar a tag.

## Testes de resiliência

```bash
# Ver o balanceamento: cada instância recebe 1/3 das requisições
for i in $(seq 9); do curl -s localhost:8080/api/health; done
docker compose logs backend1 backend2 backend3 | grep health

# Derrubar uma instância: o site continua respondendo pelas outras
docker compose stop backend1
curl localhost:8080/api/health

# Persistência: crie um jogo, rode "docker compose down" e "docker compose up -d"; o jogo continua existindo
```
