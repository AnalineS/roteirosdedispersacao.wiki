# API Reference

## Base URL

```
Production: https://api.roteirosdispensacao.com.br
Staging: https://hml-api.roteirosdispensacao.com.br
Development: http://localhost:8080
```

## Autenticacao

```bash
# Header
Authorization: Bearer <token>
```

## Formato Padrao de Erro

Todas as respostas de erro seguem este formato padronizado:

```json
{
  "error": "Mensagem legivel",
  "error_code": "RESOURCE_NOT_FOUND",
  "timestamp": "2025-01-15T10:30:00.000Z",
  "request_id": "req_1705312200000",
  "details": null
}
```

| Campo | Tipo | Descricao |
|-------|------|-----------|
| `error` | string | Mensagem de erro legivel |
| `error_code` | string | Codigo maquina em UPPER_SNAKE_CASE |
| `timestamp` | string | ISO-8601 |
| `request_id` | string | ID unico para rastreamento |
| `details` | object/null | Contexto adicional (opcional) |

### Error Codes

| error_code | HTTP | Descricao |
|------------|------|-----------|
| `BAD_REQUEST` | 400 | Requisicao invalida |
| `UNAUTHORIZED` | 401 | Nao autorizado |
| `FORBIDDEN` | 403 | Acesso proibido |
| `RESOURCE_NOT_FOUND` | 404 | Recurso nao encontrado |
| `METHOD_NOT_ALLOWED` | 405 | Metodo HTTP nao suportado |
| `PAYLOAD_TOO_LARGE` | 413 | Payload excede limite |
| `RATE_LIMIT_EXCEEDED` | 429 | Too Many Requests |
| `INTERNAL_ERROR` | 500 | Erro interno |
| `SERVICE_UNAVAILABLE` | 503 | Servico indisponivel |

## Endpoints

### Chat

#### POST /api/v1/chat

Envia mensagem para o assistente. Aceita anexo opcional com OCR.

**Request**

```json
{
  "message": "Qual a dose de rifampicina?",
  "persona": "dr_gasnelio",
  "session_id": "uuid-opcional",
  "attachment": {
    "fileName": "receita.png",
    "mimeType": "image/png",
    "base64Data": "iVBORw0KGgo...",
    "sizeBytes": 245000
  }
}
```

Campos alternativos aceitos (backward-compatible):

| Campo | Alternativa | Descricao |
|-------|-------------|-----------|
| `message` | `question` | Texto da pergunta |
| `persona` | `personality_id` | ID da persona |

**Response**

```json
{
  "answer": "De acordo com o PCDT...",
  "persona": "dr_gasnelio",
  "confidence": 0.92,
  "rag_used": true,
  "rag_system": "supabase_rag",
  "sources": ["hanseniase.md"],
  "medical_validation": "completed",
  "timestamp": "2026-02-12T10:00:00Z"
}
```

**Attachment (opcional)**

| Campo | Tipo | Descricao |
|-------|------|-----------|
| fileName | string | Nome do arquivo |
| mimeType | string | `image/png`, `image/jpeg`, `image/webp`, `application/pdf` |
| base64Data | string | Conteudo em base64 (max ~5MB encoded) |
| sizeBytes | number | Tamanho em bytes |

---

### Scope

#### POST /api/v1/scope

Verifica se uma pergunta esta dentro do escopo da plataforma (hanseniase/PQT).

**Request**

```json
{
  "question": "Qual a dose de rifampicina para MB?"
}
```

**Response**

```json
{
  "scope": "medical",
  "confidence": 0.95,
  "is_medical": true,
  "is_in_scope": true,
  "category": "dosagem",
  "details": { "topic": "PQT-MB" }
}
```

---

### Personas

#### GET /api/v1/personas

Lista personas disponiveis.

**Response**

```json
{
  "personas": [
    {
      "id": "dr_gasnelio",
      "name": "Dr. Gasnelio",
      "description": "Farmaceutico clinico",
      "style": "tecnico"
    },
    {
      "id": "ga",
      "name": "Ga",
      "description": "Assistente empatica",
      "style": "acolhedor"
    }
  ]
}
```

#### GET /api/v1/personas/:id

Detalhes de uma persona.

---

### Health

#### GET /api/v1/health

Status do sistema. Use `?detailed=true` para informacoes detalhadas de RAG.

**Response**

```json
{
  "status": "healthy",
  "medical_system": "operational",
  "ai_models": "available",
  "validation_system": "active",
  "rag": "CONNECTED",
  "timestamp": "2026-02-12T10:00:00Z",
  "version": "3.1.0"
}
```

#### GET /api/v1/health/live

Kubernetes liveness probe.

#### GET /api/v1/health/ready

Kubernetes readiness probe.

---

### Validacao Medica

#### POST /api/v1/validate/medical

Valida qualidade de resposta medica usando regras.

**Request**

```json
{
  "response_text": "A dose de rifampicina para adultos...",
  "sources": ["pcdt_hanseniase_2022"]
}
```

**Response**

```json
{
  "medical_accuracy": 0.88,
  "citation_quality": 0.75,
  "safety_score": 0.92,
  "validated": true,
  "warnings": [],
  "timestamp": "2026-02-12T10:00:00Z"
}
```

---

### Monitoring

#### POST /api/v1/monitoring/client-error

Recebe erros capturados pelo ErrorBoundary do frontend.

**Request**

```json
{
  "error": "TypeError: Cannot read property...",
  "componentStack": "at ChatInput...",
  "url": "/chat",
  "userAgent": "Mozilla/5.0...",
  "timestamp": "2025-01-15T10:30:00Z"
}
```

**Response**

```json
{
  "status": "received",
  "error_id": "cerr_1705312200000"
}
```

---

### Feedback

#### POST /api/v1/feedback

Envia feedback sobre resposta.

**Request**

```json
{
  "message_id": "uuid",
  "rating": 5,
  "comment": "Resposta util",
  "type": "helpful"
}
```

**Response**

```json
{
  "success": true,
  "feedback_id": "uuid"
}
```

---

### Authentication

#### POST /api/v1/auth/login

Login com email e senha.

**Request**

```json
{
  "email": "user@example.com",
  "password": "senha123"
}
```

**Response**

```json
{
  "access_token": "eyJ...",
  "refresh_token": "eyJ...",
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "name": "Usuario",
    "roles": ["user"]
  }
}
```

#### POST /api/v1/auth/register

Registrar novo usuario.

#### POST /api/v1/auth/password-reset

Solicitar recuperacao de senha (envia email real).

**Request**

```json
{
  "email": "user@example.com"
}
```

#### POST /api/v1/auth/refresh

Renovar access token.

#### POST /api/v1/auth/logout

Encerrar sessao.

---

### Gamification

Todos os endpoints requerem `Authorization: Bearer <token>`.

#### GET /api/v1/gamification/progress/:userId

Progresso do usuario.

**Response**

```json
{
  "user_id": "abc123",
  "total_xp": 450,
  "level": 2,
  "level_name": "Aprendiz",
  "completed_cases": ["caso_001", "caso_002"],
  "unlocked_achievements": ["first_step", "curious"],
  "streak_days": 5,
  "total_time_spent": 180
}
```

#### GET /api/v1/gamification/achievements/:userId

Achievements do usuario.

#### GET /api/v1/gamification/leaderboard

Top usuarios. Query: `?limit=10` (max 50).

#### POST /api/v1/gamification/quiz

Submeter resposta de quiz.

#### GET /api/v1/gamification/notifications

Notificacoes de gamificacao do usuario autenticado.

#### POST /api/v1/gamification/sync

Sincronizar progresso local com backend.

#### GET /api/v1/gamification/certification-progress

Progresso para certificacao.

#### POST /api/v1/gamification/progress

Atualizar progresso.

#### POST /api/v1/gamification/achievements/unlock

Desbloquear achievement.

---

### Analytics (Admin)

Requerem JWT + email em ADMIN_EMAILS.

#### GET /api/v1/analytics/admin/stats

Estatisticas gerais do sistema.

#### GET /api/v1/analytics/admin/recent-activity

Atividade recente dos usuarios.

#### GET /api/v1/analytics/admin/realtime-users

Usuarios ativos em tempo real.

---

## Rate Limits

| Endpoint | Limite |
|----------|--------|
| /api/v1/chat | 20/min |
| /api/v1/auth/* | 5/min |
| /api/v1/gamification/* | 60/min |
| /api/v1/analytics/admin/* | 30/min |
| /api/v1/* | 100/min |

## Headers

### Request

```
Content-Type: application/json
Authorization: Bearer <token>
X-Request-ID: uuid (opcional)
```

### Response

```
Content-Type: application/json
X-Request-ID: uuid
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 99
X-RateLimit-Reset: 1234567890
```

## OpenAPI

Documentacao interativa disponivel em:
- `/api/v1/docs` - Swagger UI
- `/api/v1/openapi.json` - Especificacao OpenAPI
