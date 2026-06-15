<script setup>
import { ref, computed } from 'vue'

const numeroA = ref('')
const numeroB = ref('')
const operacao = ref('+')

const operacoes = [
  { valor: '+', simbolo: '+', nome: 'Adição' },
  { valor: '-', simbolo: '−', nome: 'Subtração' },
  { valor: '*', simbolo: '×', nome: 'Multiplicação' },
  { valor: '/', simbolo: '÷', nome: 'Divisão' },
]

const simboloAtual = computed(() => {
  const op = operacoes.find((o) => o.valor === operacao.value)
  return op ? op.simbolo : '?'
})

const resultado = computed(() => {
  const a = parseFloat(numeroA.value)
  const b = parseFloat(numeroB.value)

  if (numeroA.value === '' || numeroB.value === '' || isNaN(a) || isNaN(b)) {
    return null
  }

  switch (operacao.value) {
    case '+':
      return a + b
    case '-':
      return a - b
    case '*':
      return a * b
    case '/':
      if (b === 0) return Infinity
      return a / b
    default:
      return null
  }
})

const resultadoFormatado = computed(() => {
  if (resultado.value === null) return '— — —'
  if (resultado.value === Infinity) return 'Erro: ÷ por 0'

  // Evita dízimas com ruído de ponto flutuante, mantendo até 6 casas decimais
  const arredondado = Math.round(resultado.value * 1e6) / 1e6
  return arredondado.toString().replace('.', ',')
})

const emErro = computed(() => resultado.value === Infinity)
</script>

<template>
  <main class="calculadora">
    <header class="cabecalho">
      <span class="rotulo">Vue 3 · Reativo</span>
      <h1>Calculadora Aritmética</h1>
      <p class="subtitulo">
        Altere os campos abaixo e o resultado é recalculado na hora, sem precisar clicar em nada.
      </p>
    </header>

    <section class="visor" :class="{ 'visor--erro': emErro }">
      <div class="visor__expressao">
        <span class="visor__numero">{{ numeroA !== '' ? numeroA : '0' }}</span>
        <span class="visor__operador">{{ simboloAtual }}</span>
        <span class="visor__numero">{{ numeroB !== '' ? numeroB : '0' }}</span>
        <span class="visor__operador">=</span>
      </div>
      <div class="visor__resultado">{{ resultadoFormatado }}</div>
    </section>

    <section class="campos">
      <label class="campo">
        <span class="campo__rotulo">Primeiro número</span>
        <input
          v-model="numeroA"
          type="number"
          placeholder="0"
          inputmode="decimal"
          aria-label="Primeiro número"
        />
      </label>

      <label class="campo campo--operacao">
        <span class="campo__rotulo">Operação</span>
        <select v-model="operacao" aria-label="Operação aritmética">
          <option v-for="op in operacoes" :key="op.valor" :value="op.valor">
            {{ op.simbolo }} {{ op.nome }}
          </option>
        </select>
      </label>

      <label class="campo">
        <span class="campo__rotulo">Segundo número</span>
        <input
          v-model="numeroB"
          type="number"
          placeholder="0"
          inputmode="decimal"
          aria-label="Segundo número"
        />
      </label>
    </section>

    <p class="rodape">Operações disponíveis: adição, subtração, multiplicação e divisão.</p>
  </main>
</template>

<style scoped>
.calculadora {
  width: 100%;
  max-width: 460px;
  background: #fffdf9;
  border: 2px solid var(--ink);
  border-radius: 10px;
  padding: 32px;
  box-shadow: 8px 8px 0 var(--accent-soft);
}

.cabecalho {
  margin-bottom: 24px;
}

.rotulo {
  display: inline-block;
  font-family: 'Space Mono', monospace;
  font-size: 12px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--accent);
  background: var(--accent-soft);
  padding: 4px 10px;
  border-radius: 4px;
  margin-bottom: 12px;
}

h1 {
  font-family: 'Manrope', sans-serif;
  font-weight: 800;
  font-size: 28px;
  margin: 0 0 8px;
  letter-spacing: -0.01em;
}

.subtitulo {
  margin: 0;
  color: var(--ink-soft);
  font-size: 14px;
  line-height: 1.5;
}

.visor {
  background: var(--display-bg);
  color: var(--display-ink);
  border: 2px solid var(--display-ink);
  border-radius: 8px;
  padding: 18px 20px;
  margin-bottom: 24px;
  font-family: 'Space Mono', monospace;
  box-shadow: inset 0 2px 6px rgba(0, 0, 0, 0.12);
  transition: background 0.2s ease, color 0.2s ease;
}

.visor--erro {
  background: #f4d3cf;
  color: #7a2c20;
  border-color: #7a2c20;
}

.visor__expressao {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  align-items: baseline;
  font-size: 16px;
  opacity: 0.75;
  margin-bottom: 6px;
  word-break: break-all;
}

.visor__operador {
  font-weight: 700;
}

.visor__resultado {
  font-size: 32px;
  font-weight: 700;
  letter-spacing: 0.02em;
  word-break: break-all;
  min-height: 1.2em;
}

.campos {
  display: flex;
  gap: 12px;
  align-items: flex-end;
}

.campo {
  display: flex;
  flex-direction: column;
  gap: 6px;
  flex: 1;
}

.campo--operacao {
  flex: 1.1;
}

.campo__rotulo {
  font-size: 12px;
  font-weight: 600;
  color: var(--ink-soft);
  text-transform: uppercase;
  letter-spacing: 0.06em;
}

input,
select {
  font-family: 'Space Mono', monospace;
  font-size: 16px;
  padding: 10px 12px;
  border: 2px solid var(--ink);
  border-radius: 6px;
  background: #fff;
  color: var(--ink);
  width: 100%;
}

select {
  cursor: pointer;
  font-family: 'Manrope', sans-serif;
  font-weight: 600;
}

input:focus,
select:focus {
  outline: none;
  border-color: var(--accent);
  box-shadow: 0 0 0 3px var(--accent-soft);
}

.rodape {
  margin: 20px 0 0;
  font-size: 12px;
  color: var(--ink-soft);
  text-align: center;
}

@media (max-width: 480px) {
  .campos {
    flex-direction: column;
    align-items: stretch;
  }

  .visor__resultado {
    font-size: 26px;
  }
}
</style>
