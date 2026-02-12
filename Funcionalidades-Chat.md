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
