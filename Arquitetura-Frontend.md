# Arquitetura Frontend

## Estrutura de Diretorios

```
apps/frontend-nextjs/
├── src/
│   ├── app/                    # App Router (rotas)
│   ├── components/             # Componentes React
│   │   ├── analytics/          # Componentes de analytics
│   │   ├── chat/               # Interface de chat
│   │   ├── educational/        # Modulos educacionais
│   │   ├── navigation/         # Navegacao
│   │   └── personas/           # Seletores de persona
│   ├── hooks/                  # Custom hooks
│   ├── services/               # Integracao API
│   ├── contexts/               # Context providers
│   ├── lib/                    # Bibliotecas utilitarias
│   │   ├── analytics/          # Configuracoes GA4
│   │   └── csp/                # Modulo CSP centralizado
│   ├── types/                  # TypeScript types
│   ├── utils/                  # Funcoes utilitarias
│   └── constants/              # Constantes
├── public/                     # Assets estaticos
└── tests/                      # Testes
```

## Rotas da Aplicacao

### Paginas Principais

| Rota | Descricao |
|------|-----------|
| `/` | Home com seletor de persona |
| `/chat` | Interface de chat com IA |
| `/dashboard` | Painel do usuario |
| `/login` | Autenticacao |
| `/cadastro` | Registro |
| `/profile` | Perfil do usuario |
| `/progress` | Progresso do usuario |

### Conteudo Educacional

| Rota | Descricao |
|------|-----------|
| `/cronograma` | Cronograma de dispensacao |
| `/glossario` | Glossario medico |
| `/sobre` | Sobre a plataforma (inclui metodologia, referencias, tese) |
| `/equipe` | Equipe do projeto |
| `/vida-com-hanseniase` | Conteudo educativo |
| `/modules` | Modulos de aprendizado |
| `/simulador` | Simulador de medicamentos |
| `/timeline` | Timeline de tratamento |
| `/downloads` | Downloads de recursos |
| `/resources` | Recursos educacionais |
| `/resources/calculator` | Calculadora de doses |
| `/resources/checklist` | Checklist de dispensacao |

### Redirecionamentos (Issue #13)

| Rota Antiga | Destino |
|-------------|---------|
| `/metodologia` | `/sobre#metodologia` |
| `/metodologia/detalhada` | `/sobre#metodologia` |
| `/referencias` | `/sobre#referencias` |
| `/sobre-a-tese` | `/sobre#tese` |

### Gamificacao

| Rota | Descricao |
|------|-----------|
| `/certificacao` | Certificados |
| `/gamification-demo` | Demo de gamificacao |
| `/progressive-disclosure-demo` | Demo de UX progressivo |

### Compliance

| Rota | Descricao |
|------|-----------|
| `/acessibilidade` | Declaracao de acessibilidade |
| `/privacidade` | Politica de privacidade |
| `/termos` | Termos de uso |
| `/conformidade` | LGPD |
| `/etica` | Framework etico |

### Administrativo

| Rota | Descricao |
|------|-----------|
| `/admin` | Painel admin |
| `/admin/analytics` | Dashboard de analytics |
| `/admin/analytics/master` | Master dashboard |
| `/search` | Busca global |
| `/notifications` | Notificacoes |

## Componentes Principais

### Layout

```
components/
├── layout/
│   ├── Header.tsx
│   ├── Footer.tsx
│   ├── Navigation.tsx
│   └── Sidebar.tsx
```

### Chat

```
components/
├── chat/
│   ├── modern/
│   │   ├── ModernChatContainer.tsx   # Container principal (memo)
│   │   ├── ModernChatHeader.tsx      # Header com PersonaSwitch
│   │   ├── ChatEmptyState.tsx        # Tela inicial com cards/perguntas
│   │   ├── ChatMessagesArea.tsx      # Area de mensagens com scroll
│   │   ├── ChatErrorMessage.tsx      # Erros classificados (#330)
│   │   ├── PersonaSwitch.tsx         # Toggle dr_gasnelio/ga
│   │   ├── SmartIndicators.tsx       # Sentimento/RAG/fallback
│   │   └── ExportChatModal.tsx       # Exportacao de conversa
│   └── accessibility/
│       ├── AccessibleChatInput.tsx   # Input WCAG 2.1 AA
│       └── ChatAccessibilityProvider.tsx
```

### Personas

```
components/
├── personas/
│   ├── PersonaSelectorUnified.tsx    # Cards na homepage
│   └── PersonaCard.tsx               # Card individual

contexts/
├── PersonaContext/
│   ├── PersonaContext.tsx             # Provider + hooks exportados
│   ├── usePersonaResolution.ts       # Pipeline de resolucao (6 fontes)
│   ├── usePersonaActions.ts          # setPersona, clearPersona
│   ├── analytics.ts                  # Tracking de eventos
│   ├── utils.ts                      # localStorage, historico
│   └── types.ts                      # ValidPersonaId, PersonaSource
```

### Educacional

```
components/
├── educational/
│   ├── LearningModule.tsx
│   ├── ProgressTracker.tsx
│   └── QuizComponent.tsx
```

### Analytics

```
components/
├── analytics/
│   ├── AnalyticsProvider.tsx
│   ├── ClientAnalytics.tsx
│   ├── CognitiveLoadAuditor.tsx
│   ├── EnhancedCoreWebVitals.tsx
│   ├── GlobalTrackingProvider.tsx
│   ├── GoogleAnalyticsSetup.tsx
│   ├── MasterDashboard.tsx
│   ├── MicrosoftClarity.tsx
│   ├── MobileUXAuditor.tsx
│   ├── UXAnalyticsProvider.tsx
│   └── WebVitalsDashboard.tsx
```

## Gerenciamento de Estado

### Context API

```typescript
// PersonaContext - Resolucao assincrona com pipeline de prioridades
// URL > explicita > perfil > recomendacao > historico > default('ga')
const PersonaContext = createContext<PersonaContextValue | null>(null);
```

### Custom Hooks

| Hook | Uso |
|------|-----|
| `usePersonaContext` | Estado completo de persona + acoes |
| `useCurrentPersona` | Persona atual + config + loading |
| `usePersonaActions` | setPersona, clearPersona, isPersonaAvailable |
| `usePersonaAnalytics` | Historico e estatisticas de persona |
| `useSafePersonaFromURL` | Sincronizacao de persona via URL |
| `usePersonasEnhanced` | Fetch de personas com cache e auto-refresh |
| `useChat` | Mensagens, sentimento, RAG, erros |
| `useConversationHistory` | Historico de conversas (localStorage) |
| `useIntelligentRouting` | Roteamento automatico de persona |
| `useChatNavigation` | Navegacao entre mensagens |
| `useAuth` | Autenticacao |
| `useAnalytics` | Tracking de eventos |
| `useUnifiedAnalytics` | Analytics unificado |
| `useLGPDConsent` | Consentimento LGPD |

## Services

### API

```typescript
// services/api.ts
const API_BASE = process.env.NEXT_PUBLIC_API_URL;

export const chatService = {
  sendMessage: (message: string, persona: string) =>
    fetch(`${API_BASE}/api/v1/chat`, {
      method: 'POST',
      body: JSON.stringify({ message, persona })
    })
};
```

### Analytics

```typescript
// services/unifiedAnalytics.ts
import { UnifiedAnalytics } from '@/services/unifiedAnalytics';

UnifiedAnalytics.trackEvent({
  name: 'user_action',
  category: 'navigation',
  properties: { page: '/chat' }
});
```

## Utils

### Continuous Improvement System

```typescript
// utils/continuousImprovementSystem.ts
import ContinuousImprovementSystem from '@/utils/continuousImprovementSystem';

const cis = new ContinuousImprovementSystem();
cis.collectFeedback(feedbackData);
const summary = cis.getFeedbackSummary();
```

## Middleware e Seguranca

O `middleware.ts` (Edge Runtime) roda em todas as rotas de pagina e e responsavel por:

- Aplicar o CSP centralizado via `src/lib/csp/cspConfig.ts` (ver [[Arquitetura CSP]])
- Normalizar parametros de persona nas URLs (`/chat?persona=...`)
- Redirecionar selecoes de persona da home para `/chat`
- Definir headers de seguranca por ambiente (dev/staging/producao)
- Headers `Reporting-Endpoints` para reporte de violacoes CSP

Assets estaticos (`_next/static/`, `_next/image/`) nao passam pelo middleware. Headers de seguranca nao-CSP para esses assets sao definidos em `next.config.js`.

## Links

- [[Arquitetura CSP]]
- [[Analytics e Observabilidade]]
- [[Arquitetura Backend]]
- [[Arquitetura Cloud]]
