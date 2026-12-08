<script setup lang="ts">
useSiteSeo({
  path: '/games',
  title: 'Games | Koveesoft',
  description: 'Games and apps from independent software studio Koveesoft, including Paper Sudoku, Paper Nonogram, and BlueTube for Roku.',
})

interface Slot {
  slot: string
  title?: string
  tagline?: string
  genre?: string
  artwork?: string
  color?: string
  status: string
  store?: { label: string; url: string }
}

interface Section {
  id: string
  eyebrow: string
  title: string
  items: Slot[]
}

const sections: Section[] = [
  {
    id: 'games',
    eyebrow: 'Game Catalog',
    title: 'Games',
    items: [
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
    ],
  },
  {
    id: 'other',
    eyebrow: 'Apps & Tools',
    title: 'Other',
    items: [
      {
        slot: '01',
        title: 'BlueTube',
        tagline: 'A privacy-focused YouTube client for Roku.',
        genre: 'Roku app',
        artwork: '/images/bluetube.svg',
        color: '#173f66',
        status: 'Available now',
        store: {
          label: 'Get it on Roku',
          url: 'https://channelstore.roku.com/details/a9af41503e70bfe1ad7d52c665be8a5c:95d72a8846be19ff0a89a54a58823944/bluetube',
        },
      },
    ],
  },
]
</script>

<template>
  <div class="games">
    <section
      v-for="(section, index) in sections"
      :id="section.id"
      :key="section.id"
      class="games-section"
      :aria-labelledby="`${section.id}-title`"
    >
      <div class="games-head">
        <div>
          <p class="eyebrow">{{ section.eyebrow }}</p>
          <h1 v-if="index === 0" :id="`${section.id}-title`">{{ section.title }}<span class="dot">.</span></h1>
          <h2 v-else :id="`${section.id}-title`" class="section-title">{{ section.title }}<span class="dot">.</span></h2>
        </div>
      </div>

      <ul class="slots" :aria-label="section.title">
        <li v-for="item in section.items" :key="item.slot" class="slot" :class="{ 'slot-filled': item.title }">
          <div
            class="slot-art"
            :style="item.color ? { '--slot-color': item.color } : undefined"
            aria-hidden="true"
          >
            <span class="slot-tag">{{ item.genre ?? `Slot ${item.slot}` }}</span>
            <img v-if="item.artwork" class="slot-image" :src="item.artwork" width="360" height="360" alt="">
            <span v-else class="slot-glyph">?</span>
            <span class="slot-status">Status // {{ item.title ? item.status : 'TBA' }}</span>
          </div>
          <div class="slot-meta">
            <component :is="index === 0 ? 'h2' : 'h3'" v-if="item.title" class="slot-title">{{ item.title }}</component>
            <p v-else class="slot-title">Coming soon</p>
            <span class="slot-sub">{{ item.status }}</span>
          </div>
          <p v-if="item.tagline" class="slot-tagline">{{ item.tagline }}</p>
          <a
            v-if="item.store"
            class="cta slot-cta"
            :href="item.store.url"
            target="_blank"
            rel="noopener"
          >{{ item.store.label }} <span aria-hidden="true">&rarr;</span><span class="sr-only"> (opens in a new tab)</span></a>
        </li>
      </ul>
    </section>
  </div>
</template>