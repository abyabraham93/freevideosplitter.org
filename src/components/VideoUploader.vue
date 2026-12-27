<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { createFFmpeg, fetchFile } from '@ffmpeg/ffmpeg'

const file = ref(null)
const url = ref('')
const player = ref(null)
const playing = ref(false)
const timeline = ref(null)
let gesture
let animation
const duration = ref(0)
const time = ref(0)
const cuts = ref([])
const interval = ref(30)
const frames = ref([])
const dragging = ref(false)
const error = ref('')
const busy = ref('')
const downloads = ref([])
let decoder
let engine

function clearResults() {
  downloads.value.forEach((item) => URL.revokeObjectURL(item.url))
  downloads.value = []
  error.value = ''
}

function reset() {
  stopTracking()
  gesture = null
  clearResults()
  if (decoder) {
    decoder.onseeked = decoder.onloadedmetadata = null
    decoder.removeAttribute('src')
    decoder.load()
    decoder = null
  }
  URL.revokeObjectURL(url.value)
  url.value = ''
  file.value = null
  duration.value = time.value = 0
  cuts.value = []
  frames.value = []
}
// Suppress browser navigation even when a file misses the drop area.
function dragOver(event) {
  if (!event.dataTransfer.types.includes('Files')) return
  event.preventDefault()
  event.dataTransfer.dropEffect = url.value ? 'none' : 'copy'
  dragging.value = !url.value
}
function leave(event) {
  if (!event.relatedTarget) dragging.value = false
}
function drop(event) {
  event.preventDefault()
  if (!url.value) openFile(event.dataTransfer.files)
}
onMounted(() => {
  window.addEventListener('keydown', onSpace, true)
  window.addEventListener('dragover', dragOver)
  window.addEventListener('dragleave', leave)
  window.addEventListener('drop', drop)
})
onUnmounted(() => {
  window.removeEventListener('keydown', onSpace, true)
  window.removeEventListener('dragover', dragOver)
  window.removeEventListener('dragleave', leave)
  window.removeEventListener('drop', drop)
  reset()
})

function openFile(files) {
  dragging.value = false
  if (!files.length || busy.value) return
  const video = files[0]
  if (
    files.length !== 1 ||
    !video.size ||
    !(video.type.startsWith('video/') || /\.(mp4|m4v|mov|webm|mkv|avi|ogv)$/i.test(video.name))
  ) {
    error.value = 'Choose one video file, such as an MP4 or WebM.'
    return
  }
  reset()
  file.value = video
  url.value = URL.createObjectURL(video)
}

function unsupported() {
  reset()
  error.value = 'Your browser can’t play this video. Try an MP4 with H.264 video.'
}

function ready() {
  const video = player.value
  if (!video.videoWidth || !Number.isFinite(video.duration) || video.duration <= 0)
    return unsupported()
  duration.value = video.duration
  // Seek a separate video so building the timeline never moves the preview.
  decoder = document.createElement('video')
  decoder.muted = true
  decoder.playsInline = true
  const canvas = document.createElement('canvas')
  canvas.width = 120
  canvas.height = Math.max(1, Math.round((120 * video.videoHeight) / video.videoWidth))
  const seek = () => {
    decoder.currentTime = ((frames.value.length + 0.5) * video.duration) / 16
  }
  decoder.onloadedmetadata = seek
  decoder.onseeked = () => {
    canvas.getContext('2d').drawImage(decoder, 0, 0, canvas.width, canvas.height)
    frames.value.push(canvas.toDataURL('image/jpeg', 0.65))
    if (frames.value.length < 16) seek()
  }
  decoder.src = url.value
}

function clock(seconds) {
  const tenths = Math.round(seconds * 10)
  const pad = (n) => String(n).padStart(2, '0')
  const hours = Math.floor(tenths / 36000)
  return (
    (hours ? hours + ':' : '') +
    pad(Math.floor(tenths / 600) % 60) +
    ':' +
    pad(Math.floor(tenths / 10) % 60) +
    '.' +
    (tenths % 10)
  )
}

function togglePlayback() {
  if (player.value.paused) player.value.play()
  else player.value.pause()
}

function onSpace(event) {
  if (
    !duration.value ||
    event.code !== 'Space' ||
    event.altKey ||
    event.metaKey ||
    event.ctrlKey ||
    event.target.matches('input:not([type=range]), textarea, [contenteditable]')
  )
    return
  event.preventDefault()
  event.stopPropagation()
  if (!event.repeat) togglePlayback()
}

function trackPlayback() {
  playing.value = true
  time.value = player.value.currentTime
  animation = requestAnimationFrame(trackPlayback)
}

function stopTracking() {
  cancelAnimationFrame(animation)
  playing.value = false
}

function addCut() {
  if (busy.value) return
  time.value = player.value.currentTime
  if (canCut.value) changeCuts([...cuts.value, time.value].sort((a, b) => a - b))
}

// A press on the scissors can turn into a scrub without adding a cut.
function startDrag(event, index = null) {
  if (!event.isPrimary || event.button !== 0 || gesture) return
  event.currentTarget.setPointerCapture(event.pointerId)
  const start = index === null ? player.value.currentTime : cuts.value[index]
  gesture = { id: event.pointerId, x: event.clientX, start, index, moved: false }
  seekTo(start)
}

function moveDrag(event) {
  if (gesture?.id !== event.pointerId) return
  const { x, start, index } = gesture
  const dx = event.clientX - x
  if (!gesture.moved && Math.abs(dx) < 4) return
  gesture.moved = true
  const target = start + (dx / timeline.value.clientWidth) * duration.value
  if (index === null) {
    seekTo(Math.max(0, Math.min(duration.value, target)))
    return
  }
  if (busy.value) return
  const min = (cuts.value[index - 1] ?? 0) + 0.1
  const max = (cuts.value[index + 1] ?? duration.value) - 0.1
  const next = Math.max(min, Math.min(max, target))
  if (next !== cuts.value[index]) {
    clearResults()
    cuts.value[index] = next
    seekTo(next)
  }
}

function finishDrag(event) {
  if (gesture?.id !== event.pointerId) return
  if (event.type === 'pointerup' && gesture.index === null && !gesture.moved) addCut()
  gesture = null
}

function seekTo(seconds) {
  player.value.pause()
  player.value.currentTime = time.value = seconds
}

const canCut = computed(
  () =>
    time.value >= 0.1 &&
    duration.value - time.value >= 0.1 &&
    cuts.value.every((cut) => Math.abs(cut - time.value) >= 0.1),
)
function changeCuts(points) {
  clearResults()
  cuts.value = points
}

function autoSplit() {
  const step = interval.value
  if (!Number.isInteger(step) || step < 1 || step >= duration.value) {
    error.value = 'Enter a whole number of seconds shorter than the video.'
    return
  }
  const points = Array.from(
    { length: Math.ceil(duration.value / step) - 1 },
    (_, i) => (i + 1) * step,
  )
  const added = points.filter(
    (t) => duration.value - t >= 0.1 && cuts.value.every((cut) => Math.abs(cut - t) >= 0.1),
  )
  if (added.length) changeCuts([...cuts.value, ...added].sort((a, b) => a - b))
}

const clips = computed(() =>
  [...cuts.value, duration.value].map((end, i) => ({
    start: cuts.value[i - 1] ?? 0,
    end,
  })),
)

async function generate() {
  if (busy.value || !cuts.value.length) return
  player.value.pause()
  error.value = ''
  busy.value = 'Preparing editor…'
  try {
    if (!window.crossOriginIsolated) {
      error.value =
        'This page needs browser isolation to split video. Open the site directly in a recent browser.'
      return
    }
    if (!engine?.isLoaded()) {
      engine = createFFmpeg({ corePath: '/ffmpeg/ffmpeg-core.js' })
      await engine.load()
    }
    engine.FS('writeFile', 'input', await fetchFile(file.value))
    const ext = file.value.name.match(/\.([a-z0-9]+)$/i)?.[1].toLowerCase() || 'mp4'
    const base = file.value.name.replace(/\.[^.]+$/, '')
    for (let i = downloads.value.length; i < clips.value.length; i++) {
      busy.value = 'Splitting ' + (i + 1) + ' of ' + clips.value.length + '…'
      const { start, end } = clips.value[i]
      const output = 'clip.' + ext
      try {
        await engine.run(
          '-ss',
          String(start),
          '-i',
          'input',
          '-t',
          String(end - start),
          '-c',
          'copy',
          output,
        )
        const data = engine.FS('readFile', output)
        if (!data.length) throw new Error('Empty clip')
        downloads.value.push({
          url: URL.createObjectURL(new Blob([data], { type: file.value.type })),
          name: base + '-' + String(i + 1).padStart(2, '0') + '.' + ext,
        })
      } finally {
        if (engine.FS('readdir', '/').includes(output)) engine.FS('unlink', output)
      }
    }
  } catch {
    error.value = 'Couldn’t split this video. Try again or choose a smaller MP4.'
  } finally {
    busy.value = ''
    if (engine?.isLoaded() && engine.FS('readdir', '/').includes('input'))
      engine.FS('unlink', 'input')
  }
}
</script>

<template>
  <section v-if="!url" class="intro">
    <h1>Split your video<span>.</span></h1>
    <p>Cut a video into clips right in your browser. Nothing gets uploaded.</p>
    <label class="drop" :class="{ dragging }">
      <input type="file" accept="video/*,.mkv,.mov,.avi" @change="openFile($event.target.files)" />
      <svg class="film" viewBox="0 0 152 100" aria-hidden="true">
        <defs>
          <g id="strip">
            <rect width="61" height="62" rx="7" fill="#2340be" />
            <path d="M6 6H56M6 56H56" stroke="white" stroke-width="4" stroke-dasharray="5 6" />
            <rect x="4" y="12" width="53" height="38" rx="2" fill="#a4d9ff" />
            <circle cx="42" cy="23" r="6" fill="#ffdc67" />
            <path d="M4 42 21 24 47 50H4" fill="#5376fa" />
            <path d="M18 50 44 33 57 42V50" fill="#294ee0" />
          </g>
        </defs>
        <use href="#strip" transform="translate(4 22) rotate(-9 30 31)" />
        <use href="#strip" transform="translate(87 22) rotate(9 30 31)" />
        <path d="M76 5V95" stroke="#4264ff" stroke-width="2.5" stroke-dasharray="5 5" />
      </svg>
      <strong>{{ dragging ? 'Drop to open' : 'Drop a video here' }}</strong>
      <span class="primary">Choose video</span>
      <span class="hint">MP4, MOV, WebM and more</span>
    </label>
  </section>
  <section v-else class="editor">
    <div class="row">
      <strong class="filename">{{ file.name }}</strong
      ><button :disabled="!!busy" @click="reset">Change video</button>
    </div>
    <video
      ref="player"
      :src="url"
      controls
      playsinline
      @play="trackPlayback"
      @pause="stopTracking"
      @loadedmetadata="ready"
      @error="unsupported"
      @timeupdate="time = $event.target.currentTime"
    ></video>
    <template v-if="duration">
      <div class="row times">
        <span>{{ clock(time) }}</span
        >{{ clock(duration) }}
      </div>
      <div ref="timeline" class="timeline">
        <img v-for="(frame, i) in frames" :key="i" :src="frame" alt="" />
        <input
          type="range"
          aria-label="Video position"
          :max="duration"
          step="0.01"
          :value="time"
          @input="seekTo($event.target.valueAsNumber)"
        />
        <div
          v-for="(cut, i) in cuts"
          :key="i"
          class="cut"
          :style="{ left: (cut / duration) * 100 + '%' }"
        >
          <button
            class="marker"
            :disabled="!!busy"
            :title="'Jump to ' + clock(cut) + ' or drag to move'"
            @pointerdown="startDrag($event, i)"
            @pointermove="moveDrag"
            @lostpointercapture="finishDrag"
            @pointerup="finishDrag"
            @click="seekTo(cuts[i])"
          ></button>
          <button
            class="remove"
            :disabled="!!busy"
            :title="'Remove cut at ' + clock(cut)"
            @click="changeCuts(cuts.filter((t) => t !== cut))"
          >
            ×
          </button>
        </div>
        <button
          class="scissors"
          title="Split here"
          :aria-disabled="!!busy || !canCut"
          :style="{ left: (time / duration) * 100 + '%' }"
          @pointerdown="startDrag($event)"
          @pointermove="moveDrag"
          @pointerup="finishDrag"
          @lostpointercapture="finishDrag"
          @click="!$event.detail && addCut()"
        >
          <svg viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="2.6">
            <circle cx="9" cy="9" r="3.4" />
            <circle cx="9" cy="23" r="3.4" />
            <path d="M12 11 25 24M12 21 25 8" stroke-linecap="round" />
          </svg>
        </button>
      </div>
      <div class="tools">
        <button class="play" title="Play or pause (Space)" @click="togglePlayback">
          <svg viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
            <path :d="playing ? 'M3 2h4v12H3zM9 2h4v12H9z' : 'M3 1L15 8 3 15Z'" /></svg
          >{{ playing ? 'Pause' : 'Play' }}
        </button>
        <button class="primary" :disabled="!!busy || !canCut" @click="addCut">Split here</button>
        <form @submit.prevent="autoSplit">
          <label
            >Every
            <input v-model.number="interval" type="number" required min="1" :disabled="!!busy" />
            sec</label
          >
          <button :disabled="!!busy">Auto split</button>
        </form>
      </div>
      <p v-if="!cuts.length">Drag along the timeline and tap the scissors to cut.</p>
      <template v-else>
        <div class="row summary">
          <strong>{{ clips.length }} clips</strong>
          <button
            v-if="downloads.length < clips.length"
            class="primary"
            :disabled="!!busy"
            @click="generate"
          >
            {{ busy || (error ? 'Try again' : 'Create clips') }}
          </button>
        </div>
        <div v-for="(clip, i) in clips" :key="i" class="row clip">
          <button @click="seekTo(clip.start)">
            {{ i + 1 }}. &nbsp; {{ clock(clip.start) }} – {{ clock(clip.end) }}
          </button>
          <span>{{ clock(clip.end - clip.start) }}</span>
          <a v-if="downloads[i]" :href="downloads[i].url" :download="downloads[i].name">Download</a>
        </div>
      </template>
    </template>
  </section>
  <p v-if="error" role="alert">{{ error }}</p>
</template>
