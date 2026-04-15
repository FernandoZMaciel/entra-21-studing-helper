<script setup>
import { BookOpen, Code, FileText, Check, Clock, Lock, Search, ChevronDown } from 'lucide-vue-next'

const colors = [
  { name: 'Primary', class: 'bg-primary', hex: '#2563eb' },
  { name: 'Primary Dark', class: 'bg-primary-dark', hex: '#1d4ed8' },
  { name: 'Accent', class: 'bg-accent', hex: '#06b6d4' },
  { name: 'Secondary', class: 'bg-secondary', hex: '#64748b' },
  { name: 'Success', class: 'bg-success', hex: '#10b981' },
  { name: 'Warning', class: 'bg-warning', hex: '#f59e0b' },
  { name: 'Error', class: 'bg-error', hex: '#ef4444' },
]

const badges = ['Fundamentos', 'JavaScript', 'Vue.js', 'Hands-on', 'Exercício']
</script>

<template>
  <div class="min-h-screen pb-16">
    <section class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
      <div class="text-center max-w-2xl mx-auto mb-12">
        <h1 class="text-4xl font-bold mb-4">Design System</h1>
        <p class="text-muted-foreground">Sistema de design minimalista para a plataforma Entra21</p>
      </div>
    </section>

    <section class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-8 border-t border-border">
      <h2 class="text-2xl font-semibold mb-8">Tipografia</h2>
      <div class="bg-card border border-border rounded-xl p-8 space-y-6">
        <div>
          <span class="text-xs text-muted-foreground uppercase tracking-wider">H1 / Display</span>
          <h1 class="text-4xl font-bold mt-2">Título Principal</h1>
        </div>
        <div>
          <span class="text-xs text-muted-foreground uppercase tracking-wider">H2 / Section</span>
          <h2 class="text-3xl font-semibold mt-2">Título de Seção</h2>
        </div>
        <div>
          <span class="text-xs text-muted-foreground uppercase tracking-wider">H3 / Subsection</span>
          <h3 class="text-2xl font-semibold mt-2">Título de Subseção</h3>
        </div>
        <div>
          <span class="text-xs text-muted-foreground uppercase tracking-wider">H4 / Card Title</span>
          <h4 class="text-xl font-medium mt-2">Título de Card</h4>
        </div>
        <div>
          <span class="text-xs text-muted-foreground uppercase tracking-wider">Body</span>
          <p class="text-base mt-2">Este é um parágrafo de exemplo com texto de corpo. Deve ter boa legibilidade em telas de todos os tamanhos.</p>
        </div>
        <div>
          <span class="text-xs text-muted-foreground uppercase tracking-wider">Small / Caption</span>
          <p class="text-sm text-muted-foreground mt-1">Texto auxiliar e legendas</p>
        </div>
        <div>
          <span class="text-xs text-muted-foreground uppercase tracking-wider">Code</span>
          <code class="block bg-muted text-sm mt-2 px-4 py-3 rounded-lg font-mono">const greeting = 'Hello, World!';</code>
        </div>
      </div>
    </section>

    <section class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-8 border-t border-border">
      <h2 class="text-2xl font-semibold mb-8">Paleta de Cores</h2>
      <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-7 gap-4">
        <div v-for="color in colors" :key="color.name" class="bg-card border border-border rounded-xl overflow-hidden">
          <div :class="[color.class, 'h-24 flex items-center justify-center']">
            <span class="text-white text-xs font-mono opacity-75">{{ color.hex }}</span>
          </div>
          <div class="p-4">
            <p class="font-medium text-sm">{{ color.name }}</p>
            <p class="text-xs text-muted-foreground mt-1">{{ color.hex }}</p>
          </div>
        </div>
      </div>
    </section>

    <section class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-8 border-t border-border">
      <h2 class="text-2xl font-semibold mb-8">Botões</h2>
      <div class="bg-card border border-border rounded-xl p-8">
        <div class="flex flex-wrap items-center gap-4 mb-8">
          <button class="inline-flex items-center justify-center gap-2 bg-primary text-white px-5 py-2.5 rounded-lg font-medium hover:bg-primary-dark transition-colors">
            Primary
          </button>
          <button class="inline-flex items-center justify-center gap-2 bg-card text-foreground border border-border px-5 py-2.5 rounded-lg font-medium hover:bg-muted transition-colors">
            Secondary
          </button>
          <button class="inline-flex items-center justify-center gap-2 text-primary px-5 py-2.5 rounded-lg font-medium hover:bg-primary/10 transition-colors">
            Ghost
          </button>
          <button class="inline-flex items-center justify-center gap-2 bg-primary/10 text-primary px-5 py-2.5 rounded-lg font-medium hover:bg-primary/20 transition-colors">
            Outline
          </button>
          <button class="inline-flex items-center justify-center gap-2 bg-success text-white px-5 py-2.5 rounded-lg font-medium hover:opacity-90 transition-opacity">
            Success
          </button>
          <button class="inline-flex items-center justify-center gap-2 bg-warning text-white px-5 py-2.5 rounded-lg font-medium hover:opacity-90 transition-opacity">
            Warning
          </button>
          <button class="inline-flex items-center justify-center gap-2 bg-error text-white px-5 py-2.5 rounded-lg font-medium hover:opacity-90 transition-opacity">
            Error
          </button>
        </div>
        <div class="flex flex-wrap items-center gap-4">
          <button class="inline-flex items-center justify-center gap-2 bg-primary text-white px-5 py-2.5 rounded-lg font-medium opacity-50 cursor-not-allowed" disabled>
            Disabled
          </button>
          <button class="inline-flex items-center justify-center gap-2 bg-primary text-white px-6 py-3 rounded-lg font-medium hover:bg-primary-dark transition-colors">
            Large Button
          </button>
          <button class="inline-flex items-center justify-center gap-2 bg-primary text-white px-3 py-1.5 rounded-md font-medium hover:bg-primary-dark transition-colors text-sm">
            Small
          </button>
        </div>
      </div>
    </section>

    <section class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-8 border-t border-border">
      <h2 class="text-2xl font-semibold mb-8">Cards</h2>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div class="bg-card border border-border rounded-xl p-6">
          <div class="w-12 h-12 bg-primary/10 rounded-xl flex items-center justify-center mb-4">
            <BookOpen class="w-6 h-6 text-primary" />
          </div>
          <h3 class="font-semibold text-lg mb-2">Módulos</h3>
          <p class="text-sm text-muted-foreground">Organize seus estudos por módulos e tópicos para uma aprendizagem estruturada.</p>
        </div>
        <div class="bg-card border border-border rounded-xl p-6">
          <div class="w-12 h-12 bg-accent/10 rounded-xl flex items-center justify-center mb-4">
            <Code class="w-6 h-6 text-accent" />
          </div>
          <h3 class="font-semibold text-lg mb-2">Hands-on</h3>
          <p class="text-sm text-muted-foreground">Pratique com exercícios interativos e projetos reais do mercado.</p>
        </div>
        <div class="bg-card border border-border rounded-xl p-6">
          <div class="w-12 h-12 bg-success/10 rounded-xl flex items-center justify-center mb-4">
            <FileText class="w-6 h-6 text-success" />
          </div>
          <h3 class="font-semibold text-lg mb-2">Materiais</h3>
          <p class="text-sm text-muted-foreground">Acesse apostilas, slides e recursos extras para complementar seus estudos.</p>
        </div>
      </div>
    </section>

    <section class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-8 border-t border-border">
      <h2 class="text-2xl font-semibold mb-8">Badges e Tags</h2>
      <div class="bg-card border border-border rounded-xl p-8">
        <div class="flex flex-wrap gap-3">
          <span v-for="badge in badges" :key="badge" class="inline-flex items-center px-3 py-1.5 rounded-md text-sm font-medium bg-primary/10 text-primary">
            {{ badge }}
          </span>
        </div>
        <div class="flex flex-wrap gap-3 mt-4">
          <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-md text-sm font-medium bg-success/10 text-success">
            <Check class="w-3.5 h-3.5" /> Concluído
          </span>
          <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-md text-sm font-medium bg-warning/10 text-warning">
            <Clock class="w-3.5 h-3.5" /> Em progresso
          </span>
          <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-md text-sm font-medium bg-muted text-muted-foreground">
            <Lock class="w-3.5 h-3.5" /> Bloqueado
          </span>
        </div>
      </div>
    </section>

    <section class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-8 border-t border-border">
      <h2 class="text-2xl font-semibold mb-8">Espaçamento</h2>
      <div class="bg-card border border-border rounded-xl p-8 space-y-4">
        <div class="flex items-center gap-4">
          <div class="w-4 h-4 bg-primary rounded-sm flex-shrink-0"></div>
          <div class="h-4 bg-primary/20 rounded h-1" style="width: 8px;"></div>
          <span class="text-sm text-muted-foreground w-20">xs (4px)</span>
        </div>
        <div class="flex items-center gap-4">
          <div class="w-4 h-4 bg-primary rounded-sm flex-shrink-0"></div>
          <div class="h-4 bg-primary/20 rounded h-2" style="width: 16px;"></div>
          <span class="text-sm text-muted-foreground w-20">sm (8px)</span>
        </div>
        <div class="flex items-center gap-4">
          <div class="w-4 h-4 bg-primary rounded-sm flex-shrink-0"></div>
          <div class="h-4 bg-primary/20 rounded h-4" style="width: 32px;"></div>
          <span class="text-sm text-muted-foreground w-20">md (16px)</span>
        </div>
        <div class="flex items-center gap-4">
          <div class="w-4 h-4 bg-primary rounded-sm flex-shrink-0"></div>
          <div class="h-4 bg-primary/20 rounded h-6" style="width: 48px;"></div>
          <span class="text-sm text-muted-foreground w-20">lg (24px)</span>
        </div>
        <div class="flex items-center gap-4">
          <div class="w-4 h-4 bg-primary rounded-sm flex-shrink-0"></div>
          <div class="h-4 bg-primary/20 rounded h-8" style="width: 64px;"></div>
          <span class="text-sm text-muted-foreground w-20">xl (32px)</span>
        </div>
        <div class="flex items-center gap-4">
          <div class="w-4 h-4 bg-primary rounded-sm flex-shrink-0"></div>
          <div class="h-4 bg-primary/20 rounded h-12" style="width: 96px;"></div>
          <span class="text-sm text-muted-foreground w-20">2xl (48px)</span>
        </div>
      </div>
    </section>

    <section class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-8 border-t border-border">
      <h2 class="text-2xl font-semibold mb-8">Inputs</h2>
      <div class="bg-card border border-border rounded-xl p-8 space-y-6 max-w-xl">
        <div>
          <label class="block text-sm font-medium mb-2">Label</label>
          <input type="text" placeholder="Digite aqui..." class="w-full px-4 py-3 bg-background border border-border rounded-lg text-foreground placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-primary/20 focus:border-primary transition-colors">
        </div>
        <div>
          <label class="block text-sm font-medium mb-2">Busca</label>
          <div class="relative">
            <Search class="w-5 h-5 text-muted-foreground absolute left-3 top-1/2 -translate-y-1/2" />
            <input type="text" placeholder="Buscar módulo..." class="w-full pl-10 pr-4 py-3 bg-background border border-border rounded-lg text-foreground placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-primary/20 focus:border-primary transition-colors">
          </div>
        </div>
        <div>
          <label class="block text-sm font-medium mb-2">Select</label>
          <div class="relative">
            <select class="w-full px-4 py-3 pr-10 bg-background border border-border rounded-lg text-foreground focus:outline-none focus:ring-2 focus:ring-primary/20 focus:border-primary transition-colors appearance-none cursor-pointer">
              <option>Selecione uma opção</option>
              <option>JavaScript Básico</option>
              <option>Vue.js Intermediário</option>
              <option>TypeScript Avançado</option>
            </select>
            <ChevronDown class="w-5 h-5 text-muted-foreground absolute right-3 top-1/2 -translate-y-1/2 pointer-events-none" />
          </div>
        </div>
      </div>
    </section>

    <section class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-8 border-t border-border">
      <h2 class="text-2xl font-semibold mb-8">Bordas e Sombras</h2>
      <div class="bg-card border border-border rounded-xl p-8 space-y-8">
        <div>
          <h3 class="text-sm font-medium text-muted-foreground mb-4">Border Radius</h3>
          <div class="flex flex-wrap gap-4">
            <div class="w-20 h-20 bg-muted flex items-center justify-center rounded-sm">
              <span class="text-xs text-muted-foreground">sm</span>
            </div>
            <div class="w-20 h-20 bg-muted flex items-center justify-center rounded-md">
              <span class="text-xs text-muted-foreground">md</span>
            </div>
            <div class="w-20 h-20 bg-muted flex items-center justify-center rounded-lg">
              <span class="text-xs text-muted-foreground">lg</span>
            </div>
            <div class="w-20 h-20 bg-muted flex items-center justify-center rounded-xl">
              <span class="text-xs text-muted-foreground">xl</span>
            </div>
            <div class="w-20 h-20 bg-muted flex items-center justify-center rounded-full">
              <span class="text-xs text-muted-foreground">full</span>
            </div>
          </div>
        </div>
        <div>
          <h3 class="text-sm font-medium text-muted-foreground mb-4">Sombras</h3>
          <div class="flex flex-wrap gap-6 items-end">
            <div class="w-28 h-28 bg-card border border-border rounded-lg p-4 flex items-center justify-center shadow-sm">
              <span class="text-xs text-muted-foreground">shadow-sm</span>
            </div>
            <div class="w-28 h-28 bg-card border border-border rounded-lg p-4 flex items-center justify-center shadow-md">
              <span class="text-xs text-muted-foreground">shadow-md</span>
            </div>
            <div class="w-28 h-28 bg-card border border-border rounded-lg p-4 flex items-center justify-center shadow-lg">
              <span class="text-xs text-muted-foreground">shadow-lg</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-8 border-t border-border">
      <h2 class="text-2xl font-semibold mb-8">Exemplo de Módulo</h2>
      <div class="bg-card border border-border rounded-xl overflow-hidden">
        <div class="bg-primary px-6 py-4">
          <div class="flex items-center gap-3">
            <span class="bg-white/20 text-white text-sm px-2.5 py-1 rounded">Módulo 1</span>
            <span class="text-white/80 text-sm">JavaScript Fundamentals</span>
          </div>
        </div>
        <div class="p-6 space-y-4">
          <div class="flex items-center gap-4 p-4 bg-muted rounded-lg border border-border hover:border-primary/30 transition-colors cursor-pointer">
            <div class="w-10 h-10 bg-success/10 rounded-full flex items-center justify-center flex-shrink-0">
              <Check class="w-5 h-5 text-success" />
            </div>
            <div class="flex-1 min-w-0">
              <h4 class="font-medium">1.1 Variáveis e Tipos de Dados</h4>
              <p class="text-sm text-muted-foreground mt-1">Aprenda sobre let, const, string, number e boolean</p>
            </div>
            <span class="text-xs text-muted-foreground bg-background px-2.5 py-1 rounded-md flex-shrink-0">Concluído</span>
          </div>
          <div class="flex items-center gap-4 p-4 bg-muted rounded-lg border border-border hover:border-primary/30 transition-colors cursor-pointer">
            <div class="w-10 h-10 bg-warning/10 rounded-full flex items-center justify-center flex-shrink-0">
              <Clock class="w-5 h-5 text-warning" />
            </div>
            <div class="flex-1 min-w-0">
              <h4 class="font-medium">1.2 Operadores e Expressões</h4>
              <p class="text-sm text-muted-foreground mt-1">Operadores aritméticos, lógicos e de comparação</p>
            </div>
            <span class="text-xs text-warning bg-warning/10 px-2.5 py-1 rounded-md flex-shrink-0">Em progresso</span>
          </div>
          <div class="flex items-center gap-4 p-4 bg-muted rounded-lg border border-border opacity-60 cursor-not-allowed">
            <div class="w-10 h-10 bg-muted rounded-full flex items-center justify-center flex-shrink-0">
              <Lock class="w-5 h-5 text-muted-foreground" />
            </div>
            <div class="flex-1 min-w-0">
              <h4 class="font-medium">1.3 Estruturas Condicionais</h4>
              <p class="text-sm text-muted-foreground mt-1">if, else, switch e operador ternário</p>
            </div>
            <span class="text-xs text-muted-foreground bg-background px-2.5 py-1 rounded-md flex-shrink-0">Bloqueado</span>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>
