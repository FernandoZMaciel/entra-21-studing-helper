<script setup>
import { BookOpen, Code, FileText, ArrowRight } from 'lucide-vue-next'
</script>

<template>
  <div class="min-h-screen">
    <section class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-24">
      <div class="text-center max-w-2xl mx-auto">
        <h1 class="text-4xl md:text-5xl font-bold mb-6">
          Entra21 Helper
        </h1>
        <p class="text-lg text-muted-foreground mb-8">
          Página de estudos para os alunos do curso Entra21. Acesse conteúdos, exercícios e materiais complementares.
        </p>
        <div class="flex flex-wrap justify-center gap-4">
          <a href="/design-system" class="inline-flex items-center gap-2 bg-primary text-white px-6 py-3 rounded-lg font-medium hover:bg-primary-dark transition-colors">
            Ver Design System
            <ArrowRight class="w-4 h-4" />
          </a>
        </div>
      </div>
    </section>

    <section class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div class="bg-card border border-border rounded-xl p-6 hover:border-primary/50 transition-colors">
          <div class="w-12 h-12 bg-primary/10 rounded-xl flex items-center justify-center mb-4">
            <BookOpen class="w-6 h-6 text-primary" />
          </div>
          <h3 class="font-semibold text-lg mb-2">Módulos</h3>
          <p class="text-sm text-muted-foreground">Organize seus estudos por módulos e tópicos para uma aprendizagem estruturada.</p>
        </div>
        <div class="bg-card border border-border rounded-xl p-6 hover:border-accent/50 transition-colors">
          <div class="w-12 h-12 bg-accent/10 rounded-xl flex items-center justify-center mb-4">
            <Code class="w-6 h-6 text-accent" />
          </div>
          <h3 class="font-semibold text-lg mb-2">Hands-on</h3>
          <p class="text-sm text-muted-foreground">Pratique com exercícios interativos e projetos reais do mercado.</p>
        </div>
        <div class="bg-card border border-border rounded-xl p-6 hover:border-success/50 transition-colors">
          <div class="w-12 h-12 bg-success/10 rounded-xl flex items-center justify-center mb-4">
            <FileText class="w-6 h-6 text-success" />
          </div>
          <h3 class="font-semibold text-lg mb-2">Materiais</h3>
          <p class="text-sm text-muted-foreground">Acesse apostilas, slides e recursos extras para complementar seus estudos.</p>
        </div>
      </div>
    </section>
  </div>
</template>
