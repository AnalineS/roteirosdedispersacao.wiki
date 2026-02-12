# Sistema de Gamificacao

## Arquitetura

```
┌─────────────────────────────────────────────────────────────┐
│                  GAMIFICATION ENGINE                         │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │   Points    │  │   Badges    │  │   Levels    │          │
│  │   System    │  │   System    │  │   System    │          │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘          │
│         │                │                │                  │
│         └────────────────┼────────────────┘                  │
│                          │                                   │
│              ┌───────────▼───────────┐                       │
│              │  Backend API (Flask)   │                       │
│              │  gamification_blueprint│                       │
│              └───────────┬───────────┘                       │
│                          │                                   │
│              ┌───────────▼───────────┐                       │
│              │  SQLite + localStorage │                       │
│              │  (hybrid storage)      │                       │
│              └───────────────────────┘                       │
└─────────────────────────────────────────────────────────────┘
```

## Backend API (Novo - 2026-02-12)

### Blueprint: `gamification_blueprint.py`

**Arquivo:** `apps/backend/blueprints/gamification_blueprint.py` (1199 linhas)
**Prefix:** `/api/v1`
**Auth:** Todos os endpoints requerem JWT (`@require_auth`)

### Endpoints

#### GET /gamification/progress/:userId

Retorna progresso completo do usuario.

**Response:**

```json
{
  "user_id": "abc123",
  "total_xp": 450,
  "level": 2,
  "level_name": "Aprendiz",
  "completed_cases": ["caso_001", "caso_002"],
  "unlocked_achievements": ["first_step", "curious"],
  "streak_days": 5,
  "total_time_spent": 180,
  "last_activity": "2026-02-12T10:30:00Z"
}
```

#### GET /gamification/achievements/:userId

Retorna achievements desbloqueados e disponiveis.

**Response:**

```json
{
  "unlocked": [
    {
      "id": "first_step",
      "name": "Primeiro Passo",
      "unlocked_at": "2026-02-10T08:00:00Z"
    }
  ],
  "available": [
    {
      "id": "expert",
      "name": "Expert",
      "description": "Completar todos os modulos",
      "progress": 0.57
    }
  ]
}
```

#### GET /gamification/leaderboard

Retorna top usuarios por XP.

**Query params:** `?limit=10` (default 10, max 50)

**Response:**

```json
{
  "leaderboard": [
    {
      "rank": 1,
      "user_id": "user_001",
      "user_name": "Maria",
      "total_xp": 1500,
      "level": 5
    }
  ],
  "total_users": 42
}
```

#### POST /gamification/quiz

Submete resposta de quiz.

**Request:**

```json
{
  "quiz_id": "quiz_001",
  "question_id": "q_003",
  "answer": "B",
  "time_spent": 45
}
```

**Response:**

```json
{
  "correct": true,
  "xp_earned": 10,
  "total_xp": 460,
  "streak_bonus": false
}
```

#### GET /gamification/notifications

Retorna notificacoes de gamificacao para o usuario autenticado.

**Response:**

```json
{
  "notifications": [
    {
      "id": "notif_001",
      "type": "achievement_unlocked",
      "title": "Conquista desbloqueada!",
      "message": "Voce ganhou 'Primeiro Passo'",
      "read": false,
      "created_at": "2026-02-12T10:00:00Z"
    }
  ]
}
```

#### POST /gamification/sync

Sincroniza progresso local (localStorage) com backend.

**Request:**

```json
{
  "local_progress": {
    "total_xp": 450,
    "completed_cases": ["caso_001"],
    "unlocked_achievements": ["first_step"],
    "streak_days": 3
  }
}
```

**Response:**

```json
{
  "synced": true,
  "merged_progress": { ... },
  "conflicts": []
}
```

#### GET /gamification/certification-progress

Retorna progresso para certificacao. Tipo alinhado com `CertificationProgress` do frontend.

**Response:**

```json
{
  "userId": "abc123",
  "userName": "Maria",
  "email": "maria@example.com",
  "startDate": "2026-01-15T00:00:00Z",
  "lastActivity": "2026-02-12T10:30:00Z",
  "casesCompleted": [
    {
      "caseId": "caso_001",
      "caseTitle": "Caso Pediatrico Basico",
      "category": "pediatrico",
      "difficulty": "basico",
      "score": 85,
      "maxScore": 100,
      "percentage": 85,
      "timeSpent": 30,
      "attemptNumber": 1,
      "completionDate": "2026-02-10T08:00:00Z"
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

#### POST /gamification/progress

Atualiza progresso do usuario.

**Request:**

```json
{
  "action": "complete_case",
  "case_id": "caso_002",
  "score": 90,
  "time_spent": 25
}
```

#### POST /gamification/achievements/unlock

Desbloqueia achievement manualmente.

**Request:**

```json
{
  "achievement_id": "perfectionist",
  "context": {
    "quiz_id": "quiz_001",
    "score": 100
  }
}
```

### Seguranca

- JWT obrigatorio em todos os endpoints
- userId no path validado contra token do usuario (previne acesso a dados de outros)
- Input validation com schema explicito para POST
- Rate limiting via SQLite rate limiter

---

## Sistema de Pontos

### Acoes e Valores

```typescript
export const POINT_VALUES = {
  MODULE_COMPLETE: 100,
  MODULE_START: 10,
  QUIZ_CORRECT: 10,
  QUIZ_COMPLETE: 25,
  QUIZ_PERFECT: 50,
  CHAT_MESSAGE: 2,
  CHAT_FEEDBACK: 5,
  DAILY_LOGIN: 5,
  STREAK_BONUS: 10,
  PROFILE_COMPLETE: 20
};
```

### Calculo

```typescript
export function calculatePoints(
  action: keyof typeof POINT_VALUES,
  multiplier: number = 1
): number {
  return POINT_VALUES[action] * multiplier;
}

export function applyStreakBonus(
  points: number,
  streakDays: number
): number {
  const bonus = Math.min(streakDays * 0.1, 0.5);
  return Math.floor(points * (1 + bonus));
}
```

## Sistema de Badges

### Definicoes

```typescript
export const BADGES = {
  FIRST_STEP: {
    id: 'first_step',
    name: 'Primeiro Passo',
    description: 'Completou o primeiro modulo',
    icon: 'trophy',
    criteria: { modules_completed: 1 }
  },
  STUDIOUS: {
    id: 'studious',
    name: 'Estudioso',
    description: 'Completou 5 modulos',
    icon: 'book',
    criteria: { modules_completed: 5 }
  },
  EXPERT: {
    id: 'expert',
    name: 'Expert',
    description: 'Completou todos os modulos',
    icon: 'star',
    criteria: { modules_completed: 7 }
  },
  CURIOUS: {
    id: 'curious',
    name: 'Curioso',
    description: 'Fez 10 perguntas no chat',
    icon: 'message',
    criteria: { chat_messages: 10 }
  },
  DEDICATED: {
    id: 'dedicated',
    name: 'Dedicado',
    description: '7 dias consecutivos',
    icon: 'flame',
    criteria: { streak_days: 7 }
  },
  PERFECTIONIST: {
    id: 'perfectionist',
    name: 'Perfeccionista',
    description: '100% em um quiz',
    icon: 'check-circle',
    criteria: { perfect_quiz: 1 }
  }
};
```

## Sistema de Niveis

### Definicoes

```typescript
export const LEVELS = [
  { level: 1, name: 'Iniciante', min_points: 0, max_points: 100 },
  { level: 2, name: 'Aprendiz', min_points: 101, max_points: 300 },
  { level: 3, name: 'Praticante', min_points: 301, max_points: 600 },
  { level: 4, name: 'Conhecedor', min_points: 601, max_points: 1000 },
  { level: 5, name: 'Especialista', min_points: 1001, max_points: Infinity }
];
```

## Componentes UI

### PointsDisplay

```typescript
export function PointsDisplay({ points, animate }: PointsDisplayProps) {
  return (
    <div className="flex items-center gap-2">
      <CoinIcon className="w-5 h-5 text-yellow-500" />
      <motion.span
        key={points}
        initial={animate ? { scale: 1.5 } : false}
        animate={{ scale: 1 }}
        className="font-bold"
      >
        {points.toLocaleString()}
      </motion.span>
    </div>
  );
}
```

### BadgeGrid

```typescript
export function BadgeGrid({ badges, earned }: BadgeGridProps) {
  return (
    <div className="grid grid-cols-3 gap-4">
      {badges.map(badge => (
        <BadgeCard
          key={badge.id}
          badge={badge}
          earned={earned.includes(badge.id)}
        />
      ))}
    </div>
  );
}
```

### LevelProgress

```typescript
export function LevelProgress({ points }: { points: number }) {
  const level = calculateLevel(points);
  const progress = calculateProgress(points);

  return (
    <div className="space-y-2">
      <div className="flex justify-between text-sm">
        <span>Nivel {level.level}: {level.name}</span>
        <span>{Math.floor(progress)}%</span>
      </div>
      <div className="h-2 bg-gray-200 rounded-full overflow-hidden">
        <motion.div
          className="h-full bg-primary"
          initial={{ width: 0 }}
          animate={{ width: `${progress}%` }}
        />
      </div>
    </div>
  );
}
```

## Storage

### Schema Backend (SQLite)

```sql
-- learning_progress table (DatabaseManager)
total_xp INTEGER DEFAULT 0
completed_cases TEXT  -- JSON array
unlocked_achievements TEXT  -- JSON array
streak_days INTEGER DEFAULT 0
total_time_spent INTEGER DEFAULT 0
last_activity TIMESTAMP

-- certifications table (DatabaseManager)
user_id TEXT
status TEXT  -- eligible/pending/issued
requirements_met TEXT  -- JSON
issued_at TIMESTAMP
```

### Frontend Cache

```typescript
// localStorage keys
'gamification_progress'  // cache do gamificationAPI
'simulador_session_history'  // session history do simulador
```

## Integracao Frontend-Backend

### gamificationAPI.ts

Singleton service que:
1. Verifica cache local primeiro (TTL: 5 min)
2. Faz fetch para `/api/v1/gamification/*` endpoints
3. Atualiza cache local com resposta
4. Fallback honesto se backend indisponivel

### Hooks

| Hook | Funcao |
|------|--------|
| `useGamification()` | Estado completo de gamificacao |
| `useProgressData()` | Dados de progresso para UI |
| `useSafeAuth()` | User ID e token para requests |
