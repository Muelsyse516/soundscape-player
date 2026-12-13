<script setup>
import { computed, inject, ref, watch } from 'vue'
import {
  Heart,
  Maximize2,
  Music2,
  Pause,
  Play,
  SkipBack,
  SkipForward,
  ListMusic,
  Shuffle,
  Repeat1,
  Volume2,
  VolumeX,
  PanelsTopLeft,
} from 'lucide-vue-next'
import { queueLocation, queueFromPlayer } from '../browseOrigin'
import { time } from '../persistence'
import { useMusic, usePlayer } from '../stores/music'

const props = defineProps({
  playerRoute: { type: Object, required: true },
  inShell: Boolean,
  nowPlaying: Boolean,
})
const origin = computed(() => props.playerRoute.query.from)
const volumeOpen = ref(false)
const volumeBox = ref(null)
const volumeButton = ref(null)

function closeVolume() {
  volumeOpen.value = false
  volumeButton.value.focus()
}

watch([origin, () => props.nowPlaying], () => {
  volumeOpen.value = false
  clearSeekHover()
})
watch(volumeOpen, (open, _, onCleanup) => {
  if (!open) return
  function dismiss(event) {
    if (!volumeBox.value.contains(event.target)) volumeOpen.value = false
  }
  document.addEventListener('pointerdown', dismiss)
  document.addEventListener('focusin', dismiss)
  onCleanup(() => {
    document.removeEventListener('pointerdown', dismiss)
    document.removeEventListener('focusin', dismiss)
  })
})

const galleryDockInShell = inject('galleryDockInShell', false)
const music = useMusic()
const player = usePlayer()
function cycleMode() {
  player.mode = player.modes[(player.modes.indexOf(player.mode) + 1) % player.modes.length]
  music.notify(player.mode)
}
const favorite = computed(() => music.favorites.includes(player.id))
const duration = computed(() => (Number.isFinite(player.duration) ? player.duration : 0))
const progress = computed(() =>
  duration.value > 0 ? Math.min(100, (player.position / duration.value) * 100) : 0,
)
const hoverRatio = ref(null)
const tooltipPercent = computed(() =>
  hoverRatio.value === null ? progress.value : hoverRatio.value * 100,
)
const tooltipTime = computed(() =>
  hoverRatio.value === null ? player.position : hoverRatio.value * duration.value,
)

function trackSeekHover(event) {
  if (!duration.value) return
  const rect = event.currentTarget.getBoundingClientRect()
  if (!rect.width) return
  hoverRatio.value = Math.min(1, Math.max(0, (event.clientX - rect.left) / rect.width))
}

function clearSeekHover() {
  hoverRatio.value = null
}
</script>

<template>
  <footer
    v-if="inShell || !galleryDockInShell"
    class="home-dock"
    :class="{ 'stage-dock': nowPlaying }"
    aria-label="播放与收藏"
  >
    <RouterLink
      v-if="player.song && !nowPlaying"
      class="home-dock-track is-link"
      :to="playerRoute"
      aria-label="进入播放页"
    >
      <img :src="player.song.cover" alt="" />
      <span class="home-dock-meta">
        <b>{{ player.song.title }}</b>
        <span>{{ player.song.artist }}</span>
      </span>
    </RouterLink>
    <div v-else class="home-dock-track">
      <img v-if="player.song" :src="player.song.cover" alt="" />
      <span v-else class="home-dock-placeholder" aria-hidden="true"><Music2 /></span>
      <span class="home-dock-meta">
        <b>{{ player.song?.title || '暂无曲目' }}</b>
        <span v-if="player.song">{{ player.song.artist }}</span>
      </span>
    </div>
    <div class="home-dock-transport">
      <button
        type="button"
        class="home-icon"
        aria-label="上一首"
        :disabled="!player.song"
        @click="player.step(-1)"
      >
        <SkipBack aria-hidden="true" />
      </button>
      <button
        type="button"
        class="home-icon home-dock-play"
        :aria-label="player.playing ? '暂停' : '播放'"
        :disabled="!player.song"
        @click="player.toggle"
      >
        <Pause v-if="player.playing" aria-hidden="true" />
        <Play v-else aria-hidden="true" />
      </button>
      <button
        type="button"
        class="home-icon"
        aria-label="下一首"
        :disabled="!player.song"
        @click="player.step(1)"
      >
        <SkipForward aria-hidden="true" />
      </button>
    </div>
    <div class="home-dock-actions">
      <button
        type="button"
        class="home-icon home-mode"
        :title="player.mode"
        :aria-label="'播放模式：' + player.mode"
        @click="cycleMode"
      >
        <Shuffle v-if="player.mode === '随机播放'" />
        <Repeat1 v-else-if="player.mode === '单曲循环'" />
        <ListMusic v-else />
      </button>
      <div ref="volumeBox" class="home-volume" @keydown.esc.prevent="closeVolume">
        <button
          ref="volumeButton"
          type="button"
          class="home-icon"
          aria-label="音量"
          title="音量"
          :aria-expanded="volumeOpen"
          @click="volumeOpen = !volumeOpen"
        >
          <Volume2 v-if="player.volume" />
          <VolumeX v-else />
        </button>
        <div v-if="volumeOpen" class="home-popover home-volume-panel">
          <input
            v-model.number="player.volume"
            type="range"
            min="0"
            max="1"
            step="0.01"
            aria-label="调节音量"
          />
          <span>{{ Math.round(player.volume * 100) }}%</span>
        </div>
      </div>
      <button
        type="button"
        class="home-icon home-dock-heart"
        aria-label="收藏当前曲目"
        :aria-pressed="favorite"
        :disabled="!player.song"
        @click="music.favorite(player.id)"
      >
        <Heart aria-hidden="true" />
      </button>
      <RouterLink
        class="home-icon"
        :to="nowPlaying ? queueFromPlayer(playerRoute.query) : queueLocation(origin)"
        aria-label="队列"
        title="队列拼贴"
      >
        <PanelsTopLeft aria-hidden="true" />
      </RouterLink>
      <RouterLink
        v-if="player.song && !nowPlaying"
        class="home-icon"
        :to="playerRoute"
        aria-label="展开播放页"
      >
        <Maximize2 aria-hidden="true" />
      </RouterLink>
    </div>
    <div
      class="home-seek"
      :style="{
        '--home-progress': progress + '%',
        '--home-tip': tooltipPercent + '%',
      }"
      @pointermove="trackSeekHover"
      @pointerleave="clearSeekHover"
    >
      <span v-if="duration" class="home-seek-tip" aria-hidden="true">
        {{ time(tooltipTime) }} / {{ time(duration) }}
      </span>
      <input
        type="range"
        min="0"
        :max="duration"
        step="0.1"
        :value="Math.min(duration, player.position)"
        :disabled="!duration"
        aria-label="播放进度"
        :aria-valuetext="time(player.position) + ' / ' + time(duration)"
        @input="player.seek($event.target.value)"
      />
    </div>
  </footer>
</template>
