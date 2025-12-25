# Arquitetura Backend

## Estrutura de Diretorios

```
apps/backend/
├── main.py                     # Entry point
├── config/                     # Configuracoes
│   ├── dr_gasnelio_technical_prompt.py
│   ├── ga_empathetic_prompt.py
│   └── environment_config.py
├── core/                       # Nucleo do sistema
│   ├── auth/                   # Autenticacao JWT
│   ├── security/               # Seguranca
│   ├── cloud/                  # Integracao GCP
│   ├── rag/                    # Sistema RAG
│   └── personas/               # Gerenciamento personas
├── services/                   # Servicos de negocio
│   ├── ai/                     # Implementacao IA
│   ├── rag/                    # RAG services
│   └── storage/                # Armazenamento
├── blueprints/                 # Rotas modularizadas
└── tests/                      # Testes
```

## 8 Blueprints Estrategicos

### 1. Medical Core

```python
# blueprints/medical_core_blueprint.py
# Endpoints principais de chat e personas

POST /api/v1/chat           # Conversacao com IA
GET  /api/v1/personas       # Info das personas
GET  /api/v1/health         # Health check
POST /api/v1/validate       # Validacao de respostas
```

### 2. User Management

```python
# blueprints/user_management_blueprint.py
# Gerenciamento de usuarios

GET  /api/v1/user/profile   # Perfil
POST /api/v1/user/auth      # Autenticacao
GET  /api/v1/user/sessions  # Sessoes
```

### 3. Analytics & Observability

```python
# blueprints/analytics_observability_blueprint.py
# Metricas e monitoramento

GET  /api/v1/analytics      # Dados de uso
GET  /api/v1/metrics        # Performance
GET  /api/v1/monitoring     # Status sistema
```

### 4. Engagement & Multimodal

```python
# blueprints/engagement_multimodal_blueprint.py
# Feedback e processamento de imagens

POST /api/v1/feedback       # Feedback usuario
POST /api/v1/multimodal     # Upload imagens
GET  /api/v1/engagement     # Engajamento
```

### 5. Infrastructure

```python
# blueprints/infrastructure_blueprint.py
# Cache e recursos

GET  /api/v1/cache          # Status cache
POST /api/v1/memory         # Otimizacao memoria
GET  /api/v1/infrastructure # Recursos
```

### 6. API Documentation

```python
# blueprints/api_documentation_blueprint.py
# Documentacao interativa

GET  /api/v1/docs           # Documentacao
GET  /api/v1/docs/swagger   # Swagger UI
GET  /api/v1/openapi.json   # OpenAPI spec
```

### 7. Authentication & Gamification

```python
# blueprints/authentication_blueprint.py
# Auth e gamificacao

POST /api/v1/auth/verify    # Verificar token
GET  /api/v1/auth/gamification  # Pontos
POST /api/v1/auth/security  # Ops seguranca
```

### 8. Communication & Feedback

```python
# blueprints/communication_blueprint.py
# Notificacoes e comunicacao

GET  /api/v1/notifications  # Notificacoes
GET  /api/v1/feedback/stats # Estatisticas
```

## Fluxo de Requisicao

```
Request
   │
   ▼
┌──────────────┐
│   CORS       │
│   Middleware │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│    Rate      │
│   Limiter    │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│    JWT       │
│  Validator   │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  Blueprint   │
│   Handler    │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   Service    │
│    Layer     │
└──────┬───────┘
       │
       ▼
Response
```

## Servicos Principais

### AI Service

```python
# services/ai/dr_gasnelio_enhanced.py
class DrGasnelioService:
    def generate_response(self, query: str) -> str:
        context = self.rag.retrieve(query)
        return self.llm.generate(query, context)
```

### RAG Service

```python
# services/rag/simple_rag.py
class RAGService:
    def retrieve(self, query: str, k: int = 5):
        embedding = self.embed(query)
        return self.vector_store.similarity_search(embedding, k)
```

### Vector Store

```python
# services/vector_store.py
class VectorStore:
    def __init__(self):
        self.client = supabase.create_client(url, key)

    def similarity_search(self, embedding, k):
        return self.client.rpc('match_documents', {
            'query_embedding': embedding,
            'match_count': k
        })
```
