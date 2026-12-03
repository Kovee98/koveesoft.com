<script setup lang="ts">
useSiteSeo({
  path: '/games',
  title: 'Games | Koveesoft',
  description: 'Explore Paper Sudoku and Paper Nonogram, two paper-inspired puzzle games from independent software studio Koveesoft.',
})

interface GameSlot {
  slot: string
  title?: string
  tagline?: string
  genre?: string
  artwork?: string
  color?: string
  status: string
}

const games: GameSlot[] = [
  {
    slot: '01',
    title: 'Paper Sudoku',
    tagline: 'Write it in. Like paper.',
    genre: 'Puzzle',
    artwork: '/images/paper-sudoku.svg',
    color: '#4c679a',
    status: 'Coming soon',
  },
  {
    slot: '02',
    title: 'Paper Nonogram',
    tagline: 'Shade the squares. Reveal the picture.',
    genre: 'Puzzle',
    artwork: '/images/paper-nonogram.svg',
    color: '#3a6055',
    status: 'In development',
  },
  { slot: '03', status: 'Title TBA' },
]
</script>

<template>
  <section class="games" aria-labelledby="games-title">
    <div class="games-head">
      <div>
        <p class="eyebrow">Game Catalog</p>
        <h1 id="games-title">Games<span class="dot">.</span></h1>
      </div>
    </div>

    <ul class="slots" aria-label="Games">
      <li v-for="game in games" :key="game.slot" class="slot" :class="{ 'slot-filled': game.title }">
        <div
          class="slot-art"
          :style="game.color ? { '--slot-color': game.color } : undefined"
          aria-hidden="true"
        >
          <span class="slot-tag">{{ game.genre ?? `Slot ${game.slot}` }}</span>
          <img v-if="game.artwork" class="slot-image" :src="game.artwork" width="360" height="360" alt="">
          <span v-else class="slot-glyph">?</span>
          <span class="slot-status">Status // {{ game.title ? game.status : 'TBA' }}</span>
        </div>
        <div class="slot-meta">
          <h2 v-if="game.title" class="slot-title">{{ game.title }}</h2>
          <p v-else class="slot-title">Coming soon</p>
          <span class="slot-sub">{{ game.status }}</span>
        </div>
        <p v-if="game.tagline" class="slot-tagline">{{ game.tagline }}</p>
      </li>
    </ul>
  </section>
</template>
