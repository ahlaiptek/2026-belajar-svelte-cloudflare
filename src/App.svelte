<script lang="ts">
  import Calculator from './lib/Calculator.svelte'

  let dark = $state(false)

  $effect(() => {
    const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches
    dark = prefersDark
  })

  $effect(() => {
    document.documentElement.classList.toggle('dark', dark)
  })
</script>

<div
  class="min-h-dvh bg-slate-100 text-slate-900 transition-colors duration-200 dark:bg-slate-950 dark:text-slate-100"
>
  <header class="mx-auto flex max-w-4xl items-center justify-between px-4 pt-5 pb-2 sm:px-6 sm:pt-7">
    <div>
      <h1 class="text-lg font-bold tracking-tight sm:text-xl">Kalkulator Sederhana</h1>
      <p class="text-xs text-slate-500 dark:text-slate-400">Svelte + Tailwind CSS di Cloudflare</p>
    </div>

    <button
      type="button"
      onclick={() => (dark = !dark)}
      class="inline-flex cursor-pointer items-center gap-2 rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs font-medium text-slate-700 shadow-xs transition hover:bg-slate-50 dark:border-slate-800 dark:bg-slate-900 dark:text-slate-200 dark:hover:bg-slate-800"
      aria-label="Ubah tema"
    >
      <span>{dark ? '☀️ Terang' : '🌙 Gelap'}</span>
    </button>
  </header>

  <main class="flex min-h-[calc(100dvh-5rem)] items-center justify-center px-4 py-6 sm:px-6">
    <Calculator />
  </main>
</div>
