# Sistema RAG

Retrieval-Augmented Generation para fornecer respostas baseadas na base de conhecimento oficial sobre hanseniase.

## Arquitetura

```
┌─────────────────┐
│   Query Usuario │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Embedding    │
│   (OpenAI API)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vector Search  │
│   (pgvector)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Top K Chunks   │
│    Retrieval    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Context Assembly│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   LLM Response  │
│   Generation    │
└─────────────────┘
```

## Componentes

### Embedding Service

```python
# services/unified_embedding_service.py

class EmbeddingService:
    def __init__(self):
        self.client = OpenAI()
        self.model = "text-embedding-ada-002"
        self.dimension = 1536

    def embed(self, text: str) -> list[float]:
        response = self.client.embeddings.create(
            input=text,
            model=self.model
        )
        return response.data[0].embedding

    def embed_batch(self, texts: list[str]) -> list[list[float]]:
        response = self.client.embeddings.create(
            input=texts,
            model=self.model
        )
        return [d.embedding for d in response.data]
```

### Vector Store

```python
# services/vector_store.py

class VectorStore:
    def __init__(self):
        self.client = supabase.create_client(
            os.getenv("SUPABASE_URL"),
            os.getenv("SUPABASE_KEY")
        )

    def similarity_search(
        self,
        query_embedding: list[float],
        k: int = 5,
        threshold: float = 0.7
    ) -> list[Document]:
        result = self.client.rpc(
            'match_documents',
            {
                'query_embedding': query_embedding,
                'match_count': k,
                'match_threshold': threshold
            }
        ).execute()

        return [
            Document(
                content=row['content'],
                metadata=row['metadata'],
                similarity=row['similarity']
            )
            for row in result.data
        ]
```

### RAG Service

```python
# services/rag/simple_rag.py

class RAGService:
    def __init__(self):
        self.embedding_service = EmbeddingService()
        self.vector_store = VectorStore()

    def retrieve(self, query: str, k: int = 5) -> list[Document]:
        embedding = self.embedding_service.embed(query)
        return self.vector_store.similarity_search(embedding, k)

    def generate_context(self, documents: list[Document]) -> str:
        context_parts = []
        for i, doc in enumerate(documents, 1):
            context_parts.append(
                f"[Fonte {i}]\n{doc.content}\n"
            )
        return "\n".join(context_parts)
```

## Base de Conhecimento

### Estrutura

```
data/
├── knowledge-base/
│   ├── hanseniase.md           # Documento principal
│   ├── hanseniase.pdf          # PDF completo
│   └── roteiro_hanseniase_basico.md
├── structured/
│   ├── clinical_taxonomy.json
│   ├── dosing_protocols.json
│   ├── dispensing_workflow.json
│   └── pharmacovigilance_guidelines.json
└── embeddings/
    └── cached_embeddings.json
```

### Documentos Principais

| Documento | Descricao | Chunks |
|-----------|-----------|--------|
| hanseniase.md | PCDT completo | ~150 |
| roteiro_basico.md | Guia simplificado | ~50 |
| dosing_protocols.json | Protocolos de dose | ~30 |
| clinical_taxonomy.json | Taxonomia medica | ~40 |

## Subpaginas

- [Base de Conhecimento](RAG-Base-de-Conhecimento)
- [Processamento de Documentos](RAG-Processamento)
- [Configuracao Vector Store](RAG-Vector-Store)
