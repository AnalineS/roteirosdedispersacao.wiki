# Base de Conhecimento

## Fontes Primarias

### PCDT Hanseniase 2022

Protocolo Clinico e Diretrizes Terapeuticas do Ministerio da Saude.

**Arquivo**: `data/knowledge-base/hanseniase.md`

**Conteudo**:
- Definicao e classificacao
- Diagnostico clinico e laboratorial
- Esquemas terapeuticos (PB e MB)
- Tratamento de reacoes
- Alta por cura
- Vigilancia epidemiologica

### Roteiro Basico

Guia simplificado para dispensacao.

**Arquivo**: `data/knowledge-base/roteiro_hanseniase_basico.md`

**Conteudo**:
- Fluxo de atendimento
- Checklist de dispensacao
- Orientacoes ao paciente
- Retorno mensal

## Dados Estruturados

### clinical_taxonomy.json

```json
{
  "formas_clinicas": {
    "indeterminada": {
      "descricao": "Forma inicial",
      "caracteristicas": ["manchas hipocromicas", "alteracao sensibilidade"]
    },
    "tuberculoide": {
      "descricao": "Forma localizada",
      "caracteristicas": ["placas bem definidas", "nervos espessados"]
    },
    "dimorfa": {
      "descricao": "Forma intermediaria",
      "caracteristicas": ["lesoes variadas", "instabilidade imunologica"]
    },
    "virchowiana": {
      "descricao": "Forma disseminada",
      "caracteristicas": ["infiltracao difusa", "nodulos", "madarose"]
    }
  }
}
```

### dosing_protocols.json

```json
{
  "paucibacilar": {
    "duracao_meses": 6,
    "medicamentos": {
      "rifampicina": {
        "dose_adulto": "600mg",
        "frequencia": "mensal supervisionada"
      },
      "dapsona": {
        "dose_adulto": "100mg",
        "frequencia": "diaria autoadministrada"
      }
    }
  },
  "multibacilar": {
    "duracao_meses": 12,
    "medicamentos": {
      "rifampicina": {
        "dose_adulto": "600mg",
        "frequencia": "mensal supervisionada"
      },
      "dapsona": {
        "dose_adulto": "100mg",
        "frequencia": "diaria autoadministrada"
      },
      "clofazimina": {
        "dose_adulto": "300mg mensal + 50mg diario",
        "frequencia": "mensal supervisionada + diaria"
      }
    }
  }
}
```

### dispensing_workflow.json

```json
{
  "etapas": [
    {
      "ordem": 1,
      "nome": "Acolhimento",
      "acoes": [
        "Identificar paciente",
        "Verificar ficha de acompanhamento",
        "Confirmar retorno mensal"
      ]
    },
    {
      "ordem": 2,
      "nome": "Avaliacao",
      "acoes": [
        "Perguntar sobre efeitos adversos",
        "Verificar adesao ao tratamento",
        "Avaliar sinais de reacao"
      ]
    },
    {
      "ordem": 3,
      "nome": "Dispensacao",
      "acoes": [
        "Entregar cartela do mes",
        "Administrar dose supervisionada",
        "Registrar no prontuario"
      ]
    },
    {
      "ordem": 4,
      "nome": "Orientacao",
      "acoes": [
        "Reforcar importancia da adesao",
        "Orientar sobre efeitos esperados",
        "Agendar proximo retorno"
      ]
    }
  ]
}
```

### pharmacovigilance_guidelines.json

```json
{
  "efeitos_adversos": {
    "rifampicina": {
      "comuns": ["urina avermelhada", "nausea"],
      "graves": ["hepatotoxicidade", "trombocitopenia"],
      "monitoramento": "TGO/TGP se sintomas"
    },
    "dapsona": {
      "comuns": ["anemia leve", "metahemoglobinemia leve"],
      "graves": ["sindrome de hipersensibilidade", "agranulocitose"],
      "monitoramento": "Hemograma se sintomas"
    },
    "clofazimina": {
      "comuns": ["pigmentacao cutanea", "ictiose"],
      "graves": ["dor abdominal intensa"],
      "monitoramento": "Clinico"
    }
  },
  "alertas": {
    "talidomida": {
      "contraindicacao_absoluta": "Mulheres em idade fertil sem contracepcao",
      "programa_obrigatorio": "Termo de consentimento"
    }
  }
}
```

## Indexacao

### Processo de Chunking

```python
def chunk_document(content: str, chunk_size: int = 500, overlap: int = 50):
    chunks = []
    start = 0

    while start < len(content):
        end = start + chunk_size
        chunk = content[start:end]

        # Ajustar para nao cortar palavras
        if end < len(content):
            last_space = chunk.rfind(' ')
            if last_space > chunk_size * 0.8:
                chunk = chunk[:last_space]
                end = start + last_space

        chunks.append({
            'content': chunk.strip(),
            'start_index': start,
            'end_index': end
        })

        start = end - overlap

    return chunks
```

### Metadados

Cada chunk armazena:

| Campo | Descricao |
|-------|-----------|
| content | Texto do chunk |
| source | Arquivo de origem |
| section | Secao do documento |
| page | Pagina (se PDF) |
| chunk_index | Indice do chunk |
| embedding | Vetor 1536 dimensoes |
