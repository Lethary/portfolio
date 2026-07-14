<script setup lang="ts">
import { mdiWeatherNight, mdiWeatherSunny } from '@mdi/js'
import { typingTexts } from '~/config/typingTexts'

const currentText = ref('')
const isReducedMotion = ref(false)
const isDark = ref(false)
let animationTimer: ReturnType<typeof setTimeout> | undefined
let mediaQuery: MediaQueryList | undefined

const firstText = typingTexts.find((item) => item.text.length > 0)?.text ?? ''

function schedule(callback: () => void, delay: number) {
  animationTimer = setTimeout(callback, delay)
}

function startTyping() {
  if (isReducedMotion.value || typingTexts.length === 0) {
    currentText.value = firstText
    return
  }

  let textIndex = 0

  const typeText = (characterIndex = 0) => {
    const item = typingTexts[textIndex]

    if (!item) return

    if (characterIndex < item.text.length) {
      currentText.value = item.text.slice(0, characterIndex + 1)
      schedule(() => typeText(characterIndex + 1), item.typingSpeed)
      return
    }

    schedule(deleteText, item.displayDuration)
  }

  const deleteText = () => {
    const item = typingTexts[textIndex]

    if (!item) return

    if (currentText.value.length > 0) {
      currentText.value = currentText.value.slice(0, -1)
      schedule(deleteText, item.deletingSpeed)
      return
    }

    textIndex = (textIndex + 1) % typingTexts.length
    schedule(() => typeText(), typingTexts[textIndex]?.typingSpeed ?? 80)
  }

  typeText()
}

function handleMotionChange(event: MediaQueryListEvent) {
  isReducedMotion.value = event.matches
  if (event.matches) {
    if (animationTimer) clearTimeout(animationTimer)
    currentText.value = firstText
  } else {
    currentText.value = ''
    startTyping()
  }
}

function setTheme(dark: boolean) {
  isDark.value = dark
  document.documentElement.classList.toggle('dark', dark)
  document.documentElement.classList.toggle('light', !dark)
  localStorage.setItem('portfolio-theme', dark ? 'dark' : 'light')
}

function toggleTheme() {
  setTheme(!isDark.value)
}

onMounted(() => {
  mediaQuery = window.matchMedia('(prefers-reduced-motion: reduce)')
  isReducedMotion.value = mediaQuery.matches
  mediaQuery.addEventListener('change', handleMotionChange)
  const savedTheme = localStorage.getItem('portfolio-theme')
  const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches
  setTheme(savedTheme ? savedTheme === 'dark' : prefersDark)
  startTyping()
})

onBeforeUnmount(() => {
  if (animationTimer) clearTimeout(animationTimer)
  mediaQuery?.removeEventListener('change', handleMotionChange)
})
</script>

<template>
  <main class="grid h-screen place-items-center bg-portfolio-background font-body text-portfolio-foreground">
    <div class="flex h-[90vh] w-[90vw] flex-col overflow-hidden px-6 py-8 sm:px-10">
      <header class="flex items-center justify-between">
        <span class="font-heading text-sm text-portfolio-subtle" aria-label="Portfolio">
          Portfolio
        </span>
        <button
          class="grid size-10 place-items-center rounded-full border border-portfolio-line text-portfolio-muted hover:text-portfolio-foreground focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-portfolio-accent"
          type="button"
          :aria-label="isDark ? 'Activer le mode clair' : 'Activer le mode sombre'"
          @click="toggleTheme"
        >
          <svg class="size-5" viewBox="0 0 24 24" aria-hidden="true">
            <path fill="currentColor" :d="isDark ? mdiWeatherSunny : mdiWeatherNight" />
          </svg>
        </button>
      </header>

      <section class="mx-auto grid w-full min-w-[95%] flex-1 items-center gap-12 lg:grid-cols-2 lg:gap-20">
        <div>
          <h1 class="font-heading text-6xl leading-tight tracking-tight">
            <span>Je suis </span>
            <span class="text-portfolio-subtle" aria-live="polite">{{ currentText }}</span><span class="text-portfolio-accent animate-pulse" aria-hidden="true">|</span>
          </h1>
        </div>

        <div class="grid aspect-square w-full max-w-lg place-items-center rounded-3xl border border-dashed border-portfolio-line text-sm text-portfolio-muted" role="img" aria-label="Emplacement pour votre photo">
          Votre photo
        </div>
      </section>

      <footer class="flex justify-between text-xs text-portfolio-muted">
        <span>Accueil</span>
        <span aria-hidden="true">01</span>
      </footer>
    </div>
  </main>
</template>
