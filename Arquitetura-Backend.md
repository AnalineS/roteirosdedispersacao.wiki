# Arquitetura Backend

## Estrutura de Diretorios

```
apps/backend/
├── main.py                     # Entry point (15 blueprints registrados)
├── app_config.py               # Configuracao centralizada (com validacao SECRET_KEY)
├── config/                     # Configuracoes de personas
│   ├── dr_gasnelio_technical_prompt.py
│   ├── ga_empathetic_prompt.py
│   └── environment_config.py
├── core/                       # Nucleo do sistema
│   ├── auth/                   # Autenticacao JWT
│   ├── security/               # Seguranca
│   ├── cloud/                  # Integracao GCP
│   ├── rag/                    # Sistema RAG
│   ├── validation/             # Scope detection, sanitization
│   ├── alerts/                 # Sistema de notificacao
│   ├── app_factory/            # Flask app factory (error handlers padronizados)
│   └── personas/               # Gerenciamento personas
├── services/                   # Servicos de negocio
│   ├── ai/                     # Implementacao IA
│   ├── email/                  # Servico de email (ABC-based providers)
│   ├── rag/                    # RAG services
│   ├── auth/                   # JWT auth manager
│   ├── validation/             # Validacao medica
│   ├── integrations/           # Multimodal processor
│   ├── storage/                # Feedback repository
│   └── security/               # Rate limiter
├── utils/                      # Utilitarios
│   └── api_errors.py           # Helper de erros padronizados (request_id, error_code)
├── blueprints/                 # 15 rotas modularizadas
└── tests/                      # Testes
```

## 15 Blueprints Ativos

### 1. Medical Core

```python
# blueprints/medical_core_blueprint.py
POST /api/v1/chat               # Conversacao com IA (+ upload, aceita message/question)
GET  /api/v1/health              # Health check
GET  /api/v1/health/live         # Liveness probe
GET  /api/v1/health/ready        # Readiness probe
POST /api/v1/validate/medical    # Validacao medica real
POST /api/v1/scope               # Verificacao de escopo (hanseniase/PQT)
GET  /api/v1/diagnostics/embeddings  # Diagnostico de embeddings
```

**Fluxo do `/api/v1/chat` (atualizado 2026-02-12):**

```
POST /api/v1/chat
   │
   ├─ @medical_chat_limit (20/min por IP)
   │
   ├─ Hard limit: len(raw_message) > 5000 -> 400
   │
   ├─ InputValidator.sanitize_string(msg, max_length=2000)
   │
   ├─ Scope detection (non-blocking):
   │   └─ Fora de escopo? -> resposta de redirecionamento
   │
   ├─ Attachment OCR (se presente):
   │   └─ _extract_attachment_context() -> texto concatenado
   │
   ├─ RAG query com contexto completo
   │
   └─ Response: {answer, persona, confidence, sources, medical_validation: 'not_performed'}
```

### 2. Personas

```python
# blueprints/personas_blueprint.py
GET  /api/v1/personas            # Lista personas
GET  /api/v1/personas/<id>       # Detalhe persona
```

### 3. Authentication

```python
# blueprints/authentication_blueprint.py
POST /api/v1/auth/login          # Login
POST /api/v1/auth/register       # Registro
POST /api/v1/auth/refresh        # Refresh token
POST /api/v1/auth/logout         # Logout
POST /api/v1/auth/password-reset # Recuperacao de senha
GET  /api/v1/auth/profile        # Perfil
POST /api/v1/auth/google/initiate  # OAuth Google
GET  /api/v1/auth/google/callback  # Callback Google
```

### 4. Gamification

```python
# blueprints/gamification_blueprint.py (1199 linhas)
GET  /api/v1/gamification/progress/<userId>     # Progresso
GET  /api/v1/gamification/achievements/<userId>  # Achievements
GET  /api/v1/gamification/leaderboard           # Ranking
POST /api/v1/gamification/quiz                  # Quiz
GET  /api/v1/gamification/notifications         # Notificacoes
POST /api/v1/gamification/sync                  # Sincronizar
GET  /api/v1/gamification/certification-progress # Certificacao
POST /api/v1/gamification/progress              # Atualizar progresso
POST /api/v1/gamification/achievements/unlock   # Desbloquear
```

### 5. Analytics & Observability

```python
# blueprints/analytics_observability_blueprint.py
GET  /api/v1/analytics                          # Dados de uso
GET  /api/v1/analytics/admin/stats              # Stats admin
GET  /api/v1/analytics/admin/recent-activity    # Atividade recente
GET  /api/v1/analytics/admin/realtime-users     # Usuarios em tempo real
```

### 6. Feedback

```python
# blueprints/feedback_blueprint.py
POST /api/v1/feedback            # Enviar feedback
GET  /api/v1/feedback/stats      # Estatisticas
GET  /api/v1/feedback/export     # Exportar
```

### 7. Engagement & Multimodal

```python
# blueprints/engagement_multimodal_blueprint.py
POST /api/v1/multimodal          # Upload imagens
GET  /api/v1/engagement          # Metricas engajamento
```

### 8. Infrastructure

```python
# blueprints/infrastructure_blueprint.py
GET  /api/v1/cache/status        # Status cache
GET  /api/v1/health/detailed     # Health detalhado
```

### 9. Communication

```python
# blueprints/communication_blueprint.py
GET  /api/v1/notifications       # Notificacoes
POST /api/v1/email/send          # Envio de email
```

### 10. Monitoring

```python
# blueprints/monitoring_blueprint.py
GET  /api/v1/monitoring/stats    # Metricas sistema
GET  /api/v1/monitoring/health   # Health monitoring
POST /api/v1/monitoring/client-error  # Erros do ErrorBoundary frontend
```

### 11. Observability

```python
# blueprints/observability.py
GET  /api/v1/observability/*     # Integracao GCP
```

### 12. GA4 Integration

```python
# blueprints/ga4_integration_blueprint.py
POST /api/v1/ga4/events          # Proxy de eventos GA4
```

### 13. API Documentation

```python
# blueprints/docs_blueprint.py
GET  /api/v1/docs                # Documentacao
GET  /api/v1/docs/swagger        # Swagger UI
GET  /api/v1/openapi.json        # OpenAPI spec
```

### 14. Alerts

```python
# blueprints/alerts_blueprint.py
GET  /api/v1/alerts              # Alertas sistema (admin only)
POST /api/v1/alerts/acknowledge  # Reconhecer alerta
```

### 15. Logging

```python
# blueprints/logging_blueprint.py
GET  /api/v1/logs                # Logs do sistema
POST /api/v1/logs/export         # Exportar logs
```

**Removido:** `user_management_blueprint.py` (retornava mock tokens, risco de seguranca)

## Fluxo de Requisicao

```
Request
   │
   ▼
┌──────────────┐
│   CORS       │
│   Middleware  │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│    Rate      │
│   Limiter    │
│  (SQLite)    │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│    JWT       │
│  Validator   │
│  (require_   │
│   auth)      │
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
# services/rag/supabase_rag_system.py
def query_rag_system(message, persona, max_chunks):
    # Embedding -> Vector search -> LLM generation
    pass
```

### Multimodal Processor

```python
# services/integrations/multimodal_processor.py
class MultimodalProcessor:
    def process_base64(self, base64_data, mime_type):
        # Decode -> Temp file -> OCR -> Return text
        pass
```

### Medical Validator

```python
# services/validation/medical_validator.py
class MedicalResponseValidator:
    def validate_response(self, response_text, sources):
        # Rule-based: medical accuracy, citation quality, safety score
        pass
```

### Feedback Repository

```python
# services/storage/feedback_repository.py
class FeedbackRepository:
    # SQLite persistence for feedback data
    pass
```

### JWT Auth Manager

```python
# services/auth/jwt_auth_manager.py
class JWTAuthManager:
    def generate_token(self, user_id, email, name): ...
    def verify_token(self, token): ...
    def generate_password_reset_token(self, email): ...
```

### API Error Helper

```python
# utils/api_errors.py
def api_error(message, error_code, status_code, details=None):
    # Retorna resposta padronizada com request_id e timestamp
    pass
# Shortcuts: bad_request(), unauthorized(), forbidden(), not_found(), server_error()
```

## Registro de Blueprints (main.py)

Todos os blueprints sao registrados com try/except para tolerancia a falhas:

```python
try:
    from blueprints.gamification_blueprint import gamification_bp
    app.register_blueprint(gamification_bp)
except Exception as e:
    logger.warning("gamification_blueprint not available: %s", e)
```

Se um blueprint falhar ao carregar, os demais continuam funcionando.
