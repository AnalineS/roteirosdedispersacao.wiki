# Seguranca e Compliance

## Visao Geral

A plataforma implementa seguranca em multiplas camadas seguindo padroes enterprise.

```
┌─────────────────────────────────────────────────────────────┐
│                    SECURITY LAYERS                           │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │    WAF      │  │   CORS      │  │    CSP      │          │
│  │  (Cloud)    │  │  Headers    │  │  Headers    │          │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘          │
│         └────────────────┼────────────────┘                  │
│                          │                                   │
│  ┌─────────────┐  ┌──────▼──────┐  ┌─────────────┐          │
│  │    Rate     │  │    JWT      │  │   Input     │          │
│  │   Limiting  │  │   Auth      │  │ Sanitization│          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
│                          │                                   │
│                 ┌────────▼────────┐                          │
│                 │  Zero Trust     │                          │
│                 │  Architecture   │                          │
│                 └─────────────────┘                          │
└─────────────────────────────────────────────────────────────┘
```

## Validacao de SECRET_KEY em Producao

O backend valida a SECRET_KEY na inicializacao:

| Regra | Detalhe |
|-------|---------|
| Comprimento minimo | >= 32 caracteres |
| Sem prefixo dev | Chaves com prefixo `dev-` rejeitadas em producao |
| Obrigatoria | Aplicacao recusa iniciar sem SECRET_KEY valida |

```python
# app_config.py - validate()
if env == 'production':
    if not secret_key or len(secret_key) < 32:
        raise ValueError('SECRET_KEY must be >= 32 chars in production')
    if secret_key.startswith('dev-'):
        raise ValueError('Development SECRET_KEY not allowed in production')
```

## Formato Padrao de Erro da API

Todas as respostas de erro incluem `request_id` para rastreamento:

```json
{
  "error": "Mensagem legivel",
  "error_code": "RESOURCE_NOT_FOUND",
  "timestamp": "2025-01-15T10:30:00.000Z",
  "request_id": "req_1705312200000",
  "details": null
}
```

Helper centralizado: `utils/api_errors.py`.

## Autenticacao JWT

### Configuracao

```python
# core/auth/jwt_manager.py

class JWTManager:
    def __init__(self):
        self.secret = os.getenv('JWT_SECRET')
        self.algorithm = 'HS256'
        self.access_token_expire = timedelta(hours=1)
        self.refresh_token_expire = timedelta(days=7)

    def create_access_token(self, user_id: str) -> str:
        payload = {
            'sub': user_id,
            'exp': datetime.utcnow() + self.access_token_expire,
            'iat': datetime.utcnow(),
            'type': 'access'
        }
        return jwt.encode(payload, self.secret, algorithm=self.algorithm)

    def verify_token(self, token: str) -> dict:
        try:
            payload = jwt.decode(
                token,
                self.secret,
                algorithms=[self.algorithm]
            )
            return payload
        except jwt.ExpiredSignatureError:
            raise AuthError('Token expirado')
        except jwt.InvalidTokenError:
            raise AuthError('Token invalido')
```

### Middleware

```python
# core/auth/jwt_validator.py

def require_auth(f):
    @wraps(f)
    def decorated(*args, **kwargs):
        token = request.headers.get('Authorization', '').replace('Bearer ', '')

        if not token:
            return jsonify({'error': 'Token nao fornecido'}), 401

        try:
            payload = jwt_manager.verify_token(token)
            g.user_id = payload['sub']
        except AuthError as e:
            return jsonify({'error': str(e)}), 401

        return f(*args, **kwargs)
    return decorated
```

## Rate Limiting

### Configuracao

```python
# core/security/production_rate_limiter.py

RATE_LIMITS = {
    'chat': '20/minute',
    'auth': '5/minute',
    'api': '100/minute',
    'feedback': '10/minute'
}

class RateLimiter:
    def __init__(self):
        self.limiter = Limiter(
            key_func=get_remote_address,
            storage_uri="memory://"
        )

    def limit(self, endpoint_type: str):
        limit = RATE_LIMITS.get(endpoint_type, '100/minute')
        return self.limiter.limit(limit)
```

## Input Sanitization

### Bleach

```python
# core/validation/sanitizer.py

import bleach

ALLOWED_TAGS = ['b', 'i', 'u', 'p', 'br']
ALLOWED_ATTRIBUTES = {}

def sanitize_input(text: str) -> str:
    # Remove HTML malicioso
    cleaned = bleach.clean(
        text,
        tags=ALLOWED_TAGS,
        attributes=ALLOWED_ATTRIBUTES,
        strip=True
    )

    # Remove caracteres de controle
    cleaned = ''.join(
        char for char in cleaned
        if unicodedata.category(char) != 'Cc'
    )

    return cleaned.strip()
```

### Pydantic Validation

```python
from pydantic import BaseModel, validator

class ChatRequest(BaseModel):
    message: str
    persona: str

    @validator('message')
    def validate_message(cls, v):
        if len(v) > 2000:
            raise ValueError('Mensagem muito longa')
        return sanitize_input(v)

    @validator('persona')
    def validate_persona(cls, v):
        if v not in ['dr-gasnelio', 'ga']:
            raise ValueError('Persona invalida')
        return v
```

## Seguranca do Chat (Auditoria 2026-02-12)

O endpoint `POST /api/v1/chat` recebeu 5 camadas de seguranca:

### Rate Limiting

```python
# blueprints/medical_core_blueprint.py
from core.security.production_rate_limiter import medical_chat_limit

@medical_core_bp.route('/chat', methods=['POST'])
@medical_chat_limit  # 20/minute por IP
def chat():
```

### Input Sanitization + Hard Limit

```python
# Rejeita antes de qualquer processamento
raw_message = (data.get('message') or data.get('question', ''))
if len(raw_message) > 5000:
    return api_error('Message too long', 'MESSAGE_TOO_LONG', 400)

# Sanitiza HTML, control chars, trunca a 2000
validator = get_input_validator()
message = validator.sanitize_string(message, max_length=2000)
```

### Limites Alinhados Frontend-Backend

| Camada | Limite | Detalhe |
|--------|--------|---------|
| Backend hard limit | 5000 chars | Rejeita antes de qualquer processamento |
| Backend sanitizacao | 2000 chars | `sanitize_string(msg, max_length=2000)` |
| Frontend AccessibleChatInput | 2000 chars | `maxLength={2000}` |
| Frontend ModernChatInput | 2000 chars | `maxLength={2000}` |

### Scope Detection (Pre-RAG Filter)

```python
# Non-blocking: se falhar, chat continua normalmente
try:
    from core.validation.scope_detector import detect_question_scope
    scope_result = detect_question_scope(message)
    if scope_result and not scope_result.get('is_in_scope', True):
        return jsonify({
            'answer': f"Essa pergunta esta fora do meu escopo...",
            'rag_system': 'scope_filtered',
            'confidence': 0.1
        }), 200
except Exception:
    logger.warning("Scope detection failed (non-blocking)")
```

### Label de Validacao Medica

Corrigido de `medical_validation: 'completed'` (falso) para `'not_performed'`. O `MedicalResponseValidator` nao e executado durante o chat, apenas no endpoint dedicado `/api/v1/validate/medical`.

---

## CORS

```python
# core/security/custom_cors.py

CORS_CONFIG = {
    'origins': [
        'https://roteirosdedispensacao.com',
        'https://www.roteirosdedispensacao.com'
    ],
    'methods': ['GET', 'POST', 'OPTIONS'],
    'allow_headers': ['Content-Type', 'Authorization'],
    'expose_headers': ['X-Request-ID'],
    'supports_credentials': True,
    'max_age': 86400
}

def configure_cors(app):
    CORS(app, resources={
        r"/api/*": CORS_CONFIG
    })
```

## Headers de Seguranca

### Frontend (Next.js)

O CSP do frontend e gerenciado por um modulo centralizado em `src/lib/csp/cspConfig.ts`, aplicado pelo `middleware.ts` a cada request. Detalhes completos em [[Arquitetura CSP]].

Diretivas principais em producao:

| Diretiva | Valor |
|----------|-------|
| `default-src` | `'self'` |
| `script-src` | `'self' 'unsafe-inline'` + dominios GA e Clarity |
| `style-src` | `'self' 'unsafe-inline'` + fonts.googleapis.com |
| `font-src` | `'self' data:` + Google Fonts |
| `connect-src` | `'self'` + API + `*.roteirosdispensacao.com.br` + GA + Clarity |
| `frame-src` | `'none'` |
| `object-src` | `'none'` |
| `frame-ancestors` | `'none'` |

Outros headers (X-Content-Type-Options, X-Frame-Options, HSTS, Referrer-Policy, Permissions-Policy) sao definidos tanto no middleware quanto em `next.config.js` (para assets estaticos).

Violacoes CSP sao reportadas para `/api/csp-report` e registradas no Cloud Logging.

### Backend (Flask)

```python
# core/security/security_framework.py

@app.after_request
def add_security_headers(response):
    response.headers['X-Content-Type-Options'] = 'nosniff'
    response.headers['X-Frame-Options'] = 'DENY'
    response.headers['X-XSS-Protection'] = '1; mode=block'
    response.headers['Referrer-Policy'] = 'strict-origin-when-cross-origin'
    response.headers['Permissions-Policy'] = 'geolocation=(), microphone=()'

    return response
```

## LGPD Compliance

### Principios

| Principio | Implementacao |
|-----------|---------------|
| Finalidade | Dados usados apenas para educacao |
| Adequacao | Coleta minima necessaria |
| Necessidade | Sem dados sensiveis extras |
| Transparencia | Politica de privacidade clara |
| Seguranca | Criptografia e controles |

### Direitos do Usuario

```python
# core/lgpd/user_rights.py

class LGPDService:
    def export_user_data(self, user_id: str) -> dict:
        """Direito de acesso aos dados"""
        return {
            'profile': get_user_profile(user_id),
            'progress': get_user_progress(user_id),
            'chat_history': get_chat_history(user_id)
        }

    def delete_user_data(self, user_id: str) -> bool:
        """Direito ao esquecimento"""
        delete_chat_history(user_id)
        delete_user_progress(user_id)
        anonymize_user_profile(user_id)
        return True

    def rectify_user_data(self, user_id: str, data: dict) -> bool:
        """Direito de retificacao"""
        update_user_profile(user_id, data)
        return True
```

## WCAG 2.1 AA

### Checklist

| Criterio | Status |
|----------|--------|
| 1.1.1 Texto alternativo | OK |
| 1.3.1 Info e relacoes | OK |
| 1.4.3 Contraste | OK |
| 2.1.1 Teclado | OK |
| 2.4.1 Bypass blocks | OK |
| 3.1.1 Idioma da pagina | OK |
| 4.1.1 Parsing | OK |
| 4.1.2 Name, Role, Value | OK |

## Subpaginas

- [Autenticacao JWT](Seguranca-Autenticacao)
- [LGPD](Seguranca-LGPD)
- [Acessibilidade WCAG](Seguranca-Acessibilidade)
