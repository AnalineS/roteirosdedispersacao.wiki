# Mapeamento de Funcionalidades e Status

Auditoria completa de todas as funcionalidades do projeto com status de implementacao, problemas identificados e proximos passos. Atualizado em 2026-02-11.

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
| Backend | 13 | 3 | 4 | 5 | 1 |
| Frontend | 22 | 13 | 5 | 2 | 2 |
| **Total** | **35** | **16** | **9** | **7** | **3** |

---

## Backend (Flask API)

### 1. :warning: Chat com IA e Personas

| Campo | Valor |
|-------|-------|
| Endpoint | `POST /api/v1/chat` |
| Arquivo | `blueprints/medical_core_blueprint.py:22` |
| Status | **Parcialmente funcional** |

**O que faz:** Recebe perguntas sobre hanseniase e retorna respostas contextualizadas via RAG + LLM (OpenRouter), com personalidade definida pelo persona selecionado (Dr. Gasnelio ou Ga).

**Problemas:**
- Quando o RAG falha, o fallback retorna resposta generica estatica hardcoded (linhas 72-98) que NAO responde a pergunta do usuario
- Fallback retorna `confidence: 0.3` e `system_used: "fallback"` - sem RAG o sistema inteiro se reduz a texto estatico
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
- Nenhum mecanismo de alerta quando o RAG esta offline

---

### 3. :white_check_mark: Sistema de Personas

| Campo | Valor |
|-------|-------|
| Endpoint | `GET /api/v1/personas` |
| Arquivo | `blueprints/personas_blueprint.py` |
| Status | **Funcional** |

**O que faz:** Retorna informacoes detalhadas das 2 personas (Dr. Gasnelio e Ga), com capabilities, exemplos, limitacoes e formato de resposta.

**Detalhes:**
- Dados de personas reais e coerentes com o dominio
- Cache com TTL de 24h
- Rate limiting configurado (300 req/min)
- Fallback para dados estaticos se o servico de personas nao carregar
- Endpoint de detalhe individual funcional (`GET /api/v1/personas/<id>`)

---

### 4. :warning: Feedback

| Campo | Valor |
|-------|-------|
| Endpoint | `POST /api/v1/feedback` |
| Arquivo | `blueprints/feedback_blueprint.py` |
| Status | **Parcialmente funcional - armazenamento volatil** |

**O que faz:** Coleta, valida, sanitiza e armazena feedback dos usuarios sobre qualidade das respostas.

**Problemas:**
- Armazenamento feito apenas em CACHE na memoria com TTL de 30 dias
- Comentario na linha 82: _"Armazena feedback (em cache por enquanto, depois no AstraDB)"_
- Ao reiniciar o servidor, todos os feedbacks sao perdidos
- Estatisticas por persona funcionam mas sao volateis
- Rate limiting e um placeholder que nao faz nada (linhas 150-162)

---

### 5. :white_check_mark: Autenticacao JWT

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/v1/auth/*` (10 rotas) |
| Arquivo | `blueprints/authentication_blueprint.py` |
| Status | **Funcional** |

**O que faz:** Login/registro com email+senha, Google OAuth, refresh tokens, logout, perfil de usuario.

**Detalhes:**
- JWT com cookies httpOnly, secure, SameSite=Strict
- Google OAuth (initiate + callback)
- Role management baseado em ADMIN_EMAILS env var
- Token refresh e session revocation
- Depende do `jwt_auth_manager` estar operacional

---

### 6. :red_circle: User Management

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/v1/user/*` |
| Arquivo | `blueprints/user_management_blueprint.py` |
| Status | **100% dados mockados** |

**O que faz (deveria):** Gerenciar perfis de usuarios e autenticacao alternativa.

**Problemas:**
- `GET /profile` retorna dados hardcoded: `user_id: 'user_123'`, `name: 'Healthcare Professional'`
- `POST /auth/login` retorna `access_token: 'mock_jwt_token'` sem qualquer validacao
- Progresso do usuario totalmente fabricado
- Duplica funcionalidade do `authentication_blueprint` de forma insegura
- **Risco de seguranca:** qualquer requisicao retorna token valido

---

### 7. :red_circle: Validacao Medica

| Campo | Valor |
|-------|-------|
| Endpoint | `POST /api/v1/validate/medical` |
| Arquivo | `blueprints/medical_core_blueprint.py:194` |
| Status | **Dados hardcoded** |

**O que faz (deveria):** Validar qualidade e precisao de respostas medicas.

**Problemas:**
- Retorna scores fixos independente da entrada: `medical_accuracy: 0.92`, `citation_quality: 0.88`, `safety_score: 0.95`
- Nenhuma validacao real e executada sobre os dados recebidos
- Sempre retorna `validated: True`
- Cria falsa impressao de validacao medica

---

### 8. :red_circle: Analytics e Observability

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/v1/analytics/*` |
| Arquivo | `blueprints/analytics_observability_blueprint.py` |
| Status | **Mock data quando servico indisponivel** |

**O que faz (deveria):** Rastrear eventos, sessoes e metricas em tempo real.

**Problemas:**
- Quando `analytics_service` nao esta disponivel (linha 159): retorna mock data com todos os valores em zero
- `/analytics/sessions` fabrica `topPages` com multiplicadores ficticios (linhas 200-204): `views: metrics.get('sessions') * 2.5`
- `/analytics/stats` retorna apenas `{'status': 'active'}` sem dados reais
- Tracking de eventos depende de servico externo que pode nao estar conectado

---

### 9. :red_circle: Monitoring/Stats

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/v1/monitoring/stats` |
| Arquivos | `blueprints/engagement_multimodal_blueprint.py`, `blueprints/monitoring_blueprint.py` |
| Status | **Dados simulados** |

**O que faz (deveria):** Exibir metricas de monitoramento do sistema em tempo real.

**Problemas:**
- Uptime calculado com timestamp hardcoded (`1727211000`)
- `total_requests: 0`, `successful_requests: 0`, `average_response_time: 0.25` - tudo estatico
- `monitoring_blueprint.py:130` declara: _"Metricas simuladas (serao reais com persistence layer)"_
- UsabilityMonitor retorna dados hardcoded: `api_latency: "450ms"`, `cache_hit_rate: "75%"`

---

### 10. :red_circle: Notifications

| Campo | Valor |
|-------|-------|
| Endpoint | `GET /api/v1/notifications` |
| Arquivo | `blueprints/communication_blueprint.py` |
| Status | **Stub** |

**O que faz (deveria):** Gerenciar notificacoes para usuarios.

**Problemas:**
- Apenas 1 endpoint, retorna `{'count': 0}` sempre
- Nenhuma logica de notificacao implementada
- 4 linhas de codigo total (excluindo imports)

---

### 11. :red_circle: Infrastructure Status

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/v1/cache/status`, `/api/v1/health/detailed` |
| Arquivo | `blueprints/infrastructure_blueprint.py` |
| Status | **Respostas estaticas** |

**O que faz (deveria):** Retornar status real de cache e saude detalhada da infraestrutura.

**Problemas:**
- Cache status retorna `{'status': 'active'}` sem verificar estado real
- Health detalhado retorna dados sobre Docker/build hardcoded

---

### 12. :white_check_mark: Health Checks

| Campo | Valor |
|-------|-------|
| Endpoints | `/health`, `/api/health`, `/api/v1/health`, `/_ah/health` |
| Arquivo | `main.py` |
| Status | **Funcional** |

**O que faz:** Verifica saude do sistema em diferentes niveis de detalhe.

**Detalhes:**
- 3 niveis de health check implementados
- Liveness e readiness probes para Kubernetes
- Health check do RAG com modo detalhado opcional
- Integracao com Cloud Run e Docker

---

### 13. :white_check_mark: Base de Conhecimento

| Campo | Valor |
|-------|-------|
| Diretorio | `data/knowledge-base/`, `data/structured/` |
| Status | **Funcional - dados reais** |

**O que faz:** Fornece dados medicos reais sobre hanseniase e PQT-U para o sistema RAG.

**Detalhes:**
- 3 arquivos no knowledge-base: `hanseniase.md`, `hanseniase.pdf`, `roteiro_hanseniase_basico.md`
- 9 JSONs estruturados com protocolos reais de dosagem, taxonomia clinica, workflows
- `dosing_protocols.json` contem dados medicos detalhados do PCDT Hanseniase 2022
- Conteudo autentico baseado em pesquisa de doutorado

---

## Frontend (Next.js)

### 14. :white_check_mark: Pagina Inicial (`/`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/page.tsx` |
| Status | **Funcional** |

**O que faz:** Landing page com apresentacao das personas, FAQ, informacoes da pesquisa, canais de suporte.

**Detalhes:**
- Selecao de persona redireciona para /chat
- FAQ com accordion funcional
- Secoes: Hero, Assistentes Virtuais, Sumario Executivo, Pesquisa, FAQ, Canais de Suporte

---

### 15. :warning: Chat (`/chat`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/chat/page.tsx` |
| Status | **Funcional (depende do backend)** |

**O que faz:** Interface de chat interativo com personas de IA, troca de persona, historico, favoritos, feedback, acessibilidade.

**Detalhes positivos:**
- ~30 hooks integrados (persona switch, conversation history, favorites, regenerate tracking)
- LGPD compliance, accessibility provider
- Routing inteligente, sentiment analysis

**Problemas:**
- `TODO: Implementar processamento de arquivos` (linha 288) - upload de imagens/arquivos nao funciona
- Qualidade da resposta depende inteiramente do backend RAG estar operacional

---

### 16. :warning: Dashboard Educacional (`/dashboard`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/dashboard/page.tsx` |
| Status | **Funcional (frontend-only)** |

**O que faz:** Visao geral do progresso educacional com gamificacao, achievements, leaderboard.

**Problemas:**
- `userId: "user-session-id"` hardcoded no ProgressDashboard (linha 52)
- Dados de progresso vem do localStorage, nao do backend
- Sem sincronizacao entre dispositivos

---

### 17. :red_circle: Admin Dashboard (`/admin`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/admin/page.tsx` |
| Status | **Dados mockados** |

**O que faz (deveria):** Painel administrativo com estatisticas reais do sistema.

**Problemas:**
- Lista de admin emails hardcoded no frontend (linhas 10-15) - **risco de seguranca**
- `loadAdminStats()` (linha 39): _"Simular carregamento de estatisticas"_ - dados fabricados: `totalUsers: 3247`, `activeToday: 156`, `totalConversations: 15892`
- `/admin/analytics` (linha 109): `setIsAdmin(true); // TODO: Integrar com sistema real de auth`

---

### 18. :white_check_mark: Login (`/login`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/login/page.tsx` |
| Status | **Funcional** |

**O que faz:** Autenticacao de usuarios com email/senha.

**Detalhes:**
- Integra com `useSafeAuth` hook
- Chama `login({ email, password })` no backend real
- Redirect para dashboard apos sucesso
- UI completa com show/hide password

---

### 19. :x: Cadastro (`/cadastro`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/cadastro/page.tsx` |
| Status | **NAO FUNCIONAL** |

**O que faz (deveria):** Registrar novos usuarios com email ou Google.

**Problemas:**
- Linha 141: `// TODO: Implementar registro com backend API`
- `handleSubmit` faz apenas `console.log('Registro:', formData)` + `setTimeout(2000)` - simulacao pura
- Google register (linha 161): `// TODO: Implementar registro com Google` - console.log + setTimeout
- UI completa (formulario multi-step) mas ZERO integracao com backend
- **Nenhum usuario pode se registrar na plataforma**

---

### 20. :x: Recuperacao de Senha (`/esqueci-senha`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/esqueci-senha/page.tsx` |
| Status | **NAO FUNCIONAL** |

**O que faz (deveria):** Enviar email de recuperacao de senha.

**Problemas:**
- Linha 26: _"Simular chamada da API para recuperacao de senha"_
- Faz `setTimeout(2000)` e mostra tela de sucesso
- Nenhum email e enviado, nenhuma API e chamada
- **Usuario que esquecer a senha nao tem como recuperar**

---

### 21. :white_check_mark: Perfil de Usuario (`/profile`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/profile/page.tsx` |
| Status | **Funcional (localStorage)** |

**O que faz:** Exibir e editar perfil do usuario autenticado.

---

### 22. :white_check_mark: Glossario Medico (`/glossario`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/glossario/page.tsx` |
| Status | **Funcional** |

**O que faz:** Dicionario interativo de termos medicos sobre hanseniase com tooltips.

**Detalhes:**
- 11 termos medicos reais com tooltips interativos
- Categorizado: Siglas, Farmacologia, Patologia, Procedimentos
- Componente `MedicalTermTooltip` com definicoes, pronuncia, termos relacionados

---

### 23. :warning: Simulador Clinico (`/simulador`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/simulador/page.tsx` |
| Status | **Parcialmente funcional - dados mockados** |

**O que faz:** Simulacao interativa de casos clinicos para treinamento farmaceutico.

**Problemas:**
- Linha 26: `const mockCompletedCases = ['caso_001_pediatrico_basico']` - progresso hardcoded
- Linha 49: _"Simular delay de API"_ - progresso carregado via setTimeout
- Linhas 143-144: _"Mock: casos completados pelo usuario"_
- Os casos clinicos em si (`CLINICAL_CASES`) contem dados reais
- XP e achievements rastreados apenas no frontend (localStorage)

---

### 24. :white_check_mark: Gamificacao (`/gamification-demo`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/gamification-demo/page.tsx` |
| Status | **Funcional (frontend-only)** |

**O que faz:** Sistema de badges, quiz educacional, progresso e leaderboard.

**Detalhes:**
- Quiz real com perguntas medicas (`getQuizByUserLevel`)
- Leaderboard com subscricao real-time via Supabase
- Achievements via `useGamification` hook
- Dados persistidos em localStorage

---

### 25. :white_check_mark: Vida com Hanseniase (`/vida-com-hanseniase`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/vida-com-hanseniase/page.tsx` |
| Status | **Funcional** |

**O que faz:** Conteudo educacional sobre qualidade de vida, direitos e apoio para pacientes.

**Detalhes:**
- Schema.org MedicalWebPage completo
- ContentSegmentation com seletor de audiencia (paciente vs profissional)
- SEO estruturado com JSON-LD

---

### 26. :white_check_mark: Modulos Educacionais (`/modules`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/modules/page.tsx` |
| Status | **Funcional** |

**O que faz:** Hub de conteudo educacional organizado em modulos progressivos.

---

### 27. :warning: Certificacao (`/certificacao`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/certificacao/page.tsx` |
| Status | **Parcialmente funcional** |

**O que faz:** Gerar certificados de conclusao do programa educacional.

**Problemas:**
- Tenta buscar progresso do backend (`/api/v1/gamification/certification-progress`)
- Endpoint backend provavelmente nao existe - usa dados vazios como fallback
- CertificateGenerator componente existe mas depende de dados que nao chegam

---

### 28. :warning: Notificacoes (`/notifications`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/notifications/page.tsx` |
| Status | **UI implementada, backend stub** |

**O que faz:** Configuracoes de notificacoes do usuario.

**Problemas:**
- Backend retorna `count: 0` sempre
- Configuracoes salvas em localStorage, sem efeito real

---

### 29. :white_check_mark: Busca (`/search`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/search/page.tsx` |
| Status | **Funcional** |

**O que faz:** Busca global por dosagens, contraindicacoes, efeitos e interacoes medicamentosas.

---

### 30. :white_check_mark: Progresso (`/progress`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/progress/page.tsx` |
| Status | **Funcional (localStorage)** |

**O que faz:** Progresso detalhado, achievements, learning path e compartilhamento.

---

### 31. :white_check_mark: Paginas Institucionais

| Pagina | Rota | Status |
|--------|------|--------|
| Sobre a Pesquisa | `/sobre` | :white_check_mark: Funcional |
| Equipe | `/equipe` | :white_check_mark: Funcional |
| Termos de Uso | `/termos` | :white_check_mark: Funcional |
| Privacidade/LGPD | `/privacidade` | :white_check_mark: Funcional |
| Acessibilidade | `/acessibilidade` | :white_check_mark: Funcional |
| Etica | `/etica` | :white_check_mark: Funcional |
| Conformidade | `/conformidade` | :white_check_mark: Funcional |

**O que faz:** Informacoes sobre pesquisa, equipe, termos de uso, LGPD, acessibilidade, etica e conformidade.

---

### 32. :white_check_mark: Timeline e Cronograma

| Pagina | Rota | Status |
|--------|------|--------|
| Timeline | `/timeline` | :white_check_mark: Funcional |
| Cronograma | `/cronograma` | :white_check_mark: Funcional |

---

### 33. :white_check_mark: Sitemap (`/sitemap`)

| Campo | Valor |
|-------|-------|
| Arquivo | `app/sitemap/page.tsx` |
| Status | **Funcional** |

---

### 34. :warning: PWA / Service Worker

| Campo | Valor |
|-------|-------|
| Status | **Parcialmente implementado** |

**Detalhes:**
- Hook `useServiceWorker` existe
- Pagina `/offline` existe
- `useOfflineDetection` hook implementado
- Funcionalidade offline real nao foi validada em producao

---

### 35. :white_check_mark: Analytics Frontend

| Campo | Valor |
|-------|-------|
| Diretorio | `services/` (6+ arquivos de analytics) |
| Status | **Estrutura completa** |

**Detalhes:**
- Google Analytics via `GoogleAnalytics.tsx`
- `unifiedAnalytics.ts`, `medicalAnalyticsClient.ts`, `UserTrackingService.ts`
- Dados reais dependem do backend analytics estar operacional

---

## Problemas Criticos (Prioridade Alta)

### 1. Cadastro nao funciona
- **Rota:** `/cadastro`
- **Impacto:** Nenhum usuario novo pode se registrar
- **Solucao:** Integrar `handleSubmit` e `handleGoogleRegister` com `authentication_blueprint.py`

### 2. Recuperacao de senha e fake
- **Rota:** `/esqueci-senha`
- **Impacto:** Usuarios que esquecem a senha ficam bloqueados
- **Solucao:** Criar endpoint backend de password reset com envio real de email

### 3. User Management Blueprint retorna mock token
- **Arquivo:** `blueprints/user_management_blueprint.py`
- **Impacto:** Risco de seguranca - qualquer request retorna token "valido"
- **Solucao:** Remover blueprint ou integrar com `jwt_auth_manager` real

### 4. Admin Dashboard com dados fabricados
- **Rota:** `/admin`
- **Impacto:** Administradores veem numeros falsos
- **Solucao:** Criar endpoints reais de estatisticas no backend

### 5. Validacao Medica hardcoded
- **Arquivo:** `medical_core_blueprint.py:194`
- **Impacto:** Falsa impressao de validacao clinica
- **Solucao:** Implementar scoring real ou remover endpoint

### 6. Feedback armazenado em cache volatil
- **Arquivo:** `feedback_blueprint.py`
- **Impacto:** Todos os feedbacks sao perdidos ao reiniciar servidor
- **Solucao:** Migrar armazenamento para Supabase PostgreSQL

### 7. Monitoring com metricas estaticas
- **Arquivos:** `engagement_multimodal_blueprint.py`, `monitoring_blueprint.py`
- **Impacto:** Nenhuma metrica real esta sendo coletada
- **Solucao:** Implementar coleta real de metricas com persistence layer

---

## Proximos Passos Sugeridos

**Fase 1 - Criticos (seguranca e funcionalidade basica):**
1. Integrar cadastro com backend auth
2. Implementar password reset real
3. Remover ou corrigir `user_management_blueprint`
4. Remover ou implementar validacao medica real

**Fase 2 - Dados reais (eliminar mocks):**
5. Migrar feedback para banco de dados persistente
6. Implementar admin stats reais
7. Conectar monitoring com metricas reais
8. Implementar notifications backend

**Fase 3 - Robustez:**
9. Alertas quando RAG esta offline
10. Sincronizar gamificacao/progresso via backend
11. Validar PWA em producao
12. Implementar upload de arquivos no chat
