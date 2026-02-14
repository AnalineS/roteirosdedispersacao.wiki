# Chat Interface

## Componentes

### Estrutura

```
┌─────────────────────────────────────────┐
│  ChatHeader                             │
│  [Avatar] [Nome Persona] [Status]       │
├─────────────────────────────────────────┤
│                                         │
│  MessageList                            │
│  ┌───────────────────────────────────┐  │
│  │ [User] Qual a dose de rifampicina?│  │
│  └───────────────────────────────────┘  │
│  ┌───────────────────────────────────┐  │
│  │ [Persona] De acordo com o PCDT... │  │
│  └───────────────────────────────────┘  │
│                                         │
├─────────────────────────────────────────┤
│  [Attachment Preview]  (se houver)      │
│  MessageInput                           │
│  [________________] [📎] [Enviar]       │
└─────────────────────────────────────────┘
```

### ChatHeader

```typescript
interface ChatHeaderProps {
  persona: PersonaInfo;
  status: 'online' | 'typing' | 'offline';
}

export function ChatHeader({ persona, status }: ChatHeaderProps) {
  return (
    <header className="flex items-center gap-4 p-4 border-b">
      <Image
        src={persona.avatar}
        alt={persona.name}
        width={48}
        height={48}
        className="rounded-full"
      />
      <div>
        <h2 className="font-bold">{persona.name}</h2>
        <span className="text-sm text-gray-500">
          {status === 'typing' ? 'Digitando...' : persona.description}
        </span>
      </div>
    </header>
  );
}
```

### MessageList

```typescript
interface Message {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
  persona?: string;
}

export function MessageList({ messages }: { messages: Message[] }) {
  const listRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    listRef.current?.scrollTo({
      top: listRef.current.scrollHeight,
      behavior: 'smooth'
    });
  }, [messages]);

  return (
    <div ref={listRef} className="flex-1 overflow-y-auto p-4 space-y-4">
      {messages.map((message) => (
        <MessageBubble key={message.id} message={message} />
      ))}
    </div>
  );
}
```

### MessageBubble

```typescript
export function MessageBubble({ message }: { message: Message }) {
  const isUser = message.role === 'user';

  return (
    <div className={cn(
      "flex gap-3",
      isUser ? "flex-row-reverse" : "flex-row"
    )}>
      {!isUser && (
        <PersonaAvatar persona={message.persona} size="sm" />
      )}
      <div className={cn(
        "max-w-[80%] rounded-lg p-3",
        isUser
          ? "bg-primary text-white"
          : "bg-gray-100 text-gray-900"
      )}>
        <p className="whitespace-pre-wrap">{message.content}</p>
        <time className="text-xs opacity-70">
          {formatTime(message.timestamp)}
        </time>
      </div>
    </div>
  );
}
```

### MessageInput

```typescript
export function MessageInput({
  value,
  onChange,
  onSend,
  onFileUpload,
  disabled
}: MessageInputProps) {
  const handleKeyDown = (e: KeyboardEvent) => {
    if (e.key === 'Enter' && !e.shiftKey) {
      e.preventDefault();
      onSend();
    }
  };

  return (
    <div className="flex gap-2 p-4 border-t">
      <textarea
        value={value}
        onChange={(e) => onChange(e.target.value)}
        onKeyDown={handleKeyDown}
        placeholder="Digite sua mensagem..."
        disabled={disabled}
        className="flex-1 resize-none rounded-lg border p-3"
        rows={1}
        aria-label="Campo de mensagem"
      />
      <button
        onClick={() => fileInputRef.current?.click()}
        disabled={disabled}
        aria-label="Anexar arquivo"
      >
        📎
      </button>
      <button
        onClick={onSend}
        disabled={disabled || !value.trim()}
        className="px-4 py-2 bg-primary text-white rounded-lg"
        aria-label="Enviar mensagem"
      >
        Enviar
      </button>
    </div>
  );
}
```

## Upload de Arquivos (Novo - 2026-02-12)

### Tipos Aceitos

| Tipo | MIME | Extensao |
|------|------|----------|
| Imagem PNG | image/png | .png |
| Imagem JPEG | image/jpeg | .jpg, .jpeg |
| Imagem WebP | image/webp | .webp |
| Documento PDF | application/pdf | .pdf |

### Limites

| Propriedade | Valor |
|-------------|-------|
| Tamanho maximo | 5MB (5 * 1024 * 1024 bytes) |
| Texto extraido maximo | 2000 caracteres |
| Encoding | Base64 |

### Fluxo de Upload

```
1. Usuario clica no botao de anexo (📎)
2. Seleciona arquivo do dispositivo
3. Frontend valida:
   - Tipo MIME (PNG, JPG, WEBP, PDF)
   - Tamanho (max 5MB)
4. FileReader converte para base64
5. Arquivo armazenado como pendingAttachment
6. Preview exibido na interface
7. Ao enviar mensagem:
   - attachment incluido no payload
   - Backend extrai texto via OCR
   - Texto concatenado ao contexto da pergunta
   - RAG processa mensagem + contexto do arquivo
```

### Interface TypeScript

```typescript
interface ChatAttachmentPayload {
  fileName: string;
  mimeType: string;
  base64Data: string;
  sizeBytes: number;
}

interface ChatRequest {
  message: string;
  persona: string;
  session_id?: string;
  attachment?: ChatAttachmentPayload;
}
```

### Backend OCR

```python
# blueprints/medical_core_blueprint.py

def _extract_attachment_context(attachment: dict) -> str:
    """Extract text via OCR from base64 image/PDF."""
    # Validates MIME type against allowlist
    # Validates base64 size (max ~5MB encoded)
    # Calls MultimodalProcessor.process_base64()
    # Returns extracted text (max 2000 chars)
    # Graceful fallback if OCR unavailable
```

### Mensagens de Feedback

| Situacao | Mensagem |
|----------|----------|
| Arquivo selecionado | Toast: "Arquivo {nome} anexado" |
| Tipo invalido | Erro: "Tipo de arquivo nao suportado" |
| Tamanho excedido | Erro: "Arquivo muito grande (max 5MB)" |
| OCR indisponivel | "[Arquivo anexado, texto nao extraido]" |

## Estados

### Loading

```typescript
export function ChatLoading() {
  return (
    <div className="flex gap-2 p-4">
      <PersonaAvatar size="sm" />
      <div className="flex gap-1">
        <span className="w-2 h-2 bg-gray-400 rounded-full animate-bounce" />
        <span className="w-2 h-2 bg-gray-400 rounded-full animate-bounce delay-100" />
        <span className="w-2 h-2 bg-gray-400 rounded-full animate-bounce delay-200" />
      </div>
    </div>
  );
}
```

### Error

```typescript
export function ChatError({ error, onRetry }: ChatErrorProps) {
  return (
    <div className="p-4 bg-red-50 border border-red-200 rounded-lg">
      <p className="text-red-600">{error}</p>
      <button
        onClick={onRetry}
        className="mt-2 text-sm text-red-600 underline"
      >
        Tentar novamente
      </button>
    </div>
  );
}
```

## Acessibilidade

### ARIA Labels

```typescript
// Regiao principal do chat
<main role="main" aria-label="Chat com assistente">

// Lista de mensagens
<div role="log" aria-live="polite" aria-label="Historico de mensagens">

// Status de digitacao
<span role="status" aria-live="polite">
  {isTyping ? 'Assistente esta digitando' : ''}
</span>

// Botao de upload
<button aria-label="Anexar arquivo">
```

### Navegacao por Teclado

| Tecla | Acao |
|-------|------|
| Enter | Enviar mensagem |
| Shift+Enter | Nova linha |
| Tab | Navegar elementos |
| Escape | Fechar modais |

### Screen Reader

- Anuncio de novas mensagens
- Identificacao de remetente
- Status de envio
- Erros de conexao
- Feedback de upload de arquivo

## Auditoria e Correcoes (2026-02-12)

### Backend - Seguranca

| Correcao | Arquivo | Detalhe |
|----------|---------|---------|
| Rate limiting no `/chat` | `medical_core_blueprint.py` | Decorator `@medical_chat_limit` aplicado |
| Sanitizacao de input | `medical_core_blueprint.py` | `InputValidator.sanitize_string(msg, max_length=2000)` |
| Hard limit de tamanho | `medical_core_blueprint.py` | Rejeita mensagens > 5000 chars antes de processar |
| Label de validacao | `medical_core_blueprint.py` | `medical_validation: 'not_performed'` (era `'completed'` falso) |
| Scope detection | `medical_core_blueprint.py` | Filtra perguntas fora do escopo antes do RAG |

### Frontend - Bugs Corrigidos

| Bug | Arquivo | Correcao |
|-----|---------|----------|
| Mensagens duplicadas | `useChat.ts`, `page.tsx` | Parametro `skipUserMessageAdd` evita duplicacao entre stores |
| Attachment nao chegava ao OCR | `useChat.ts` | Rota com attachment via `sendChatMessage` direto ao backend |
| Feedback simulado | `FeedbackWidget.tsx` | `setTimeout` substituido por `fetch` real ao `/api/v1/feedback` |
| URL de personas errada | `FeedbackWidget.tsx` | `fetch('/api/personas')` trocado por `getPersonas()` |
| Testes quebrados | `api.test.ts` | Reescrito com imports, endpoints e tipos corretos |
| console.log em producao | `page.tsx` | Substituido por `logger` de `@/utils/logger` |
| Limite de caracteres inconsistente | `ModernChatInput.tsx` | `maxLength` alinhado a 2000 (era 1000) |

### Frontend - Melhorias de UX

| Melhoria | Arquivo | Detalhe |
|----------|---------|---------|
| Perguntas-exemplo por persona | `ChatEmptyState.tsx` | 4 sugestoes por persona (dr_gasnelio, ga) |
| Preview de anexo | `AccessibleChatInput.tsx` | Chip com nome, tamanho e botao remover |
| Textarea multi-linha | `ModernChatInput.tsx` | `<input>` convertido para `<textarea>` com auto-resize |

### Limites Alinhados

| Camada | Limite | Detalhe |
|--------|--------|---------|
| Backend hard limit | 5000 chars | Rejeita antes de qualquer processamento |
| Backend sanitizacao | 2000 chars | `sanitize_string(msg, max_length=2000)` |
| Frontend AccessibleChatInput | 2000 chars | `maxLength={2000}` |
| Frontend ModernChatInput | 2000 chars | `maxLength={2000}` |

### Fluxo de Mensagem Corrigido

```
1. Usuario digita mensagem + opcional: anexa arquivo
2. page.tsx:sendMessageWithHistory()
   - Captura pendingAttachment antes de limpar estado
   - Cria userMessage com texto descritivo para display
   - Adiciona ao conversation history (store unico)
   - Chama sendMessage(msg, persona, 0, skipUserMessageAdd=true, attachment)
3. useChat.ts:sendMessage()
   - NAO adiciona userMessage (skipUserMessageAdd=true)
   - Se attachment com base64Data presente:
     -> Chama sendChatMessage() direto ao backend (OCR path)
   - Se sem attachment:
     -> Chama personaRAG.queryWithPersona() (RAG local)
4. Backend /api/v1/chat:
   - Rate limiting (medical_chat_limit)
   - Sanitizacao (InputValidator)
   - Scope detection (filtra fora de escopo)
   - OCR de attachment se presente
   - RAG query com contexto completo
   - Resposta com confidence e sources
```

### Correcoes de Persona e Envio (2026-02-13)

7 bugs corrigidos no fluxo de selecao de persona e envio de mensagens.

#### Causa Raiz

O `selectedPersona` no `page.tsx` ficava `null` durante resolucao assincrona do `PersonaContext`, bloqueando `handleSendMessage` (que faz `if (!selectedPersona) return`) e impedindo qualquer interacao com o chat. O `PersonaSwitch` exibia `'ga'` como selecionado mesmo com estado `null` (`selected || 'ga'`).

#### Bugs Corrigidos

| # | Bug | Arquivo | Correcao |
|---|-----|---------|----------|
| 1 | `handlePersonaChange` falhava silenciosamente | `page.tsx` | Estado local definido ANTES da chamada assincrona ao contexto |
| 2 | `selectedPersona` null durante resolucao | `page.tsx` | Inicializacao com fallback para `localStorage` |
| 3 | Sync effect usava `queueMicrotask` | `page.tsx` | Substituido por `setSelectedPersona` direto, `contextPersona` como unica dependencia |
| 4 | Stale conversation check antes de declaracoes | `page.tsx` | `useEffect` movido para depois das declaracoes de state/hooks (TS2448) |
| 5 | PersonaSwitch mostrava `'ga'` com `null` | `PersonaSwitch.tsx` | Estado neutro (cinza, slider centralizado com "?") quando `selected` e `null` |
| 6 | Empty state sem orientacao | `ModernChatContainer.tsx` | `ChatEmptyState` exibido quando persona selecionada mas sem mensagens |
| 7 | Fallback `personaId` invalido | `ModernChatContainer.tsx` | `'gasnelio'` corrigido para `'dr_gasnelio'` |

#### Fluxo de Selecao Corrigido

```
1. Pagina carrega -> selectedPersona = contextPersona || localStorage || null
2. PersonaSwitch exibe estado neutro (cinza, "?") se null
3. Usuario clica no toggle ou card de persona
4. handlePersonaChange(personaId):
   a. setSelectedPersona(personaId)     # UI responde imediatamente
   b. createConversation(personaId)     # Nova conversa criada
   c. clearAnalysis()                   # Limpa routing
   d. Se pendingQuestion: envia automaticamente via sendMessageWithHistory()
   e. await setPersona(personaId)       # Propaga ao contexto (non-blocking)
5. ChatEmptyState mostra perguntas-exemplo para a persona selecionada
6. Usuario digita e envia -> fluxo normal de mensagem
```

#### Fluxo de Pergunta Pendente

```
1. Usuario digita pergunta SEM persona selecionada
2. Pergunta armazenada em pendingQuestion
3. Usuario seleciona persona via toggle/card
4. handlePersonaChange detecta pendingQuestion
5. Limpa input e pendingQuestion
6. Envia automaticamente via sendMessageWithHistory(question, personaId)
7. Se falha: restaura pergunta no inputValue
```
