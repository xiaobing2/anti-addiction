<template>
  <div class="app">
    <header class="header">
      <div class="container header-inner">
        <div class="brand">
          <div class="brand-mark" aria-hidden="true">⏳</div>
          <div>
            <div class="brand-name">清醒上网</div>
            <div class="brand-sub">网络防沉迷 · 专注与休息的自我管理工具</div>
          </div>
        </div>
        <div class="header-actions">
          <button class="btn ghost" @click="openSettings">规则设置</button>
          <button class="btn primary" @click="quickStart">一键专注</button>
        </div>
      </div>
    </header>

    <main class="container main">
      <div class="grid">
        <section class="card hero">
          <div class="hero-left">
            <h1>把“刷一会儿”变成“有边界”。</h1>
            <p class="muted">
              用计时、提醒与复盘，减少无意识上网。数据默认仅保存在本地浏览器，不上传。
            </p>
            <div class="pills">
              <span class="pill">专注计时</span>
              <span class="pill">强制休息</span>
              <span class="pill">今日统计</span>
              <span class="pill">预设规则</span>
            </div>
          </div>
          <div class="hero-right">
            <div class="stat">
              <div class="stat-label">今日专注</div>
              <div class="stat-value">{{ today.focusMinutes }}<small> 分钟</small></div>
            </div>
            <div class="stat">
              <div class="stat-label">今日休息</div>
              <div class="stat-value">{{ today.breakMinutes }}<small> 分钟</small></div>
            </div>
            <div class="stat">
              <div class="stat-label">启动次数</div>
              <div class="stat-value">{{ today.sessions }}</div>
            </div>
          </div>
        </section>

        <section class="card timer">
          <div class="card-head">
            <h2>专注计时器</h2>
            <div class="tags">
              <button
                v-for="p in presets"
                :key="p.key"
                class="chip"
                :class="{ active: presetKey === p.key }"
                @click="applyPreset(p.key)"
              >
                {{ p.label }}
              </button>
            </div>
          </div>

          <div class="timer-face">
            <div class="time">{{ mmss }}</div>
            <div class="sub muted">{{ phaseLabel }}</div>
          </div>

          <div class="timer-actions">
            <button class="btn primary" @click="toggle" :disabled="overlay.locked">
              {{ running ? '暂停' : '开始' }}
            </button>
            <button class="btn ghost" @click="reset" :disabled="running">重置</button>
            <button class="btn danger" @click="stopAndSave">结束并记录</button>
          </div>

          <div class="settings-row">
            <label class="field">
              <span>专注时长（分钟）</span>
              <input v-model.number="config.focusMinutes" type="number" min="5" max="120" :disabled="running" />
            </label>
            <label class="field">
              <span>休息时长（分钟）</span>
              <input v-model.number="config.breakMinutes" type="number" min="1" max="30" :disabled="running" />
            </label>
            <label class="field">
              <span>连续上限（分钟）</span>
              <input v-model.number="config.hardLimitMinutes" type="number" min="10" max="240" :disabled="running" />
            </label>
          </div>

          <p class="tiny muted">
            提示：当连续专注达到“连续上限”时，会进入强制休息遮罩（本地提醒）。
          </p>
        </section>

        <section class="card insights">
          <div class="card-head">
            <h2>今日复盘</h2>
            <button class="btn ghost small" @click="exportJson">导出 JSON</button>
          </div>
          <div class="ins-grid">
            <div class="ins">
              <div class="ins-label">今日目标</div>
              <div class="ins-value">{{ config.dailyGoalMinutes }} 分钟</div>
            </div>
            <div class="ins">
              <div class="ins-label">完成度</div>
              <div class="ins-value">{{ completion }}%</div>
            </div>
            <div class="ins">
              <div class="ins-label">最长连续专注</div>
              <div class="ins-value">{{ today.longestFocus }} 分钟</div>
            </div>
            <div class="ins">
              <div class="ins-label">建议</div>
              <div class="ins-value">{{ suggestion }}</div>
            </div>
          </div>
          <div class="list">
            <div v-if="todayLog.length === 0" class="muted">今天还没有记录，先完成一次专注吧。</div>
            <div v-for="(e, idx) in todayLog" :key="idx" class="log">
              <div class="log-title">
                <strong>{{ e.type === 'focus' ? '专注' : '休息' }}</strong>
                <span class="muted tiny">{{ e.at }}</span>
              </div>
              <div class="muted">时长：{{ e.minutes }} 分钟 · 预设：{{ e.preset }}</div>
            </div>
          </div>
        </section>
      </div>
    </main>

    <footer class="footer">
      <div class="container footer-inner">
        <div>© {{ year }} 清醒上网 · 防沉迷工具</div>
        <div class="tiny muted">本项目由阿里云ESA提供加速、计算和保护</div>
      </div>
    </footer>

    <!-- 强制休息遮罩 -->
    <div v-if="overlay.show" class="overlay">
      <div class="overlay-card">
        <h2>该休息了</h2>
        <p class="muted">
          你已经连续专注 {{ overlay.reachedMinutes }} 分钟。为了防止疲劳与沉迷，现在进入强制休息。
        </p>
        <div class="overlay-actions">
          <button class="btn primary" @click="startBreak">开始休息（{{ config.breakMinutes }} 分钟）</button>
          <button class="btn ghost" @click="snooze">延后 3 分钟（一次）</button>
        </div>
        <p class="tiny muted">说明：这是自我管理工具，不会阻止你使用浏览器；但会用遮罩提醒你暂停。</p>
      </div>
    </div>

    <!-- 规则设置弹窗 -->
    <div v-if="settingsOpen" class="overlay">
      <div class="overlay-card">
        <h2>规则设置</h2>
        <div class="settings-row">
          <label class="field">
            <span>每日目标（分钟）</span>
            <input v-model.number="config.dailyGoalMinutes" type="number" min="10" max="600" />
          </label>
          <label class="field">
            <span>提醒方式</span>
            <select v-model="config.notifyMode">
              <option value="toast">页面提示</option>
              <option value="sound">提示音（轻）</option>
            </select>
          </label>
        </div>
        <div class="overlay-actions">
          <button class="btn primary" @click="saveConfig">保存</button>
          <button class="btn ghost" @click="settingsOpen = false">关闭</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, reactive, ref } from 'vue'

const presets = [
  { key: 'study', label: '学习', focus: 25, rest: 5, limit: 60 },
  { key: 'work', label: '工作', focus: 45, rest: 8, limit: 90 },
  { key: 'sleep', label: '睡前', focus: 15, rest: 10, limit: 30 },
  { key: 'custom', label: '自定义', focus: 30, rest: 5, limit: 60 },
]

const presetKey = ref('study')
const phase = ref('focus') // focus | break
const running = ref(false)
const secondsLeft = ref(25 * 60)
const tick = ref(null)

const settingsOpen = ref(false)
const overlay = reactive({ show: false, locked: false, reachedMinutes: 0, snoozed: false })

const today = reactive({ focusMinutes: 0, breakMinutes: 0, sessions: 0, longestFocus: 0 })
const todayLog = ref([])

const config = reactive({
  focusMinutes: 25,
  breakMinutes: 5,
  hardLimitMinutes: 60,
  dailyGoalMinutes: 120,
  notifyMode: 'toast',
})

const year = computed(() => new Date().getFullYear())
const mmss = computed(() => {
  const m = Math.floor(secondsLeft.value / 60)
  const s = secondsLeft.value % 60
  return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`
})
const phaseLabel = computed(() => (phase.value === 'focus' ? '专注中' : '休息中'))
const completion = computed(() => {
  const v = (today.focusMinutes / Math.max(1, config.dailyGoalMinutes)) * 100
  return Math.min(100, Math.round(v))
})
const suggestion = computed(() => {
  if (today.focusMinutes >= config.dailyGoalMinutes) return '今天做得很好，奖励自己一个轻松的晚上。'
  if (today.sessions === 0) return '先从一次 15-25 分钟的短专注开始。'
  if (today.longestFocus < 20) return '可以尝试延长一次专注到 25 分钟，减少频繁切换。'
  return '保持节奏：专注—休息—复盘，别让疲劳把你拉回刷屏。'
})

function todayKey() {
  const d = new Date()
  const y = d.getFullYear()
  const m = String(d.getMonth() + 1).padStart(2, '0')
  const day = String(d.getDate()).padStart(2, '0')
  return `${y}-${m}-${day}`
}

function load() {
  const raw = localStorage.getItem('anti_addiction_state_v1')
  if (!raw) return
  try {
    const s = JSON.parse(raw)
    if (s?.config) Object.assign(config, s.config)
    const tk = todayKey()
    if (s?.days?.[tk]) {
      Object.assign(today, s.days[tk].summary || {})
      todayLog.value = s.days[tk].log || []
    }
  } catch {
    // ignore
  }
}

function persist() {
  const tk = todayKey()
  const raw = localStorage.getItem('anti_addiction_state_v1')
  let s = { config: {}, days: {} }
  try {
    if (raw) s = JSON.parse(raw)
  } catch {
    // ignore
  }
  s.config = { ...config }
  s.days = s.days || {}
  s.days[tk] = { summary: { ...today }, log: todayLog.value }
  localStorage.setItem('anti_addiction_state_v1', JSON.stringify(s))
}

function notify(text) {
  if (config.notifyMode === 'sound') {
    try {
      const ctx = new (window.AudioContext || window.webkitAudioContext)()
      const o = ctx.createOscillator()
      const g = ctx.createGain()
      o.type = 'sine'
      o.frequency.value = 660
      g.gain.value = 0.03
      o.connect(g)
      g.connect(ctx.destination)
      o.start()
      setTimeout(() => {
        o.stop()
        ctx.close()
      }, 180)
    } catch {
      // ignore
    }
  }
  // 简单 toast：复用 error 区域太重，这里直接 alert 最低成本；也可扩展为更漂亮的 toast
  // eslint-disable-next-line no-alert
  if (config.notifyMode === 'toast') alert(text)
}

function applyPreset(key) {
  presetKey.value = key
  const p = presets.find((x) => x.key === key) || presets[0]
  config.focusMinutes = p.focus
  config.breakMinutes = p.rest
  config.hardLimitMinutes = p.limit
  reset()
}

function openSettings() {
  settingsOpen.value = true
}

function saveConfig() {
  settingsOpen.value = false
  persist()
  notify('已保存设置')
}

function quickStart() {
  if (!running.value) {
    phase.value = 'focus'
    secondsLeft.value = Math.max(1, config.focusMinutes) * 60
    toggle()
  }
}

function startInterval() {
  stopInterval()
  tick.value = setInterval(() => {
    secondsLeft.value -= 1
    if (secondsLeft.value <= 0) {
      if (phase.value === 'focus') {
        record('focus', config.focusMinutes)
        notify('专注结束，开始休息')
        phase.value = 'break'
        secondsLeft.value = Math.max(1, config.breakMinutes) * 60
      } else {
        record('break', config.breakMinutes)
        notify('休息结束，回到专注')
        phase.value = 'focus'
        secondsLeft.value = Math.max(1, config.focusMinutes) * 60
      }
    }

    // 强制休息：只在专注阶段触发
    if (phase.value === 'focus') {
      const elapsed = config.focusMinutes * 60 - secondsLeft.value
      const elapsedMinutes = Math.floor(elapsed / 60)
      if (elapsedMinutes >= config.hardLimitMinutes && !overlay.show && !overlay.locked) {
        overlay.show = true
        overlay.locked = true
        overlay.reachedMinutes = elapsedMinutes
        stopInterval()
      }
    }
  }, 1000)
}

function stopInterval() {
  if (tick.value) clearInterval(tick.value)
  tick.value = null
}

function toggle() {
  running.value = !running.value
  if (running.value) {
    today.sessions += 1
    startInterval()
  } else {
    stopInterval()
  }
  persist()
}

function reset() {
  stopInterval()
  running.value = false
  overlay.show = false
  overlay.locked = false
  overlay.reachedMinutes = 0
  overlay.snoozed = false
  phase.value = 'focus'
  secondsLeft.value = Math.max(1, config.focusMinutes) * 60
}

function record(type, minutes) {
  const at = new Date()
  const stamp = `${String(at.getHours()).padStart(2, '0')}:${String(at.getMinutes()).padStart(2, '0')}`
  todayLog.value.unshift({ type, minutes, preset: presetKey.value, at: stamp })
  if (type === 'focus') {
    today.focusMinutes += minutes
    today.longestFocus = Math.max(today.longestFocus, minutes)
  } else {
    today.breakMinutes += minutes
  }
  persist()
}

function stopAndSave() {
  if (phase.value === 'focus') {
    const planned = config.focusMinutes * 60
    const elapsed = Math.max(0, planned - secondsLeft.value)
    const m = Math.max(0, Math.round(elapsed / 60))
    if (m > 0) record('focus', m)
  } else {
    const planned = config.breakMinutes * 60
    const elapsed = Math.max(0, planned - secondsLeft.value)
    const m = Math.max(0, Math.round(elapsed / 60))
    if (m > 0) record('break', m)
  }
  notify('已结束并记录')
  reset()
}

function startBreak() {
  overlay.show = false
  phase.value = 'break'
  secondsLeft.value = Math.max(1, config.breakMinutes) * 60
  running.value = true
  overlay.locked = false
  startInterval()
}

function snooze() {
  if (overlay.snoozed) return
  overlay.snoozed = true
  overlay.show = false
  // 继续专注 3 分钟
  secondsLeft.value = Math.max(1, secondsLeft.value + 3 * 60)
  running.value = true
  overlay.locked = false
  startInterval()
}

function exportJson() {
  const payload = {
    exportedAt: new Date().toISOString(),
    today: todayKey(),
    config: { ...config },
    summary: { ...today },
    log: todayLog.value,
  }
  const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json;charset=utf-8' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = `anti-addiction-${todayKey()}.json`
  a.click()
  URL.revokeObjectURL(url)
}

onMounted(() => {
  load()
  reset()
})

onBeforeUnmount(() => stopInterval())
</script>
