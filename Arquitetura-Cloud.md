# Arquitetura Cloud

## Visao Geral GCP

```
┌─────────────────────────────────────────────────────────────┐
│                    Google Cloud Platform                     │
│                                                              │
│  ┌─────────────────┐      ┌─────────────────┐               │
│  │   Cloud Run     │      │   Cloud Run     │               │
│  │   (Frontend)    │      │   (Backend)     │               │
│  │   Next.js 14    │      │   Flask 3.1     │               │
│  └────────┬────────┘      └────────┬────────┘               │
│           │                        │                         │
│           └──────────┬─────────────┘                         │
│                      │                                       │
│           ┌──────────▼──────────┐                           │
│           │   Cloud Storage     │                           │
│           │   (Assets/Backups)  │                           │
│           └─────────────────────┘                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
      ┌───────▼───────┐   │    ┌───────▼───────┐
      │   Supabase    │   │    │   OpenRouter  │
      │  PostgreSQL   │   │    │   AI Gateway  │
      │   pgvector    │   │    │               │
      └───────────────┘   │    └───────────────┘
                          │
                  ┌───────▼───────┐
                  │    GitHub     │
                  │    Actions    │
                  └───────────────┘
```

## Cloud Run

### Frontend Container

```yaml
# cloudbuild.yaml (frontend)
steps:
  - name: 'gcr.io/cloud-builders/docker'
    args: ['build', '-t', 'gcr.io/$PROJECT_ID/frontend', './apps/frontend-nextjs']
  - name: 'gcr.io/cloud-builders/docker'
    args: ['push', 'gcr.io/$PROJECT_ID/frontend']
  - name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    args: ['run', 'deploy', 'frontend', '--image', 'gcr.io/$PROJECT_ID/frontend']
```

### Backend Container

```yaml
# cloudbuild.yaml (backend)
steps:
  - name: 'gcr.io/cloud-builders/docker'
    args: ['build', '-t', 'gcr.io/$PROJECT_ID/backend', './apps/backend']
  - name: 'gcr.io/cloud-builders/docker'
    args: ['push', 'gcr.io/$PROJECT_ID/backend']
  - name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    args: ['run', 'deploy', 'backend', '--image', 'gcr.io/$PROJECT_ID/backend']
```

### Configuracoes

| Parametro | Frontend | Backend |
|-----------|----------|---------|
| CPU | 1 | 2 |
| Memory | 512Mi | 1Gi |
| Max Instances | 10 | 5 |
| Concurrency | 80 | 40 |
| Timeout | 300s | 300s |

## Cloud Storage

### Buckets

| Bucket | Uso |
|--------|-----|
| `roteiro-assets` | Imagens e arquivos estaticos |
| `roteiro-backups` | Backups de dados |
| `roteiro-embeddings` | Cache de embeddings |

### Estrutura

```
roteiro-assets/
├── images/
│   ├── personas/
│   └── educational/
├── documents/
└── exports/

roteiro-backups/
├── database/
└── vectors/
```

## Supabase

### PostgreSQL + pgvector

```sql
-- Tabela de documentos vetorizados
CREATE TABLE documents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  content TEXT NOT NULL,
  embedding VECTOR(1536),
  metadata JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Indice para busca por similaridade
CREATE INDEX ON documents
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);

-- Funcao de busca semantica
CREATE FUNCTION match_documents(
  query_embedding VECTOR(1536),
  match_count INT
)
RETURNS TABLE (id UUID, content TEXT, similarity FLOAT)
AS $$
  SELECT id, content, 1 - (embedding <=> query_embedding) AS similarity
  FROM documents
  ORDER BY embedding <=> query_embedding
  LIMIT match_count;
$$ LANGUAGE SQL;
```

## Variaveis de Ambiente

### Frontend (.env)

```bash
NEXT_PUBLIC_API_URL=https://backend-xxxxx.run.app
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
```

### Backend (.env)

```bash
# Database
SUPABASE_URL=https://xxxxx.supabase.co
SUPABASE_KEY=xxxxx

# AI
OPENROUTER_API_KEY=xxxxx
OPENAI_API_KEY=xxxxx  # Para embeddings

# Cloud
GCP_PROJECT_ID=xxxxx
GCS_BUCKET=roteiro-assets

# Security
JWT_SECRET=xxxxx
CORS_ORIGINS=https://roteirosdedispensacao.com
```

## Monitoramento

### Cloud Monitoring

- Metricas de CPU/memoria
- Latencia de requisicoes
- Taxa de erros
- Logs centralizados

### Alertas

| Alerta | Condicao | Acao |
|--------|----------|------|
| High Error Rate | >5% erros 5min | Email + Slack |
| High Latency | p95 > 2s | Email |
| Memory Warning | >80% | Auto-scale |
