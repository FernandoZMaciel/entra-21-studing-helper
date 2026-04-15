# Design System — entra-21-studing-helper

Estilo: **Moderno / Minimalista** — foco em legibilidade, espaço generoso e tipografia limpa. **Tema Escuro**.

---

## Ícones

Biblioteca: **Lucide Vue Next** (https://lucide.dev/vue)

```bash
bun add lucide-vue-next
```

Importação:
```vue
import { BookOpen, Code, Check } from 'lucide-vue-next'
```

---

## Cores

### Paleta Principal (Tema Escuro)

| Token | Hex | Uso |
|-------|-----|-----|
| `--primary` | `#2563eb` | Ações principais, links, destaques |
| `--primary-dark` | `#1d4ed8` | Hover em elementos primários |
| `--accent` | `#06b6d4` | Hovers, badges, destaques sutis |
| `--secondary` | `#64748b` | Texto secundário, ícones |
| `--success` | `#10b981` | Estados de sucesso |
| `--warning` | `#f59e0b` | Avisos |
| `--error` | `#ef4444` | Erros |

### Fundo (Tema Escuro)

| Token | Hex | Uso |
|-------|-----|-----|
| `--background` | `#09090b` | Fundo principal (quase preto) |
| `--card` | `#18181b` | Cards, painéis |
| `--muted` | `#27272a` | Blocos de código, citações, inputs |
| `--border` | `#3f3f46` | Bordas, separadores |

### Texto (Tema Escuro)

| Token | Hex | Uso |
|-------|-----|-----|
| `--foreground` | `#fafafa` | Títulos, corpo principal |
| `--muted-foreground` | `#a1a1aa` | Texto secundário, placeholders |

### Tailwind Config

```js
// main.css
@theme {
  --color-primary: #2563eb;
  --color-primary-dark: #1d4ed8;
  --color-accent: #06b6d4;
  --color-secondary: #64748b;
  --color-success: #10b981;
  --color-warning: #f59e0b;
  --color-error: #ef4444;
  --color-background: #09090b;
  --color-card: #18181b;
  --color-muted: #27272a;
  --color-border: #3f3f46;
  --color-foreground: #fafafa;
  --color-muted-foreground: #a1a1aa;
}
```

---

## Tipografia

### Font Family

- **Display/Headings**: `Inter` (Google Fonts)
- **Body**: `Inter`
- **Code**: `JetBrains Mono` (Google Fonts)

### Escala

| Elemento | Classe | Uso |
|----------|--------|-----|
| `h1` | `text-4xl font-bold` | Título principal |
| `h2` | `text-3xl font-semibold` | Título de seção |
| `h3` | `text-2xl font-semibold` | Título de subseção |
| `h4` | `text-xl font-medium` | Título de card |
| body | `text-base` | Parágrafos |
| small | `text-sm text-muted-foreground` | Legendas |
| code | `font-mono text-sm bg-muted px-4 py-3 rounded-lg` | Blocos de código |

---

## Espaçamento

Base: `4px` (Tailwind default).

| Token | Classe | px |
|-------|--------|----|
| `xs` | `gap-1` / `p-1` | 4 |
| `sm` | `gap-2` / `p-2` | 8 |
| `md` | `gap-4` / `p-4` | 16 |
| `lg` | `gap-6` / `p-6` | 24 |
| `xl` | `gap-8` / `p-8` | 32 |
| `2xl` | `gap-12` / `p-12` | 48 |

### Padding interno de componentes

| Componente | Padding |
|------------|---------|
| Cards | `p-6` (24px) |
| Botões | `px-5 py-2.5` (mínimo 40px altura) |
| Inputs | `px-4 py-3` |
| Seções de página | `py-8` ou `py-12` |

---

## Bordas

| Token | Classe | px |
|-------|--------|-----|
| `sm` | `rounded-sm` | 4px |
| `md` | `rounded-md` | 6px |
| `lg` | `rounded-lg` | 8px |
| `xl` | `rounded-xl` | 12px |
| `full` | `rounded-full` | círculo |

---

## Sombras

| Token | Classe | Uso |
|-------|--------|-----|
| `sm` | `shadow-sm` | Cards, elementos levemente elevados |
| `md` | `shadow-md` | Dropdowns |
| `lg` | `shadow-lg` | Modais |

---

## Padrões de Componentes

### Botões

```vue
<!-- Primário -->
<button class="inline-flex items-center justify-center gap-2 bg-primary text-white px-5 py-2.5 rounded-lg font-medium hover:bg-primary-dark transition-colors">
  Primary
</button>

<!-- Secundário -->
<button class="inline-flex items-center justify-center gap-2 bg-card text-foreground border border-border px-5 py-2.5 rounded-lg font-medium hover:bg-muted transition-colors">
  Secondary
</button>

<!-- Ghost -->
<button class="inline-flex items-center justify-center gap-2 text-primary px-5 py-2.5 rounded-lg font-medium hover:bg-primary/10 transition-colors">
  Ghost
</button>

<!-- Outline -->
<button class="inline-flex items-center justify-center gap-2 bg-primary/10 text-primary px-5 py-2.5 rounded-lg font-medium hover:bg-primary/20 transition-colors">
  Outline
</button>
```

### Cards

```vue
<div class="bg-card border border-border rounded-xl p-6">
  <!-- conteúdo -->
</div>
```

### Badges/Tags

```vue
<span class="inline-flex items-center px-3 py-1.5 rounded-md text-sm font-medium bg-primary/10 text-primary">
  Tag
</span>
```

### Inputs

```vue
<input 
  type="text" 
  placeholder="Digite aqui..." 
  class="w-full px-4 py-3 bg-background border border-border rounded-lg text-foreground placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-primary/20 focus:border-primary transition-colors"
>
```

---

## Layout

### Container

```vue
<div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
  <!-- conteúdo -->
</div>
```

### Grid

- 2-3 colunas para cards de recursos: `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6`

---

## Princípios

1. **Legibilidade primeiro** — corpo com `text-base` e `leading-relaxed`
2. **Consistência** — usar apenas tokens definidos, nunca valores hardcoded hex
3. **Responsividade** — mobile-first, usar breakpoints (`sm:`, `md:`, `lg:`)
4. **Espaço em branco** — dar "respiro" com `p-6` em cards, nunca menos que `p-4`
5. **Contraste** — texto secundário usar `text-muted-foreground` (#a1a1aa), nunca menor
6. **Ícones** — usar Lucide Vue Next para ícones consistentes, tamanho `w-5 h-5` ou `w-6 h-6`
