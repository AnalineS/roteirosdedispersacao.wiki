# Testes e QA

## 15 Tipos de Testes

A plataforma utiliza 15 categorias de testes automatizados.

```
┌─────────────────────────────────────────────────────────────┐
│                    TESTING PYRAMID                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│                    ┌─────────┐                               │
│                    │   E2E   │  Playwright                   │
│                    └────┬────┘                               │
│               ┌─────────┴─────────┐                          │
│               │    Integration    │  Jest + API              │
│               └─────────┬─────────┘                          │
│          ┌──────────────┴──────────────┐                     │
│          │           Unit              │  Jest + Pytest      │
│          └─────────────────────────────┘                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Categorias de Testes

### Frontend (Next.js)

| # | Tipo | Ferramenta | Diretorio |
|---|------|------------|-----------|
| 1 | Unit | Jest | tests/unit/ |
| 2 | Integration | Jest | tests/integration/ |
| 3 | E2E | Playwright | tests/e2e/ |
| 4 | Accessibility | Jest-axe | tests/accessibility/ |
| 5 | Performance | Lighthouse | tests/performance/ |
| 6 | Visual | Playwright | tests/visual/ |
| 7 | Personas | Jest | tests/personas/ |
| 8 | Consistency | Jest | tests/consistency/ |
| 9 | Cache | Jest | tests/cache/ |
| 10 | Clinical QA | Jest | tests/clinicalCasesQA.test.ts |
| 11 | Dose Calculator | Jest | tests/doseCalculatorQA.test.ts |
| 12 | Interactive | Jest | tests/interactiveComponentsQA.test.ts |
| 13 | Security/CSP | Jest | src/lib/csp/__tests__/, src/__tests__/middleware-csp.test.ts |

### Backend (Flask)

| # | Tipo | Ferramenta | Diretorio |
|---|------|------------|-----------|
| 13 | Unit | Pytest | tests/unit/ |
| 14 | Integration | Pytest | tests/integration/ |
| 15 | Security | Bandit | - |

## Comandos

### Frontend

```bash
# Todos os testes
npm run test

# Por categoria
npm run test:unit
npm run test:integration
npm run test:e2e
npm run test:a11y
npm run test:performance
npm run test:security

# Validacao CSP (CI/CD)
npm run validate:csp

# Coverage
npm run test:coverage

# Watch mode
npm run test:watch
```

### Backend

```bash
# Todos os testes
pytest

# Por categoria
pytest tests/unit/
pytest tests/integration/

# Coverage
pytest --cov=apps/backend --cov-report=html

# Seguranca
bandit -r apps/backend/
```

## Exemplos de Testes

### Unit Test (Component)

```typescript
// tests/unit/PersonaCard.test.tsx

describe('PersonaCard', () => {
  it('renders persona information', () => {
    const persona = {
      id: 'dr-gasnelio',
      name: 'Dr. Gasnelio',
      description: 'Farmaceutico clinico'
    };

    render(<PersonaCard persona={persona} onSelect={jest.fn()} />);

    expect(screen.getByText('Dr. Gasnelio')).toBeInTheDocument();
    expect(screen.getByText('Farmaceutico clinico')).toBeInTheDocument();
  });

  it('calls onSelect when clicked', () => {
    const onSelect = jest.fn();
    render(<PersonaCard persona={mockPersona} onSelect={onSelect} />);

    fireEvent.click(screen.getByRole('button'));

    expect(onSelect).toHaveBeenCalledTimes(1);
  });
});
```

### Integration Test (API)

```typescript
// tests/integration/chat.test.ts

describe('Chat API Integration', () => {
  it('sends message and receives response', async () => {
    const response = await fetch('/api/v1/chat', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        message: 'Qual a dose de rifampicina?',
        persona: 'dr-gasnelio'
      })
    });

    const data = await response.json();

    expect(response.status).toBe(200);
    expect(data.message).toBeDefined();
    expect(data.persona).toBe('dr-gasnelio');
  });
});
```

### Accessibility Test

```typescript
// tests/accessibility/chat.test.tsx

describe('Chat Accessibility', () => {
  it('has no accessibility violations', async () => {
    const { container } = render(<ChatInterface />);
    const results = await axe(container);

    expect(results).toHaveNoViolations();
  });

  it('supports keyboard navigation', () => {
    render(<ChatInterface />);

    const input = screen.getByRole('textbox');
    const button = screen.getByRole('button', { name: /enviar/i });

    input.focus();
    expect(document.activeElement).toBe(input);

    userEvent.tab();
    expect(document.activeElement).toBe(button);
  });
});
```

### Clinical QA Test

```typescript
// tests/clinicalCasesQA.test.ts

describe('Clinical Cases QA', () => {
  it('validates PB dosing information', () => {
    const response = generateResponse('dose rifampicina PB', 'dr-gasnelio');

    expect(response).toContain('600mg');
    expect(response).toContain('mensal');
    expect(response).toContain('supervisionada');
  });

  it('validates MB dosing information', () => {
    const response = generateResponse('dose clofazimina MB', 'dr-gasnelio');

    expect(response).toContain('300mg');
    expect(response).toContain('50mg');
  });
});
```

### E2E Test (Playwright)

```typescript
// tests/e2e/chat-flow.spec.ts

test.describe('Chat Flow', () => {
  test('complete chat interaction', async ({ page }) => {
    await page.goto('/');

    // Selecionar persona
    await page.click('[data-testid="persona-dr-gasnelio"]');

    // Navegar para chat
    await page.waitForURL('/chat*');

    // Enviar mensagem
    await page.fill('[data-testid="message-input"]', 'Ola');
    await page.click('[data-testid="send-button"]');

    // Verificar resposta
    await expect(page.locator('[data-testid="assistant-message"]'))
      .toBeVisible({ timeout: 10000 });
  });
});
```

## E2E: Chat Usability & Accuracy (Novo - 2026-02-12)

Arquivo: `tests/e2e/chat-usability-accuracy.spec.ts`

Suite Playwright com 12 grupos de testes cobrindo usabilidade e acuracia do chat:

| # | Suite | Testes | Foco |
|---|-------|--------|------|
| 1 | Chat Page Structure | 4 | Renderizacao, header, input, acessibilidade |
| 2 | Persona Selection | 4 | Selecao visual, troca de persona, highlights |
| 3 | Empty State & Suggestions | 3 | Perguntas-exemplo por persona, click-to-send |
| 4 | Message Sending Flow | 4 | Envio, exibicao, feedback visual, scroll |
| 5 | Character Limits | 3 | Limite 2000, warning 1600, critico 1900 |
| 6 | Textarea Behavior | 3 | Multi-linha, Enter envia, Shift+Enter quebra |
| 7 | Attachment Preview | 4 | Chip visual, remocao, tipos invalidos, tamanho |
| 8 | Accessibility | 4 | ARIA labels, teclado, contrast, screen reader |
| 9 | Response Accuracy | 5 | PQT-U, rifampicina, escopo, persona-specific |
| 10 | Feedback Widget | 3 | Thumbs up/down, submit, API call real |
| 11 | Edge Cases | 3 | Mensagem vazia, caracteres especiais, reconexao |
| 12 | Mobile Responsiveness | 3 | Layout, teclado virtual, swipe |

Execucao:
```bash
npx playwright test tests/e2e/chat-usability-accuracy.spec.ts --project=chromium
```

---

## Coverage

### Metas

| Metrica | Meta | Atual |
|---------|------|-------|
| Statements | 80% | 85% |
| Branches | 75% | 78% |
| Functions | 80% | 82% |
| Lines | 80% | 85% |

### Relatorio

```bash
# Gerar relatorio HTML
npm run test:coverage

# Visualizar
open coverage/lcov-report/index.html
```

## CI/CD Integration

### GitHub Actions

```yaml
# .github/workflows/test.yml

name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm run test:coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v3
```

## Quality Gates

### Pre-commit

- Lint (ESLint)
- Type check (TypeScript)
- Unit tests afetados

### Pre-deploy (Frontend)

- Validacao CSP (`npm run validate:csp`)
- Testes de seguranca (`npm run test:security`)
- Ambos executam antes do build Docker no pipeline CI/CD
- Detalhes em [[Arquitetura CSP]] e [[Deploy e CI CD]]

### Pre-merge

- Todos os testes
- Coverage >= 80%
- Security scan
- Accessibility audit
