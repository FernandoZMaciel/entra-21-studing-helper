<script setup>
import { RouterLink, RouterView } from 'vue-router'
import { BookOpen, Palette } from 'lucide-vue-next'
</script>

<template>
  <div class="min-h-screen bg-background">
    <header class="bg-card border-b border-border sticky top-0 z-50">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-16">
          <RouterLink to="/" class="flex items-center gap-2 hover:opacity-80 transition-opacity">
            <div class="w-8 h-8 bg-primary rounded-lg flex items-center justify-center">
              <span class="text-white font-bold text-sm">E</span>
            </div>
            <span class="font-semibold">Entra21 Helper</span>
          </RouterLink>
          <nav class="flex items-center gap-1">
            <RouterLink 
              to="/" 
              class="flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-medium hover:bg-muted transition-colors"
              active-class="bg-muted text-foreground"
            >
              <BookOpen class="w-4 h-4" />
              <span class="hidden sm:inline">Início</span>
            </RouterLink>
            <RouterLink 
              to="/design-system" 
              class="flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-medium hover:bg-muted transition-colors"
              active-class="bg-muted text-foreground"
            >
              <Palette class="w-4 h-4" />
              <span class="hidden sm:inline">Design System</span>
            </RouterLink>
          </nav>
        </div>
      </div>
    </header>

    <RouterView />

    <footer class="bg-card border-t border-border mt-16">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
        <div class="flex flex-col md:flex-row items-center justify-between gap-4">
          <div class="flex items-center gap-2">
            <div class="w-6 h-6 bg-primary rounded-md flex items-center justify-center">
              <span class="text-white font-bold text-xs">E</span>
            </div>
            <span class="font-medium text-sm">Entra21 Helper</span>
          </div>
          <p class="text-sm text-muted-foreground">Feito para os alunos do Entra21</p>
        </div>
      </div>
    </footer>
  </div>
</template>
