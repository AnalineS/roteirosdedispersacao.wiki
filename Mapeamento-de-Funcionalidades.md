# Mapeamento de Funcionalidades e Status

Auditoria completa de todas as funcionalidades do projeto com status de implementacao, problemas identificados e proximos passos. Atualizado em 2026-02-12.

## Legenda de Status

| Icone | Status | Descricao |
|-------|--------|-----------|
| :white_check_mark: | Funcional | Implementacao completa e operacional |
| :warning: | Parcial | Estrutura existe mas com limitacoes ou dependencias externas |
| :red_circle: | Mock/Stub | Dados fabricados, hardcoded ou simulados |
| :x: | Quebrado | TODO explicito, sem integracao, nao funciona |

## Resumo Geral

| Categoria | Total | :white_check_mark: Funcional | :warning: Parcial | :red_circle: Mock | :x: Quebrado |
|-----------|-------|------------------------------|--------------------|--------------------|--------------|
| Backend | 14 | 6 | 4 | 3 | 1 |
| Frontend | 22 | 17 | 3 | 0 | 2 |
| **Total** | **36** | **23** | **7** | **3** | **2** |

---

## Backend (Flask API)

### 1. :warning: Chat com IA e Personas

| Campo | Valor |
|-------|-------|
| Endpoint | `POST /api/v1/chat` |
| Arquivo | `blueprints/medical_core_blueprint.py:60` |
| Status | **Parcialmente funcional** |

**O que faz:** Recebe perguntas sobre hanseniase e retorna respostas contextualizadas via RAG + LLM (OpenRouter), com personalidade definida pelo persona selecionado (Dr. Gasnelio ou Ga). Aceita anexos opcionais (imagens e PDFs) com OCR via MultimodalProcessor.

**Atualizado (2026-02-12):**
- Suporte a upload de arquivos (campo `attachment` no payload)
- OCR de imagens (PNG, JPG, WEBP) e PDFs via `MultimodalProcessor.process_base64`
- Limite de 5MB por arquivo, tipos MIME validados
- Texto extraido e concatenado ao contexto da mensagem

**Auditoria de Chat (2026-02-12):** 12 bugs corrigidos, 5 melhorias de UX:
- Rate limiting `@medical_chat_limit` aplicado ao endpoint
- Input sanitization via `InputValidator.sanitize_string(msg, max_length=2000)` + hard limit 5000 chars
- Label `medical_validation` corrigido de `'completed'` (falso) para `'not_performed'`
- Scope detection integrado: filtra perguntas fora do escopo antes do RAG
- Fix duplicacao de mensagens no frontend (parametro `skipUserMessageAdd`)
- Attachments agora chegam ao backend OCR via `sendChatMessage` direto
- FeedbackWidget usa API real (`/api/v1/feedback`) em vez de simulacao
- Perguntas-exemplo por persona no empty state
- Preview chip de anexo com botao remover
- Textarea multi-linha com auto-resize no ModernChatInput

**Problemas remanescentes:**
- Quando o RAG falha, o fallback retorna resposta generica estatica que NAO responde a pergunta do usuario
- Sem RAG conectado, nenhuma pergunta e realmente respondida

---

### 2. :warning: Sistema RAG / Supabase Vector Store

| Campo | Valor |
|-------|-------|
| Diretorio | `services/rag/` (14 arquivos) |
| Arquivo principal | `services/rag/supabase_rag_system.py` |
| Status | **Estrutura completa, dependente de infra externa** |

**O que faz:** Recupera trechos relevantes da base de conhecimento usando busca semantica com pgvector (Supabase), gera embeddings e alimenta o LLM com contexto.

**Problemas:**
- Todas as dependencias importam com `try/except` e `DEPENDENCIES_AVAILABLE = False` como fallback
- Se Supabase, embeddings ou OpenRouter estiverem indisponiveis, o RAG inteiro desliga silenciosamente

---

### 3. :white_check_mark: Sistema de Personas

| Campo | Valor |
|-------|-------|
| Endpoint | `GET /api/v1/personas` |
| Arquivo | `blueprints/personas_blueprint.py` |
| Status | **Funcional** |

**O que faz:** Retorna informacoes detalhadas das 2 personas (Dr. Gasnelio e Ga), com capabilities, exemplos, limitacoes e formato de resposta.

---

### 4. :white_check_mark: Feedback

| Campo | Valor |
|-------|-------|
| Endpoint | `POST /api/v1/feedback` |
| Arquivo | `blueprints/feedback_blueprint.py` |
| Status | **Funcional** |

**Atualizado (2026-02-12):**
- Blueprint registrado no main.py (antes nao estava ativo)
- Conflito de rota com `engagement_multimodal_blueprint` resolvido (rota duplicada removida)
- Armazenamento via `FeedbackRepository` com SQLite persistence

---

### 5. :white_check_mark: Autenticacao JWT

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/v1/auth/*` (10 rotas) |
| Arquivo | `blueprints/authentication_blueprint.py` |
| Status | **Funcional** |

**O que faz:** Login/registro com email+senha, Google OAuth, refresh tokens, logout, perfil de usuario.

**Atualizado (2026-02-12):**
- `jwt_auth_manager` com metodos de password reset e token generation
- Templates de email para recuperacao de senha (HTML + JSON)
- Cadastro e recuperacao de senha integrados

---

### 6. :white_check_mark: Gamificacao (NOVO)

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/v1/gamification/*` (9 rotas) |
| Arquivo | `blueprints/gamification_blueprint.py` (1199 linhas) |
| Status | **Funcional** |

**Criado (2026-02-12):**
- `GET /gamification/progress/:userId` - Progresso do usuario
- `GET /gamification/achievements/:userId` - Achievements desbloqueados
- `GET /gamification/leaderboard` - Top usuarios por XP
- `POST /gamification/quiz` - Submeter resposta de quiz
- `GET /gamification/notifications` - Notificacoes de gamificacao
- `POST /gamification/sync` - Sincronizar progresso local com backend
- `GET /gamification/certification-progress` - Progresso para certificacao
- `POST /gamification/progress` - Atualizar progresso
- `POST /gamification/achievements/unlock` - Desbloquear achievement

Todos requerem JWT auth, input validation, rate limiting.

---

### 7. :white_check_mark: Validacao Medica

| Campo | Valor |
|-------|-------|
| Endpoint | `POST /api/v1/validate/medical` |
| Arquivo | `blueprints/medical_core_blueprint.py:240` |
| Status | **Funcional** |

**Atualizado (2026-02-12):**
- Implementacao real via `MedicalResponseValidator` (`services/validation/medical_validator.py`)
- Validacao baseada em regras: precisao medica, qualidade de citacoes, score de seguranca

---

### 8. :warning: Analytics e Observability

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/v1/analytics/*` |
| Arquivo | `blueprints/analytics_observability_blueprint.py` |
| Status | **Parcialmente funcional** |

**Atualizado (2026-02-12):**
- `GET /analytics/admin/recent-activity` - Atividade recente real
- `GET /analytics/admin/realtime-users` - Usuarios em tempo real

**Problemas remanescentes:**
- Metricas gerais dependem de servico externo

---

### 9. :red_circle: Monitoring/Stats

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/v1/monitoring/stats` |
| Arquivo | `blueprints/monitoring_blueprint.py` |
| Status | **Registrado, metricas simuladas** |

**Atualizado (2026-02-12):**
- Blueprint registrado no main.py
- `logging_blueprint.py` corrigido: sintaxe JS e asyncio

---

### 10. :warning: Notifications

| Campo | Valor |
|-------|-------|
| Endpoint | `GET /api/v1/notifications` |
| Arquivo | `blueprints/communication_blueprint.py` |
| Status | **Parcialmente funcional** |

---

### 11. :red_circle: Infrastructure Status

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/v1/cache/status`, `/api/v1/health/detailed` |
| Arquivo | `blueprints/infrastructure_blueprint.py` |
| Status | **Respostas estaticas** |

---

### 12. :white_check_mark: Health Checks

| Campo | Valor |
|-------|-------|
| Endpoints | `/health`, `/api/health`, `/api/v1/health`, `/_ah/health` |
| Arquivo | `main.py` |
| Status | **Funcional** |

---

### 13. :white_check_mark: Base de Conhecimento

| Campo | Valor |
|-------|-------|
| Diretorio | `data/knowledge-base/`, `data/structured/` |
| Status | **Funcional - dados reais** |

---

### 14. Blueprints Adicionais Registrados

**Atualizado (2026-02-12):** 7 blueprints registrados no main.py:

| Blueprint | Arquivo | Status |
|-----------|---------|--------|
| monitoring_bp | monitoring_blueprint.py | :red_circle: Metricas simuladas |
| observability_bp | observability.py | :warning: Dependencias GCP |
| ga4_bp | ga4_integration_blueprint.py | :warning: Dependencias externas |
| feedback_bp | feedback_blueprint.py | :white_check_mark: Funcional |
| docs_bp | docs_blueprint.py | :white_check_mark: Swagger/OpenAPI |
| alerts_bp | alerts_blueprint.py | :warning: Require admin |
| logging_bp | logging_blueprint.py | :white_check_mark: Corrigido |

**Removido:** `user_management_blueprint.py` (retornava mock tokens - risco de seguranca)

---

## Frontend (Next.js)

### 15. :white_check_mark: Chat (`/chat`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/chat/page.tsx` |
| Status | **Funcional** |

**Atualizado (2026-02-12):**
- Upload de arquivos (PNG, JPG, WEBP, PDF ate 5MB)
- Conversao base64, validacao client-side, toast notifications
- Backend processa OCR e concatena texto extraido ao contexto

**Auditoria de Chat (2026-02-12):** 7 bugs corrigidos, 3 melhorias de UX no frontend:
- Fix duplicacao de mensagens: parametro `skipUserMessageAdd` evita dupla insercao entre stores
- Fix attachment nao chegava ao OCR: rota com attachment via `sendChatMessage` direto ao backend
- Fix FeedbackWidget usava `setTimeout` fake -> agora `fetch` real ao `/api/v1/feedback`
- Fix FeedbackWidget buscava personas de URL errada -> usa `getPersonas()` de `@/services/api`
- Fix `api.test.ts` reescrito com imports, endpoints e tipos corretos
- Fix `console.log` em producao -> substituido por `logger` de `@/utils/logger`
- Fix limite de caracteres inconsistente: `ModernChatInput` alinhado a 2000 (era 1000)
- Perguntas-exemplo por persona no empty state (4 sugestoes por persona)
- Preview chip de anexo com nome, tamanho e botao remover
- Textarea multi-linha com auto-resize no `ModernChatInput` (era `<input type="text">`)

---

### 16. :white_check_mark: Dashboard Educacional (`/dashboard`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/dashboard/page.tsx` |
| Status | **Funcional** |

**Atualizado (2026-02-12):**
- `userId` usa `user?.uid` do hook `useSafeAuth` (antes hardcoded)

---

### 17. :white_check_mark: Admin Dashboard (`/admin`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/admin/page.tsx` |
| Status | **Funcional** |

**Atualizado (2026-02-12):**
- Atividade recente via `GET /api/v1/analytics/admin/recent-activity`
- Interface `RecentActivity` tipada

---

### 18. :white_check_mark: Cadastro (`/cadastro`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/cadastro/page.tsx` |
| Status | **Funcional** |

**Atualizado (2026-02-12):**
- Integrado com `POST /api/v1/auth/register`
- Google OAuth register integrado

---

### 19. :white_check_mark: Recuperacao de Senha (`/esqueci-senha`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/esqueci-senha/page.tsx` |
| Status | **Funcional** |

**Atualizado (2026-02-12):**
- Integrado com `POST /api/v1/auth/password-reset`
- Email de recuperacao real

---

### 20. :white_check_mark: Simulador Clinico (`/simulador`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/simulador/page.tsx` |
| Status | **Funcional** |

**Atualizado (2026-02-12):**
- Session history persistido em localStorage (max 50 sessions)
- Date hydration automatico ao carregar
- Progresso via gamification API

---

### 21. :white_check_mark: Certificacao (`/certificacao`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/certificacao/page.tsx` |
| Status | **Funcional** |

**Atualizado (2026-02-12):**
- Endpoint backend existe e retorna dados reais
- Tipo de resposta alinhado com `CertificationProgress`
- Auth token incluido no fetch

---

### 22. :white_check_mark: Progresso (`/progress`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/progress/page.tsx` |
| Status | **Funcional** |

**Atualizado (2026-02-12):**
- Dados mock removidos (era 100% hardcoded)
- Integrado com gamification API via `useProgressData()` hook

---

### 23. :white_check_mark: Admin Analytics (`/admin/analytics`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/admin/analytics/page.tsx` |
| Status | **Funcional** |

**Atualizado (2026-02-12):**
- Real-time users via `GET /api/v1/analytics/admin/realtime-users`

---

### Demais paginas (sem alteracoes)

| Pagina | Rota | Status |
|--------|------|--------|
| Pagina Inicial | `/` | :white_check_mark: |
| Login | `/login` | :white_check_mark: |
| Perfil | `/profile` | :white_check_mark: |
| Glossario | `/glossario` | :white_check_mark: |
| Gamificacao Demo | `/gamification-demo` | :white_check_mark: |
| Vida com Hanseniase | `/vida-com-hanseniase` | :white_check_mark: |
| Modulos | `/modules` | :white_check_mark: |
| Notificacoes | `/notifications` | :warning: Backend parcial |
| Busca | `/search` | :white_check_mark: |
| Institucionais | `/sobre`, `/equipe`, `/termos`, etc | :white_check_mark: |
| Timeline/Cronograma | `/timeline`, `/cronograma` | :white_check_mark: |
| Sitemap | `/sitemap` | :white_check_mark: |
| PWA | Service Worker | :warning: Parcial |

---

## Changelog (2026-02-12)

### Criados
- `gamification_blueprint.py` - 9 endpoints de gamificacao
- `medical_validator.py` - Validacao medica real baseada em regras
- `feedback_repository.py` - Persistencia de feedback em SQLite
- Upload de arquivos no chat (OCR de imagens e PDFs)
- Session history do simulador (localStorage, max 50 sessions)
- Password reset templates de email

### Corrigidos
- `logging_blueprint.py`: `.substring()` JS -> `[:100]` Python
- `logging_blueprint.py`: `asyncio.create_task()` -> `threading.Thread`
- Conflito de rota `POST /feedback` entre blueprints
- Dashboard `userId` hardcoded -> `useSafeAuth`
- Progress page 100% mock -> dados reais
- Admin atividade recente hardcoded -> fetch real
- Admin analytics realtime hardcoded -> fetch real
- Certificacao: tipo backend alinhado com frontend + auth token
- Cadastro: integrado com backend auth real
- Recuperacao de senha: integrado com backend real

### Removidos
- `user_management_blueprint.py` (mock tokens, risco de seguranca)

### Registrados no main.py
- +7 blueprints: monitoring, observability, ga4, feedback, docs, alerts, logging
- Total ativo: 15 blueprints
