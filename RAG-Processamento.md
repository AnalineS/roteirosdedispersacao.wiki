# Processamento de Documentos

## Pipeline de Indexacao

```
┌─────────────────┐
│  Documento Raw  │
│  (MD/PDF/JSON)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Parser       │
│  (Tipo-especif.)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Preprocessor  │
│  (Limpeza texto)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Chunker      │
│ (500 chars/50ov)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Embedder      │
│  (OpenAI Ada)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vector Store   │
│   (Supabase)    │
└─────────────────┘
```

## Parsers

### Markdown Parser

```python
# services/rag/knowledge_loader.py

class MarkdownParser:
    def parse(self, filepath: str) -> list[Section]:
        with open(filepath, 'r', encoding='utf-8') as f:
            content = f.read()

        sections = []
        current_section = None
        current_content = []

        for line in content.split('\n'):
            if line.startswith('#'):
                if current_section:
                    sections.append(Section(
                        title=current_section,
                        content='\n'.join(current_content)
                    ))
                current_section = line.lstrip('#').strip()
                current_content = []
            else:
                current_content.append(line)

        if current_section:
            sections.append(Section(
                title=current_section,
                content='\n'.join(current_content)
            ))

        return sections
```

### PDF Parser

```python
class PDFParser:
    def parse(self, filepath: str) -> list[Page]:
        import fitz  # PyMuPDF

        pages = []
        doc = fitz.open(filepath)

        for page_num, page in enumerate(doc):
            text = page.get_text()
            pages.append(Page(
                number=page_num + 1,
                content=text
            ))

        return pages
```

### JSON Parser

```python
class JSONParser:
    def parse(self, filepath: str) -> list[Entry]:
        with open(filepath, 'r', encoding='utf-8') as f:
            data = json.load(f)

        entries = []
        self._flatten(data, [], entries)
        return entries

    def _flatten(self, obj, path, entries):
        if isinstance(obj, dict):
            for key, value in obj.items():
                self._flatten(value, path + [key], entries)
        elif isinstance(obj, list):
            for i, item in enumerate(obj):
                self._flatten(item, path + [str(i)], entries)
        else:
            entries.append(Entry(
                path='.'.join(path),
                value=str(obj)
            ))
```

## Preprocessamento

### Limpeza de Texto

```python
class TextPreprocessor:
    def clean(self, text: str) -> str:
        # Remover multiplos espacos
        text = re.sub(r'\s+', ' ', text)

        # Remover caracteres especiais
        text = re.sub(r'[^\w\s.,;:!?()-]', '', text)

        # Normalizar unicode
        text = unicodedata.normalize('NFKC', text)

        # Lowercase para busca
        text = text.lower()

        return text.strip()
```

### Normalizacao Medica

```python
class MedicalNormalizer:
    def __init__(self):
        self.synonyms = {
            'pqt': 'poliquimioterapia',
            'pb': 'paucibacilar',
            'mb': 'multibacilar',
            'enh': 'eritema nodoso hansenico',
            'rft': 'rifampicina'
        }

    def normalize(self, text: str) -> str:
        for abbrev, full in self.synonyms.items():
            text = re.sub(
                rf'\b{abbrev}\b',
                f'{abbrev} ({full})',
                text,
                flags=re.IGNORECASE
            )
        return text
```

## Chunking

### Estrategia

| Parametro | Valor | Justificativa |
|-----------|-------|---------------|
| chunk_size | 500 chars | Balanco contexto/precisao |
| overlap | 50 chars | Preservar contexto entre chunks |
| separator | sentence | Nao cortar frases |

### Implementacao

```python
class SemanticChunker:
    def __init__(self, chunk_size=500, overlap=50):
        self.chunk_size = chunk_size
        self.overlap = overlap

    def chunk(self, text: str) -> list[Chunk]:
        # Dividir em sentencas
        sentences = self._split_sentences(text)

        chunks = []
        current_chunk = []
        current_size = 0

        for sentence in sentences:
            sentence_size = len(sentence)

            if current_size + sentence_size > self.chunk_size:
                if current_chunk:
                    chunks.append(Chunk(
                        content=' '.join(current_chunk),
                        sentences=len(current_chunk)
                    ))

                # Overlap: manter ultimas sentencas
                overlap_sentences = []
                overlap_size = 0
                for s in reversed(current_chunk):
                    if overlap_size + len(s) <= self.overlap:
                        overlap_sentences.insert(0, s)
                        overlap_size += len(s)
                    else:
                        break

                current_chunk = overlap_sentences
                current_size = overlap_size

            current_chunk.append(sentence)
            current_size += sentence_size

        if current_chunk:
            chunks.append(Chunk(
                content=' '.join(current_chunk),
                sentences=len(current_chunk)
            ))

        return chunks

    def _split_sentences(self, text: str) -> list[str]:
        return re.split(r'(?<=[.!?])\s+', text)
```

## Script de Indexacao

```bash
# Executar indexacao completa
python index_knowledge_base.py --force

# Indexar apenas novos documentos
python index_knowledge_base.py --incremental

# Verificar status
python index_knowledge_base.py --status
```

```python
# index_knowledge_base.py

def main():
    parser = MarkdownParser()
    chunker = SemanticChunker()
    embedder = EmbeddingService()
    store = VectorStore()

    # Carregar documentos
    for filepath in Path('data/knowledge-base').glob('*.md'):
        sections = parser.parse(filepath)

        for section in sections:
            chunks = chunker.chunk(section.content)

            for chunk in chunks:
                embedding = embedder.embed(chunk.content)

                store.insert({
                    'content': chunk.content,
                    'embedding': embedding,
                    'metadata': {
                        'source': filepath.name,
                        'section': section.title
                    }
                })

    print(f"Indexados {store.count()} chunks")

if __name__ == '__main__':
    main()
```
