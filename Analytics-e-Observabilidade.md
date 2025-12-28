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
| `/admin/analytics` | Dashboard basico |
| `/admin/analytics/master` | Master dashboard |

### Metricas Exibidas

- Sessoes e usuarios
- Eventos por categoria
- Metricas de persona
- Progresso educacional
- Core Web Vitals
- Feedback ratings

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
