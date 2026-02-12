# API Reference

## Base URL

```
Production: https://backend-xxxxx.run.app
Development: http://localhost:8080
```

## Autenticacao

```bash
# Header
Authorization: Bearer <token>
```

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

**Response**

```json
{
  "response": "De acordo com o PCDT...",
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

**Erros**

| Codigo | Descricao |
|--------|-----------|
| 400 | Mensagem ausente ou persona invalida |
| 429 | Rate limit excedido |
| 500 | Erro interno |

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
  "version": "1.0.0"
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

### Gamification (Novo - 2026-02-12)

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

**Response**

```json
{
  "unlocked": [
    { "id": "first_step", "name": "Primeiro Passo", "unlocked_at": "..." }
  ],
  "available": [
    { "id": "expert", "name": "Expert", "progress": 0.57 }
  ]
}
```

#### GET /api/v1/gamification/leaderboard

Top usuarios. Query: `?limit=10` (max 50).

**Response**

```json
{
  "leaderboard": [
    { "rank": 1, "user_id": "...", "user_name": "Maria", "total_xp": 1500, "level": 5 }
  ],
  "total_users": 42
}
```

#### POST /api/v1/gamification/quiz

Submeter resposta de quiz.

**Request**

```json
{
  "quiz_id": "quiz_001",
  "question_id": "q_003",
  "answer": "B",
  "time_spent": 45
}
```

**Response**

```json
{
  "correct": true,
  "xp_earned": 10,
  "total_xp": 460
}
```

#### GET /api/v1/gamification/notifications

Notificacoes de gamificacao do usuario autenticado.

#### POST /api/v1/gamification/sync

Sincronizar progresso local com backend.

**Request**

```json
{
  "local_progress": {
    "total_xp": 450,
    "completed_cases": ["caso_001"],
    "unlocked_achievements": ["first_step"]
  }
}
```

#### GET /api/v1/gamification/certification-progress

Progresso para certificacao (tipo alinhado com frontend `CertificationProgress`).

**Response**

```json
{
  "userId": "abc123",
  "userName": "Maria",
  "casesCompleted": [
    {
      "caseId": "caso_001",
      "caseTitle": "Caso Pediatrico",
      "category": "pediatrico",
      "score": 85,
      "percentage": 85
    }
  ],
  "averageScore": 85,
  "certificationStatus": "in_progress",
  "strengthAreas": ["pediatrico"],
  "improvementAreas": ["adulto"],
  "recommendedCases": ["caso_003"]
}
```

#### POST /api/v1/gamification/progress

Atualizar progresso.

#### POST /api/v1/gamification/achievements/unlock

Desbloquear achievement.

---

### Analytics (Admin)

Requerem JWT + email em ADMIN_EMAILS.

#### GET /api/v1/analytics/admin/stats

Estatisticas gerais do sistema.

#### GET /api/v1/analytics/admin/recent-activity (Novo)

Atividade recente dos usuarios.

**Response**

```json
{
  "recent_activity": [
    {
      "user_id": "abc123",
      "user_name": "Maria",
      "action": "Completou caso clinico",
      "timestamp": "2026-02-12T10:30:00Z"
    }
  ]
}
```

#### GET /api/v1/analytics/admin/realtime-users (Novo)

Usuarios ativos em tempo real.

**Response**

```json
{
  "active_users": 12,
  "window_minutes": 5
}
```

---

## Rate Limits

| Endpoint | Limite |
|----------|--------|
| /api/v1/chat | 20/min |
| /api/v1/auth/* | 5/min |
| /api/v1/gamification/* | 60/min |
| /api/v1/analytics/admin/* | 30/min |
| /api/v1/* | 100/min |

## Codigos de Erro

| Codigo | Significado |
|--------|-------------|
| 200 | Sucesso |
| 201 | Criado |
| 400 | Bad Request |
| 401 | Nao autorizado |
| 403 | Proibido |
| 404 | Nao encontrado |
| 429 | Too Many Requests |
| 500 | Erro interno |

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
