# Funcionalidades

## Visao Geral

A plataforma oferece multiplas funcionalidades educacionais integradas.

```
┌───────────────────────────────────────────────────────────────────────────────────┐
│                              FUNCIONALIDADES                                       │
├───────────┬───────────┬───────────┬───────────┬───────────┬───────────┬──────────┤
│   Busca   │   Chat    │ Educacional│ Gamificacao│ Simulador │ Certificacao│Feedback│
│   PCDT    │  IA Dual  │   Modulos  │   Pontos   │Medicamentos│  Programa │  CIS   │
│           │ + Upload  │            │  + Backend │ + History  │  + Backend │        │
└───────────┴───────────┴───────────┴───────────┴───────────┴───────────┴──────────┘
```

## Busca PCDT

Sistema de busca inteligente baseado na taxonomia clinica (PCDT).

### Recursos

- Auto-sugestoes ao digitar (300ms debounce)
- Matching de sinonimos (rifampicina -> rifampin, RIF)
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
- Coleta de feedback integrada
- **Upload de arquivos** (imagens PNG/JPG/WEBP e PDFs ate 5MB) com OCR

### Fluxo

```
Usuario -> Seleciona Persona -> Envia Mensagem (+ Arquivo opcional)
                                    |
                            [OCR se arquivo anexado]
                                    |
                            RAG Retrieval
                                    |
                            LLM Generation
                                    |
                            Validacao
                                    |
                            Resposta
                                    |
                            Feedback (CIS)
```

### Upload de Arquivos

| Propriedade | Valor |
|-------------|-------|
| Tipos aceitos | PNG, JPG, WEBP, PDF |
| Tamanho maximo | 5MB |
| Processamento | OCR via MultimodalProcessor (EasyOCR + Tesseract) |
| Limite de texto | 2000 caracteres extraidos |

```
Arquivo -> Validacao (tipo + tamanho) -> Base64 -> Backend OCR -> Texto extraido -> Contexto RAG
```

Para mais detalhes: [Chat Interface](Funcionalidades-Chat)

## Notificacoes (Toast)

A plataforma utiliza toast notifications para feedback ao usuario (sem `alert()` nativo):

```typescript
window.dispatchEvent(new CustomEvent('show-error-toast', {
  detail: { message: 'Mensagem', severity: 'info' }
}));
```

Severidades: `success`, `info`, `warning`, `error`.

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

### Backend API

9 endpoints em `/api/v1/gamification/*`, todos com JWT auth:

| Endpoint | Metodo | Descricao |
|----------|--------|-----------|
| `/progress/:userId` | GET | Progresso do usuario (XP, nivel, casos) |
| `/achievements/:userId` | GET | Achievements desbloqueados |
| `/leaderboard` | GET | Top usuarios por XP |
| `/quiz` | POST | Submeter resposta de quiz |
| `/notifications` | GET | Notificacoes de gamificacao |
| `/sync` | POST | Sincronizar progresso local |
| `/certification-progress` | GET | Progresso para certificacao |
| `/progress` | POST | Atualizar progresso |
| `/achievements/unlock` | POST | Desbloquear achievement |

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

Para mais detalhes: [Gamificacao](Funcionalidades-Gamificacao)

## Simulador de Medicamentos

### Funcionalidades

- Calculo de doses por peso
- Visualizacao de esquemas
- Cronograma de tratamento
- Alertas de interacoes
- **Persistencia de session history** em localStorage (max 50 sessoes)
- Export PDF real (jsPDF) com dados do calculo
- Export PDF do timeline de tratamento PQT-U
- Envio por email via backend

### Interface

```
+-------------------------------------+
|  SIMULADOR DE DOSES                 |
+-------------------------------------+
|  Classificacao: [PB] [MB]           |
|  Peso: [____] kg                    |
|  Idade: [____] anos                 |
+-------------------------------------+
|  RESULTADO:                         |
|  Rifampicina: 600mg mensal          |
|  Dapsona: 100mg diaria              |
|  Clofazimina: 300mg + 50mg          |
+-------------------------------------+
|  [Download PDF] [Enviar Email]      |
+-------------------------------------+
```

### Persistencia

| Propriedade | Valor |
|-------------|-------|
| Storage | localStorage |
| Key | `simulador_session_history` |
| Limite | 50 sessoes mais recentes |
| Dados | CaseSession[] com Date hydration |

### Exports Reais (PDF/CSV)

| Componente | Formato | Descricao |
|------------|---------|-----------|
| BasicCalculator | PDF | Resultado de dosagem com dados do paciente |
| AdvancedCalculator | PDF | Calculo detalhado + email |
| ExportOptions | PDF/Email | Opcoes de export com progresso |
| InteractiveTimeline | PDF | Relatorio completo do tratamento PQT-U |
| CertificateGenerator | PDF | Certificado de conclusao educacional |
| MasterDashboard | CSV | Export de relatorio de analytics |
| AdminAnalyticsDashboard | CSV/PDF | Export de metricas administrativas |

Todos os exports usam `jsPDF` para geracao real de PDF. Nenhum arquivo .txt placeholder.

## Sistema de Certificacao

### Funcionalidades

- Progresso rastreado via gamification API
- Verificacao de elegibilidade por criterios (score, casos, categorias)
- Geracao de certificados PDF com QR code
- Verificacao de autenticidade

### Criterios

| Criterio | Valor |
|----------|-------|
| Score minimo | 80% |
| Casos obrigatorios | 4 de 5 |
| Categorias obrigatorias | pediatrico, adulto, gravidez |
| Prazo | 90 dias |
| Tentativas por caso | Max 3 |

### Backend

`GET /api/v1/gamification/certification-progress` retorna:
- Status: `not_started`, `in_progress`, `eligible`, `certified`
- Casos completados com scores detalhados
- Areas fortes e areas de melhoria
- Casos recomendados

## Sistema de Feedback (CIS)

Sistema interno de melhoria continua com 28 metodos.

### Tipos de Feedback

| Tipo | Descricao |
|------|-----------|
| Usability Rating | Facilidade, navegacao, design |
| Content Quality | Precisao, relevancia, clareza |
| Learning Effectiveness | Engajamento, retencao |
| Technical Issues | Bugs, performance |
| Suggestions | Melhorias propostas |

### Recursos

- Coleta automatica de dados comportamentais
- Analise de sentimento (PT-BR)
- Identificacao de temas
- Segmentacao por device/userType/persona
- Analise de tendencias
- A/B Testing framework

### Dashboards

| Rota | Descricao |
|------|-----------|
| `/admin` | Dashboard principal com atividade recente real |
| `/admin/analytics` | Dashboard com metricas e usuarios em tempo real |
| `/admin/analytics/master` | Master dashboard |

Para mais detalhes: [Analytics e Observabilidade](Analytics-e-Observabilidade)

## Validacao Medica

`POST /api/v1/validate/medical` usa `MedicalResponseValidator`:
- Validacao baseada em regras (nao mais hardcoded)
- Scores reais de precisao medica, qualidade de citacoes e seguranca
- Avalia conteudo recebido contra criterios farmaceuticos

## Subpaginas

- [Busca PCDT](Sistema-de-Busca-PCDT)
- [Chat Interface](Funcionalidades-Chat)
- [Modulos Educacionais](Funcionalidades-Modulos)
- [Gamificacao](Funcionalidades-Gamificacao)
- [Simulador](Funcionalidades-Simulador)
- [Certificacao](Funcionalidades-Certificacao)
- [Analytics](Analytics-e-Observabilidade)
- [Upload de Arquivos](Funcionalidades-Upload-Arquivos)
