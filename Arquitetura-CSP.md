# Arquitetura CSP

Content Security Policy (CSP) do frontend da plataforma Roteiro de Dispensacao.

## Visao Geral

O CSP e gerenciado exclusivamente pelo `middleware.ts` utilizando um modulo de configuracao compartilhado em `src/lib/csp/cspConfig.ts`. Este modulo e a unica fonte de verdade para todas as diretivas CSP.

```
┌──────────────────────────────────────────────────────────┐
│                  ARQUITETURA CSP                          │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  src/lib/csp/cspConfig.ts   (modulo compartilhado)       │
│         │                                                 │
│         ▼                                                 │
│  middleware.ts              (define header CSP por req)   │
│         │                                                 │
│         ├──► Paginas HTML   (CSP completo aplicado)       │
│         └──► /api/*         (nao passa pelo middleware)   │
│                                                           │
│  next.config.js headers()   (apenas headers nao-CSP)     │
│         │                                                 │
│         └──► _next/static/  (X-Content-Type-Options etc)  │
│         └──► _next/image/                                 │
│                                                           │
│  /api/csp-report            (endpoint de violacoes)       │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

## Por que middleware e nao next.config.js?

- Middleware roda por request, permitindo CSP dinamico por ambiente (dev/staging/producao)
- O dominio da API varia por ambiente e e injetado dinamicamente
- `next.config.js` `headers()` e estatico e era sobrescrito pelo middleware para rotas de pagina
- Headers nao-CSP (X-Content-Type-Options, HSTS, etc.) permanecem em `next.config.js` para assets estaticos que nao passam pelo middleware (`_next/static/`, `_next/image/`)

## Por que `'unsafe-inline'` e necessario

Next.js App Router gera tags `<script>` inline para dados RSC (`self.__next_f.push([...])`). Esses scripts nao recebem nonces automaticamente do framework. Alem disso:

- `GoogleAnalytics.tsx` e `MicrosoftClarity.tsx` usam `dangerouslySetInnerHTML` para configuracao de analytics
- `layout.tsx` contem script inline de remocao da tela de loading
- 5 componentes de acessibilidade injetam elementos `<style>` dinamicamente via `document.createElement('style')`

Remover `'unsafe-inline'` exigiria suporte nativo a nonces no Next.js RSC, indisponivel no Next.js 14/15.

## Allowlist de Dominios

| Diretiva | Dominios | Justificativa |
|----------|----------|---------------|
| `script-src` | `'self' 'unsafe-inline'`, googletagmanager.com, clarity.ms | Hidratacao RSC + scripts de analytics |
| `style-src` | `'self' 'unsafe-inline'`, fonts.googleapis.com | Estilos dinamicos + CSS do Google Fonts |
| `font-src` | `'self' data:`, fonts.googleapis.com, fonts.gstatic.com | Arquivos de fontes do Google Fonts |
| `img-src` | `'self' data: blob: https:` | Imagens medicas, geracao PDF, data URIs |
| `connect-src` | `'self'`, dominio API, `*.roteirosdispensacao.com.br`, GA, Clarity | Chamadas API + beacons analytics |
| `frame-src` | `'none'` | Bloqueia todos os iframes |
| `object-src` | `'none'` | Bloqueia plugins (Flash, Java) |
| `frame-ancestors` | `'none'` | Impede embedding em outros sites |
| `base-uri` | `'self'` | Previne sequestro de base tag |
| `form-action` | `'self'` | Restringe submissao de formularios |

### Adicoes apenas em desenvolvimento

- `'unsafe-eval'` em `script-src` (necessario para HMR/Fast Refresh do Next.js)
- `ws:` e `wss:` em `connect-src` (WebSocket para hot reload)
- `upgrade-insecure-requests` e omitido em desenvolvimento

## Como adicionar um novo dominio externo

1. Editar `src/lib/csp/cspConfig.ts`
2. Adicionar o dominio na categoria apropriada em `CSP_DOMAINS` (ou criar nova categoria)
3. Referenciar em `buildCspDirectives()` na diretiva correta
4. Executar `npm run test:security` para verificar testes
5. Executar `npm run validate:csp` para validar CSP de producao
6. Deploy em staging (branch `hml`) e verificar no DevTools:
   - Sem erros CSP no Console
   - Novo recurso carrega no tab Network
7. Verificar logs de `/api/csp-report` para violacoes
8. Merge para `main` para producao

## Reporte de Violacoes

Violacoes CSP sao reportadas para `/api/csp-report` (staging e producao).

- Aceita formato legado `application/csp-report` e Reporting API v1 `application/reports+json`
- Registra JSON estruturado para stdout (Cloud Run / Cloud Logging)
- Campos registrados: `blocked-uri`, `violated-directive`, `document-uri`, `source-file`, `line-number`
- Nenhum dado de paciente e incluido nos reports CSP (apenas URIs e nomes de diretivas)

O header `Reporting-Endpoints` e definido pelo middleware para suporte ao Chrome 96+.

## Consideracoes LGPD / Medicas

- Google Analytics configurado com `anonymize_ip: true` e `allow_google_signals: false`
- `frame-ancestors 'none'` impede a aplicacao medica de ser incorporada em outros sites
- `object-src 'none'` bloqueia todos os plugins
- Reports de violacao CSP contem zero dados de pacientes
- `connect-src` restringe conexoes apenas a dominios proprios + analytics

## Gate de Seguranca CI/CD

O pipeline de deploy inclui duas etapas de validacao antes do build Docker:

1. **`npm run validate:csp`** - Valida string CSP de producao contra diretivas obrigatorias, verifica wildcards perigosos, confirma dominios externos permitidos
2. **`npm run test:security`** - Executa todos os testes unitarios e de integracao relacionados a CSP

Ambos devem passar para o deploy do frontend prosseguir.

## Procedimentos de Rollback

### Imediato (modo report-only)

Em `middleware.ts`, trocar o nome do header de `Content-Security-Policy` para `Content-Security-Policy-Report-Only`. O CSP reportara violacoes sem bloquear recursos.

### Rollback completo

```bash
git revert <commit-hash>
git push origin main
```

### Rollout progressivo

1. Deploy em staging (branch `hml`) primeiro
2. Verificar no DevTools: sem erros CSP, pagina carrega corretamente
3. Verificar Cloud Logging para violacoes em `/api/csp-report`
4. Merge para `main` para producao
5. Monitorar logs do Cloud Run por 24h

## Mapa de Arquivos

| Arquivo | Funcao |
|---------|--------|
| `src/lib/csp/cspConfig.ts` | Modulo CSP compartilhado (unica fonte de verdade) |
| `middleware.ts` | Define header CSP por request usando o modulo compartilhado |
| `next.config.js` | Apenas headers nao-CSP (para assets estaticos) |
| `src/app/api/csp-report/route.ts` | Endpoint de reporte de violacoes |
| `src/lib/csp/__tests__/cspConfig.test.ts` | Testes unitarios do modulo CSP |
| `src/__tests__/middleware-csp.test.ts` | Testes de integracao do middleware CSP |
| `src/app/api/csp-report/__tests__/route.test.ts` | Testes do endpoint de reporte |
| `scripts/validate-csp.js` | Script de validacao CI/CD |

## Links Relacionados

- [[Seguranca e Compliance]]
- [[Arquitetura Frontend]]
- [[Deploy e CI CD]]
- [[Testes e QA]]
