# Sistema de Busca PCDT

O sistema de busca PCDT (Protocolo Clínico e Diretrizes Terapêuticas) é um componente reutilizável que oferece auto-sugestões inteligentes baseadas na taxonomia clínica, filtros médicos e estados vazios contextuais.

## Visão Geral

| Aspecto | Descrição |
|---------|-----------|
| **Componente Principal** | `PCDTSearchSystem` |
| **Variantes** | header, chat, page |
| **Fonte de Dados** | `clinical_taxonomy.json` |
| **Acessibilidade** | WCAG 2.1 AA, ARIA combobox pattern |

## Arquitetura

```
components/search/
├── PCDTSearchSystem.tsx      # Componente principal (3 variantes)
├── PCDTSearchTypes.ts        # Definições de tipos TypeScript
├── PCDTFilterChips.tsx       # Chips de filtros médicos
├── PCDTEmptyState.tsx        # Estado vazio contextual
├── PCDTSuggestionList.tsx    # Dropdown de auto-sugestões
├── PCDTResultItem.tsx        # Item de resultado com destaque
├── index.ts                  # Exports centralizados
└── hooks/
    ├── usePCDTSearch.ts      # Hook principal combinando tudo
    ├── usePCDTSuggestions.ts # Sugestões com debounce
    └── usePCDTFilters.ts     # Estado de filtros com URL sync

services/
└── pcdtTermService.ts        # Indexação da taxonomia clínica
```

## Componentes

### PCDTSearchSystem

Componente principal que orquestra toda a funcionalidade de busca.

```tsx
import { PCDTSearchSystem } from '@/components/search';

// Variante header (navegação global)
<PCDTSearchSystem
  variant="header"
  enableFilterChips={false}
  placeholder="Buscar termos PCDT..."
/>

// Variante page (página /busca dedicada)
<PCDTSearchSystem
  variant="page"
  enableFilterChips={true}
  enableVoiceSearch={true}
  maxSuggestions={8}
  maxResults={20}
/>

// Variante chat (integração com personas)
<PCDTSearchSystem
  variant="chat"
  personaContext="dr_gasnelio"
/>
```

#### Props

| Prop | Tipo | Default | Descrição |
|------|------|---------|-----------|
| `variant` | `'header' \| 'chat' \| 'page'` | `'page'` | Variante visual |
| `enableFilterChips` | `boolean` | `true` | Exibir chips de filtros |
| `enableVoiceSearch` | `boolean` | `false` | Habilitar busca por voz |
| `maxSuggestions` | `number` | Variante | Limite de sugestões |
| `maxResults` | `number` | Variante | Limite de resultados |
| `placeholder` | `string` | - | Placeholder do input |
| `onSearch` | `function` | - | Callback de busca |
| `onResultSelect` | `function` | - | Callback de seleção |

### PCDTFilterChips

Chips de filtros para categorias médicas com ícones e cores distintas.

| Categoria | Ícone | Cor | Descrição |
|-----------|-------|-----|-----------|
| `dose` | Pill | Amarelo | Dosagens e posologia |
| `contraindication` | AlertTriangle | Vermelho | Contraindicações |
| `effect` | Activity | Roxo | Efeitos adversos |
| `interaction` | Link | Laranja | Interações medicamentosas |
| `population` | Users | Azul | Populações especiais |
| `medication` | Capsule | Verde | Medicamentos específicos |

### PCDTSuggestionList

Dropdown de sugestões com navegação por teclado e suporte a leitores de tela.

**Recursos de acessibilidade:**
- `role="listbox"` no container
- `role="option"` em cada item
- `aria-activedescendant` para navegação por teclado
- `aria-selected` para seleção atual
- Scroll automático para item ativo

**Atalhos de teclado:**
- `↑↓` - Navegar entre sugestões
- `Enter` - Selecionar sugestão
- `Escape` - Fechar dropdown

### PCDTEmptyState

Estados vazios contextuais com sugestões rápidas.

| Tipo | Descrição |
|------|-----------|
| `initial` | Estado inicial, exibe exemplos de busca |
| `no-results` | Sem resultados, sugere sinônimos |
| `error` | Erro de busca, opção de retry |

## Hooks

### usePCDTSearch

Hook principal que combina sugestões, filtros e resultados.

```tsx
const {
  query,
  setQuery,
  results,
  suggestions,
  filters,
  activeFilters,
  filterCounts,
  hasActiveFilters,
  isLoading,
  isEmpty,
  hasNoResults,
  error,
  search,
  selectSuggestion,
  toggleFilter,
  clearAll,
  clearSuggestions,
  clearFilters,
} = usePCDTSearch({
  variant: 'page',
  maxSuggestions: 8,
  maxResults: 20,
  syncWithUrl: true,
});
```

### usePCDTSuggestions

Sugestões com debounce de 300ms e cache de 5 minutos.

```tsx
const {
  suggestions,
  isLoading,
  error,
  search,
  clearSuggestions,
} = usePCDTSuggestions({
  maxResults: 10,
  enabled: true,
});
```

### usePCDTFilters

Gerenciamento de filtros com sincronização opcional de URL.

```tsx
const {
  filters,
  activeFilters,
  toggleFilter,
  setMedication,
  setPopulation,
  clearFilters,
  filterCounts,
  hasActiveFilters,
} = usePCDTFilters({
  syncWithUrl: true,
  onChange: (filters) => console.log(filters),
});
```

## Serviço de Termos

O `pcdtTermService` indexa a taxonomia clínica para busca eficiente.

### Fontes de Dados

| Arquivo | Conteúdo |
|---------|----------|
| `clinical_taxonomy.json` | Domínios, categorias, medicamentos, populações |
| Domínios (Level 1) | CP, PH, DW, SM, PE, RF |
| Medicamentos | rifampicina, clofazimina, dapsona + aliases |
| Populações | adulto >50kg, 30-50kg, pediátrico <30kg, gestante |

### API do Serviço

```tsx
import { pcdtTermService } from '@/services/pcdtTermService';

// Buscar termos
const results = pcdtTermService.searchTerms('rifampicina', {
  maxResults: 10,
  categories: ['dose', 'effect'],
  medications: ['rifampicina'],
});

// Obter sinônimos
const synonyms = pcdtTermService.getSynonyms('rifampicina');
// → ['rifampin', 'RIF', 'R']

// Expandir query com sinônimos
const expanded = pcdtTermService.expandQueryWithSynonyms('rifampicina dose');
// → ['rifampicina dose', 'rifampin dose', 'RIF dose']

// Termos populares para empty state
const popular = pcdtTermService.getPopularTerms();
```

### Algoritmo de Matching

O scoring considera:

1. **Match exato** (+100 pontos)
2. **Começa com query** (+80 pontos)
3. **Contém query** (+50 pontos)
4. **Match de palavras** (+20 pontos cada)
5. **Match em keywords** (+15 pontos)
6. **Match em sinônimos** (+10 pontos)
7. **Peso do termo** (multiplicador 0.0-1.0)

## Integração

### Header Navigation

Localização: `components/navigation/NavigationHeader.tsx`

```tsx
{!isMobile && pathname !== '/' && (
  <div className="px-4 sm:px-6 lg:px-8 pb-4">
    <PCDTSearchSystem
      variant="header"
      enableFilterChips={false}
      placeholder="Buscar termos PCDT, medicamentos, protocolos..."
      className="max-w-2xl mx-auto"
    />
  </div>
)}
```

### Página /search

Localização: `app/search/page.tsx`

```tsx
<PCDTSearchSystem
  variant="page"
  enableFilterChips={true}
  enableVoiceSearch={true}
  placeholder="Buscar dosagem, contraindicações, efeitos, interações..."
  maxSuggestions={8}
  maxResults={20}
/>
```

## Tipos TypeScript

### PCDTFilterCategory

```typescript
type PCDTFilterCategory =
  | 'dose'            // CP - Clinical Protocols
  | 'contraindication' // PH - Pharmacology
  | 'effect'          // SM - Safety Monitoring
  | 'interaction'     // PH - Pharmacology
  | 'population'      // CP - Clinical Protocols
  | 'medication'      // Level 3 - medication_specific
  | 'protocol'        // DW - Dispensing Workflow
  | 'education';      // PE - Patient Education
```

### PCDTSuggestion

```typescript
interface PCDTSuggestion {
  id: string;
  term: string;
  category: PCDTFilterCategory;
  synonyms: string[];
  keywords: string[];
  source: 'taxonomy' | 'protocol' | 'pharmacovigilance' | 'mechanism';
  domainCode?: 'CP' | 'PH' | 'DW' | 'SM' | 'PE' | 'RF';
  medication?: 'rifampicina' | 'clofazimina' | 'dapsona';
  population?: 'adult_over_50kg' | 'weight_30_50kg' | 'pediatric_under_30kg';
  weight: number;
  complexity: 'simple' | 'standard' | 'complex';
}
```

## Performance

| Métrica | Valor |
|---------|-------|
| Debounce sugestões | 300ms |
| Cache TTL | 5 minutos |
| Max sugestões header | 5 |
| Max sugestões page | 8 |
| Max resultados page | 20 |

## Acessibilidade

O sistema segue as diretrizes WCAG 2.1 AA:

- **ARIA Combobox Pattern** para o input de busca
- **Navegação por teclado** completa
- **Anúncios de leitor de tela** para resultados
- **Contraste de cores** adequado (mínimo 4.5:1)
- **Foco visível** em todos os elementos interativos
- **Labels descritivos** em português

## Referências

- [Issue #10](https://github.com/AnalineS/roteirosdedispersacao/issues/10) - UX: Busca com auto-sugestões
- [Commit 820e7643](https://github.com/AnalineS/roteirosdedispersacao/commit/820e7643) - Implementação
- [WAI-ARIA Combobox](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/) - Pattern de acessibilidade
