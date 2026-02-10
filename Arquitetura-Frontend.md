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
│   ├── ChatInterface.tsx
│   ├── MessageList.tsx
│   ├── MessageInput.tsx
│   ├── PersonaAvatar.tsx
│   └── RoutingIndicator.tsx
```

### Personas

```
components/
├── personas/
│   ├── PersonaSelectorUnified.tsx
│   ├── PersonaCard.tsx
│   └── PersonaContext.tsx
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
// PersonaContext - Estado global da persona selecionada
const PersonaContext = createContext<PersonaContextType>({
  selectedPersona: null,
  setPersona: () => {},
  isLoading: false
});
```

### Custom Hooks

| Hook | Uso |
|------|-----|
| `usePersonaState` | Estado da persona |
| `usePersonaFromURL` | Persistencia na URL |
| `useChat` | Logica do chat |
| `useAuth` | Autenticacao |
| `useAnalytics` | Tracking de eventos |
| `useUnifiedAnalytics` | Analytics unificado |
| `useGoogleAnalyticsTracking` | GA4 tracking |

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
