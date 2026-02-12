# Sistema de Certificacao

Sistema de certificacao educacional para o simulador clinico, baseado na tese de doutorado de Nelio Gomes de Moura Junior.

## Visao Geral

```
┌──────────────────────────────────────────────────────────┐
│                 CERTIFICATION PIPELINE                     │
├──────────────────────────────────────────────────────────┤
│                                                            │
│  ┌────────────┐   ┌────────────┐   ┌────────────────┐    │
│  │  Completar │ → │ Verificar  │ → │    Gerar       │    │
│  │   Casos    │   │ Elegibil.  │   │  Certificado   │    │
│  └────────────┘   └────────────┘   └────────────────┘    │
│       │                │                    │              │
│  learning_progress  criterios         CertificateGenerator │
│  (gamification API) (score, casos,    (PDF + QR code)     │
│                      categorias)                           │
└──────────────────────────────────────────────────────────┘
```

## Criterios de Certificacao

| Criterio | Valor | Descricao |
|----------|-------|-----------|
| Score minimo | 80% | Media ponderada de todos os casos |
| Casos obrigatorios | 4 de 5 | Minimo de casos completados |
| Categorias | pediatrico, adulto, gravidez | 3 categorias obrigatorias |
| Prazo | 90 dias | Desde o inicio da primeira atividade |
| Tentativas | Max 3 por caso | Previne tentativa infinita |

## Backend API

### GET /api/v1/gamification/certification-progress

Retorna progresso para certificacao do usuario autenticado. Requer JWT.

**Response type alinhado com frontend `CertificationProgress`:**

```json
{
  "userId": "abc123",
  "userName": "Maria Silva",
  "email": "maria@example.com",
  "startDate": "2026-01-15T00:00:00Z",
  "lastActivity": "2026-02-12T10:30:00Z",
  "casesCompleted": [
    {
      "caseId": "caso_001_pediatrico_basico",
      "caseTitle": "Caso Pediatrico Basico",
      "category": "pediatrico",
      "difficulty": "basico",
      "score": 85,
      "maxScore": 100,
      "percentage": 85,
      "timeSpent": 30,
      "attemptNumber": 1,
      "completionDate": "2026-02-10T08:00:00Z",
      "stepResults": [],
      "competencyScores": []
    }
  ],
  "totalScore": 85,
  "averageScore": 85,
  "totalTimeSpent": 30,
  "certificationStatus": "in_progress",
  "strengthAreas": ["pediatrico"],
  "improvementAreas": ["adulto", "gravidez"],
  "recommendedCases": ["caso_003_adulto", "caso_004_gravidez"]
}
```

### Status de Certificacao

| Status | Descricao |
|--------|-----------|
| `not_started` | Nenhum caso completado |
| `in_progress` | Casos iniciados, criterios nao atendidos |
| `eligible` | Todos os criterios atendidos, certificado pode ser gerado |
| `certified` | Certificado emitido |

### Calculo de Areas

**Strength Areas:** Categorias onde o score medio >= 80%
**Improvement Areas:** Categorias obrigatorias sem caso completado ou com score < 80%
**Recommended Cases:** Casos das categorias de melhoria, priorizados por dificuldade

## Frontend (certificacao/page.tsx)

### Integracao

```typescript
// Busca progresso com auth token
const token = localStorage.getItem('auth_token');
const response = await fetch(
  `${API_BASE}/api/v1/gamification/certification-progress`,
  { headers: { 'Authorization': `Bearer ${token}` } }
);
const data: CertificationProgress = await response.json();
```

### Componentes

| Componente | Funcao |
|------------|--------|
| ProgressOverview | Visao geral do progresso (score, casos, status) |
| CasesList | Lista de casos completados com scores |
| RequirementsChecklist | Checklist visual de criterios |
| CertificateGenerator | Geracao de PDF com QR code |
| StrengthsWeaknesses | Areas fortes e de melhoria |

### Fallback

Se o endpoint falhar (rede, auth, 500), exibe:
- Banner de erro informativo
- Dados do usuario autenticado (nome, email)
- Status `not_started` com zeros
- Mensagem honesta: "Nao foi possivel carregar progresso"

## Tipos TypeScript

### CertificationProgress

```typescript
interface CertificationProgress {
  userId: string;
  userName: string;
  email?: string;
  startDate: Date;
  lastActivity: Date;
  casesCompleted: CompletedCase[];
  totalScore: number;
  averageScore: number;
  totalTimeSpent: number;
  certificationStatus: 'not_started' | 'in_progress' | 'eligible' | 'certified';
  certificationDate?: Date;
  certificateId?: string;
  strengthAreas: string[];
  improvementAreas: string[];
  recommendedCases: string[];
}
```

### CompletedCase

```typescript
interface CompletedCase {
  caseId: string;
  caseTitle: string;
  category: string;
  difficulty: string;
  score: number;
  maxScore: number;
  percentage: number;
  timeSpent: number;
  attemptNumber: number;
  completionDate: Date;
  stepResults: StepResult[];
  competencyScores: CompetencyScore[];
}
```

## Verificacao de Elegibilidade

```typescript
function checkCertificationEligibility(
  progress: CertificationProgress,
  criteria: CertificationCriteria
): { eligible: boolean; missing: string[] } {
  // 1. Verifica numero de casos completados >= requiredCompletions
  // 2. Verifica averageScore >= minimumScore
  // 3. Verifica categorias obrigatorias cobertas
  // 4. Verifica prazo (timeLimit em dias)
  // Retorna lista de requisitos faltantes
}
```

## Certificado

### Dados do Certificado

| Campo | Fonte |
|-------|-------|
| Nome do recipiente | `progress.userName` |
| Data de emissao | `new Date()` |
| Score geral | `progress.averageScore` |
| Casos completados | `progress.casesCompleted.length` |
| Carga horaria | 12 horas (configuravel) |
| Orientador | Nelio Gomes de Moura Junior |
| Instituicao | Programa de Pos-graduacao em Ciencias Farmaceuticas |
| Codigo de verificacao | `generateVerificationCode()` (crypto-secure) |
| QR Code | URL de verificacao + codigo |

### Template

Layout academico com:
- Header: "CERTIFICADO DE CONCLUSAO"
- Corpo: texto parametrizado com dados do aluno
- Competencias listadas
- Score e casos
- Assinatura do orientador
- QR code de verificacao
- Rodape institucional

### Formatos de Exportacao

| Formato | Resolucao |
|---------|-----------|
| PDF | Standard, High, Print |
| PNG | Standard, High |
| JPG | Standard |
