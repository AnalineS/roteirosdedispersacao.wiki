# Upload de Arquivos no Chat

Funcionalidade de upload de imagens e documentos PDF no chat, com OCR (Optical Character Recognition) para extração de texto.

## Visao Geral

```
┌──────────────────────────────────────────────────────────────┐
│                    UPLOAD PIPELINE                             │
├──────────────────────────────────────────────────────────────┤
│                                                                │
│  ┌─────────┐    ┌──────────┐    ┌──────────┐    ┌─────────┐  │
│  │ Selecao │ -> │ Validacao│ -> │  Base64  │ -> │  Envio  │  │
│  │ Arquivo │    │ (MIME +  │    │ Encoding │    │ Backend │  │
│  │         │    │  Size)   │    │          │    │         │  │
│  └─────────┘    └──────────┘    └──────────┘    └────┬────┘  │
│                                                       │       │
│                                               ┌───────▼──────┐│
│                                               │  OCR Engine  ││
│                                               │ (Multimodal  ││
│                                               │  Processor)  ││
│                                               └───────┬──────┘│
│                                                       │       │
│                                               ┌───────▼──────┐│
│                                               │ Texto -> RAG ││
│                                               │   Context    ││
│                                               └──────────────┘│
└──────────────────────────────────────────────────────────────┘
```

## Especificacoes

### Tipos Aceitos

| Tipo | MIME Type | Extensao | Uso |
|------|-----------|----------|-----|
| PNG | image/png | .png | Imagens, screenshots, receitas |
| JPEG | image/jpeg | .jpg, .jpeg | Fotos, documentos escaneados |
| WebP | image/webp | .webp | Imagens web otimizadas |
| PDF | application/pdf | .pdf | Documentos, bulas, receitas |

### Limites

| Propriedade | Valor | Motivo |
|-------------|-------|--------|
| Tamanho maximo | 5MB | Performance de upload + encoding base64 |
| Base64 max encoded | ~7MB | 5MB raw -> ~7MB encoded |
| Texto extraido max | 2000 caracteres | Limite de contexto RAG |
| Arquivos por mensagem | 1 | Simplicidade de processamento |

## Frontend (chat/page.tsx)

### Estado

```typescript
const [pendingAttachment, setPendingAttachment] = useState<ChatAttachmentPayload | null>(null);

interface ChatAttachmentPayload {
  fileName: string;
  mimeType: string;
  base64Data: string;
  sizeBytes: number;
}
```

### Fluxo de Upload

1. Usuario clica no botao de anexo ou usa drag-and-drop
2. `handleFileUpload(files: FileList)` e chamado
3. Validacao:
   - Tipo MIME esta na allowlist?
   - Tamanho <= 5MB?
4. FileReader converte para base64
5. `pendingAttachment` armazena o arquivo
6. Preview exibido na interface
7. Ao enviar mensagem:
   - `attachment` incluido no payload de `sendChatMessage`
   - Contexto do arquivo prepended ao `message` como nota visual
   - `pendingAttachment` limpo apos envio

### Validacao Client-Side

```typescript
const ALLOWED_TYPES = ['image/png', 'image/jpeg', 'image/webp', 'application/pdf'];
const MAX_SIZE_BYTES = 5 * 1024 * 1024; // 5MB

// Tipo invalido -> showError("Tipo de arquivo nao suportado...")
// Tamanho excedido -> showError("Arquivo muito grande...")
// Sucesso -> showSuccess("Arquivo {nome} anexado")
```

## Backend (medical_core_blueprint.py)

### Processamento

```python
_ALLOWED_ATTACHMENT_MIME = frozenset([
    'image/png', 'image/jpeg', 'image/webp', 'application/pdf'
])
_MAX_BASE64_LEN = 7_000_000  # ~5MB encoded

def _extract_attachment_context(attachment: dict) -> str:
    """Extract text from base64-encoded attachment via multimodal OCR."""
    # 1. Validate MIME type
    # 2. Validate base64 size
    # 3. Call MultimodalProcessor.process_base64()
    # 4. Return extracted text (max 2000 chars)
    # 5. Graceful fallback if OCR fails
```

### MultimodalProcessor.process_base64

```python
# services/integrations/multimodal_processor.py

def process_base64(self, base64_data: str, mime_type: str) -> Optional[Dict]:
    """
    1. Decode base64 to bytes
    2. Write to temp file with correct extension
    3. Run _perform_ocr() (EasyOCR + Tesseract)
    4. Delete temp file
    5. Return {'text': '...', 'confidence': 0.85}
    """
```

### OCR Engines

| Engine | Prioridade | Descricao |
|--------|-----------|-----------|
| EasyOCR | 1 | OCR neural, suporte PT-BR |
| Tesseract | 2 | Fallback, open-source |
| PIL | 3 | Metadata basica de imagem |

## Seguranca

| Medida | Implementacao |
|--------|--------------|
| MIME allowlist | Frozenset no servidor, array no cliente |
| Tamanho maximo | Validacao dupla (client + server) |
| Base64 validation | Limite de comprimento no servidor |
| Temp file cleanup | Bloco finally remove arquivo temporario |
| XSS prevention | Texto extraido nao e HTML-rendered |
| Path traversal | Nomes de arquivo sanitizados |

## Mensagens de Feedback

| Situacao | Tipo | Mensagem |
|----------|------|----------|
| Arquivo selecionado | Toast sucesso | "Arquivo {nome} anexado" |
| Tipo invalido | Toast erro | "Tipo nao suportado. Aceitos: PNG, JPG, WEBP, PDF" |
| Tamanho excedido | Toast erro | "Arquivo muito grande. Maximo: 5MB" |
| OCR sucesso | Log info | "Attachment OCR ok: {nome}, text_len={n}" |
| OCR falha | Log warning | "Attachment OCR failed: {erro}" |
| OCR indisponivel | No contexto | "[Arquivo anexado, texto nao extraido]" |

## Preview de Anexo no Input (Novo - 2026-02-12)

Quando um arquivo e selecionado, um chip visual aparece na area de input:

```
┌─────────────────────────────────────────────────┐
│  [receita.png (245KB) ×]  [________________] [Enviar] │
└─────────────────────────────────────────────────┘
```

### Componente

```typescript
// components/chat/accessibility/AccessibleChatInput.tsx

{pendingAttachment && (
  <div className="attachment-chip" role="status"
    aria-label={`Arquivo anexado: ${pendingAttachment.fileName}`}>
    <span>{pendingAttachment.fileName} ({(pendingAttachment.sizeBytes / 1024).toFixed(0)}KB)</span>
    <button onClick={onRemoveAttachment} aria-label="Remover anexo">&times;</button>
  </div>
)}
```

### Props Threading

```
page.tsx (pendingAttachment state)
  └─ ModernChatContainer (pendingAttachment, onRemoveAttachment)
       └─ AccessibleChatInput (pendingAttachment, onRemoveAttachment)
            └─ Attachment chip rendered
```

## Fluxo Corrigido de Envio (2026-02-12)

Antes da auditoria, o attachment era convertido em texto descritivo e o `base64Data` era descartado antes de chegar ao backend. O OCR nunca recebia o arquivo real.

Fluxo corrigido:

```
1. Usuario anexa arquivo -> pendingAttachment (com base64Data)
2. page.tsx:sendMessageWithHistory():
   - Captura pendingAttachment ANTES de limpar estado
   - Cria userMessage com texto descritivo para display
   - Chama sendMessage(msg, persona, 0, skipUserMessageAdd=true, attachment)
3. useChat.ts:sendMessage():
   - Se attachment com base64Data presente:
     -> Chama sendChatMessage() direto ao backend (OCR path)
   - Se sem attachment:
     -> Chama personaRAG.queryWithPersona() (RAG local)
4. Backend /api/v1/chat:
   - _extract_attachment_context(attachment) -> OCR -> texto
   - Texto concatenado ao contexto da pergunta
   - RAG processa mensagem + contexto do arquivo
```

## Limitacoes Conhecidas

- Apenas 1 arquivo por mensagem (nao suporta multiplos)
- OCR depende de EasyOCR/Tesseract estar instalado no backend
- PDFs com imagens escaneadas podem ter OCR de baixa qualidade
- Sem preview de PDF no frontend (apenas nome do arquivo)
- Sem barra de progresso de upload (conversao base64 e sincrona)
