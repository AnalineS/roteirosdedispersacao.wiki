# Deploy e CI/CD

## Pipeline Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    CI/CD PIPELINE                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Push ──► Changes ──► CSP/Security ──► Build ──► Deploy     │
│                                                              │
│   │         │              │              │          │        │
│   ▼         ▼              ▼              ▼          ▼        │
│  Git    paths-filter   validate:csp   Docker    Cloud Run   │
│  main    frontend/     test:security  CPU-only              │
│  hml     backend                      torch                  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## GitHub Actions

### Workflow Principal: Deploy to Cloud Run

```yaml
# .github/workflows/deploy.yml

name: Deploy to Cloud Run

on:
  push:
    branches: [main, hml]
  workflow_dispatch:
    inputs:
      environment:
        description: 'Environment to deploy'
        required: true
        default: 'hml'
        type: choice
        options: [hml, production]
      service:
        description: 'Service to deploy'
        required: true
        default: 'all'
        type: choice
        options: [all, frontend, backend]
```

O workflow detecta automaticamente quais servicos foram alterados via `dorny/paths-filter@v3` e faz deploy seletivo. O ambiente e determinado pela branch: `main` = production, `hml` = staging. Deploy manual tambem disponivel via `workflow_dispatch`.

### Jobs

| Job | Funcao |
|-----|--------|
| `changes` | Detecta arquivos alterados (paths-filter) e determina ambiente |
| `deploy-frontend` | CSP validation + Security tests + Docker build + Deploy Cloud Run |
| `deploy-backend` | Free disk space + Docker build (torch CPU-only) + Deploy Cloud Run |

### Backend: Limpeza de Disco

O backend build requer limpeza previa de disco no GitHub Actions runner (14GB) para comportar PyTorch + dependencias de ML:

```yaml
- name: Free disk space
  run: |
    sudo rm -rf /usr/share/dotnet
    sudo rm -rf /opt/ghc
    sudo rm -rf /usr/local/share/boost
    sudo rm -rf "$AGENT_TOOLSDIRECTORY"
    sudo rm -rf /usr/share/swift
    sudo rm -rf /usr/local/lib/android
    sudo docker image prune -af 2>/dev/null || true
    df -h
```

## Docker

### Frontend Dockerfile

```dockerfile
# apps/frontend-nextjs/Dockerfile

FROM node:20-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

EXPOSE 3000
CMD ["node", "server.js"]
```

### Backend Dockerfile

Build em 2 stages com PyTorch CPU-only. Cloud Run nao tem GPU, entao CUDA e desnecessario. A instalacao do torch CPU-only antes do `requirements.txt` impede que `easyocr` puxe a versao CUDA (~2.5GB).

```dockerfile
# apps/backend/Dockerfile - 2-stage build

ARG PYTHON_VERSION=3.11

# Stage 1: Builder
FROM python:${PYTHON_VERSION}-slim as builder

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential gcc g++ pkg-config \
    libglib2.0-0 libsm6 libxext6 libxrender-dev libgomp1 libglib2.0-dev \
    tesseract-ocr tesseract-ocr-por libtesseract-dev \
    libpq-dev libopencv-dev libgl1-mesa-dri libgthread-2.0-0 \
    curl ca-certificates \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

WORKDIR /build
COPY requirements.txt .

# PyTorch CPU-only FIRST - impede easyocr de puxar CUDA
RUN pip install --upgrade pip setuptools wheel && \
    pip install --no-cache-dir \
        torch==2.8.0+cpu torchvision==0.23.0+cpu \
        --index-url https://download.pytorch.org/whl/cpu && \
    pip install --no-cache-dir -r requirements.txt && \
    pip cache purge && \
    find /usr/local/lib/python*/site-packages -name "*.pyc" -delete && \
    find /usr/local/lib/python*/site-packages -name "__pycache__" -type d -exec rm -rf {} + 2>/dev/null || true && \
    find /usr/local/lib/python*/site-packages/torch/lib -name "*.so.debug" -delete 2>/dev/null || true && \
    find /usr/local/lib/python*/site-packages -name "tests" -type d -exec rm -rf {} + 2>/dev/null || true

# Stage 2: Production
FROM python:${PYTHON_VERSION}-slim as production
# ... runtime deps, COPY --from=builder, entrypoint.sh via dumb-init
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD curl -f http://localhost:8080/api/v1/health || exit 1
ENTRYPOINT ["dumb-init", "--", "/entrypoint.sh"]
```

Arquivo unico: `Dockerfile`. Nao existe Dockerfile.optimized (removido por redundancia).

## Environments

### Configuracao

| Ambiente | Branch | URL |
|----------|--------|-----|
| Development | local | localhost |
| Staging | hml | hml.roteirosdispensacao.com.br |
| Production | main | roteirosdispensacao.com.br |

### Centralizacao em GitHub Settings

Toda configuracao do deploy esta centralizada no GitHub (Settings > Secrets and variables > Actions). Zero valores hardcoded no `deploy.yml`.

#### Secrets (valores sensiveis)

| Secret | Uso |
|--------|-----|
| `GCP_SA_KEY` | Service account JSON para autenticacao GCP |
| `OPENROUTER_API_KEY` | Chave API do OpenRouter (modelos LLM) |
| `JWT_SECRET_KEY` | Chave secreta JWT (>= 32 chars, sem prefixo `dev-` em producao) |
| `PASSWORD_SALT` | Salt para hashing de senhas |
| `GCS_BUCKET_NAME` | Nome do bucket Google Cloud Storage |
| `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | Client ID OAuth Google (build arg frontend) |
| `SUPABASE_URL` | URL do Supabase |
| `SUPABASE_SERVICE_KEY` | Service key Supabase |
| `SUPABASE_ANON_KEY` | Anon key Supabase |
| `SUPABASE_DB_URL` | Connection string PostgreSQL |
| `SUPABASE_JWT_SIGNING_KEY` | JWT signing key Supabase |
| `HUGGINGFACE_API_KEY` | API key HuggingFace (embeddings) |
| `EMAIL_PASSWORD` | Senha do email de notificacao |
| `ADMIN_EMAILS` | Emails de administradores |

#### Variables (configuracao nao-sensivel)

| Variavel | Valor | Uso |
|----------|-------|-----|
| `GCP_PROJECT_ID` | `red-truck-468923-s4` | Projeto GCP |
| `GCP_REGION` | `us-central1` | Regiao Cloud Run |
| `NODE_VERSION` | `20` | Versao Node.js no CI |
| `PRODUCTION_FRONTEND_SERVICE` | `roteiro-dispensacao-frontend` | Servico Cloud Run frontend prod |
| `PRODUCTION_BACKEND_SERVICE` | `roteiro-dispensacao-api` | Servico Cloud Run backend prod |
| `HML_FRONTEND_SERVICE` | `hml-frontend` | Servico Cloud Run frontend hml |
| `HML_BACKEND_SERVICE` | `hml-api` | Servico Cloud Run backend hml |
| `NEXT_PUBLIC_API_URL_PRODUCTION` | `https://api.roteirosdispensacao.com.br` | URL da API producao |
| `NEXT_PUBLIC_API_URL_STAGING` | `https://hml-api.roteirosdispensacao.com.br` | URL da API staging |
| `NEXT_PUBLIC_PRODUCTION_DOMAIN` | `roteirosdispensacao.com.br` | Dominio producao |
| `NEXT_PUBLIC_STAGING_DOMAIN` | `hml.roteirosdispensacao.com.br` | Dominio staging |
| `NEXT_PUBLIC_BASE_URL_PRODUCTION` | `https://roteirosdispensacao.com.br` | URL base producao |
| `NEXT_PUBLIC_BASE_URL_STAGING` | `https://hml.roteirosdispensacao.com.br` | URL base staging |
| `RAG_ENABLED` | `false` | Habilitar sistema RAG |
| `EMBEDDINGS_ENABLED` | `false` | Habilitar embeddings |
| `FRONTEND_PORT` | `3000` | Porta Cloud Run frontend |
| `FRONTEND_MEMORY` | `512Mi` | Memoria Cloud Run frontend |
| `FRONTEND_CPU` | `1` | CPUs Cloud Run frontend |
| `FRONTEND_MAX_INSTANCES` | `10` | Max instancias frontend |
| `BACKEND_PORT` | `8080` | Porta Cloud Run backend |
| `BACKEND_MEMORY` | `1Gi` | Memoria Cloud Run backend |
| `BACKEND_CPU` | `1` | CPUs Cloud Run backend |
| `BACKEND_MAX_INSTANCES` | `10` | Max instancias backend |
| `BACKEND_TIMEOUT` | `300` | Timeout request backend (segundos) |
| `EMBEDDING_MODEL` | modelo de embedding | Modelo HuggingFace |
| `SEMANTIC_SIMILARITY_THRESHOLD` | threshold | Limiar de similaridade semantica |
| `CORS_ORIGINS_PROD_SAFE` | origens separadas por `;` | CORS producao |
| `CORS_ORIGINS_HML_SAFE` | origens separadas por `;` | CORS staging |

### Como alterar configuracao

1. Acessar GitHub > Settings > Secrets and variables > Actions
2. Alterar variavel/secret desejado
3. Re-executar workflow: Actions > Deploy to Cloud Run > Run workflow

## Monitoramento

### Cloud Monitoring

```yaml
# Alertas configurados
- name: high-error-rate
  condition: error_rate > 5%
  duration: 5m
  notification: email, slack

- name: high-latency
  condition: p95_latency > 2s
  duration: 5m
  notification: email

- name: memory-warning
  condition: memory_usage > 80%
  duration: 10m
  notification: slack
```

### Logging

```python
# Structured logging
import google.cloud.logging

client = google.cloud.logging.Client()
client.setup_logging()

logger = logging.getLogger(__name__)
logger.info("Request processed", extra={
    'request_id': request_id,
    'persona': persona,
    'response_time': elapsed
})
```

### Client Error Reporting

O frontend envia erros capturados pelo ErrorBoundary para o backend:

```
POST /api/v1/monitoring/client-error
```

Payload: `{ error, componentStack, url, userAgent, timestamp }`. Registrado no Cloud Logging para rastreamento.

## Gate de Seguranca CSP

O pipeline de deploy do frontend inclui validacoes de seguranca CSP antes do build Docker:

```yaml
- name: CSP validation
  working-directory: apps/frontend-nextjs
  run: npm run validate:csp

- name: Security tests
  working-directory: apps/frontend-nextjs
  run: npm run test:security
```

| Etapa | Comando | Validacoes |
|-------|---------|------------|
| CSP validation | `npm run validate:csp` | Diretivas obrigatorias presentes, sem wildcards perigosos, dominios externos permitidos, `upgrade-insecure-requests` em producao |
| Security tests | `npm run test:security` | Testes unitarios do modulo CSP, testes de integracao do middleware, testes do endpoint de reporte |

Se qualquer validacao falhar, o build Docker nao executa e o deploy e bloqueado.

Detalhes completos da arquitetura CSP em [[Arquitetura CSP]].

## Rollback

### Automatico

```yaml
# Cloud Run traffic split
gcloud run services update-traffic frontend \
  --to-revisions=frontend-v1=100

# Rollback para versao anterior
gcloud run services update-traffic frontend \
  --to-revisions=frontend-v0=100
```

### Manual

```bash
# Listar revisoes
gcloud run revisions list --service=frontend

# Rollback
gcloud run services update-traffic frontend \
  --to-revisions=REVISION_NAME=100
```
