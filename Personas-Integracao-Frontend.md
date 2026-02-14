# Integracao Frontend - Personas

## PersonaContext

### Arquitetura

```
contexts/PersonaContext/
├── PersonaContext.tsx      # Provider + hooks exportados
├── usePersonaResolution.ts # Pipeline de resolucao
├── usePersonaActions.ts    # setPersona, clearPersona, refreshPersonas
├── analytics.ts            # Tracking de eventos de persona
├── utils.ts                # Funcoes utilitarias
├── types.ts                # Tipos TypeScript
└── index.ts                # Exports limpos
```

### PersonaContextValue

```typescript
interface PersonaContextValue {
  currentPersona: ValidPersonaId | null;     // 'dr_gasnelio' | 'ga'
  availablePersonas: Record<string, PersonaConfig>;
  history: PersonaHistoryEntry[];
  isLoading: boolean;
  error: string | null;

  setPersona: (id: ValidPersonaId, source?: PersonaSource) => Promise<void>;
  clearPersona: () => void;
  getPersonaConfig: (id: ValidPersonaId) => PersonaConfig | null;
  isPersonaAvailable: (id: ValidPersonaId) => boolean;
  getRecommendedPersona: () => ValidPersonaId | null;
  refreshPersonas: () => Promise<void>;
}
```

### Pipeline de Resolucao

Prioridade (maior para menor):

| # | Fonte | Descricao |
|---|-------|-----------|
| 1 | URL | `?persona=ga` via `useSafePersonaFromURL` |
| 2 | Explicita | `setPersona()` chamado pelo usuario |
| 3 | Perfil | `profile.selectedPersona` do usuario |
| 4 | Recomendacao | Baseado no tipo de perfil |
| 5 | Historico | Persona mais usada |
| 6 | Default | `'ga'` |

### Hooks Exportados

| Hook | Retorno |
|------|---------|
| `usePersonaContext()` | Estado completo + acoes |
| `useCurrentPersona()` | `{ persona, config, isLoading }` |
| `usePersonaActions()` | `{ setPersona, clearPersona, isPersonaAvailable }` |
| `usePersonaAnalytics()` | `{ history, stats }` |

### Persistencia

| Camada | Mecanismo |
|--------|-----------|
| URL | `useSafePersonaFromURL` sincroniza `?persona=` |
| localStorage | `selectedPersona` + `personaLastChanged` |
| Contexto React | Resolucao assincrona com ref guard |
| Estado local (page.tsx) | Fallback para localStorage na inicializacao |

## PersonaSwitch (Chat Header)

Toggle compacto no header do chat para alternar entre personas.

### Interface

```typescript
// components/chat/modern/PersonaSwitch.tsx

interface PersonaSwitchProps {
  personas: Record<string, Persona>;
  selected: string | null;           // null = sem selecao
  onChange: (personaId: string) => void;
  isMobile?: boolean;
}
```

### Estados Visuais

| Estado | Background | Slider | Labels |
|--------|-----------|--------|--------|
| Sem selecao (`null`) | Cinza neutro | Centralizado com "?" | Ambos esmaecidos |
| Dr. Gasnelio | Azul escuro | Esquerda com avatar | "Dr. Gasnelio" em negrito |
| Ga | Rosa/coral | Direita com avatar | "Ga" em negrito |

### Comportamento

```
Primeiro clique (sem selecao): seleciona 'ga'
Cliques seguintes: alterna entre 'ga' e 'dr_gasnelio'
Transicao: 200ms com feedback visual (spinner + opacity 0.6)
Mobile: labels ocultados, exibe avatar + nome da persona atual
```

## Componentes de Selecao

### PersonaSelectorUnified (Homepage)

Cards de persona na homepage para selecao inicial.

```typescript
// components/personas/PersonaSelectorUnified.tsx
// Exibe cards lado a lado com avatar, nome, descricao e estilo
// Clique direciona para /chat?persona={id}
```

### ChatEmptyState (Tela Inicial do Chat)

Exibido quando `!selectedPersona || messages.length === 0`.

```
┌────────────────────────────────────────┐
│  Sem persona: Cards de ambas personas  │
│  Com persona: Perguntas-exemplo (4x)   │
│  + Botao para trocar persona           │
└────────────────────────────────────────┘
```

## Integracao com Chat (page.tsx)

### Estado Local vs Contexto

O `page.tsx` mantém `selectedPersona` como estado local com sincronizacao ao `PersonaContext`:

```typescript
// Inicializacao: contexto > localStorage > null
const [selectedPersona, setSelectedPersona] = useState<string | null>(() => {
  if (contextPersona) return contextPersona;
  if (typeof window !== 'undefined') {
    return safeLocalStorage()?.getItem('selectedPersona') || null;
  }
  return null;
});

// Sincronizacao unidirecional: contexto -> local
useEffect(() => {
  if (contextPersona && contextPersona !== selectedPersona) {
    setSelectedPersona(contextPersona);
  }
}, [contextPersona]);
```

### handlePersonaChange

Estado local definido ANTES da chamada assincrona ao contexto para resposta imediata da UI:

```typescript
const handlePersonaChange = useCallback(async (personaId: string) => {
  // 1. UI responde imediatamente
  setSelectedPersona(personaId);
  createConversation(personaId);
  clearAnalysis();

  // 2. Envia pergunta pendente se existir
  if (pendingQuestion) {
    await sendMessageWithHistory(pendingQuestion, personaId);
  }

  // 3. Propaga ao contexto (non-blocking)
  try {
    await setPersona(personaId as ValidPersonaId, 'explicit');
  } catch (error) {
    logger.error('Erro ao propagar persona para contexto:', error);
  }
}, [setPersona, createConversation, clearAnalysis, pendingQuestion, sendMessageWithHistory]);
```

## API Integration

### Chat Service

```typescript
// services/api.ts - sendChatMessage()

POST /api/v1/chat
Body: {
  message: string,      // tambem aceita 'question'
  persona: string,      // tambem aceita 'personality_id'
  session_id?: string,
  attachment?: ChatAttachmentPayload
}

Response: {
  response: string,
  confidence: number,
  sources: string[],
  persona: string
}
```

### Persona IDs

| ID | Persona | Modelo |
|----|---------|--------|
| `dr_gasnelio` | Dr. Gasnelio (tecnico) | Meta Llama 3.2-3B |
| `ga` | Ga (empatica) | Kimie K2 Chat |

IDs usam underscore (`dr_gasnelio`), nao hifen.
