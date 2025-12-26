# Funcionalidades

## Visao Geral

A plataforma oferece multiplas funcionalidades educacionais integradas.

```
┌───────────────────────────────────────────────────────────────────────┐
│                         FUNCIONALIDADES                                │
├───────────┬───────────┬───────────┬───────────┬───────────────────────┤
│   Busca   │   Chat    │ Educacional│ Gamificacao│    Simulador        │
│   PCDT    │  IA Dual  │   Modulos  │   Pontos   │  Medicamentos       │
└───────────┴───────────┴───────────┴───────────┴───────────────────────┘
```

## Busca PCDT

Sistema de busca inteligente baseado na taxonomia clinica (PCDT).

### Recursos

- Auto-sugestoes ao digitar (300ms debounce)
- Matching de sinonimos (rifampicina → rifampin, RIF)
- Filtros por categoria medica (chips)
- Destaque de termos nos resultados
- Navegacao por teclado (WCAG 2.1 AA)

### Categorias de Filtro

| Categoria | Descricao |
|-----------|-----------|
| Dosagem | Posologia e doses por peso |
| Contraindicacoes | Situacoes de risco |
| Efeitos | Reacoes adversas |
| Interacoes | Medicamentos incompativeis |
| Populacoes | Gestante, pediatrico, etc |
| Medicamentos | rifampicina, clofazimina, dapsona |

### Variantes

| Variante | Local | Recursos |
|----------|-------|----------|
| header | Navegacao global | Compacta, sem chips, max 5 sugestoes |
| chat | Interface de chat | Apenas sugestoes, contexto persona |
| page | /search | Completa, chips, 20 resultados |

Para mais detalhes: [Sistema de Busca PCDT](Sistema-de-Busca-PCDT)

## Chat Conversacional

Interface de conversa com dois assistentes de IA.

### Recursos

- Selecao de persona (Dr. Gasnelio ou Ga)
- Historico de conversas
- Respostas baseadas em RAG
- Validacao de qualidade
- Suporte a multiplas sessoes

### Fluxo

```
Usuario → Seleciona Persona → Envia Mensagem
                                    ↓
                            RAG Retrieval
                                    ↓
                            LLM Generation
                                    ↓
                            Validacao
                                    ↓
                            Resposta
```

## Modulos Educacionais

### Estrutura

| Modulo | Conteudo |
|--------|----------|
| Introducao | O que e hanseniase |
| Diagnostico | Identificacao e classificacao |
| Tratamento PB | Esquema paucibacilar |
| Tratamento MB | Esquema multibacilar |
| Reacoes | Identificacao e manejo |
| Dispensacao | Fluxo de atendimento |
| Farmacovigilancia | Monitoramento |

### Recursos

- Conteudo progressivo
- Quiz ao final de cada modulo
- Tracking de progresso
- Certificado de conclusao

## Sistema de Gamificacao

### Pontuacao

| Acao | Pontos |
|------|--------|
| Completar modulo | 100 |
| Acertar quiz | 10 por questao |
| Login diario | 5 |
| Interacao chat | 2 |

### Conquistas

| Conquista | Criterio |
|-----------|----------|
| Primeiro Passo | Completar primeiro modulo |
| Estudioso | Completar 5 modulos |
| Expert | Completar todos os modulos |
| Curioso | 10 perguntas no chat |
| Dedicado | 7 dias consecutivos |

### Niveis

| Nivel | Pontos |
|-------|--------|
| Iniciante | 0-100 |
| Aprendiz | 101-500 |
| Conhecedor | 501-1000 |
| Especialista | 1001+ |

## Simulador de Medicamentos

### Funcionalidades

- Calculo de doses por peso
- Visualizacao de esquemas
- Cronograma de tratamento
- Alertas de interacoes

### Interface

```
┌─────────────────────────────────────┐
│  SIMULADOR DE DOSES                 │
├─────────────────────────────────────┤
│  Classificacao: [PB] [MB]           │
│  Peso: [____] kg                    │
│  Idade: [____] anos                 │
├─────────────────────────────────────┤
│  RESULTADO:                         │
│  Rifampicina: 600mg mensal          │
│  Dapsona: 100mg diaria              │
│  Clofazimina: 300mg + 50mg          │
└─────────────────────────────────────┘
```

## Subpaginas

- [Busca PCDT](Sistema-de-Busca-PCDT)
- [Chat Interface](Funcionalidades-Chat)
- [Modulos Educacionais](Funcionalidades-Modulos)
- [Gamificacao](Funcionalidades-Gamificacao)
- [Simulador](Funcionalidades-Simulador)
