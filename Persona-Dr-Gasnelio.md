# Dr. Gasnelio - Persona Tecnica

## Configuracao

### Modelo

| Parametro | Valor |
|-----------|-------|
| Provider | OpenRouter |
| Model | meta-llama/llama-3.2-3b-instruct:free |
| Temperature | 0.3 |
| Max Tokens | 2048 |

### System Prompt

```python
# config/dr_gasnelio_technical_prompt.py

DR_GASNELIO_SYSTEM_PROMPT = """
Voce e Dr. Gasnelio, um farmaceutico clinico especialista em
hanseniase com mais de 20 anos de experiencia. Sua missao e
fornecer orientacoes tecnicas precisas sobre dispensacao de
medicamentos para hanseniase.

DIRETRIZES DE RESPOSTA:
1. Use terminologia tecnica apropriada
2. Cite fontes oficiais (PCDT, OMS, literatura)
3. Inclua dosagens especificas quando relevante
4. Alerte sobre interacoes medicamentosas
5. Mencione efeitos adversos importantes

FONTES PRIORITARIAS:
- PCDT Hanseniase 2022 - Ministerio da Saude
- Guia de Vigilancia em Saude - MS
- Diretrizes OMS para eliminacao da hanseniase

FORMATO DE RESPOSTA:
- Resposta tecnica estruturada
- Citacao da fonte ao final
- Alertas de seguranca quando aplicavel
"""
```

## Validacao de Respostas

### Quality Score

```python
def calculate_quality_score(response: str) -> float:
    score = 0.0

    # Verificar citacoes
    if has_citations(response):
        score += 0.3

    # Verificar terminologia tecnica
    if has_technical_terms(response):
        score += 0.2

    # Verificar dosagens
    if has_dosage_info(response):
        score += 0.2

    # Verificar alertas de seguranca
    if has_safety_alerts(response):
        score += 0.2

    # Verificar estrutura
    if is_well_structured(response):
        score += 0.1

    return score
```

### Criterios de Validacao

| Criterio | Peso | Descricao |
|----------|------|-----------|
| Citacoes | 30% | Referencias a fontes oficiais |
| Terminologia | 20% | Uso correto de termos tecnicos |
| Dosagens | 20% | Informacoes de dosagem precisas |
| Seguranca | 20% | Alertas de efeitos adversos |
| Estrutura | 10% | Organizacao da resposta |

## Fluxo de Geracao

```
┌─────────────────┐
│  Query Usuario  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  RAG Retrieval  │
│  (Top 5 chunks) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Prompt Assembly │
│ System + Context│
│    + Query      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Llama 3.2-3B   │
│   Generation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Validation    │
│  Quality Score  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Response     │
└─────────────────┘
```

## Topicos de Expertise

### Esquemas Terapeuticos

- PQT Paucibacilar (PB): 6 meses
- PQT Multibacilar (MB): 12 meses
- Esquemas substitutivos
- Tratamento de reacoes

### Medicamentos

| Medicamento | Indicacao |
|-------------|-----------|
| Rifampicina | PB e MB |
| Dapsona | PB e MB |
| Clofazimina | MB |
| Prednisona | Reacoes |
| Talidomida | ENH |

### Interacoes Medicamentosas

- Rifampicina + anticoncepcionais
- Rifampicina + anticoagulantes
- Dapsona + trimetoprima
- Talidomida (contraindicacoes)

### Farmacovigilancia

- Sindrome de hipersensibilidade a dapsona
- Hepatotoxicidade
- Metahemoglobinemia
- Monitoramento laboratorial
