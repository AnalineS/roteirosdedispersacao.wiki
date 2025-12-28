# Arquitetura do Sistema

## Visao Geral

```
┌─────────────────────────────────────────────────────────────┐
│                      USUARIOS                                │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                 FRONTEND (Next.js 14)                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │    Chat     │  │  Educacional│  │ Gamificacao │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
│  ┌─────────────────────────────────────────────────┐        │
│  │              Analytics Layer                     │        │
│  │  GA4 + Clarity + CIS (28 metodos)               │        │
│  └─────────────────────────────────────────────────┘        │
│                    Cloud Run                                 │
└───────────┬─────────────────┬───────────────────────────────┘
            │                 │
            │ REST API        │ Analytics Events
            │                 │
┌───────────▼─────────────────│───────────────────────────────┐
│                  BACKEND (Flask 3.1)                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │
│  │ Medical  │  │  User    │  │Analytics │  │ Infra    │     │
│  │  Core    │  │Management│  │Observable│  │          │     │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘     │
│                    Cloud Run                                 │
└───────┬─────────────────┬─────────────────┬─────────────────┘
        │                 │                 │
┌───────▼───────┐ ┌───────▼───────┐ ┌───────▼───────┐
│   OpenRouter  │ │   Supabase    │ │  GCP Storage  │
│  (AI Models)  │ │  (pgvector)   │ │   (Assets)    │
└───────────────┘ └───────────────┘ └───────────────┘

        ┌─────────────────────────────────────────┐
        │         EXTERNAL ANALYTICS              │
        │  ┌─────────────┐  ┌─────────────┐       │
        │  │    GA4      │  │  Clarity    │       │
        │  │  (events)   │  │ (heatmaps)  │       │
        │  └─────────────┘  └─────────────┘       │
        └─────────────────────────────────────────┘
```

## Stack Tecnologica

### Frontend

| Tecnologia | Versao | Uso |
|------------|--------|-----|
| Next.js | 14 | Framework React com SSR |
| React | 19 | Biblioteca UI |
| TypeScript | 5.x | Tipagem estatica |
| Tailwind CSS | 3.x | Estilizacao |
| Framer Motion | 11.x | Animacoes |

### Backend

| Tecnologia | Versao | Uso |
|------------|--------|-----|
| Flask | 3.1 | Framework web |
| Python | 3.11 | Linguagem |
| SQLAlchemy | 2.x | ORM |
| Pydantic | 2.x | Validacao |
| PyJWT | 2.x | Autenticacao |

### AI e ML

| Tecnologia | Uso |
|------------|-----|
| OpenRouter | Gateway para modelos |
| Llama 3.2-3B | Dr. Gasnelio |
| Kimie K2 | Ga |
| OpenAI Embeddings | Vetorizacao |
| ChromaDB | Vector store dev |

### Analytics

| Tecnologia | Uso |
|------------|-----|
| Google Analytics 4 | Eventos e metricas |
| Microsoft Clarity | Heatmaps e sessoes |
| CIS (interno) | Feedback e A/B testing |
| Unified Analytics | Ponte entre sistemas |

### Infraestrutura

| Servico | Uso |
|---------|-----|
| Google Cloud Run | Hosting containers |
| Google Cloud Storage | Assets e backups |
| Supabase PostgreSQL | Banco principal + pgvector |
| GitHub Actions | CI/CD |

## Subpaginas

- [Frontend](Arquitetura-Frontend)
- [Backend](Arquitetura-Backend)
- [Infraestrutura Cloud](Arquitetura-Cloud)
- [Analytics e Observabilidade](Analytics-e-Observabilidade)
