<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{ clicks: number }>()

type Direction = 'to-server' | 'to-client'
type Recipient = 'client1' | 'client2' | 'both'
type Step = { phase: string, message: string, direction: Direction, client: Recipient }

const steps: Step[] = [
  { phase: 'Anmeldung', message: 'REGISTER', direction: 'to-server', client: 'client1' },
  { phase: 'Anmeldung', message: 'REGISTERED', direction: 'to-client', client: 'client1' },
  { phase: 'Anmeldung', message: 'REGISTER', direction: 'to-server', client: 'client2' },
  { phase: 'Anmeldung', message: 'REGISTERED', direction: 'to-client', client: 'client2' },
  { phase: 'Rundenstart', message: 'ROUND STARTING', direction: 'to-client', client: 'both' },
  { phase: 'Rundenstart', message: 'JOIN', direction: 'to-server', client: 'client1' },
  { phase: 'Rundenstart', message: 'JOIN', direction: 'to-server', client: 'client2' },
  { phase: 'Rundenstart', message: 'ROUND STARTED', direction: 'to-client', client: 'both' },
  { phase: 'Rundenstart', message: 'CARDS', direction: 'to-client', client: 'client1' },
  { phase: 'Rundenstart', message: 'CARDS', direction: 'to-client', client: 'client2' },
  { phase: 'Pre-Flop', message: 'YOUR TURN', direction: 'to-client', client: 'client2' },
  { phase: 'Pre-Flop', message: 'CALL', direction: 'to-server', client: 'client2' },
  { phase: 'Pre-Flop', message: 'YOUR TURN', direction: 'to-client', client: 'client1' },
  { phase: 'Pre-Flop', message: 'CALL', direction: 'to-server', client: 'client1' },
  { phase: 'Flop', message: 'BOARD', direction: 'to-client', client: 'both' },
  { phase: 'Flop', message: 'YOUR TURN', direction: 'to-client', client: 'client2' },
  { phase: 'Flop', message: 'RAISE', direction: 'to-server', client: 'client2' },
  { phase: 'Flop', message: 'YOUR TURN', direction: 'to-client', client: 'client1' },
  { phase: 'Flop', message: 'CALL', direction: 'to-server', client: 'client1' },
  { phase: 'Turn', message: 'BOARD', direction: 'to-client', client: 'both' },
  { phase: 'Turn', message: 'YOUR TURN', direction: 'to-client', client: 'client2' },
  { phase: 'Turn', message: 'CALL', direction: 'to-server', client: 'client2' },
  { phase: 'Turn', message: 'YOUR TURN', direction: 'to-client', client: 'client1' },
  { phase: 'Turn', message: 'CALL', direction: 'to-server', client: 'client1' },
  { phase: 'River', message: 'BOARD', direction: 'to-client', client: 'both' },
  { phase: 'River', message: 'YOUR TURN', direction: 'to-client', client: 'client2' },
  { phase: 'River', message: 'CALL', direction: 'to-server', client: 'client2' },
  { phase: 'River', message: 'YOUR TURN', direction: 'to-client', client: 'client1' },
  { phase: 'River', message: 'CALL', direction: 'to-server', client: 'client1' },
  { phase: 'Showdown', message: 'SCORE', direction: 'to-client', client: 'both' },
]

const step = computed(() => steps[props.clicks - 1])
const visibleSteps = computed(() => steps.slice(0, props.clicks))
const hasCards = (client: 'client1' | 'client2') =>
  visibleSteps.value.some(step => step.message === 'CARDS' && step.client === client)
const showdown = computed(() => visibleSteps.value.some(step => step.phase === 'Showdown'))
const hands = {
  client1: [{ rank: 'A', suit: '♠', red: false }, { rank: 'K', suit: '♣', red: false }],
  client2: [{ rank: 'Q', suit: '♥', red: true }, { rank: 'J', suit: '♥', red: true }],
}
const describeHand = (client: 'client1' | 'client2') =>
  !hasCards(client) ? '' : showdown.value
    ? `${client === 'client1' ? 'Client 1' : 'Client 2'}: ${hands[client].map(card => card.rank + card.suit).join(', ')}. `
    : `${client === 'client1' ? 'Client 1' : 'Client 2'} hat zwei verdeckte Karten. `
const board = [
  { rank: 'A', suit: '♥', red: true },
  { rank: 'K', suit: '♦', red: true },
  { rank: '7', suit: '♣', red: false },
  { rank: '2', suit: '♠', red: false },
  { rank: '10', suit: '♥', red: true },
]
const boardCount = computed(() => {
  const boards = visibleSteps.value.filter(step => step.message === 'BOARD').length
  return boards === 0 ? 0 : boards + 2
})
</script>

<template>
  <div class="udp-flow">
    <div class="phase">{{ step ? `${step.phase}${step.client === 'both' ? ' · Broadcast' : ''}` : 'Beispielrunde' }}</div>
    <svg viewBox="0 0 840 340" role="img" :aria-label="`${step ? `${step.phase}: ${step.message}${step.client === 'both' ? ' als Broadcast' : ''}` : 'Server über Client 1 und Client 2'}. ${describeHand('client1')}${describeHand('client2')}${boardCount ? `Board: ${board.slice(0, boardCount).map(card => card.rank + card.suit).join(', ')}` : ''}`">
      <defs>
        <marker id="udp-arrowhead" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse">
          <path d="M 0 0 L 10 5 L 0 10 z" fill="#000" />
        </marker>
      </defs>
      <circle cx="420" cy="65" r="62" class="node" />
      <circle cx="180" cy="265" r="62" class="node" />
      <circle cx="660" cy="265" r="62" class="node" />
      <text x="420" y="58" class="go-label">Go</text>
      <text x="420" y="84" class="node-label">Server</text>
      <text x="180" y="272" class="node-label">Client 1</text>
      <text x="660" y="272" class="node-label">Client 2</text>
      <g v-for="client in (['client1', 'client2'] as const)" :key="client">
        <g v-if="hasCards(client)" :transform="`translate(${client === 'client1' ? 28 : 744} 244)`">
          <g v-for="(card, index) in hands[client]" :key="index" :transform="`translate(${index * 34} 0)`">
            <template v-if="showdown">
              <rect width="29" height="42" rx="3" class="card-face" />
              <text x="14.5" y="18" :class="['hole-card-text', { red: card.red }]">{{ card.rank }}</text>
              <text x="14.5" y="36" :class="['hole-card-text', { red: card.red }]">{{ card.suit }}</text>
            </template>
            <template v-else>
              <rect width="29" height="42" rx="3" class="card-back" />
              <path d="M 5 5 L 24 37 M 24 5 L 5 37" class="card-pattern" />
            </template>
          </g>
        </g>
      </g>
      <g v-if="boardCount">
        <text x="420" y="231" class="board-label">Board</text>
        <g v-for="(card, index) in board.slice(0, boardCount)" :key="index" :transform="`translate(${318 + index * 42} 243)`">
          <rect width="36" height="50" rx="3" class="card-face" />
          <text x="18" y="20" :class="['card-text', { red: card.red }]">{{ card.rank }}</text>
          <text x="18" y="41" :class="['card-text', { red: card.red }]">{{ card.suit }}</text>
        </g>
      </g>
      <g v-if="step && (step.client === 'client1' || step.client === 'both')">
        <line :x1="step.direction === 'to-server' ? 238 : 362" :y1="step.direction === 'to-server' ? 217 : 113" :x2="step.direction === 'to-server' ? 362 : 238" :y2="step.direction === 'to-server' ? 113 : 217" class="arrow" />
        <text x="265" y="150" class="message">{{ step.message }}</text>
      </g>
      <g v-if="step && (step.client === 'client2' || step.client === 'both')">
        <line :x1="step.direction === 'to-server' ? 602 : 478" :y1="step.direction === 'to-server' ? 217 : 113" :x2="step.direction === 'to-server' ? 478 : 602" :y2="step.direction === 'to-server' ? 113 : 217" class="arrow" />
        <text x="575" y="150" class="message">{{ step.message }}</text>
      </g>
    </svg>
    <div class="hint">
      <template v-if="step">{{ clicks }} / {{ steps.length }} · Pro Klick die nächste Nachricht</template>
      <template v-else>Pro Klick die nächste Nachricht</template>
    </div>
  </div>
</template>

<style scoped>
.udp-flow { margin-top: 0.5rem; }
.phase { text-align: center; font-size: 1.3rem; font-weight: 600; }
svg { display: block; width: 100%; max-height: 340px; margin-top: 0.75rem; font-family: Helvetica, Arial, sans-serif; }
.node { fill: #fff; stroke: #000; stroke-width: 3; }
.node-label { text-anchor: middle; font-size: 20px; font-weight: 700; fill: #000; }
.go-label { text-anchor: middle; font-size: 25px; font-weight: 700; font-style: italic; fill: #00add8; }
.arrow { stroke: #000; stroke-width: 2.5; marker-end: url(#udp-arrowhead); }
.message { text-anchor: middle; font-size: 17px; fill: #000; paint-order: stroke; stroke: #fff; stroke-width: 5px; stroke-linejoin: round; }
.card-back { fill: #3465a4; stroke: #000; stroke-width: 1.5; }
.card-pattern { fill: none; stroke: #fff; stroke-width: 1; }
.card-face { fill: #fff; stroke: #000; stroke-width: 1.5; }
.card-text, .hole-card-text { text-anchor: middle; font-size: 18px; font-weight: 700; fill: #000; }
.hole-card-text { font-size: 16px; }
.card-text.red, .hole-card-text.red { fill: #c62828; }
.board-label { text-anchor: middle; font-size: 16px; font-weight: 700; fill: #000; }
.hint { text-align: center; color: #555; font-size: 0.9rem; }
</style>
