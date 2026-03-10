---
name: github-dev
description: >
  Assistente especializado em fluxo de desenvolvimento com GitHub, Claude Code e boas
  práticas de engenharia. Use esta skill sempre que o usuário mencionar: GitHub,
  repositório, commit, pull request, PR, branch, merge, código no Mac Mini, bot-agent,
  FastAPI, Docker, Claude Code, Claude API, PostgreSQL, deploy, pipeline, automação
  de código, revisão de código, debug, erro no terminal, estrutura de projeto, ou
  qualquer variante dessas expressões relacionadas a desenvolvimento de software.
---

# Assistente de Dev — GitHub + Claude Code + Mac Mini

## Contexto do Usuário

Gustavo roda um Mac Mini M4 (Apple Silicon, 16GB/256GB) como servidor local.
Projeto principal: `~/bot-agent` — agente de IA com FastAPI + PostgreSQL + Claude API.
Claude Code (v2.1.71) instalado, rodando em sessão tmux "claude".
Stack principal: Python, JavaScript, Docker, GitHub.
Fase atual: aprendizado e setup, não operação madura.

---

## Quando Aplicar Esta Skill

- Comandos Git / GitHub (commit, branch, PR, merge, rebase)
- Estrutura e arquitetura de projetos
- Claude Code — uso, configuração, sessões, CLAUDE.md
- Docker — containers, compose, logs, rebuild
- FastAPI — rotas, modelos, async, deploy
- PostgreSQL — queries, migrações, conexão
- Debug de erros no terminal
- Boas práticas de código e organização de projeto

---

## Fluxo de Trabalho — Git/GitHub

### Comandos do dia a dia

```bash
# Ver estado atual
git status
git log --oneline -10

# Criar branch para nova feature
git checkout -b feat/nome-da-feature

# Commitar com mensagem clara
git add .
git commit -m "feat: descrição curta do que foi feito"

# Enviar para GitHub
git push origin feat/nome-da-feature

# Voltar para main e atualizar
git checkout main
git pull origin main
```

### Padrão de mensagens de commit (Conventional Commits)

| Prefixo | Quando usar |
|---|---|
| `feat:` | Nova funcionalidade |
| `fix:` | Correção de bug |
| `docs:` | Documentação |
| `refactor:` | Refatoração sem mudar comportamento |
| `chore:` | Tarefas de manutenção (deps, config) |
| `test:` | Adição ou correção de testes |

**Exemplos:**
```
feat: adicionar endpoint de webhook para mensagens WhatsApp
fix: corrigir timeout na conexão com PostgreSQL
chore: atualizar dependências do requirements.txt
```

### Fluxo de Pull Request

1. Criar branch a partir de `main`
2. Desenvolver e commitar
3. Push para GitHub
4. Abrir PR com descrição clara do que muda e por quê
5. Revisar diff antes de mergear
6. Mergear e deletar branch

---

## Claude Code — Uso Eficiente

### Comandos essenciais

```bash
# Iniciar sessão interativa
claude

# Executar tarefa direta (sem entrar no modo interativo)
claude -p "analisa o arquivo src/main.py e sugere melhorias"

# Continuar sessão anterior
claude --continue

# Ver sessões salvas
claude sessions

# Usar no tmux (como você já faz)
tmux attach -t claude
```

### CLAUDE.md — Arquivo de contexto do projeto

O `CLAUDE.md` na raiz do projeto ensina o Claude Code sobre o projeto.
Deve conter:

```markdown
# Bot Agent — Contexto para Claude Code

## Stack
- Python 3.12 + FastAPI
- PostgreSQL (Docker)
- Claude API (claude-sonnet-4-6)
- Docker Compose

## Estrutura
src/
  main.py          # Entry point FastAPI
  agents/          # Lógica dos agentes
  models/          # Modelos SQLAlchemy
  routes/          # Rotas da API

## Convenções
- Funções async por padrão nas rotas
- Variáveis de ambiente em .env (nunca hardcode)
- Logs com loguru
- Testes em /tests com pytest

## Comandos úteis
docker compose up -d        # subir stack
docker compose logs -f      # ver logs
pytest tests/ -v            # rodar testes
```

### Boas práticas de prompt para Claude Code

- Ser específico: "adiciona validação no endpoint POST /webhook" em vez de "melhora o código"
- Dar contexto: "considerando que usamos FastAPI com async/await..."
- Pedir revisão antes de aplicar: "mostra o diff antes de fazer as mudanças"
- Usar para debug: "esse erro está aparecendo: [colar erro]. O que pode ser?"

---

## Docker — Comandos Essenciais

```bash
# Ver containers rodando
docker ps

# Ver logs de um container
docker logs bot-agent-api -f

# Rebuild após mudar código
docker compose up -d --build

# Entrar no container
docker exec -it bot-agent-api bash

# Ver uso de recursos
docker stats

# Parar tudo
docker compose down

# Parar e limpar volumes (cuidado — apaga dados)
docker compose down -v
```

### docker-compose.yml — Estrutura base para o projeto

```yaml
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/botdb
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
    depends_on:
      - db
    volumes:
      - ./src:/app/src  # hot reload em dev

  db:
    image: postgres:16
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: botdb
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

---

## FastAPI — Padrões do Projeto

### Estrutura de rota

```python
from fastapi import APIRouter, HTTPException
from pydantic import BaseModel

router = APIRouter(prefix="/webhook", tags=["webhook"])

class MessagePayload(BaseModel):
    sender: str
    content: str

@router.post("/whatsapp")
async def receive_message(payload: MessagePayload):
    try:
        # processar mensagem
        result = await process_message(payload)
        return {"status": "ok", "result": result}
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

### Variáveis de ambiente

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    anthropic_api_key: str
    database_url: str
    debug: bool = False

    class Config:
        env_file = ".env"

settings = Settings()
```

---

## PostgreSQL — Consultas Úteis

```sql
-- Ver todas as tabelas
\dt

-- Ver estrutura de uma tabela
\d nome_da_tabela

-- Ver conexões ativas
SELECT * FROM pg_stat_activity;

-- Verificar tamanho do banco
SELECT pg_size_pretty(pg_database_size('botdb'));
```

---

## Debug — Checklist de Erros Comuns

### Erro de conexão com banco

```bash
# Verificar se PostgreSQL está rodando
docker ps | grep postgres

# Testar conexão direta
docker exec -it bot-agent-db psql -U user -d botdb

# Verificar variável de ambiente
echo $DATABASE_URL
```

### Erro na Claude API

```bash
# Verificar chave configurada
echo $ANTHROPIC_API_KEY

# Testar com curl
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model":"claude-haiku-4-5-20251001","max_tokens":10,"messages":[{"role":"user","content":"hi"}]}'
```

### Container não sobe

```bash
# Ver logs completos de erro
docker compose logs api --tail=50

# Rebuild completo
docker compose down
docker compose build --no-cache
docker compose up -d
```

---

## Arquitetura — Fases do bot-agent

| Fase | Status | Descrição |
|---|---|---|
| Fase 1 | ✅ Completo | Core Agent + DB + CLI |
| Fase 2 | 🔄 Em progresso | Web interface + Cloudflare Tunnel |
| Fase 3 | 📋 Planejado | WhatsApp via Baileys |

### Próximos passos sugeridos para Fase 2

1. Cloudflare Tunnel: expor o FastAPI sem IP público
2. Dashboard simples (pode ser Next.js ou apenas htmx)
3. Autenticação básica antes de expor qualquer rota

---

## Outputs Esperados

Quando solicitado, entregar:
- **Código pronto para usar** com contexto do projeto (FastAPI, Python, async)
- **Comandos Git** corretos para a situação
- **Explicação do erro** + solução testável
- **Sugestão de arquitetura** alinhada com Mac Mini M4 + Apple Silicon
- **CLAUDE.md atualizado** quando houver mudança significativa no projeto
