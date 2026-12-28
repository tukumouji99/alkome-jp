<template>
  <div class="container mx-auto">
    <p class="text-4xl font-black py-4">Recent</p>
    <div class="layout">
      <div class="video">
        <div ref="playerEl"></div>
      </div>
      <div class="list-wrap"><ul class="list">
        <li
          v-for="(video, i) in videos"
          :key="video.id"
          :class="{ active: i === current }"
          @click="play(i)"
        >
          <span class="num">{{ i + 1 }}</span>
          <img :src="`https://i.ytimg.com/vi/${video.id}/mqdefault.jpg`" alt="" loading="lazy" />
          <span class="title">{{ video.title }}</span>
        </li>
      </ul></div>
    </div>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'

const PLAYLIST_ID = 'PLDcriLXfHEdH0DsPLIbWXivkm7TCHAYkF'
const playerEl = ref(null)
const videos = ref([])
const current = ref(0)
let player = null

function loadYouTubeApi() {
  return new Promise((resolve) => {
    if (window.YT?.Player) return resolve()
    const prev = window.onYouTubeIframeAPIReady
    window.onYouTubeIframeAPIReady = () => { prev?.(); resolve() }
    const tag = document.createElement('script')
    tag.src = 'https://www.youtube.com/iframe_api'
    document.head.appendChild(tag)
  })
}

async function fetchTitles(ids) {
  videos.value = ids.map((id) => ({ id, title: id }))
  await Promise.all(ids.map(async (id, i) => {
    try {
      const res = await fetch(`https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=${id}&format=json`)
      if (res.ok) videos.value[i].title = (await res.json()).title
    } catch { /* タイトル取得失敗時はID表示のまま */ }
  }))
}

function play(i) {
  current.value = i
  player?.playVideoAt(i)
}

onMounted(async () => {
  await loadYouTubeApi()
  player = new window.YT.Player(playerEl.value, {
    width: '100%',
    height: '100%',
    playerVars: { listType: 'playlist', list: PLAYLIST_ID, rel: 0 },
    events: {
      onReady: (e) => fetchTitles(e.target.getPlaylist() ?? []),
      onStateChange: (e) => { current.value = e.target.getPlaylistIndex() },
    },
  })
})
</script>

<style scoped>
.layout { display: grid; grid-template-columns: minmax(0, 1fr) 22rem; gap: 1rem; }
.video { aspect-ratio: 16 / 9; min-width: 0; }
.video :deep(iframe) { width: 100%; height: 100%; border: 0; display: block; }
.list-wrap { position: relative; min-height: 0; }
.list {
  position: absolute; inset: 0;
  overflow-y: auto; margin: 0; padding: 0; list-style: none;
}
.list li {
  display: flex; align-items: center; gap: .6rem;
  padding: .45rem .5rem; cursor: pointer; border-radius: .5rem;
}
.list li:hover { background: rgba(127, 127, 127, .15); }
.list li.active { background: rgba(94, 106, 210, .18); font-weight: 700; }
.list .num { width: 1.6rem; text-align: right; opacity: .55; font-size: .85rem; }
.list img { width: 6rem; aspect-ratio: 16 / 9; object-fit: cover; border-radius: .35rem; }
.list .title { font-size: .9rem; line-height: 1.35; }
@media (max-width: 900px) {
  .layout { grid-template-columns: 1fr; }
  .list-wrap { height: 24rem; }
}
</style>
