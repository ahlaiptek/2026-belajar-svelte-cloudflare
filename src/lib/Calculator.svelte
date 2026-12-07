<script lang="ts">
  type Operator = '+' | '−' | '×' | '÷'

  interface HistoryItem {
    id: number
    expression: string
    result: string
  }

  let current = $state('0')
  let previous = $state<string | null>(null)
  let operator = $state<Operator | null>(null)
  let overwrite = $state(false)
  let expressionPreview = $state('')
  let history = $state<HistoryItem[]>([])
  let showMobileHistory = $state(false)

  const displayLengthClass = $derived(
    current.length > 14
      ? 'text-2xl sm:text-3xl'
      : current.length > 10
        ? 'text-3xl sm:text-4xl'
        : 'text-4xl sm:text-5xl',
  )

  function formatNumber(num: number): string {
    if (!Number.isFinite(num)) return 'Error'
    const rounded = Number.parseFloat(num.toPrecision(12))
    return String(rounded)
  }

  function compute(aStr: string, bStr: string, op: Operator): string {
    const a = Number(aStr)
    const b = Number(bStr)
    if (Number.isNaN(a) || Number.isNaN(b)) return 'Error'

    switch (op) {
      case '+':
        return formatNumber(a + b)
      case '−':
        return formatNumber(a - b)
      case '×':
        return formatNumber(a * b)
      case '÷':
        if (b === 0) return 'Error'
        return formatNumber(a / b)
    }
  }

  function inputDigit(digit: string) {
    if (current === 'Error' || overwrite) {
      current = digit
      overwrite = false
      if (expressionPreview.endsWith('=')) {
        expressionPreview = ''
      }
      return
    }
    current = current === '0' ? digit : current.length < 16 ? current + digit : current
  }

  function inputDecimal() {
    if (current === 'Error' || overwrite) {
      current = '0.'
      overwrite = false
      if (expressionPreview.endsWith('=')) {
        expressionPreview = ''
      }
      return
    }
    if (!current.includes('.')) {
      current += '.'
    }
  }

  function clearAll() {
    current = '0'
    previous = null
    operator = null
    overwrite = false
    expressionPreview = ''
  }

  function backspace() {
    if (current === 'Error' || overwrite) {
      current = '0'
      overwrite = false
      return
    }
    if (current.length <= 1 || (current.length === 2 && current.startsWith('-'))) {
      current = '0'
    } else {
      current = current.slice(0, -1)
    }
  }

  function toggleSign() {
    if (current === '0' || current === 'Error') return
    current = current.startsWith('-') ? current.slice(1) : `-${current}`
  }

  function applyPercent() {
    if (current === 'Error') return
    const val = Number(current)
    if (previous !== null && operator !== null && (operator === '+' || operator === '−')) {
      current = formatNumber((Number(previous) * val) / 100)
    } else {
      current = formatNumber(val / 100)
    }
  }

  function chooseOperator(nextOp: Operator) {
    if (current === 'Error') {
      clearAll()
      return
    }

    if (previous !== null && operator !== null && !overwrite) {
      const result = compute(previous, current, operator)
      current = result
      if (result === 'Error') {
        previous = null
        operator = null
        expressionPreview = ''
        overwrite = true
        return
      }
      previous = result
    } else {
      previous = current
    }

    operator = nextOp
    expressionPreview = `${previous} ${nextOp}`
    overwrite = true
  }

  function evaluate() {
    if (previous === null || operator === null || current === 'Error') return

    const expr = `${previous} ${operator} ${current} =`
    const result = compute(previous, current, operator)

    expressionPreview = expr
    current = result
    previous = null
    operator = null
    overwrite = true

    if (result !== 'Error') {
      history = [{ id: Date.now() + Math.random(), expression: expr, result }, ...history].slice(0, 12)
    }
  }

  function useHistoryItem(item: HistoryItem) {
    current = item.result
    previous = null
    operator = null
    overwrite = true
    expressionPreview = item.expression
    showMobileHistory = false
  }

  function handleKeydown(event: KeyboardEvent) {
    if (event.ctrlKey || event.metaKey || event.altKey) return

    const { key } = event
    if (key >= '0' && key <= '9') {
      event.preventDefault()
      inputDigit(key)
    } else if (key === '.' || key === ',') {
      event.preventDefault()
      inputDecimal()
    } else if (key === '+') {
      event.preventDefault()
      chooseOperator('+')
    } else if (key === '-') {
      event.preventDefault()
      chooseOperator('−')
    } else if (key === '*') {
      event.preventDefault()
      chooseOperator('×')
    } else if (key === '/') {
      event.preventDefault()
      chooseOperator('÷')
    } else if (key === '%') {
      event.preventDefault()
      applyPercent()
    } else if (key === 'Enter' || key === '=') {
      event.preventDefault()
      evaluate()
    } else if (key === 'Backspace') {
      event.preventDefault()
      backspace()
    } else if (key === 'Escape' || key === 'c' || key === 'C') {
      event.preventDefault()
      clearAll()
    }
  }

  const baseBtn =
    'flex h-14 sm:h-15 items-center justify-center rounded-2xl text-xl font-medium transition-all duration-100 active:scale-95 select-none touch-manipulation cursor-pointer focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-orange-500'
  const numBtn = `${baseBtn} bg-slate-100 text-slate-900 hover:bg-slate-200 dark:bg-slate-800 dark:text-slate-100 dark:hover:bg-slate-700`
  const fnBtn = `${baseBtn} bg-slate-200/80 text-slate-700 hover:bg-slate-300/80 dark:bg-slate-700/80 dark:text-slate-200 dark:hover:bg-slate-600/80`
  const opBtn = `${baseBtn} bg-orange-500/15 text-orange-600 hover:bg-orange-500/25 dark:bg-orange-500/20 dark:text-orange-400 dark:hover:bg-orange-500/30`
  const activeOpBtn = `${baseBtn} bg-orange-500 text-white hover:bg-orange-600 shadow-sm`
</script>

<svelte:window onkeydown={handleKeydown} />

<div class="mx-auto flex w-full max-w-4xl flex-col items-center justify-center gap-6 lg:flex-row lg:items-stretch">
  <!-- Main Calculator Card -->
  <section
    aria-label="Kalkulator"
    class="w-full max-w-sm rounded-3xl border border-slate-200/80 bg-white p-4 shadow-xl shadow-slate-200/60 sm:p-5 dark:border-slate-800 dark:bg-slate-900 dark:shadow-black/40"
  >
    <!-- Top bar (Mobile history toggle + indicator) -->
    <div class="mb-3 flex items-center justify-between">
      <span class="text-xs font-semibold tracking-wider text-slate-400 uppercase dark:text-slate-500">
        Kalkulator
      </span>
      <button
        type="button"
        onclick={() => (showMobileHistory = !showMobileHistory)}
        class="inline-flex items-center gap-1.5 rounded-lg px-2.5 py-1 text-xs font-medium text-slate-600 transition hover:bg-slate-100 lg:hidden dark:text-slate-300 dark:hover:bg-slate-800"
      >
        <span>Riwayat</span>
        {#if history.length > 0}
          <span class="rounded-full bg-orange-500/15 px-1.5 py-0.5 text-[10px] font-semibold text-orange-600 dark:text-orange-400">
            {history.length}
          </span>
        {/if}
      </button>
    </div>

    {#if showMobileHistory}
      <!-- Mobile inline history drawer -->
      <div class="mb-4 max-h-64 overflow-y-auto rounded-2xl border border-slate-200 bg-slate-50 p-3 lg:hidden dark:border-slate-800 dark:bg-slate-950/60">
        <div class="mb-2 flex items-center justify-between">
          <span class="text-xs font-semibold text-slate-500 dark:text-slate-400">Riwayat Perhitungan</span>
          {#if history.length > 0}
            <button
              type="button"
              onclick={() => (history = [])}
              class="text-xs font-medium text-rose-500 hover:text-rose-600"
            >
              Hapus
            </button>
          {/if}
        </div>
        {#if history.length === 0}
          <p class="py-6 text-center text-sm text-slate-400 dark:text-slate-500">Belum ada riwayat</p>
        {:else}
          <ul class="space-y-1.5">
            {#each history as item (item.id)}
              <li>
                <button
                  type="button"
                  onclick={() => useHistoryItem(item)}
                  class="flex w-full flex-col items-end rounded-xl px-3 py-2 text-right transition hover:bg-white dark:hover:bg-slate-800"
                >
                  <span class="text-xs text-slate-400 dark:text-slate-500">{item.expression}</span>
                  <span class="text-base font-semibold text-slate-800 dark:text-slate-100">{item.result}</span>
                </button>
              </li>
            {/each}
          </ul>
        {/if}
      </div>
    {/if}

    <!-- Display Screen -->
    <div
      class="mb-4 flex min-h-28 flex-col items-end justify-end rounded-2xl bg-slate-50 px-4 py-3.5 text-right ring-1 ring-slate-200/70 dark:bg-slate-950/70 dark:ring-slate-800"
    >
      <div class="min-h-6 w-full truncate text-sm font-medium text-slate-400 dark:text-slate-500">
        {expressionPreview}
      </div>
      <div
        aria-live="polite"
        class={`mt-1 w-full overflow-x-auto font-semibold tracking-tight text-slate-900 tabular-nums dark:text-white ${displayLengthClass}`}
      >
        {current}
      </div>
    </div>

    <!-- Keypad Grid -->
    <div class="grid grid-cols-4 gap-2.5 sm:gap-3">
      <button type="button" onclick={clearAll} class={fnBtn} aria-label="Hapus semua">
        {current !== '0' || previous !== null ? 'C' : 'AC'}
      </button>
      <button type="button" onclick={backspace} class={fnBtn} aria-label="Hapus satu digit">
        ⌫
      </button>
      <button type="button" onclick={applyPercent} class={fnBtn} aria-label="Persen">
        %
      </button>
      <button
        type="button"
        onclick={() => chooseOperator('÷')}
        class={operator === '÷' && overwrite ? activeOpBtn : opBtn}
        aria-label="Bagi"
      >
        ÷
      </button>

      <button type="button" onclick={() => inputDigit('7')} class={numBtn}>7</button>
      <button type="button" onclick={() => inputDigit('8')} class={numBtn}>8</button>
      <button type="button" onclick={() => inputDigit('9')} class={numBtn}>9</button>
      <button
        type="button"
        onclick={() => chooseOperator('×')}
        class={operator === '×' && overwrite ? activeOpBtn : opBtn}
        aria-label="Kali"
      >
        ×
      </button>

      <button type="button" onclick={() => inputDigit('4')} class={numBtn}>4</button>
      <button type="button" onclick={() => inputDigit('5')} class={numBtn}>5</button>
      <button type="button" onclick={() => inputDigit('6')} class={numBtn}>6</button>
      <button
        type="button"
        onclick={() => chooseOperator('−')}
        class={operator === '−' && overwrite ? activeOpBtn : opBtn}
        aria-label="Kurang"
      >
        −
      </button>

      <button type="button" onclick={() => inputDigit('1')} class={numBtn}>1</button>
      <button type="button" onclick={() => inputDigit('2')} class={numBtn}>2</button>
      <button type="button" onclick={() => inputDigit('3')} class={numBtn}>3</button>
      <button
        type="button"
        onclick={() => chooseOperator('+')}
        class={operator === '+' && overwrite ? activeOpBtn : opBtn}
        aria-label="Tambah"
      >
        +
      </button>

      <button type="button" onclick={toggleSign} class={numBtn} aria-label="Ubah tanda positif negatif">
        ±
      </button>
      <button type="button" onclick={() => inputDigit('0')} class={numBtn}>0</button>
      <button type="button" onclick={inputDecimal} class={numBtn} aria-label="Koma desimal">.</button>
      <button
        type="button"
        onclick={evaluate}
        class={`${baseBtn} bg-orange-500 text-white shadow-md shadow-orange-500/25 hover:bg-orange-600`}
        aria-label="Sama dengan"
      >
        =
      </button>
    </div>
  </section>

  <!-- Desktop History Panel -->
  <aside
    aria-label="Riwayat Perhitungan"
    class="hidden w-72 flex-col rounded-3xl border border-slate-200/80 bg-white p-5 shadow-xl shadow-slate-200/60 lg:flex dark:border-slate-800 dark:bg-slate-900 dark:shadow-black/40"
  >
    <div class="mb-3 flex items-center justify-between">
      <h2 class="text-sm font-semibold text-slate-700 dark:text-slate-200">Riwayat</h2>
      {#if history.length > 0}
        <button
          type="button"
          onclick={() => (history = [])}
          class="cursor-pointer text-xs font-medium text-rose-500 transition hover:text-rose-600"
        >
          Hapus semua
        </button>
      {/if}
    </div>

    {#if history.length === 0}
      <div class="flex flex-1 flex-col items-center justify-center text-center text-sm text-slate-400 dark:text-slate-500">
        <p>Belum ada perhitungan.</p>
        <p class="mt-1 text-xs">Anda juga bisa memakai keyboard.</p>
      </div>
    {:else}
      <ul class="flex-1 space-y-2 overflow-y-auto pr-1">
        {#each history as item (item.id)}
          <li>
            <button
              type="button"
              onclick={() => useHistoryItem(item)}
              class="flex w-full cursor-pointer flex-col items-end rounded-2xl border border-transparent bg-slate-50 px-3.5 py-2.5 text-right transition hover:border-slate-200 hover:bg-slate-100 dark:bg-slate-950/60 dark:hover:border-slate-700 dark:hover:bg-slate-800"
            >
              <span class="text-xs text-slate-400 dark:text-slate-500">{item.expression}</span>
              <span class="text-lg font-semibold text-slate-800 tabular-nums dark:text-slate-100">{item.result}</span>
            </button>
          </li>
        {/each}
      </ul>
    {/if}
  </aside>
</div>
