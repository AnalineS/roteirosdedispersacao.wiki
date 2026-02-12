# Guia de Desenvolvimento

## Setup Local

### Prerequisitos

| Ferramenta | Versao |
|------------|--------|
| Node.js | 20+ |
| Python | 3.11+ |
| Git | 2.40+ |
| Docker | 24+ (opcional) |

### Clone

```bash
git clone https://github.com/AnalineS/roteirosdedispersacao.git
cd roteirosdedispersacao
```

### Frontend

```bash
cd apps/frontend-nextjs
npm install
cp .env.example .env.local
# Editar .env.local com suas variaveis
npm run dev
```

### Backend

```bash
cd apps/backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# Editar .env com suas variaveis
python main.py
```

## Variaveis de Ambiente

### Frontend (.env.local)

```bash
# API
NEXT_PUBLIC_API_URL=http://localhost:8080

# Analytics (opcional)
NEXT_PUBLIC_GA_ID=

# Feature flags
NEXT_PUBLIC_ENABLE_GAMIFICATION=true
```

### Backend (.env)

```bash
# Database
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_KEY=xxx

# AI
OPENROUTER_API_KEY=xxx
OPENAI_API_KEY=xxx

# Security
JWT_SECRET=xxx
CORS_ORIGINS=http://localhost:3000

# Environment
FLASK_ENV=development
VECTOR_STORE=chroma
```

## Estrutura de Branches

```
main (producao)
  │
  ├── develop (staging)
  │     │
  │     ├── feature/xxx
  │     ├── bugfix/xxx
  │     └── hotfix/xxx
  │
  └── release/x.x.x
```

### Convenções

| Tipo | Prefixo | Exemplo |
|------|---------|---------|
| Feature | feature/ | feature/chat-history |
| Bugfix | bugfix/ | bugfix/persona-selector |
| Hotfix | hotfix/ | hotfix/security-patch |
| Release | release/ | release/1.2.0 |

## Padroes de Codigo

### TypeScript

```typescript
// Usar tipos explicitos
function calculateDose(weight: number, age: number): DoseResult {
  // ...
}

// Evitar 'any' - usar tipos especificos
// Ruim: const data: any = response.json()
// Bom:  const data: ChatResponse = await response.json()

// Usar interfaces
interface PersonaInfo {
  id: string;
  name: string;
  description: string;
}
```

#### Regras de Type Safety

| Regra | Exemplo |
|-------|---------|
| Sem `any` em codigo de producao | Usar `unknown` + type guards |
| Event handlers tipados | `React.MouseEvent<HTMLButtonElement>` |
| API responses tipadas | Interfaces de `@/types/api` |
| Generic constraints | `<T extends Record<string, unknown>>` |

#### Logger (substituir console.log)

Usar `@/utils/logger` ao inves de `console.*` direto:

```typescript
import { logger } from '@/utils/logger';

logger.log('Mensagem');    // Silencioso em producao
logger.warn('Aviso');      // Silencioso em producao
logger.error('Erro');      // Sempre visivel
logger.debug('Debug');     // Apenas desenvolvimento
```

#### Toast Notifications (substituir alert())

Usar toast events ao inves de `alert()` nativo:

```typescript
window.dispatchEvent(new CustomEvent('show-error-toast', {
  detail: { message: 'Operacao realizada', severity: 'success' }
}));
```

### Python

```python
# Type hints
def calculate_quality_score(response: str) -> float:
    ...

# Docstrings
def generate_response(query: str, persona: str) -> dict:
    """
    Gera resposta do assistente.

    Args:
        query: Pergunta do usuario
        persona: ID da persona (dr-gasnelio ou ga)

    Returns:
        Dict com message e metadata
    """
    ...

# Usar dataclasses
@dataclass
class Document:
    content: str
    embedding: list[float]
    metadata: dict
```

### Commits

```bash
# Formato
<tipo>(<escopo>): <descricao>

# Tipos
feat:     Nova funcionalidade
fix:      Correcao de bug
docs:     Documentacao
style:    Formatacao
refactor: Refatoracao
test:     Testes
chore:    Manutencao

# Exemplos
feat(chat): add message history
fix(persona): correct selector state
docs(wiki): update API reference
```

## Comandos Uteis

### Frontend

```bash
# Desenvolvimento
npm run dev           # Servidor dev
npm run build         # Build producao
npm run start         # Servidor producao
npm run lint          # Linting
npm run lint:fix      # Auto-fix
npm run type-check    # TypeScript
npm run test          # Testes
npm run test:watch    # Testes watch mode
npm run test:coverage # Coverage
```

### Backend

```bash
# Desenvolvimento
python main.py        # Servidor dev
flask run             # Alternativo

# Testes
pytest                # Todos testes
pytest -v             # Verbose
pytest --cov          # Coverage
pytest -k "test_chat" # Filtrar

# Qualidade
black .               # Formatacao
isort .               # Ordenar imports
mypy .                # Type check
bandit -r .           # Security scan
```

### Git

```bash
# Feature branch
git checkout develop
git pull
git checkout -b feature/nome

# Commit e push
git add .
git commit -m "feat(scope): description"
git push -u origin feature/nome

# Pull request
gh pr create --base develop
```

## Debugging

### Frontend

```typescript
// Usar logger condicional (silencioso em producao)
import { logger } from '@/utils/logger';
logger.debug('Debug:', variable);

// React DevTools
// Instalar extensao no browser

// Next.js
// Verificar .next/server para SSR issues
```

### Backend

```python
# Logging
import logging
logging.debug('Debug: %s', variable)

# pdb
import pdb; pdb.set_trace()

# Flask debug mode
FLASK_DEBUG=1 python main.py
```

## Troubleshooting

### Erros Comuns

| Erro | Solucao |
|------|---------|
| Module not found | npm install / pip install |
| Port in use | Kill processo ou mudar porta |
| CORS error | Verificar CORS_ORIGINS |
| Token expired | Fazer novo login |
| DB connection | Verificar SUPABASE_URL |

### Logs

```bash
# Frontend
tail -f .next/server/logs

# Backend
tail -f logs/app.log

# Docker
docker logs -f container_name
```

## Recursos

### Documentacao

- [Next.js](https://nextjs.org/docs)
- [Flask](https://flask.palletsprojects.com/)
- [Supabase](https://supabase.com/docs)
- [OpenRouter](https://openrouter.ai/docs)

### Ferramentas

- [VS Code](https://code.visualstudio.com/)
- [Postman](https://www.postman.com/)
- [TablePlus](https://tableplus.com/)
