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
│                 ┌────────▼────────┐                          │
│                 │  Progress Store  │                          │
│                 │   (Supabase)     │                          │
│                 └──────────────────┘                          │
└─────────────────────────────────────────────────────────────┘
```

## Sistema de Pontos

### Acoes e Valores

```typescript
// lib/gamification/points.ts

export const POINT_VALUES = {
  // Modulos
  MODULE_COMPLETE: 100,
  MODULE_START: 10,

  // Quiz
  QUIZ_CORRECT: 10,
  QUIZ_COMPLETE: 25,
  QUIZ_PERFECT: 50,

  // Chat
  CHAT_MESSAGE: 2,
  CHAT_FEEDBACK: 5,

  // Engajamento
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
  const bonus = Math.min(streakDays * 0.1, 0.5); // Max 50% bonus
  return Math.floor(points * (1 + bonus));
}
```

## Sistema de Badges

### Definicoes

```typescript
// lib/gamification/badges.ts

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

### Verificacao

```typescript
export function checkBadgeEligibility(
  user: UserProgress,
  badge: Badge
): boolean {
  for (const [key, value] of Object.entries(badge.criteria)) {
    if ((user[key] || 0) < value) {
      return false;
    }
  }
  return true;
}

export function awardBadge(
  userId: string,
  badgeId: string
): Promise<void> {
  return supabase
    .from('user_badges')
    .insert({ user_id: userId, badge_id: badgeId });
}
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

### Calculo

```typescript
export function calculateLevel(points: number): Level {
  return LEVELS.find(
    level => points >= level.min_points && points <= level.max_points
  ) || LEVELS[0];
}

export function calculateProgress(points: number): number {
  const level = calculateLevel(points);
  const range = level.max_points - level.min_points;
  const progress = points - level.min_points;
  return Math.min((progress / range) * 100, 100);
}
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

## API Backend

### Endpoints

```python
# blueprints/authentication_blueprint.py

@bp.route('/api/v1/auth/gamification/points', methods=['POST'])
def add_points():
    data = request.json
    user_id = get_current_user_id()
    action = data['action']

    points = calculate_points(action)
    new_total = update_user_points(user_id, points)

    # Verificar badges
    new_badges = check_new_badges(user_id)

    return jsonify({
        'points_earned': points,
        'total_points': new_total,
        'new_badges': new_badges
    })

@bp.route('/api/v1/auth/gamification/progress', methods=['GET'])
def get_progress():
    user_id = get_current_user_id()
    progress = get_user_progress(user_id)

    return jsonify({
        'points': progress.points,
        'level': calculate_level(progress.points),
        'badges': progress.badges,
        'streak': progress.streak_days
    })
```

## Storage

### Schema

```sql
CREATE TABLE user_progress (
    user_id UUID PRIMARY KEY REFERENCES users(id),
    points INTEGER DEFAULT 0,
    streak_days INTEGER DEFAULT 0,
    last_login DATE,
    modules_completed INTEGER DEFAULT 0,
    chat_messages INTEGER DEFAULT 0,
    perfect_quizzes INTEGER DEFAULT 0,
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE user_badges (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    badge_id VARCHAR(50) NOT NULL,
    earned_at TIMESTAMP DEFAULT NOW(),
    UNIQUE(user_id, badge_id)
);
```
