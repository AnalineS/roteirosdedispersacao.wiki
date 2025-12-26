# UX Inclusivo

Princípios de design inclusivo, mobile-first e experiência do usuário acessível.

## Princípios Fundamentais

### Design para Todos

O design inclusivo beneficia todos os usuários, não apenas aqueles com deficiências:

| Contexto | Deficiência Permanente | Temporária | Situacional |
|----------|------------------------|------------|-------------|
| **Visual** | Cegueira | Catarata pós-cirurgia | Sol na tela |
| **Motor** | Paralisia | Braço quebrado | Segurando bebê |
| **Auditivo** | Surdez | Infecção de ouvido | Ambiente barulhento |
| **Cognitivo** | TDAH | Estresse | Multitarefa |

### Hierarquia de Necessidades UX

```
1. Funcional → O sistema funciona?
2. Confiável → Funciona consistentemente?
3. Usável → É fácil de usar?
4. Conveniente → É agradável de usar?
5. Significativo → Tem valor para o usuário?
```

## Mobile-First Design

### Breakpoints

| Dispositivo | Largura | Abordagem |
|-------------|---------|-----------|
| Mobile | < 640px | Design base, conteúdo prioritário |
| Tablet | 640px - 1024px | Expandir layout, adicionar contexto |
| Desktop | > 1024px | Aproveitamento total do espaço |

### CSS Mobile-First

```css
/* Base: Mobile */
.card {
  padding: 1rem;
  display: flex;
  flex-direction: column;
}

/* Tablet */
@media (min-width: 640px) {
  .card {
    padding: 1.5rem;
    flex-direction: row;
  }
}

/* Desktop */
@media (min-width: 1024px) {
  .card {
    padding: 2rem;
  }
}
```

### Touch Targets

**Requisitos WCAG 2.5.5 (AAA):**

| Elemento | Tamanho Mínimo | Espaçamento |
|----------|---------------|-------------|
| Botões | 44x44px | 8px entre elementos |
| Links em lista | 44px altura | - |
| Ícones clicáveis | 44x44px | 8px entre elementos |
| Campos de formulário | 44px altura | - |

```css
/* Garantir área de toque adequada */
.touch-target {
  min-width: 44px;
  min-height: 44px;
  padding: 12px;
}

/* Espaçamento entre targets */
.button-group {
  gap: 8px;
}
```

## Progressive Disclosure

### Conceito

Revelar informação progressivamente conforme necessidade do usuário.

### Implementação

```tsx
// Nível 1: Informação essencial visível
<div className="medication-card">
  <h3>Rifampicina 600mg</h3>
  <p>Dose mensal supervisionada</p>

  {/* Nível 2: Detalhes sob demanda */}
  <details>
    <summary>Ver detalhes de administração</summary>
    <ul>
      <li>Via oral, dose única</li>
      <li>Preferencialmente em jejum</li>
      <li>Não mastigar as cápsulas</li>
    </ul>
  </details>

  {/* Nível 3: Informação avançada */}
  <details>
    <summary>Informações técnicas</summary>
    <p>Meia-vida: 3-5 horas...</p>
  </details>
</div>
```

### Padrão para Chat

```tsx
// Resposta inicial resumida
<Message>
  A dose de rifampicina para adultos é 600mg mensal.

  <ExpandButton>
    Quer saber mais sobre administração?
  </ExpandButton>
</Message>

// Expansão sob demanda
{showDetails && (
  <Message>
    Detalhes sobre administração:
    - Via oral, dose única
    - Preferencialmente em jejum
    ...
  </Message>
)}
```

## Feedback Visual

### Estados de Componentes

Todo elemento interativo deve ter 4 estados visuais distintos:

```css
.button {
  /* 1. Default */
  background: var(--primary);

  /* 2. Hover */
  &:hover {
    background: var(--primary-dark);
  }

  /* 3. Focus */
  &:focus-visible {
    outline: 3px solid var(--focus-ring);
    outline-offset: 2px;
  }

  /* 4. Active/Pressed */
  &:active {
    transform: scale(0.98);
  }

  /* 5. Disabled */
  &:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }
}
```

### Loading States

```tsx
// Skeleton para carregamento
<div className="message-skeleton">
  <div className="avatar-skeleton animate-pulse" />
  <div className="content-skeleton">
    <div className="line animate-pulse" style={{ width: '80%' }} />
    <div className="line animate-pulse" style={{ width: '60%' }} />
  </div>
</div>

// Spinner com texto acessível
<div role="status" aria-live="polite">
  <Spinner aria-hidden="true" />
  <span className="sr-only">Carregando resposta do Dr. Gasnelio...</span>
</div>
```

### Mensagens de Erro

```tsx
// Erro contextual no formulário
<FormError>
  <ErrorIcon aria-hidden="true" />
  <span>Por favor, digite uma pergunta válida</span>
  <HelpLink>Exemplos de perguntas</HelpLink>
</FormError>

// Erro global com ação
<Toast type="error">
  <span>Não foi possível enviar a mensagem</span>
  <Button onClick={retry}>Tentar novamente</Button>
</Toast>
```

## Padrões de Navegação

### Breadcrumbs

```tsx
<nav aria-label="Breadcrumb">
  <ol className="breadcrumb">
    <li>
      <a href="/">Início</a>
      <span aria-hidden="true">/</span>
    </li>
    <li>
      <a href="/chat">Chat</a>
      <span aria-hidden="true">/</span>
    </li>
    <li aria-current="page">
      Dr. Gasnelio
    </li>
  </ol>
</nav>
```

### Menu Mobile

```tsx
<header>
  <button
    aria-expanded={isMenuOpen}
    aria-controls="mobile-menu"
    aria-label={isMenuOpen ? 'Fechar menu' : 'Abrir menu'}
    onClick={toggleMenu}
  >
    {isMenuOpen ? <CloseIcon /> : <MenuIcon />}
  </button>

  <nav
    id="mobile-menu"
    hidden={!isMenuOpen}
    aria-label="Menu principal"
  >
    {/* Links do menu */}
  </nav>
</header>
```

### Paginação Acessível

```tsx
<nav aria-label="Paginação de resultados">
  <ul className="pagination">
    <li>
      <a
        href="/page/1"
        aria-label="Página anterior"
        aria-disabled={currentPage === 1}
      >
        Anterior
      </a>
    </li>
    {pages.map(page => (
      <li key={page}>
        <a
          href={`/page/${page}`}
          aria-current={page === currentPage ? 'page' : undefined}
          aria-label={`Página ${page}`}
        >
          {page}
        </a>
      </li>
    ))}
    <li>
      <a
        href={`/page/${currentPage + 1}`}
        aria-label="Próxima página"
        aria-disabled={currentPage === totalPages}
      >
        Próxima
      </a>
    </li>
  </ul>
</nav>
```

## Redação UX

### Microcopy Efetivo

| Contexto | Ruim | Bom |
|----------|------|-----|
| Botão de envio | "Submit" | "Enviar pergunta" |
| Campo vazio | "Required" | "Digite sua pergunta" |
| Erro de rede | "Error 500" | "Não conseguimos conectar. Tente novamente." |
| Sucesso | "Success" | "Mensagem enviada!" |
| Loading | "Loading..." | "Buscando resposta..." |

### Mensagens de Estado

```tsx
// Estados do chat
const statusMessages = {
  idle: null,
  typing: 'Dr. Gasnelio está digitando...',
  sending: 'Enviando sua pergunta...',
  processing: 'Consultando base de conhecimento...',
  error: 'Não foi possível processar. Tente novamente.',
  success: null, // Mensagem aparece diretamente
};
```

### Confirmações e Alertas

```
Estrutura:
[Título claro] + [Consequência] + [Ações claras]

Exemplo - Confirmação:
Título: "Limpar conversa?"
Corpo: "Todas as mensagens serão removidas. Esta ação não pode ser desfeita."
Ações: [Cancelar] [Limpar conversa]

Exemplo - Alerta médico:
Título: "Informação importante"
Corpo: "Este conteúdo é educacional. Consulte um profissional de saúde para orientação específica."
Ação: [Entendi]
```

## Acessibilidade Cognitiva

### Carga Cognitiva

**Reduzir carga cognitiva:**

- Máximo 7 opções de menu
- Uma ação principal por tela
- Instruções passo-a-passo
- Linguagem simples (veja [Padrões de Escrita](Padroes-de-Escrita-e-Tom))

### Previsibilidade

- Mesma ação = mesmo resultado
- Elementos similares = comportamento similar
- Feedback imediato para ações
- Confirmação antes de ações destrutivas

### Memória e Contexto

```tsx
// Manter contexto durante navegação
<ChatInterface>
  {/* Mostrar pergunta original ao exibir resposta */}
  <UserQuestion>{originalQuestion}</UserQuestion>
  <AIResponse>{response}</AIResponse>
</ChatInterface>

// Persistir preferências
useEffect(() => {
  const savedPersona = localStorage.getItem('preferredPersona');
  if (savedPersona) setPersona(savedPersona);
}, []);
```

## Checklist de UX Inclusivo

### Design

- [ ] Mobile-first implementado
- [ ] Touch targets ≥ 44x44px
- [ ] Espaçamento adequado entre elementos clicáveis
- [ ] Progressive disclosure para conteúdo complexo
- [ ] Hierarquia visual clara

### Feedback

- [ ] Estados hover, focus, active distintos
- [ ] Loading states informativos
- [ ] Mensagens de erro acionáveis
- [ ] Confirmação de ações do usuário

### Navegação

- [ ] Skip links implementados
- [ ] Breadcrumbs quando apropriado
- [ ] Menu mobile acessível
- [ ] Navegação por teclado funcional

### Conteúdo

- [ ] Microcopy claro e acionável
- [ ] Linguagem simples
- [ ] Instruções passo-a-passo
- [ ] Contexto preservado

## Referências

- [Inclusive Design Principles](https://inclusivedesignprinciples.org/)
- [Nielsen Norman Group - UX Research](https://www.nngroup.com/)
- [Material Design 3](https://m3.material.io/)
- [Baymard Institute - UX Research](https://baymard.com/)
- [Web Content Accessibility Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
