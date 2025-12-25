# Arquitetura Frontend

## Estrutura de Diretorios

```
apps/frontend-nextjs/
├── src/
│   ├── app/                    # App Router (rotas)
│   ├── components/             # Componentes React
│   ├── hooks/                  # Custom hooks
│   ├── services/               # Integracao API
│   ├── contexts/               # Context providers
│   ├── lib/                    # Bibliotecas utilitarias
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

### Conteudo Educacional

| Rota | Descricao |
|------|-----------|
| `/cronograma` | Cronograma de dispensacao |
| `/glossario` | Glossario medico |
| `/metodologia` | Metodologia de ensino |
| `/referencias` | Referencias academicas |
| `/sobre` | Sobre a plataforma |
| `/sobre-a-tese` | Sobre a pesquisa |
| `/vida-com-hanseniase` | Conteudo educativo |
| `/modules` | Modulos de aprendizado |
| `/simulador` | Simulador de medicamentos |

### Gamificacao

| Rota | Descricao |
|------|-----------|
| `/certificacao` | Certificados |
| `/gamification-demo` | Demo de gamificacao |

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
│   └── PersonaAvatar.tsx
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

## Integracao com Backend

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
