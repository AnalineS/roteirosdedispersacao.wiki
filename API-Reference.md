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

Envia mensagem para o assistente.

**Request**

```json
{
  "message": "Qual a dose de rifampicina?",
  "persona": "dr-gasnelio",
  "session_id": "uuid-opcional"
}
```

**Response**

```json
{
  "message": "De acordo com o PCDT...",
  "persona": "dr-gasnelio",
  "session_id": "uuid",
  "sources": ["hanseniase.md"],
  "quality_score": 0.92
}
```

**Erros**

| Codigo | Descricao |
|--------|-----------|
| 400 | Requisicao invalida |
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
      "id": "dr-gasnelio",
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

**Response**

```json
{
  "id": "dr-gasnelio",
  "name": "Dr. Gasnelio",
  "description": "Farmaceutico clinico especialista",
  "capabilities": ["dosagem", "interacoes", "farmacovigilancia"],
  "model": "llama-3.2-3b"
}
```

---

### Health

#### GET /api/v1/health

Status do sistema.

**Response**

```json
{
  "status": "healthy",
  "version": "1.2.0",
  "services": {
    "database": "ok",
    "vector_store": "ok",
    "ai_models": "ok"
  },
  "uptime": 86400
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

### User

#### GET /api/v1/user/profile

Perfil do usuario autenticado.

**Response**

```json
{
  "id": "uuid",
  "email": "user@example.com",
  "name": "Usuario",
  "created_at": "2024-01-01T00:00:00Z"
}
```

#### PUT /api/v1/user/profile

Atualiza perfil.

**Request**

```json
{
  "name": "Novo Nome"
}
```

---

### Gamification

#### GET /api/v1/auth/gamification/progress

Progresso do usuario.

**Response**

```json
{
  "points": 450,
  "level": {
    "number": 2,
    "name": "Aprendiz"
  },
  "badges": ["first_step", "curious"],
  "streak_days": 5
}
```

#### POST /api/v1/auth/gamification/points

Adiciona pontos.

**Request**

```json
{
  "action": "MODULE_COMPLETE",
  "module_id": "tratamento-pb"
}
```

**Response**

```json
{
  "points_earned": 100,
  "total_points": 550,
  "new_badges": []
}
```

---

### Analytics

#### GET /api/v1/analytics

Metricas de uso.

**Response**

```json
{
  "total_messages": 1500,
  "active_users": 120,
  "avg_response_time": 1.2,
  "popular_topics": [
    {"topic": "dosagem", "count": 450},
    {"topic": "efeitos", "count": 320}
  ]
}
```

---

## Rate Limits

| Endpoint | Limite |
|----------|--------|
| /api/v1/chat | 20/min |
| /api/v1/auth/* | 5/min |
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

## SDKs

### JavaScript/TypeScript

```typescript
import { RoteiroAPI } from '@roteiro/sdk';

const api = new RoteiroAPI({
  baseUrl: 'https://api.roteirosdedispensacao.com',
  token: 'seu-token'
});

const response = await api.chat.send({
  message: 'Qual a dose?',
  persona: 'dr-gasnelio'
});
```

### Python

```python
from roteiro_sdk import RoteiroAPI

api = RoteiroAPI(
    base_url='https://api.roteirosdedispensacao.com',
    token='seu-token'
)

response = api.chat.send(
    message='Qual a dose?',
    persona='dr-gasnelio'
)
```

## OpenAPI

Documentacao interativa disponivel em:
- `/api/v1/docs` - Swagger UI
- `/api/v1/openapi.json` - Especificacao OpenAPI
