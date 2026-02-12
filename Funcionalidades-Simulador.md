# Simulador Clinico

Simulacao interativa de casos clinicos para treinamento farmaceutico em dispensacao de PQT-U para hanseniase.

## Visao Geral

O simulador apresenta casos clinicos realistas onde o farmaceutico pratica:
- Identificacao do esquema terapeutico
- Calculo de doses por peso/idade
- Orientacao ao paciente
- Monitoramento de efeitos adversos
- Decisoes de farmacovigilancia

## Interface

```
+-----------------------------------------------+
|  SIMULADOR CLINICO                             |
+-----------------------------------------------+
|  Caso: Pediatrico Basico                       |
|  Classificacao: [PB] [MB]                      |
|  Peso: 25 kg | Idade: 8 anos                  |
+-----------------------------------------------+
|  ETAPA 3/5: Calcular Dose                      |
|                                                 |
|  Rifampicina mensal supervisionada:            |
|  [____] mg                                      |
|                                                 |
|  [Verificar] [Pular] [Ajuda]                   |
+-----------------------------------------------+
|  Progresso: ████████░░ 60%                     |
|  Score: 85/100 | XP: +10                       |
+-----------------------------------------------+
```

## Casos Clinicos

| ID | Titulo | Categoria | Dificuldade |
|----|--------|-----------|-------------|
| caso_001 | Pediatrico Basico | pediatrico | basico |
| caso_002 | Adulto Multibacilar | adulto | intermediario |
| caso_003 | Adulto Paucibacilar | adulto | basico |
| caso_004 | Gestante com Hanseniase | gravidez | avancado |
| caso_005 | Reacao Hanseniase Tipo 2 | reacao | avancado |

Cada caso contem:
- Descricao do paciente (anamnese)
- Dados clinicos (peso, idade, classificacao)
- Etapas progressivas de decisao
- Feedback imediato por etapa
- Score final e XP ganhos

## Session History (Novo - 2026-02-12)

### Persistencia em localStorage

O historico de sessoes do simulador agora e persistido automaticamente.

| Propriedade | Valor |
|-------------|-------|
| Storage | `localStorage` |
| Key | `simulador_session_history` |
| Limite | 50 sessoes mais recentes |
| Formato | `CaseSession[]` serializado como JSON |
| Hydration | Campos `Date` reconvertidos ao carregar |

### Implementacao

```typescript
const SESSION_HISTORY_KEY = 'simulador_session_history';
const MAX_STORED_SESSIONS = 50;

// Salvar ao alterar
useEffect(() => {
  if (sessionHistory.length === 0) return;
  try {
    const toStore = sessionHistory.slice(-MAX_STORED_SESSIONS);
    localStorage.setItem(SESSION_HISTORY_KEY, JSON.stringify(toStore));
  } catch { /* localStorage full or unavailable */ }
}, [sessionHistory]);

// Carregar ao montar
useEffect(() => {
  try {
    const stored = localStorage.getItem(SESSION_HISTORY_KEY);
    if (stored) {
      const parsed = JSON.parse(stored);
      // Hydrate Date fields
      const hydrated = parsed.map((s: CaseSession) => ({
        ...s,
        startTime: new Date(s.startTime),
        endTime: s.endTime ? new Date(s.endTime) : undefined
      }));
      setSessionHistory(hydrated);
    }
  } catch { /* corrupted data, start fresh */ }
}, []);
```

### Dados Armazenados (CaseSession)

```typescript
interface CaseSession {
  caseId: string;
  caseTitle: string;
  startTime: Date;
  endTime?: Date;
  score: number;
  maxScore: number;
  xpEarned: number;
  stepsCompleted: number;
  totalSteps: number;
  completed: boolean;
}
```

### Beneficios

- Progresso nao perdido ao navegar entre paginas
- Historico de tentativas anteriores visivel
- Dados disponíveis para pagina de progresso
- Funciona offline (localStorage)

## Gamificacao Integrada

### XP por Acao

| Acao | XP |
|------|----|
| Iniciar caso | 10 |
| Completar etapa corretamente | 10 |
| Completar caso | 50-100 (por score) |
| Score perfeito (100%) | +50 bonus |

### Achievements Relacionados

| Achievement | Criterio |
|-------------|----------|
| Primeiro Passo | Completar 1 caso |
| Perfeccionista | 100% em 1 caso |
| Dedicado | 7 dias consecutivos |
| Expert | Completar todos os 5 casos |

## Calculo de Doses

### Esquemas PQT-U

**Adulto (>= 15 anos)**

| Medicamento | Dose Mensal (supervisionada) | Dose Diaria |
|-------------|------------------------------|-------------|
| Rifampicina | 600mg | - |
| Dapsona | 100mg | 100mg |
| Clofazimina | 300mg | 50mg |

**Pediatrico (< 15 anos)**

Doses ajustadas por peso:
- Rifampicina: 10-20 mg/kg (max 600mg)
- Dapsona: 1-2 mg/kg (max 100mg)
- Clofazimina: 1 mg/kg (max 300mg mensal)

## Fluxo do Simulador

```
1. Selecao de caso (lista com status de progresso)
       │
2. Apresentacao do paciente (anamnese)
       │
3. Etapa 1: Classificacao (PB/MB)
       │
4. Etapa 2: Selecao de esquema terapeutico
       │
5. Etapa 3: Calculo de doses
       │
6. Etapa 4: Orientacao ao paciente
       │
7. Etapa 5: Monitoramento (efeitos adversos)
       │
8. Resultado final (score, feedback, XP)
       │
9. Session salva em localStorage + gamification API
```

## Acessibilidade

- Navegacao por teclado em todas as etapas
- Labels ARIA em formularios de input
- Feedback visual e textual por etapa
- Contraste adequado (WCAG 2.1 AA)
- Screen reader: anuncio de progresso e resultado
