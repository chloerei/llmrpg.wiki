## Deploy on Desktop

### Install Docker

Insta Docker Desktop: https://docs.docker.com/desktop/

### Create compose.yml

Create compose.yml with content:

```yaml
name: llmrpg

services:
  web:
    image: ghcr.io/chloerei/llmrpg:latest
    depends_on:
      - postgres
    volumes:
      - ./storage:/rails/storage
    environment:
      DATABASE_URL: postgres://postgres:postgres@postgres:5432
      REDIS_URL: redis://redis:6379
      FORCE_SSL: "false"
    env_file: .env
    ports:
      - "8080:80"

  postgres:
    image: postgres:17
    volumes:
      - ./postgres/data:/var/lib/postgresql/data
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres

  redis:
    image: redis:8
```

### Setting env

Create file .env with content:

```bash
# Can be generate by `openssl rand -hex 64`
SECRET_KEY_BASE=xxx

# Only support deepseek now, will support other LLM later.
OPENAI_BASE_URL=https://api.deepseek.com
OPENAI_API_KEY=xxx
```

### Boot server

Run command:

```
docker compose up -d
```

Now visit http://localhost:8080