# Integracao Frontend - Personas

## Context API

### PersonaContext

```typescript
// contexts/PersonaContext.tsx

interface PersonaContextType {
  selectedPersona: 'dr-gasnelio' | 'ga' | null;
  setPersona: (persona: 'dr-gasnelio' | 'ga') => void;
  isLoading: boolean;
  personaInfo: PersonaInfo | null;
}

export const PersonaContext = createContext<PersonaContextType>({
  selectedPersona: null,
  setPersona: () => {},
  isLoading: false,
  personaInfo: null
});

export function PersonaProvider({ children }: { children: ReactNode }) {
  const [selectedPersona, setSelectedPersona] = useState<string | null>(null);
  const [isLoading, setIsLoading] = useState(false);
  const [personaInfo, setPersonaInfo] = useState<PersonaInfo | null>(null);

  const setPersona = useCallback(async (persona: string) => {
    setIsLoading(true);
    setSelectedPersona(persona);

    const info = await fetchPersonaInfo(persona);
    setPersonaInfo(info);

    setIsLoading(false);
  }, []);

  return (
    <PersonaContext.Provider value={{
      selectedPersona,
      setPersona,
      isLoading,
      personaInfo
    }}>
      {children}
    </PersonaContext.Provider>
  );
}
```

## Custom Hooks

### usePersonaState

```typescript
// hooks/usePersonaState.ts

export function usePersonaState() {
  const context = useContext(PersonaContext);

  if (!context) {
    throw new Error('usePersonaState must be used within PersonaProvider');
  }

  return context;
}
```

### usePersonaFromURL

```typescript
// hooks/usePersonaFromURL.ts

export function usePersonaFromURL() {
  const { setPersona } = usePersonaState();
  const searchParams = useSearchParams();
  const router = useRouter();

  useEffect(() => {
    const personaParam = searchParams.get('persona');
    if (personaParam && ['dr-gasnelio', 'ga'].includes(personaParam)) {
      setPersona(personaParam);
    }
  }, [searchParams, setPersona]);

  const updateURL = useCallback((persona: string) => {
    router.push(`?persona=${persona}`, { scroll: false });
  }, [router]);

  return { updateURL };
}
```

## Componentes

### PersonaSelectorUnified

```typescript
// components/personas/PersonaSelectorUnified.tsx

export function PersonaSelectorUnified() {
  const { selectedPersona, setPersona, isLoading } = usePersonaState();
  const { updateURL } = usePersonaFromURL();

  const personas = [
    {
      id: 'dr-gasnelio',
      name: 'Dr. Gasnelio',
      description: 'Farmaceutico clinico especialista',
      icon: '/images/dr-gasnelio.png',
      style: 'Tecnico e cientifico'
    },
    {
      id: 'ga',
      name: 'Ga',
      description: 'Assistente educadora empatica',
      icon: '/images/ga.png',
      style: 'Simples e acolhedor'
    }
  ];

  const handleSelect = (personaId: string) => {
    setPersona(personaId);
    updateURL(personaId);
  };

  return (
    <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
      {personas.map((persona) => (
        <PersonaCard
          key={persona.id}
          persona={persona}
          isSelected={selectedPersona === persona.id}
          onSelect={() => handleSelect(persona.id)}
          isLoading={isLoading}
        />
      ))}
    </div>
  );
}
```

### PersonaCard

```typescript
// components/personas/PersonaCard.tsx

interface PersonaCardProps {
  persona: PersonaInfo;
  isSelected: boolean;
  onSelect: () => void;
  isLoading: boolean;
}

export function PersonaCard({
  persona,
  isSelected,
  onSelect,
  isLoading
}: PersonaCardProps) {
  return (
    <button
      onClick={onSelect}
      disabled={isLoading}
      className={cn(
        "p-6 rounded-lg border-2 transition-all",
        isSelected
          ? "border-primary bg-primary/10"
          : "border-gray-200 hover:border-gray-300"
      )}
      aria-pressed={isSelected}
      aria-label={`Selecionar ${persona.name}`}
    >
      <Image
        src={persona.icon}
        alt={persona.name}
        width={80}
        height={80}
        className="mx-auto mb-4"
      />
      <h3 className="text-xl font-bold">{persona.name}</h3>
      <p className="text-gray-600">{persona.description}</p>
      <span className="text-sm text-gray-500">{persona.style}</span>
    </button>
  );
}
```

## Integracao com Chat

### ChatInterface

```typescript
// components/chat/ChatInterface.tsx

export function ChatInterface() {
  const { selectedPersona, personaInfo } = usePersonaState();
  const [messages, setMessages] = useState<Message[]>([]);
  const [input, setInput] = useState('');

  const sendMessage = async () => {
    if (!input.trim() || !selectedPersona) return;

    const userMessage: Message = {
      id: Date.now().toString(),
      role: 'user',
      content: input
    };

    setMessages(prev => [...prev, userMessage]);
    setInput('');

    const response = await chatService.sendMessage(input, selectedPersona);

    const assistantMessage: Message = {
      id: (Date.now() + 1).toString(),
      role: 'assistant',
      content: response.message,
      persona: selectedPersona
    };

    setMessages(prev => [...prev, assistantMessage]);
  };

  return (
    <div className="flex flex-col h-full">
      <ChatHeader persona={personaInfo} />
      <MessageList messages={messages} />
      <MessageInput
        value={input}
        onChange={setInput}
        onSend={sendMessage}
        disabled={!selectedPersona}
      />
    </div>
  );
}
```

## API Integration

### Chat Service

```typescript
// services/chatService.ts

const API_BASE = process.env.NEXT_PUBLIC_API_URL;

export const chatService = {
  async sendMessage(message: string, persona: string): Promise<ChatResponse> {
    const response = await fetch(`${API_BASE}/api/v1/chat`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        message,
        persona,
        session_id: getSessionId()
      })
    });

    if (!response.ok) {
      throw new Error('Chat request failed');
    }

    return response.json();
  },

  async getPersonaInfo(persona: string): Promise<PersonaInfo> {
    const response = await fetch(`${API_BASE}/api/v1/personas/${persona}`);
    return response.json();
  }
};
```
