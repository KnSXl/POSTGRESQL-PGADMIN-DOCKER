# Como executar o PostgreSQL + pgAdmin com Docker Compose

## 1. Pré-requisitos

Instale o [Docker Desktop](https://docs.docker.com/get-started/get-docker/) (Windows/macOS) ou o Docker Engine com o plugin Compose (Linux). Depois, confira:

```bash
docker --version
docker compose version
```

No Windows e no macOS, deixe o Docker Desktop aberto.

## 2. Prepare a pasta

Coloque o `docker-compose.yml` em uma pasta do projeto e abra o terminal nela:

```
meu-projeto/
├── docker-compose.yml
├── .env            (opcional)
├── .env.example    (opcional)
└── .gitignore      (opcional)
```

## 3. Configure o `.env` (opcional)

Sem o `.env`, são usados os valores padrão do `docker-compose.yml`. Para personalizar, crie o arquivo `.env`:

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=troque-esta-senha
POSTGRES_DB=app
POSTGRES_PORT=5432

PGADMIN_VERSION=9.20
PGADMIN_DEFAULT_EMAIL=admin@example.com
PGADMIN_DEFAULT_PASSWORD=troque-esta-senha
PGADMIN_PORT=8080
```

Se usar Git, adicione `.env` ao `.gitignore`.

## 4. Suba os serviços

```bash
docker compose up -d
```

Na primeira vez, o Docker baixa as imagens, o que pode demorar alguns minutos.

## 5. Verifique se está tudo certo

```bash
docker compose ps
```

O serviço `postgres` deve aparecer como `healthy` e o `pgadmin` como em execução. O pgAdmin pode levar um pouco para responder na primeira inicialização.

## 6. Acesse o pgAdmin

Abra http://localhost:8080 (ou a porta definida em `PGADMIN_PORT`).

| Campo | Valor padrão |
|---|---|
| E-mail | `admin@example.com` |
| Senha | `admin` |

Se você criou o `.env`, use os valores dele.

## 7. Cadastre o banco no pgAdmin

1. Clique com o botão direito em **Servers** e escolha **Register > Server**.
2. Na aba **General**, informe um nome, por exemplo `Local`.
3. Na aba **Connection**, preencha:

| Campo | Valor padrão |
|---|---|
| Host name/address | `postgres` |
| Port | `5432` |
| Maintenance database | `app` |
| Username | `postgres` |
| Password | `postgres` |

4. Clique em **Save**.

Dentro do pgAdmin, a porta é sempre `5432`, mesmo que você altere `POSTGRES_PORT`.

Para conectar a partir da sua máquina (aplicação, DBeaver etc.), use o host `localhost` e a porta definida em `POSTGRES_PORT`.

## 8. Comandos úteis

| Ação | Comando |
|---|---|
| Ver os logs | `docker compose logs -f` |
| Parar os serviços | `docker compose stop` |
| Iniciar novamente | `docker compose start` |
| Remover os containers (mantém os dados) | `docker compose down` |
| Abrir o `psql` (usuário e banco padrão) | `docker compose exec postgres psql -U postgres -d app` |
| Apagar tudo, **inclusive os dados** | `docker compose down -v` |

## 9. Problemas comuns

- **Porta já em uso:** altere `POSTGRES_PORT` ou `PGADMIN_PORT` no `.env` e rode `docker compose up -d`.
- **Senha nova não funciona:** usuário, senha e banco só são definidos quando o volume está vazio. Altere-os dentro do próprio serviço ou, se puder perder os dados, rode `docker compose down -v` e suba de novo. Isso vale também para o login inicial do pgAdmin.
- **pgAdmin não conecta ao banco:** use `postgres` como host, não `localhost`.
- **Um serviço não sobe:** veja o erro com `docker compose logs postgres` ou `docker compose logs pgadmin`.