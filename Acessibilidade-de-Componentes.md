# Acessibilidade de Componentes

Padrões ARIA, navegação por teclado e suporte a tecnologias assistivas para conformidade WCAG 2.1 AA.

## Fundamentos

### Princípios WCAG 2.1

| Princípio | Descrição | Aplicação |
|-----------|-----------|-----------|
| **Perceptível** | Informação apresentável de formas alternativas | Alt text, contraste, legendas |
| **Operável** | Interface navegável por diferentes meios | Teclado, tempo suficiente |
| **Compreensível** | Conteúdo e operação previsíveis | Linguagem clara, consistência |
| **Robusto** | Compatível com tecnologias assistivas | ARIA, HTML semântico |

### Critérios de Sucesso Obrigatórios (Nível AA)

- 1.4.3 Contraste mínimo 4.5:1 (texto normal)
- 1.4.4 Redimensionamento até 200% sem perda
- 2.1.1 Toda funcionalidade via teclado
- 2.4.6 Cabeçalhos e rótulos descritivos
- 3.1.1 Idioma da página definido

## Padrões ARIA por Tipo de Componente

### Botões

```tsx
// Botão com ação
<button
  type="button"
  aria-label="Enviar mensagem para Dr. Gasnelio"
  aria-pressed={isActive}
  disabled={isLoading}
>
  {isLoading ? 'Enviando...' : 'Enviar'}
</button>

// Botão de ícone (sem texto visível)
<button
  type="button"
  aria-label="Fechar modal"
  className="icon-button"
>
  <XIcon aria-hidden="true" />
</button>
```

### Formulários

```tsx
// Campo de texto com validação
<div>
  <label htmlFor="pergunta" id="pergunta-label">
    Sua pergunta sobre hanseníase
  </label>
  <input
    id="pergunta"
    type="text"
    aria-labelledby="pergunta-label"
    aria-describedby="pergunta-hint pergunta-error"
    aria-invalid={hasError}
    aria-required="true"
  />
  <span id="pergunta-hint" className="hint">
    Digite sua dúvida sobre medicamentos ou tratamento
  </span>
  {hasError && (
    <span id="pergunta-error" role="alert" className="error">
      Por favor, digite uma pergunta válida
    </span>
  )}
</div>
```

### Modais e Diálogos

```tsx
<div
  role="dialog"
  aria-modal="true"
  aria-labelledby="modal-title"
  aria-describedby="modal-description"
>
  <h2 id="modal-title">Confirmar ação</h2>
  <p id="modal-description">
    Deseja enviar esta pergunta para Dr. Gasnelio?
  </p>
  <button onClick={onConfirm}>Confirmar</button>
  <button onClick={onCancel}>Cancelar</button>
</div>
```

### Navegação

```tsx
<nav aria-label="Navegação principal">
  <ul role="menubar">
    <li role="none">
      <a
        href="/chat"
        role="menuitem"
        aria-current={isCurrentPage ? 'page' : undefined}
      >
        Chat com IA
      </a>
    </li>
  </ul>
</nav>

// Skip link (primeiro elemento do body)
<a
  href="#main-content"
  className="sr-only focus:not-sr-only"
>
  Pular para conteúdo principal
</a>
```

### Alertas e Notificações

```tsx
// Alerta de erro
<div role="alert" aria-live="assertive">
  Erro ao enviar mensagem. Tente novamente.
</div>

// Notificação de status
<div role="status" aria-live="polite">
  Mensagem enviada com sucesso.
</div>

// Loading state
<div role="status" aria-live="polite" aria-busy="true">
  <span className="sr-only">Carregando resposta...</span>
  <Spinner aria-hidden="true" />
</div>
```

### Abas (Tabs)

```tsx
<div role="tablist" aria-label="Informações do medicamento">
  <button
    role="tab"
    id="tab-dosagem"
    aria-selected={activeTab === 'dosagem'}
    aria-controls="panel-dosagem"
    tabIndex={activeTab === 'dosagem' ? 0 : -1}
  >
    Dosagem
  </button>
  <button
    role="tab"
    id="tab-efeitos"
    aria-selected={activeTab === 'efeitos'}
    aria-controls="panel-efeitos"
    tabIndex={activeTab === 'efeitos' ? 0 : -1}
  >
    Efeitos Adversos
  </button>
</div>

<div
  role="tabpanel"
  id="panel-dosagem"
  aria-labelledby="tab-dosagem"
  hidden={activeTab !== 'dosagem'}
>
  {/* Conteúdo da aba */}
</div>
```

## Navegação por Teclado

### Atalhos Globais

| Tecla | Ação |
|-------|------|
| `Tab` | Próximo elemento focável |
| `Shift + Tab` | Elemento focável anterior |
| `Enter` / `Space` | Ativar botão ou link |
| `Escape` | Fechar modal/dropdown |
| `Arrow Keys` | Navegar em menus/tabs |

### Implementação de Focus

```tsx
// Focus trap para modais
import { FocusTrap } from '@headlessui/react';

<FocusTrap>
  <div role="dialog" aria-modal="true">
    {/* Conteúdo do modal */}
  </div>
</FocusTrap>

// Focus visível customizado
.focus-visible:focus {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}

// Ocultar outline apenas para mouse
:focus:not(:focus-visible) {
  outline: none;
}
```

### Skip Links

```tsx
// No início do layout
<a
  href="#main-content"
  className="
    sr-only
    focus:not-sr-only
    focus:absolute
    focus:z-50
    focus:p-4
    focus:bg-white
    focus:text-primary
  "
>
  Pular para conteúdo principal
</a>

// Âncora no conteúdo
<main id="main-content" tabIndex={-1}>
  {children}
</main>
```

## Suporte a Leitores de Tela

### Texto Oculto Visualmente (sr-only)

```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

.sr-only.focus:not-sr-only {
  position: static;
  width: auto;
  height: auto;
  overflow: visible;
  clip: auto;
  white-space: normal;
}
```

### Anúncios Dinâmicos

```tsx
// Região de anúncios
<div
  id="announcer"
  role="status"
  aria-live="polite"
  className="sr-only"
/>

// Função de anúncio
function announce(message: string) {
  const announcer = document.getElementById('announcer');
  if (announcer) {
    announcer.textContent = message;
    setTimeout(() => {
      announcer.textContent = '';
    }, 1000);
  }
}

// Uso
announce('Nova mensagem de Dr. Gasnelio recebida');
```

### Testes com Leitores de Tela

**NVDA (Windows):**
```
1. Instalar NVDA: nvaccess.org
2. Abrir aplicação no navegador
3. Ativar NVDA (Ctrl + Alt + N)
4. Navegar com Tab e Arrow Keys
5. Verificar anúncios de labels e estados
```

**VoiceOver (macOS):**
```
1. Ativar: Cmd + F5
2. Navegar: VO + Arrow Keys
3. Ler conteúdo: VO + A
4. Interagir: VO + Space
```

## Contraste e Cores

### Requisitos Mínimos

| Elemento | Ratio Mínimo | Ferramenta |
|----------|--------------|------------|
| Texto normal (<18px) | 4.5:1 | WebAIM Contrast Checker |
| Texto grande (≥18px bold ou ≥24px) | 3:1 | WebAIM Contrast Checker |
| Componentes UI | 3:1 | WebAIM Contrast Checker |
| Estados de foco | 3:1 | WebAIM Contrast Checker |

### Paleta Acessível

```css
:root {
  /* Cores com contraste verificado */
  --text-primary: #1a1a1a;      /* 16.1:1 em branco */
  --text-secondary: #595959;    /* 7.0:1 em branco */
  --text-muted: #767676;        /* 4.54:1 em branco - MÍNIMO */

  /* Cores de feedback */
  --success: #0d6e0d;           /* 5.1:1 em branco */
  --error: #c41e3a;             /* 5.2:1 em branco */
  --warning: #8a6d3b;           /* 4.5:1 em branco */

  /* Cores de link */
  --link: #0056b3;              /* 7.0:1 em branco */
  --link-visited: #551a8b;      /* 7.5:1 em branco */
}
```

### Não Depender Apenas de Cor

```tsx
// Errado: apenas cor indica erro
<input className={hasError ? 'border-red' : 'border-gray'} />

// Correto: cor + ícone + texto
<div className={hasError ? 'error-state' : ''}>
  <input
    aria-invalid={hasError}
    aria-describedby="error-message"
  />
  {hasError && (
    <span id="error-message" className="error">
      <ErrorIcon aria-hidden="true" />
      Campo obrigatório
    </span>
  )}
</div>
```

## Checklist de Validação

### Antes do Commit

- [ ] HTML lang definido (`<html lang="pt-BR">`)
- [ ] Todas imagens têm alt text descritivo
- [ ] Todos inputs têm labels associados
- [ ] Contraste mínimo 4.5:1 verificado
- [ ] Navegação funciona apenas com teclado
- [ ] Skip link implementado
- [ ] Estados de foco visíveis

### Antes do Deploy

- [ ] Teste com NVDA ou VoiceOver
- [ ] Lighthouse Accessibility ≥ 90
- [ ] jest-axe sem violações
- [ ] Teste em zoom 200%
- [ ] Teste sem CSS (estrutura lógica)

### Testes Automatizados

```bash
# Executar testes de acessibilidade
npm run test:a11y

# Lighthouse via CLI
npx lighthouse <URL> --only-categories=accessibility

# axe-core via Playwright
npx playwright test --grep @a11y
```

## Ferramentas

| Ferramenta | Uso | Link |
|------------|-----|------|
| WebAIM Contrast Checker | Verificar contraste | webaim.org/resources/contrastchecker |
| WAVE | Auditoria visual | wave.webaim.org |
| axe DevTools | Extensão Chrome | deque.com/axe |
| Lighthouse | Auditoria geral | DevTools > Lighthouse |
| NVDA | Leitor de tela Windows | nvaccess.org |
| VoiceOver | Leitor de tela macOS | Built-in |

## Referências

- [WCAG 2.1 Quick Reference](https://www.w3.org/WAI/WCAG21/quickref/)
- [ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
- [MDN Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
- [Next.js Accessibility](https://nextjs.org/docs/accessibility)
