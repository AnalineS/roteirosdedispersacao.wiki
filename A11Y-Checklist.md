# Checklist de Acessibilidade (WCAG 2.1 AA)

Guia para garantir conformidade com WCAG 2.1 AA em todas as páginas e componentes.

## Checklist para Pull Requests

### Headings (Hierarquia de Títulos)

- [ ] Página possui exatamente um `<h1>`
- [ ] Se H1 não é visual (chat), usar `className="sr-only"`
- [ ] Níveis de heading seguem sequência (H1 → H2 → H3, sem pular)
- [ ] Usar `PageHeading` component para H1 de página
- [ ] Usar `HierarchyHeading` component para seções

### ARIA Labels

- [ ] Todos os inputs possuem `aria-label` ou `<label>` associado
- [ ] Botões com ícone possuem `aria-label` descritivo
- [ ] Regiões dinâmicas usam `aria-live="polite"` ou `aria-live="assertive"`
- [ ] Estados de loading usam `role="status"` e `aria-busy="true"`
- [ ] Modais usam `role="dialog"` e `aria-modal="true"`
- [ ] Grupos de seleção usam `role="group"` ou `role="radiogroup"`

### Contraste de Cores

Use estas cores que passam WCAG AA (4.5:1 para texto normal):

| Uso | Cor | Hex | Contraste |
|-----|-----|-----|-----------|
| Texto primário | Gray 900 | `#0f172a` | 16.6:1 |
| Texto secundário | Gray 700 | `#374151` | 9.0:1 |
| Texto muted | Gray 500 | `#6b7280` | 5.0:1 |
| Link | Blue 600 | `#2563eb` | 4.7:1 |
| Erro | Red 600 | `#dc2626` | 4.5:1 |
| Sucesso | Green 700 | `#15803d` | 5.3:1 |
| Alerta | Amber 700 | `#b45309` | 4.5:1 |
| Info | Blue 600 | `#2563eb` | 4.7:1 |
| UnB Primary | Navy | `#003366` | 12.4:1 |

### Navegação por Teclado

- [ ] Todos elementos interativos acessíveis via Tab
- [ ] Focus visível em todos elementos (`:focus-visible`)
- [ ] Ordem de foco lógica e sequencial
- [ ] Skip link para conteúdo principal
- [ ] Escape fecha modais e menus
- [ ] Enter/Space ativa botões

### Formulários

- [ ] Cada input possui label associado via `htmlFor`/`id`
- [ ] Campos obrigatórios marcados com `aria-required="true"`
- [ ] Erros anunciados com `aria-invalid="true"` e `aria-describedby`
- [ ] Mensagens de erro descrevem como corrigir
- [ ] Autocomplete apropriado (`email`, `password`, etc.)

### Imagens e Mídia

- [ ] Imagens informativas possuem `alt` descritivo
- [ ] Imagens decorativas usam `alt=""` ou `aria-hidden="true"`
- [ ] Ícones com significado possuem `aria-label`
- [ ] Vídeos possuem legendas/transcrição

## Testes Automatizados

### Executar Testes A11Y

```bash
cd apps/frontend-nextjs
npm run test:a11y
```

### Testes Disponíveis

| Suite | Arquivo | Descrição |
|-------|---------|-----------|
| Pages | `pages.a11y.test.tsx` | Testa estrutura de páginas principais |
| Headings | `headings.a11y.test.tsx` | Valida hierarquia H1-H6 |
| Contrast | `contrast.a11y.test.tsx` | Valida ratios de contraste |

### Adicionar Teste para Nova Página

```tsx
import { render } from '@testing-library/react';
import { axe } from 'jest-axe';

describe('NovaPagina Accessibility', () => {
  it('should have no accessibility violations', async () => {
    const { container } = render(<NovaPagina />);
    const results = await axe(container);
    expect(results).toHaveNoViolations();
  });

  it('should have exactly one H1', () => {
    const { container } = render(<NovaPagina />);
    const h1s = container.querySelectorAll('h1');
    expect(h1s.length).toBe(1);
  });
});
```

## Componentes Acessíveis

### PageHeading

Use para o H1 principal de cada página:

```tsx
import { PageHeading } from '@/components/layout/PageHeading';

// Padrão
<PageHeading>Título da Página</PageHeading>

// Com subtítulo
<PageHeading subtitle="Descrição opcional">Título</PageHeading>

// Apenas para leitores de tela (chat, dashboard)
<PageHeading srOnly>Chat com Dr. Gasnelio</PageHeading>
```

### HierarchyHeading

Use para títulos de seção (H2, H3, H4):

```tsx
import { HierarchyHeading } from '@/components/layout/VisualHierarchyOptimizer';

<HierarchyHeading level="h2">Título da Seção</HierarchyHeading>
<HierarchyHeading level="h3">Subtítulo</HierarchyHeading>
```

### LoadingSpinner

Spinner com suporte a11y:

```tsx
import LoadingSpinner from '@/components/ui/LoadingSpinner';

// Com mensagem para leitores de tela
<LoadingSpinner message="Carregando dados..." />

// Com aria-label personalizado
<LoadingSpinner aria-label="Processando requisição" />
```

## Ferramentas de Validação

### Lighthouse

```bash
# Via Chrome DevTools
F12 → Lighthouse → Accessibility

# Meta: Score ≥ 95
```

### axe DevTools

Extensão para Chrome/Firefox que identifica problemas a11y em tempo real.

### Manual Testing

1. Navegar apenas com teclado (Tab, Enter, Escape)
2. Usar leitor de tela (NVDA, VoiceOver)
3. Aumentar zoom para 200%
4. Verificar em modo alto contraste

## Links Úteis

- [WCAG 2.1 Quick Reference](https://www.w3.org/WAI/WCAG21/quickref/)
- [axe Rules](https://dequeuniversity.com/rules/axe/)
- [jest-axe Documentation](https://github.com/nickcolley/jest-axe)

## Subpáginas

- [Arquitetura Frontend](Arquitetura-Frontend)
- [Funcionalidades](Funcionalidades)
