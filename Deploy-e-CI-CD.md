# Deploy e CI/CD

## Pipeline Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    CI/CD PIPELINE                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Push ──► Lint ──► Test ──► Build ──► Security ──► Deploy   │
│                                                              │
│   │        │        │        │          │           │        │
│   ▼        ▼        ▼        ▼          ▼           ▼        │
│  Git    ESLint    Jest    Docker     Bandit    Cloud Run    │
│         TypeScript Pytest  Next.js   CodeQL                  │
│                                       Snyk                   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## GitHub Actions

### Workflow Principal

```yaml
# .github/workflows/ci-cd.yml

name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check

  test:
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run test:coverage
      - uses: codecov/codecov-action@v3

  security:
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run CodeQL
        uses: github/codeql-action/analyze@v2
      - name: Run Snyk
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}

  build:
    needs: [test, security]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v3
        with:
          name: build
          path: .next/

  deploy:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: google-github-actions/auth@v1
        with:
          credentials_json: ${{ secrets.GCP_SA_KEY }}
      - uses: google-github-actions/deploy-cloudrun@v1
        with:
          service: frontend
          region: us-central1
          image: gcr.io/${{ secrets.GCP_PROJECT }}/frontend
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

```dockerfile
# apps/backend/Dockerfile

FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8080
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "main:app"]
```

### Docker Compose (Dev)

```yaml
# docker-compose.yml

version: '3.8'

services:
  frontend:
    build: ./apps/frontend-nextjs
    ports:
      - "3000:3000"
    environment:
      - NEXT_PUBLIC_API_URL=http://backend:8080
    depends_on:
      - backend

  backend:
    build: ./apps/backend
    ports:
      - "8080:8080"
    environment:
      - FLASK_ENV=development
      - SUPABASE_URL=${SUPABASE_URL}
      - SUPABASE_KEY=${SUPABASE_KEY}
      - OPENROUTER_API_KEY=${OPENROUTER_API_KEY}
    volumes:
      - ./apps/backend:/app
```

## Cloud Run

### Deploy Frontend

```bash
# Build e push
gcloud builds submit \
  --tag gcr.io/$PROJECT_ID/frontend \
  ./apps/frontend-nextjs

# Deploy
gcloud run deploy frontend \
  --image gcr.io/$PROJECT_ID/frontend \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --memory 512Mi \
  --cpu 1 \
  --max-instances 10
```

### Deploy Backend

```bash
# Build e push
gcloud builds submit \
  --tag gcr.io/$PROJECT_ID/backend \
  ./apps/backend

# Deploy
gcloud run deploy backend \
  --image gcr.io/$PROJECT_ID/backend \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --memory 1Gi \
  --cpu 2 \
  --max-instances 5 \
  --set-env-vars "SUPABASE_URL=$SUPABASE_URL"
```

## Environments

### Configuracao

| Ambiente | Branch | URL |
|----------|--------|-----|
| Development | develop | localhost |
| Staging | staging | staging.roteirosdedispensacao.com |
| Production | main | roteirosdedispensacao.com |

### Secrets

```bash
# GitHub Secrets necessarios
GCP_PROJECT_ID
GCP_SA_KEY
SUPABASE_URL
SUPABASE_KEY
OPENROUTER_API_KEY
SNYK_TOKEN
```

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

## Gate de Seguranca CSP

O pipeline de deploy do frontend inclui validacoes de seguranca CSP antes do build Docker:

```yaml
# Etapas adicionadas ao deploy-frontend em deploy.yml

- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: '20'

- name: Install dependencies
  working-directory: apps/frontend-nextjs
  run: npm ci

- name: CSP validation
  working-directory: apps/frontend-nextjs
  run: npm run validate:csp

- name: Security tests
  working-directory: apps/frontend-nextjs
  run: npm run test:security
```

### O que cada etapa valida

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
