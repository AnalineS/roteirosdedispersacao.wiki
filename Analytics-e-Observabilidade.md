# Analytics e Observabilidade

## Visao Geral

A plataforma utiliza uma arquitetura hibrida de analytics combinando ferramentas externas e sistema interno.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         ANALYTICS STACK                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                     FRONTEND (Next.js)                            │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐   │   │
│  │  │   GA4       │  │  Clarity    │  │  Unified Analytics      │   │   │
│  │  │  (gtag)     │  │  (heatmaps) │  │     Service             │   │   │
│  │  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘   │   │
│  │         │                │                      │                 │   │
│  │         └────────────────┼──────────────────────┘                 │   │
│  │                          │                                        │   │
│  │              ┌───────────▼───────────┐                            │   │
│  │              │  Continuous Improvement│                           │   │
│  │              │  System (28 metodos)   │                           │   │
│  │              └───────────────────────┘                            │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                          │                                               │
│         ┌────────────────┼────────────────┐                             │
│         ▼                ▼                ▼                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                     │
│  │  Google     │  │  Microsoft  │  │   Backend   │                     │
│  │  Analytics  │  │   Clarity   │  │   API       │                     │
│  └─────────────┘  └─────────────┘  └─────────────┘                     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

## Componentes

### Google Analytics 4

| Arquivo | Descricao |
|---------|-----------|
| `components/GoogleAnalytics.tsx` | Script de inicializacao |
| `components/analytics/GoogleAnalyticsSetup.tsx` | Configuracao avancada |
| `lib/analytics/googleAnalyticsConfig.ts` | Configuracoes GA4 |
| `lib/analytics/useGoogleAnalyticsTracking.ts` | Hook de tracking |
| `services/analytics.ts` | API de eventos |

#### Eventos Rastreados

| Categoria | Eventos |
|-----------|---------|
| Persona | `persona_selected`, `persona_switched` |
| Chat | `chat_message_sent`, `question_resolution` |
| Educacional | `module_start`, `module_complete`, `quiz_attempt` |
| Feedback | `feedback_submitted`, `rating_given` |
| Navegacao | `page_view`, `search_query` |

#### Configuracao

```typescript
// .env.local
NEXT_PUBLIC_GA_MEASUREMENT_ID=G-XXXXXXXXXX
NEXT_PUBLIC_ANALYTICS_ENABLED=true
```

#### Validacao de Measurement ID

O GA4 so e ativado quando o measurement ID e valido:

```typescript
// lib/analytics/googleAnalyticsConfig.ts
export const isGAEnabled = (): boolean => {
  const config = getGAConfig();
  return (
    process.env.NODE_ENV === 'production' &&
    !!config.measurementId &&
    config.measurementId !== 'G-XXXXXXXXXX' &&
    config.measurementId.startsWith('G-')
  );
};
```

Sem measurement ID configurado, todas as chamadas GA sao silenciosamente ignoradas.

### Microsoft Clarity

| Arquivo | Descricao |
|---------|-----------|
| `components/analytics/MicrosoftClarity.tsx` | Componente de integracao |

#### Recursos

- Heatmaps de cliques
- Gravacao de sessoes
- Insights de UX
- Replay de erros

#### Configuracao

```typescript
// .env.local
NEXT_PUBLIC_CLARITY_PROJECT_ID=urv7ggg2od
```

#### Compliance LGPD

- Tags customizadas: `project_type: educational`, `lgpd_compliant: true`
- Sem coleta de dados sensiveis
- Mascaramento automatico de campos

### Unified Analytics Service

| Arquivo | Descricao |
|---------|-----------|
| `services/unifiedAnalytics.ts` | Servico unificado |

Ponte entre GA4, Clarity e sistema interno.

```typescript
// Uso
import { UnifiedAnalytics } from '@/services/unifiedAnalytics';

UnifiedAnalytics.trackFeedback({
  type: 'detailed',
  rating: 5,
  personaId: 'dr_gasnelio',
  componentType: 'chat'
});
```

#### Metodos Publicos

| Metodo | Descricao |
|--------|-----------|
| `init()` | Inicializa todos os sistemas |
| `setUser()` | Define usuario em todos os sistemas |
| `trackEvent()` | Evento unificado |
| `trackFeedback()` | Feedback com contexto |
| `trackPersona()` | Interacoes de persona |
| `trackEducation()` | Progresso educacional |
| `trackUX()` | Eventos de UX |
| `trackError()` | Erros categorizados |

## Continuous Improvement System (CIS)

Sistema interno de analytics com 28 metodos implementados.

| Arquivo | Descricao |
|---------|-----------|
| `utils/continuousImprovementSystem.ts` | Sistema principal |

### Arquitetura

```
┌─────────────────────────────────────────────────────────────┐
│              CONTINUOUS IMPROVEMENT SYSTEM                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │  Coleta de  │  │  Analise    │  │Recomendacoes│          │
│  │  Feedback   │  │  de Dados   │  │             │          │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘          │
│         │                │                │                  │
│         └────────────────┼────────────────┘                  │
│                          │                                   │
│              ┌───────────▼───────────┐                       │
│              │     A/B Testing       │                       │
│              │    Framework          │                       │
│              └───────────────────────┘                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Metodos por Categoria

#### Analise Quantitativa (5 metodos)

| Metodo | Descricao |
|--------|-----------|
| `getRelevantFeedback()` | Filtra por timeframe |
| `calculateAverageRatings()` | Medias por categoria |
| `analyzeTrends()` | Tendencias temporais |
| `analyzeSegments()` | Segmentacao device/userType |
| `calculateCompletionRate()` | Taxa de conclusao |

#### Analise Qualitativa (5 metodos)

| Metodo | Descricao |
|--------|-----------|
| `extractCommonThemes()` | Temas de feedback |
| `analyzeSentiment()` | Analise de sentimento |
| `identifyPriorityIssues()` | Issues por severidade |
| `analyzeUserJourneys()` | Jornadas de usuario |
| `calculateImpactMetrics()` | Metricas de impacto |

#### Recomendacoes (5 metodos)

| Metodo | Descricao |
|--------|-----------|
| `identifyCommonIssues()` | Agrupa issues |
| `identifyImprovementOpportunities()` | Oportunidades |
| `prioritizeRecommendations()` | Ordena por impacto |
| `createIssueRecommendations()` | Recomendacoes de issues |
| `createOpportunityRecommendations()` | Recomendacoes de melhorias |

#### Alertas (3 metodos)

| Metodo | Descricao |
|--------|-----------|
| `triggerCriticalIssueAlert()` | Alerta GA4 |
| `flagNegativeFeedback()` | Marca feedback negativo |
| `triggerIncrementalAnalysis()` | Analise throttled |

#### A/B Testing (6 metodos)

| Metodo | Descricao |
|--------|-----------|
| `validateABTestConfig()` | Valida configuracao |
| `getABTestFeedback()` | Feedback do teste |
| `performStatisticalAnalysis()` | Teste Z, p-value |
| `analyzeVariantPerformance()` | Metricas por variante |
| `determineWinner()` | Determina vencedor |
| `generateABTestInsights()` | Gera insights |

#### Implementacao (4 metodos)

| Metodo | Descricao |
|--------|-----------|
| `createImplementationPlan()` | Plano faseado |
| `setupImpactMonitoring()` | Configura GA4 |
| `getBaselineMetrics()` | Metricas historicas |
| `getCurrentMetrics()` | Metricas atuais |

### Exemplo de Uso

```typescript
import ContinuousImprovementSystem from '@/utils/continuousImprovementSystem';

const cis = new ContinuousImprovementSystem();

// Coletar feedback
cis.collectFeedback({
  id: 'fb_123',
  timestamp: new Date(),
  sessionId: 'session_456',
  context: {
    componentType: 'clinical_case',
    componentId: 'case_001',
    userType: 'professional',
    device: 'desktop',
    persona: 'dr_gasnelio'
  },
  feedback: {
    usabilityRating: { easeOfUse: 5, ... },
    contentQuality: { accuracy: 5, ... },
    learningEffectiveness: { engagementLevel: 4, ... },
    technicalIssues: [],
    suggestions: [],
    openFeedback: 'Excelente conteudo'
  },
  behavioralData: {
    timeSpent: 300,
    interactionCount: 15,
    completionRate: 0.9,
    retryCount: 0,
    helpRequestCount: 1,
    errorCount: 0
  }
});

// Obter resumo
const summary = cis.getFeedbackSummary();
// { totalFeedbacks: 1, averageRating: 4.5, criticalIssues: 0 }

// Obter recomendacoes
const recommendations = cis.getTopRecommendations(5);
```

## UX Analytics

### Componentes

| Componente | Arquivo | Descricao |
|------------|---------|-----------|
| UX Analytics Provider | `components/analytics/UXAnalyticsProvider.tsx` | Provider global |
| Cognitive Load Auditor | `components/analytics/CognitiveLoadAuditor.tsx` | Mede carga cognitiva |
| Mobile UX Auditor | `components/analytics/MobileUXAuditor.tsx` | Audita UX mobile |
| Core Web Vitals | `components/analytics/EnhancedCoreWebVitals.tsx` | Metricas de performance |

### Metricas Rastreadas

| Metrica | Descricao |
|---------|-----------|
| Cognitive Load Score | Carga cognitiva da pagina |
| Mobile Usability Score | Usabilidade em mobile |
| LCP | Largest Contentful Paint |
| FID | First Input Delay |
| CLS | Cumulative Layout Shift |
| TTFB | Time to First Byte |

## Dashboards

### Admin Analytics

| Rota | Descricao |
|------|-----------|
| `/admin` | Dashboard principal com atividade recente real |
| `/admin/analytics` | Dashboard com metricas e usuarios em tempo real |
| `/admin/analytics/master` | Master dashboard |

### Metricas Exibidas

- Sessoes e usuarios
- Eventos por categoria
- Metricas de persona
- Progresso educacional
- Core Web Vitals
- Feedback ratings
- Atividade recente (dados reais do backend)
- Usuarios em tempo real (sessions ativas)

### Endpoints Admin (Novo - 2026-02-12)

#### GET /api/v1/analytics/admin/recent-activity

Retorna atividade recente dos usuarios. Dados reais da tabela `analytics_events`.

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

Requer JWT + email em ADMIN_EMAILS. Usado pelo admin dashboard (`/admin`).

#### GET /api/v1/analytics/admin/realtime-users

Retorna contagem de usuarios ativos em tempo real (sessions com atividade nos ultimos 5 minutos).

```json
{
  "active_users": 12,
  "window_minutes": 5
}
```

Requer JWT + email em ADMIN_EMAILS. Usado pelo admin analytics (`/admin/analytics`).

## Configuracao de Ambiente

```bash
# .env.local

# Google Analytics 4
NEXT_PUBLIC_GA_MEASUREMENT_ID=G-XXXXXXXXXX
NEXT_PUBLIC_ANALYTICS_ENABLED=true

# Microsoft Clarity
NEXT_PUBLIC_CLARITY_PROJECT_ID=urv7ggg2od

# Feature Flags
NEXT_PUBLIC_PERFORMANCE_MONITORING=true
NEXT_PUBLIC_DEBUG_MODE=false
```

## Client Error Reporting

O `ErrorBoundary` do frontend envia erros capturados em producao para o backend:

```
POST /api/v1/monitoring/client-error
```

Payload: `{ error, componentStack, url, userAgent, timestamp }`.

Erros sao registrados no Cloud Logging para rastreamento e analise de issues em producao.

## Compliance

### LGPD

- Consentimento antes de tracking
- Mascaramento de dados sensiveis
- Direito ao esquecimento
- Exportacao de dados

### Acessibilidade

- Tracking nao interfere com leitores de tela
- Sem impacto em performance
- Graceful degradation

## Links

- [Google Analytics 4 Docs](https://developers.google.com/analytics/devguides/collection/ga4)
- [Microsoft Clarity Docs](https://docs.microsoft.com/en-us/clarity/)
- [Arquitetura Frontend](Arquitetura-Frontend)
- [Seguranca e Compliance](Seguranca-e-Compliance)
