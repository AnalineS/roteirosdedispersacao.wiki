# Roteiro de Dispensacao

Plataforma educacional para orientacao sobre dispensacao de medicamentos para hanseniase, com dois assistentes de IA especializados.

## Navegacao

| Secao | Descricao |
|-------|-----------|
| [Arquitetura](Arquitetura) | Visao geral do sistema e stack |
| [Sistema de Personas](Sistema-de-Personas) | Dr. Gasnelio e Ga |
| [Sistema RAG](Sistema-RAG) | Base de conhecimento |
| [Busca PCDT](Sistema-de-Busca-PCDT) | Auto-sugestoes e filtros medicos |
| [Funcionalidades](Funcionalidades) | Chat, modulos, gamificacao |
| [Analytics](Analytics-e-Observabilidade) | GA4, Clarity, CIS |
| [Seguranca](Seguranca-e-Compliance) | LGPD, acessibilidade |
| [Testes](Testes-e-QA) | 15 tipos de testes |
| [Deploy](Deploy-e-CI-CD) | Cloud Run, Docker |
| [Desenvolvimento](Guia-de-Desenvolvimento) | Setup e padroes |
| [API Reference](API-Reference) | Endpoints |

## Stack

| Camada | Tecnologia |
|--------|------------|
| Frontend | Next.js 14 + React 19 + TypeScript |
| Backend | Flask 3.1 + Python 3.11 |
| AI | OpenRouter (Llama 3.2 + Kimie K2) |
| Vector DB | Supabase PostgreSQL + pgvector |
| Analytics | GA4 + Microsoft Clarity + CIS |
| Cloud | Google Cloud Run + Storage |
| Testes | Jest + Playwright + Pytest |

## Personas

**Dr. Gasnelio** - Farmaceutico clinico. Respostas tecnicas com citacoes.

**Ga** - Assistente empatico. Linguagem acessivel e acolhedora.

## Metricas

- 35+ rotas frontend
- 8 blueprints backend
- 15 tipos de testes
- 28 metodos de analytics (CIS)
- WCAG 2.1 AA
- LGPD compliance

## Links

- [Repositorio](https://github.com/AnalineS/roteirosdedispersacao)
- [Site](https://roteirosdedispensacao.com)
