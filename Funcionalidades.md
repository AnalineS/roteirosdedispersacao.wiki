# Funcionalidades

## Visao Geral

A plataforma oferece multiplas funcionalidades educacionais integradas.

```
┌─────────────────────────────────────────────────────────────┐
│                    FUNCIONALIDADES                           │
├─────────────┬─────────────┬─────────────┬─────────────────────┤
│    Chat     │  Educacional│ Gamificacao │    Simulador       │
│  IA Dual    │   Modulos   │   Pontos    │  Medicamentos      │
└─────────────┴─────────────┴─────────────┴─────────────────────┘
```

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

- [Chat Interface](Funcionalidades-Chat)
- [Modulos Educacionais](Funcionalidades-Modulos)
- [Gamificacao](Funcionalidades-Gamificacao)
- [Simulador](Funcionalidades-Simulador)
