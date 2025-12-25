# Configuracao Vector Store

## Supabase PostgreSQL + pgvector

### Schema

```sql
-- Extensao pgvector
CREATE EXTENSION IF NOT EXISTS vector;

-- Tabela principal de documentos
CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content TEXT NOT NULL,
    embedding VECTOR(1536) NOT NULL,
    metadata JSONB DEFAULT '{}',
    source VARCHAR(255),
    section VARCHAR(255),
    chunk_index INTEGER,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indice para busca por similaridade (IVFFlat)
CREATE INDEX documents_embedding_idx ON documents
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);

-- Indice para busca por fonte
CREATE INDEX documents_source_idx ON documents(source);

-- Indice para metadata JSONB
CREATE INDEX documents_metadata_idx ON documents
USING gin (metadata);
```

### Funcoes

```sql
-- Busca por similaridade
CREATE OR REPLACE FUNCTION match_documents(
    query_embedding VECTOR(1536),
    match_count INT DEFAULT 5,
    match_threshold FLOAT DEFAULT 0.7
)
RETURNS TABLE (
    id UUID,
    content TEXT,
    metadata JSONB,
    similarity FLOAT
)
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN QUERY
    SELECT
        d.id,
        d.content,
        d.metadata,
        1 - (d.embedding <=> query_embedding) AS similarity
    FROM documents d
    WHERE 1 - (d.embedding <=> query_embedding) > match_threshold
    ORDER BY d.embedding <=> query_embedding
    LIMIT match_count;
END;
$$;

-- Busca hibrida (similaridade + filtro)
CREATE OR REPLACE FUNCTION match_documents_filtered(
    query_embedding VECTOR(1536),
    filter_source VARCHAR DEFAULT NULL,
    match_count INT DEFAULT 5,
    match_threshold FLOAT DEFAULT 0.7
)
RETURNS TABLE (
    id UUID,
    content TEXT,
    metadata JSONB,
    similarity FLOAT
)
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN QUERY
    SELECT
        d.id,
        d.content,
        d.metadata,
        1 - (d.embedding <=> query_embedding) AS similarity
    FROM documents d
    WHERE
        (filter_source IS NULL OR d.source = filter_source)
        AND 1 - (d.embedding <=> query_embedding) > match_threshold
    ORDER BY d.embedding <=> query_embedding
    LIMIT match_count;
END;
$$;
```

## Cliente Python

```python
# services/vector_store.py

from supabase import create_client
import os

class VectorStore:
    def __init__(self):
        self.client = create_client(
            os.getenv("SUPABASE_URL"),
            os.getenv("SUPABASE_KEY")
        )

    def insert(self, document: dict) -> str:
        result = self.client.table('documents').insert({
            'content': document['content'],
            'embedding': document['embedding'],
            'metadata': document.get('metadata', {}),
            'source': document.get('source'),
            'section': document.get('section')
        }).execute()

        return result.data[0]['id']

    def insert_batch(self, documents: list[dict]) -> list[str]:
        records = [{
            'content': d['content'],
            'embedding': d['embedding'],
            'metadata': d.get('metadata', {}),
            'source': d.get('source'),
            'section': d.get('section')
        } for d in documents]

        result = self.client.table('documents').insert(records).execute()
        return [r['id'] for r in result.data]

    def similarity_search(
        self,
        query_embedding: list[float],
        k: int = 5,
        threshold: float = 0.7,
        source_filter: str = None
    ) -> list[dict]:
        if source_filter:
            result = self.client.rpc(
                'match_documents_filtered',
                {
                    'query_embedding': query_embedding,
                    'filter_source': source_filter,
                    'match_count': k,
                    'match_threshold': threshold
                }
            ).execute()
        else:
            result = self.client.rpc(
                'match_documents',
                {
                    'query_embedding': query_embedding,
                    'match_count': k,
                    'match_threshold': threshold
                }
            ).execute()

        return result.data

    def delete_by_source(self, source: str) -> int:
        result = self.client.table('documents').delete().eq(
            'source', source
        ).execute()

        return len(result.data)

    def count(self) -> int:
        result = self.client.table('documents').select(
            'id', count='exact'
        ).execute()

        return result.count
```

## ChromaDB (Desenvolvimento)

Para desenvolvimento local, usa-se ChromaDB como fallback.

```python
# services/vector_store_dev.py

import chromadb
from chromadb.config import Settings

class ChromaVectorStore:
    def __init__(self):
        self.client = chromadb.Client(Settings(
            chroma_db_impl="duckdb+parquet",
            persist_directory="./data/chroma"
        ))
        self.collection = self.client.get_or_create_collection(
            name="documents",
            metadata={"hnsw:space": "cosine"}
        )

    def insert(self, document: dict) -> str:
        doc_id = str(uuid.uuid4())
        self.collection.add(
            ids=[doc_id],
            embeddings=[document['embedding']],
            documents=[document['content']],
            metadatas=[document.get('metadata', {})]
        )
        return doc_id

    def similarity_search(
        self,
        query_embedding: list[float],
        k: int = 5
    ) -> list[dict]:
        results = self.collection.query(
            query_embeddings=[query_embedding],
            n_results=k
        )

        return [{
            'id': results['ids'][0][i],
            'content': results['documents'][0][i],
            'metadata': results['metadatas'][0][i],
            'similarity': 1 - results['distances'][0][i]
        } for i in range(len(results['ids'][0]))]
```

## Configuracao

### Variaveis de Ambiente

```bash
# .env

# Producao (Supabase)
SUPABASE_URL=https://xxxxx.supabase.co
SUPABASE_KEY=eyJxxxxx

# Embeddings
OPENAI_API_KEY=sk-xxxxx

# Ambiente
VECTOR_STORE=supabase  # ou 'chroma' para dev
```

### Selecao Automatica

```python
# services/vector_store_factory.py

def get_vector_store():
    store_type = os.getenv('VECTOR_STORE', 'chroma')

    if store_type == 'supabase':
        from .vector_store import VectorStore
        return VectorStore()
    else:
        from .vector_store_dev import ChromaVectorStore
        return ChromaVectorStore()
```

## Performance

### Metricas

| Metrica | Valor |
|---------|-------|
| Tempo de busca (k=5) | ~50ms |
| Tempo de indexacao (por chunk) | ~200ms |
| Armazenamento por chunk | ~6KB |
| Total de chunks | ~270 |

### Otimizacoes

- Indice IVFFlat com 100 listas
- Cache de embeddings frequentes
- Batch insert para indexacao
- Connection pooling
