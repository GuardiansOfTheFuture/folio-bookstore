<script setup lang="ts">
import { computed, nextTick, onMounted, reactive, ref } from 'vue'
import { api, formatDateTime, formatPrice, parseBookstoreDate } from '@/api/client'
import type { Book, CouponView, SeckillActivityView } from '@/api/types'
import { useToastStore } from '@/stores/toast'

type Tab = 'seckill' | 'coupons'

const toast = useToastStore()
const tab = ref<Tab>('seckill')
const books = ref<Book[]>([])
const seckillList = ref<SeckillActivityView[]>([])
const couponList = ref<CouponView[]>([])
const loading = ref(true)
const loadError = ref('')
/** 首次加载成功标记：之后刷新（创建/关停后）保留已有内容，骨架/整页错误只留首次加载 */
const loadedOnce = ref(false)
let loadSeq = 0
const seckillSaving = ref(false)
const couponSaving = ref(false)
const closingId = ref<string | null>(null)


// ---- 营销表单字段级错误（第十一轮）：与后台四表单同口径，校验贴字段胶囊不只弹 toast ----
type FieldErrors = Record<string, string>
const seckillErrors = reactive<FieldErrors>({})
const couponErrors = reactive<FieldErrors>({})

function clearFieldErrors(errors: FieldErrors) {
  for (const k of Object.keys(errors)) delete errors[k]
}
function clearFieldError(errors: FieldErrors, field: string) {
  delete errors[field]
}
function focusField(id: string) {
  void nextTick(() => document.getElementById(id)?.focus())
}
/** 把本轮校验结果写入 errors 并聚焦第一个错误字段；无错误返回 true。 */
function applyFieldErrors(errors: FieldErrors, next: FieldErrors, focusIds: Record<string, string>): boolean {
  clearFieldErrors(errors)
  Object.assign(errors, next)
  const first = Object.keys(next)[0]
  if (!first) return true
  if (focusIds[first]) focusField(focusIds[first])
  return false
}
/** 服务端错误按文案关键词归属字段贴胶囊；无法归属返回 false 由调用方 toast，不双报。 */
function applyServerFieldError(errors: FieldErrors, e: unknown, rules: [string, string, string][]): boolean {
  const msg = e instanceof Error ? e.message : ''
  for (const [keyword, field, focusId] of rules) {
    if (msg.includes(keyword)) {
      clearFieldErrors(errors)
      errors[field] = msg
      focusField(focusId)
      return true
    }
  }
  return false
}

function toLocalInput(date: Date): string {
  const pad = (n: number) => String(n).padStart(2, '0')
  return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(date.getDate())}T${pad(date.getHours())}:${pad(date.getMinutes())}`
}

function defaultSeckillTimes() {
  const start = new Date(Date.now() + 5 * 60_000)
  const end = new Date(Date.now() + 24 * 60 * 60_000)
  return { start: toLocalInput(start), end: toLocalInput(end) }
}

const nowPlus = (() => {
  const start = new Date()
  const end = new Date(Date.now() + 365 * 24 * 60 * 60_000)
  return { start: toLocalInput(start), end: toLocalInput(end) }
})()

const seckillForm = reactive({
  bookId: '',
  title: '',
  description: '',
  seckillPrice: '',
  totalStock: '3',
  perUserLimit: '1',
  startsAt: defaultSeckillTimes().start,
  endsAt: defaultSeckillTimes().end,
})

const couponForm = reactive({
  name: '',
  description: '',
  type: 'FIXED' as 'FIXED' | 'PERCENT',
  thresholdAmount: '80',
  value: '10',
  totalCount: '200',
  perUserLimit: '1',
  validFrom: nowPlus.start,
  validUntil: nowPlus.end,
})

const selectedBook = computed(() => books.value.find(b => b.id === seckillForm.bookId) || null)
const seckillPreviewStock = computed(() => Number(seckillForm.totalStock) || 0)

function resetSeckillPriceHint() {
  if (selectedBook.value) {
    if (!seckillForm.title.trim()) seckillForm.title = `《${selectedBook.value.name}》限时秒杀`
    const suggested = Math.max(0.01, Math.round(selectedBook.value.price * 0.6 * 100) / 100)
    if (!seckillForm.seckillPrice) seckillForm.seckillPrice = String(suggested)
    if (selectedBook.value.stock && Number(seckillForm.totalStock) > selectedBook.value.stock) {
      seckillForm.totalStock = String(selectedBook.value.stock)
    }
  }
}

function onTypeChange() {
  couponForm.value = couponForm.type === 'PERCENT' ? '8.5' : '10'
  // 类型切换后面值口径变化，旧面值错误不残留误导
  clearFieldError(couponErrors, 'value')
}

async function loadAll() {
  const seq = ++loadSeq
  loading.value = true
  loadError.value = ''
  try {
    const [bookPage, seckills, coupons] = await Promise.all([
      api.adminBooks(1, 50),
      api.adminSeckillActivities(),
      api.adminCoupons(),
    ])
    if (seq !== loadSeq) return
    loadedOnce.value = true
    books.value = bookPage.items
    seckillList.value = seckills
    couponList.value = coupons
    if (!seckillForm.bookId && books.value.length) {
      const candidate = books.value.find(b => (b.stock ?? 0) > 0) || books.value[0]
      seckillForm.bookId = candidate.id
      resetSeckillPriceHint()
    }
  } catch (e) {
    if (seq !== loadSeq) return
    loadError.value = e instanceof Error ? e.message : '营销数据加载失败，请稍后重试'
  } finally {
    if (seq === loadSeq) loading.value = false
  }
}

function secKillCanClose(a: SeckillActivityView): boolean {
  // 未开始可关停归还全部预占；已结束可关停结算归还未售库存；进行中不中途关停
  const start = parseBookstoreDate(a.startsAt)?.getTime() ?? 0
  const end = parseBookstoreDate(a.endsAt)?.getTime() ?? 0
  return (a.statusLabel === '即将开始' && Date.now() < start)
    || (a.statusLabel === '已结束' && Date.now() >= end)
}

async function createSeckill() {
  if (seckillSaving.value) return
  const price = Number(seckillForm.seckillPrice)
  const stock = Number(seckillForm.totalStock)
  const limit = Number(seckillForm.perUserLimit)
  const next: FieldErrors = {}
  if (!seckillForm.bookId) next.bookId = '请选择秒杀图书'
  if (seckillForm.title.trim().length < 2) next.title = '请填写活动标题（至少 2 个字）'
  if (!Number.isFinite(price) || price <= 0) next.seckillPrice = '请填写正确的秒杀价'
  if (!Number.isInteger(stock) || stock < 1) next.totalStock = '秒杀库存至少为 1 本'
  if (!Number.isInteger(limit) || limit < 1 || (Number.isInteger(stock) && stock >= 1 && limit > stock)) {
    next.perUserLimit = '每人限购需为 1 到总库存之间的整数'
  }
  if (!seckillForm.startsAt) next.startsAt = '请选择开始时间'
  if (!seckillForm.endsAt) next.endsAt = '请选择结束时间'
  if (seckillForm.startsAt && seckillForm.endsAt
    && new Date(seckillForm.endsAt).getTime() <= new Date(seckillForm.startsAt).getTime()) {
    next.endsAt = '结束时间必须晚于开始时间'
  }
  if (!applyFieldErrors(seckillErrors, next, {
    bookId: 'seckill-book', title: 'seckill-title', seckillPrice: 'seckill-price',
    totalStock: 'seckill-stock', perUserLimit: 'seckill-limit', startsAt: 'seckill-start', endsAt: 'seckill-end',
  })) return
  seckillSaving.value = true
  try {
    await api.createSeckillActivity({
      bookId: seckillForm.bookId,
      title: seckillForm.title.trim(),
      description: seckillForm.description.trim() || undefined,
      seckillPrice: price,
      totalStock: stock,
      perUserLimit: limit,
      startsAt: seckillForm.startsAt,
      endsAt: seckillForm.endsAt,
    })
    clearFieldErrors(seckillErrors)
    toast.show('秒杀活动已创建，库存已预占')
    seckillForm.title = ''
    seckillForm.description = ''
    seckillForm.seckillPrice = ''
    const times = defaultSeckillTimes()
    seckillForm.startsAt = times.start
    seckillForm.endsAt = times.end
    resetSeckillPriceHint()
    await loadAll()
  } catch (e) {
    if (!applyServerFieldError(seckillErrors, e, [
      ['秒杀价', 'seckillPrice', 'seckill-price'], ['限购', 'perUserLimit', 'seckill-limit'],
      ['库存', 'totalStock', 'seckill-stock'], ['结束时间', 'endsAt', 'seckill-end'],
      ['开始时间', 'startsAt', 'seckill-start'], ['标题', 'title', 'seckill-title'],
      ['图书', 'bookId', 'seckill-book'],
    ])) toast.show(e instanceof Error ? e.message : '创建秒杀活动失败', 'error')
  } finally {
    seckillSaving.value = false
  }
}

async function closeSeckill(a: SeckillActivityView) {
  if (closingId.value) return
  const hint = a.statusLabel === '已结束'
    ? '活动已结束，未售出的秒杀库存将归还图书库存。'
    : '尚未开始的秒杀预占库存将全部归还图书库存。'
  if (!window.confirm(`关停「${a.title}」？${hint}`)) return
  closingId.value = a.id
  try {
    await api.closeSeckillActivity(a.id)
    toast.show('活动已关停，预占库存已归还')
    await loadAll()
  } catch (e) {
    toast.show(e instanceof Error ? e.message : '关停失败，请稍后重试', 'error')
  } finally {
    closingId.value = null
  }
}

async function createCoupon() {
  if (couponSaving.value) return
  const threshold = Number(couponForm.thresholdAmount)
  const rawValue = Number(couponForm.value)
  const total = Number(couponForm.totalCount)
  const limit = Number(couponForm.perUserLimit)
  const next: FieldErrors = {}
  if (couponForm.name.trim().length < 2) next.name = '请填写优惠券名称（至少 2 个字）'
  if (!Number.isFinite(threshold) || threshold < 0) next.thresholdAmount = '请填写正确的使用门槛'
  if (!Number.isFinite(rawValue) || rawValue <= 0) next.value = '请填写正确的优惠面值'
  else if (couponForm.type === 'PERCENT' && rawValue >= 10) next.value = '折扣需大于 0 且小于 10 折'
  else if (couponForm.type === 'FIXED' && threshold > 0 && rawValue >= threshold) {
    next.value = '满减金额应小于使用门槛'
  }
  if (!Number.isInteger(total) || total < 1) next.totalCount = '发放总量至少为 1 张'
  if (!Number.isInteger(limit) || limit < 1 || (Number.isInteger(total) && total >= 1 && limit > total)) {
    next.perUserLimit = '每人限领需为 1 到发放总量之间的整数'
  }
  if (!couponForm.validFrom) next.validFrom = '请选择生效时间'
  if (!couponForm.validUntil) next.validUntil = '请选择失效时间'
  if (couponForm.validFrom && couponForm.validUntil
    && new Date(couponForm.validUntil).getTime() <= new Date(couponForm.validFrom).getTime()) {
    next.validUntil = '失效时间必须晚于生效时间'
  }
  if (!applyFieldErrors(couponErrors, next, {
    name: 'coupon-name', thresholdAmount: 'coupon-threshold', value: 'coupon-value',
    totalCount: 'coupon-total', perUserLimit: 'coupon-limit', validFrom: 'coupon-from', validUntil: 'coupon-until',
  })) return
  couponSaving.value = true
  try {
    await api.createCoupon({
      name: couponForm.name.trim(),
      description: couponForm.description.trim() || undefined,
      type: couponForm.type,
      thresholdAmount: threshold,
      value: couponForm.type === 'PERCENT' ? rawValue / 10 : rawValue,
      totalCount: total,
      perUserLimit: limit,
      validFrom: couponForm.validFrom,
      validUntil: couponForm.validUntil,
    })
    clearFieldErrors(couponErrors)
    toast.show('优惠券已创建并开始发放')
    couponForm.name = ''
    couponForm.description = ''
    await loadAll()
  } catch (e) {
    if (!applyServerFieldError(couponErrors, e, [
      ['限领', 'perUserLimit', 'coupon-limit'], ['总量', 'totalCount', 'coupon-total'],
      ['门槛', 'thresholdAmount', 'coupon-threshold'], ['面值', 'value', 'coupon-value'],
      ['折扣', 'value', 'coupon-value'], ['失效时间', 'validUntil', 'coupon-until'],
      ['生效时间', 'validFrom', 'coupon-from'], ['名称', 'name', 'coupon-name'],
    ])) toast.show(e instanceof Error ? e.message : '创建优惠券失败', 'error')
  } finally {
    couponSaving.value = false
  }
}

function couponValueLabel(c: { type: string; value: number }): string {
  if (c.type === 'PERCENT') return `${Math.round(c.value * 1000) / 100} 折`
  return `减 ¥${formatPrice(c.value)}`
}

onMounted(() => { void loadAll() })
</script>

<template>
  <div>
    <div class="mt-1 flex flex-wrap items-end justify-between gap-4">
      <div>
        <RouterLink to="/admin" class="text-xs text-muted hover:text-ink transition rounded-sm outline-none focus-visible:ring-2 focus-visible:ring-accent-muted/50">← 返回运营台</RouterLink>
        <h1 class="mt-2 text-2xl font-semibold tracking-tight">营销中心</h1>
        <p class="mt-1 text-sm text-muted">创建秒杀活动、发放优惠券；所有写操作只追加审计记录。</p>
      </div>
      <div class="flex items-center gap-6 text-sm">
        <button
          type="button"
          class="relative pb-2 font-medium transition rounded-sm outline-none focus-visible:ring-2 focus-visible:ring-accent-muted/50"
          :class="tab === 'seckill' ? 'text-ink' : 'text-muted hover:text-ink'"
          :aria-current="tab === 'seckill' ? 'page' : undefined"
          @click="tab = 'seckill'"
        >秒杀活动<span v-if="tab === 'seckill'" class="absolute inset-x-0 -bottom-px h-0.5 bg-brand"></span></button>
        <button
          type="button"
          class="relative pb-2 font-medium transition rounded-sm outline-none focus-visible:ring-2 focus-visible:ring-accent-muted/50"
          :class="tab === 'coupons' ? 'text-ink' : 'text-muted hover:text-ink'"
          :aria-current="tab === 'coupons' ? 'page' : undefined"
          @click="tab = 'coupons'"
        >优惠券发放<span v-if="tab === 'coupons'" class="absolute inset-x-0 -bottom-px h-0.5 bg-brand"></span></button>
      </div>
    </div>

    <div v-if="loading && !loadedOnce" class="mt-6 grid grid-cols-1 gap-6 xl:grid-cols-[380px_minmax(0,1fr)]" aria-busy="true">
      <span class="sr-only" role="status">加载营销中心中…</span>
      <div class="skeleton h-[420px] rounded-xl" aria-hidden="true"></div>
      <div class="skeleton h-[420px] rounded-xl" aria-hidden="true"></div>
    </div>
    <div v-else-if="loadError && !loadedOnce" class="mt-6 px-1 py-8" role="alert">
      <p class="text-sm text-muted break-words">营销数据加载失败：{{ loadError }}</p>
      <button type="button" class="btn-ghost mt-4" :disabled="loading" @click="loadAll">重新加载</button>
    </div>
    <p v-if="loadedOnce && loadError" role="status" class="mt-6 text-xs text-muted leading-relaxed">
      营销数据刷新失败（{{ loadError }}），以下为上次加载的内容，刚完成的操作可能尚未显示。
      <button type="button" class="text-accent-muted hover:underline rounded focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent-muted/50" :disabled="loading" @click="loadAll">重新加载</button>
    </p>

    <!-- 秒杀活动 -->
    <div v-if="loadedOnce && tab === 'seckill'" class="mt-6 grid grid-cols-1 items-start gap-6 xl:grid-cols-[380px_minmax(0,1fr)]">
      <form class="card-surface p-5 sm:p-6" novalidate :aria-busy="seckillSaving" @submit.prevent="createSeckill">
        <fieldset class="space-y-4 min-w-0" :disabled="seckillSaving">
        <div>
          <h2 class="font-display text-lg font-semibold">新建秒杀活动</h2>
          <p class="mt-1 text-xs text-muted">创建时会从图书库存中预占秒杀库存，关停未开始或已结束的活动会归还未售库存。</p>
        </div>
        <div>
          <label for="seckill-book" class="label-text">秒杀图书</label>
          <select id="seckill-book" name="seckillBook" v-model="seckillForm.bookId" class="input-field !py-2.5 text-sm"
            :aria-invalid="seckillErrors.bookId ? 'true' : undefined" :aria-describedby="seckillErrors.bookId ? 'seckill-book-error' : undefined"
            @change="clearFieldError(seckillErrors, 'bookId'); resetSeckillPriceHint()">
            <option value="" disabled>请选择图书</option>
            <option v-for="b in books" :key="b.id" :value="b.id" :disabled="b.stock !== null && b.stock <= 0">
              {{ b.name }} · 库存 {{ b.stock ?? '未知' }} · ¥{{ formatPrice(b.price) }}
            </option>
          </select>
          <p v-if="seckillErrors.bookId" id="seckill-book-error" class="field-error" role="alert">{{ seckillErrors.bookId }}</p>
        </div>
        <div>
          <label for="seckill-title" class="label-text">活动标题</label>
          <input id="seckill-title" name="seckillTitle" v-model="seckillForm.title" maxlength="80" class="input-field !py-2.5 text-sm" placeholder="如：年末好书限时秒杀"
            :aria-invalid="seckillErrors.title ? 'true' : undefined" :aria-describedby="seckillErrors.title ? 'seckill-title-error' : undefined"
            @input="clearFieldError(seckillErrors, 'title')" />
          <p v-if="seckillErrors.title" id="seckill-title-error" class="field-error" role="alert">{{ seckillErrors.title }}</p>
        </div>
        <div>
          <label for="seckill-desc" class="label-text">活动说明（选填）</label>
          <textarea id="seckill-desc" name="seckillDesc" v-model="seckillForm.description" maxlength="300" rows="2" class="input-field !py-2.5 text-sm resize-none" placeholder="一句话说明活动规则"></textarea>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label for="seckill-price" class="label-text">秒杀价（元）</label>
            <input id="seckill-price" name="seckillPrice" v-model="seckillForm.seckillPrice" type="number" min="0.01" step="0.01" class="input-field !py-2.5 text-sm tabular-nums" placeholder="0.00"
            :aria-invalid="seckillErrors.seckillPrice ? 'true' : undefined" :aria-describedby="seckillErrors.seckillPrice ? 'seckill-price-error' : undefined"
            @input="clearFieldError(seckillErrors, 'seckillPrice')" />
          <p v-if="seckillErrors.seckillPrice" id="seckill-price-error" class="field-error" role="alert">{{ seckillErrors.seckillPrice }}</p>
          </div>
          <div>
            <label for="seckill-original" class="label-text">原价</label>
            <input id="seckill-original" name="seckillOriginal" :value="selectedBook ? `¥${formatPrice(selectedBook.price)}` : '—'" disabled class="input-field !py-2.5 text-sm tabular-nums opacity-70" />
          </div>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label for="seckill-stock" class="label-text">秒杀库存（本）</label>
            <input id="seckill-stock" name="seckillStock" v-model="seckillForm.totalStock" type="number" min="1" step="1" class="input-field !py-2.5 text-sm tabular-nums"
            :aria-invalid="seckillErrors.totalStock ? 'true' : undefined" :aria-describedby="seckillErrors.totalStock ? 'seckill-stock-error' : undefined"
            @input="clearFieldError(seckillErrors, 'totalStock')" />
          <p v-if="seckillErrors.totalStock" id="seckill-stock-error" class="field-error" role="alert">{{ seckillErrors.totalStock }}</p>
          </div>
          <div>
            <label for="seckill-limit" class="label-text">每人限购（本）</label>
            <input id="seckill-limit" name="seckillLimit" v-model="seckillForm.perUserLimit" type="number" min="1" step="1" class="input-field !py-2.5 text-sm tabular-nums"
            :aria-invalid="seckillErrors.perUserLimit ? 'true' : undefined" :aria-describedby="seckillErrors.perUserLimit ? 'seckill-limit-error' : undefined"
            @input="clearFieldError(seckillErrors, 'perUserLimit')" />
          <p v-if="seckillErrors.perUserLimit" id="seckill-limit-error" class="field-error" role="alert">{{ seckillErrors.perUserLimit }}</p>
          </div>
        </div>
        <p v-if="selectedBook" class="text-xs leading-relaxed text-muted tabular-nums">
          图书当前库存 {{ selectedBook.stock ?? '未知' }} 本，本次预占 {{ seckillPreviewStock }} 本后剩余 {{ Math.max(0, (selectedBook.stock ?? 0) - seckillPreviewStock) }} 本可按原价购买。
        </p>
        <div class="grid grid-cols-1 gap-3">
          <div>
            <label for="seckill-start" class="label-text">开始时间</label>
            <input id="seckill-start" name="seckillStart" v-model="seckillForm.startsAt" type="datetime-local" class="input-field !py-2.5 text-sm"
            :aria-invalid="seckillErrors.startsAt ? 'true' : undefined" :aria-describedby="seckillErrors.startsAt ? 'seckill-start-error' : undefined"
            @input="clearFieldError(seckillErrors, 'startsAt')" />
          <p v-if="seckillErrors.startsAt" id="seckill-start-error" class="field-error" role="alert">{{ seckillErrors.startsAt }}</p>
          </div>
          <div>
            <label for="seckill-end" class="label-text">结束时间</label>
            <input id="seckill-end" name="seckillEnd" v-model="seckillForm.endsAt" type="datetime-local" class="input-field !py-2.5 text-sm"
            :aria-invalid="seckillErrors.endsAt ? 'true' : undefined" :aria-describedby="seckillErrors.endsAt ? 'seckill-end-error' : undefined"
            @input="clearFieldError(seckillErrors, 'endsAt')" />
          <p v-if="seckillErrors.endsAt" id="seckill-end-error" class="field-error" role="alert">{{ seckillErrors.endsAt }}</p>
          </div>
        </div>
        <button type="submit" class="btn-primary w-full" :disabled="seckillSaving">{{ seckillSaving ? '创建中…' : '创建秒杀活动' }}</button>
        </fieldset>
      </form>

      <div>
        <div class="flex items-baseline justify-between gap-3">
          <h2 class="font-display text-lg font-semibold">已创建的活动</h2>
          <span class="text-xs text-muted tabular-nums">{{ seckillList.length }} 场</span>
        </div>
        <div v-if="!seckillList.length" class="mt-2 py-5 text-sm text-muted">
          还没有秒杀活动。左侧创建后会立即出现在前台「限时秒杀」。
        </div>
        <div v-else class="mt-3 space-y-2.5">
          <article v-for="a in seckillList" :key="a.id" class="card-surface flex flex-wrap items-start justify-between gap-4 p-4 sm:p-5">
            <div class="min-w-0 flex-1">
              <div class="flex flex-wrap items-center gap-x-2.5 gap-y-1">
                <h3 class="font-display text-[15px] font-semibold text-ink">{{ a.title }}</h3>
                <span class="text-xs" :class="a.status === 'ONGOING' || a.status === 'UPCOMING' ? 'text-preview-teal-text' : 'text-muted'">{{ a.statusLabel }}</span>
              </div>
              <p class="mt-1 text-xs text-muted">《{{ a.bookName }}》 · 原价 ¥{{ formatPrice(a.originalPrice) }} → 秒杀价 <span class="font-semibold text-brand-text">¥{{ formatPrice(a.seckillPrice) }}</span></p>
              <p class="mt-1.5 text-xs leading-relaxed text-muted tabular-nums">
                库存 {{ a.stockLeft }} / {{ a.totalStock }} · 已售 {{ a.soldCount }} · 每人限购 {{ a.perUserLimit }} 本<br>
                {{ formatDateTime(a.startsAt) }} 至 {{ formatDateTime(a.endsAt) }}
              </p>
            </div>
            <button
              v-if="secKillCanClose(a)"
              type="button"
              class="btn-wine-line shrink-0"
              :disabled="closingId !== null"
              :aria-busy="closingId === a.id"
              :aria-label="`关停秒杀活动「${a.title}」并归还库存`"
              @click="closeSeckill(a)"
            >{{ closingId === a.id ? '处理中…' : '关停并归还库存' }}</button>
          </article>
        </div>
      </div>
    </div>

    <!-- 优惠券 -->
    <div v-else-if="loadedOnce && tab === 'coupons'" class="mt-6 grid grid-cols-1 items-start gap-6 xl:grid-cols-[380px_minmax(0,1fr)]">
      <form class="card-surface p-5 sm:p-6" novalidate :aria-busy="couponSaving" @submit.prevent="createCoupon">
        <fieldset class="space-y-4 min-w-0" :disabled="couponSaving">
        <div>
          <h2 class="font-display text-lg font-semibold">发放优惠券</h2>
          <p class="mt-1 text-xs text-muted">创建后立即出现在前台领券中心，用户登录后领取，结算时可核销。</p>
        </div>
        <div>
          <label for="coupon-name" class="label-text">券名称</label>
          <input id="coupon-name" name="couponName" v-model="couponForm.name" maxlength="80" class="input-field !py-2.5 text-sm" placeholder="如：满 100 减 20"
            :aria-invalid="couponErrors.name ? 'true' : undefined" :aria-describedby="couponErrors.name ? 'coupon-name-error' : undefined"
            @input="clearFieldError(couponErrors, 'name')" />
          <p v-if="couponErrors.name" id="coupon-name-error" class="field-error" role="alert">{{ couponErrors.name }}</p>
        </div>
        <div>
          <label for="coupon-type" class="label-text">券类型</label>
          <select id="coupon-type" name="couponType" v-model="couponForm.type" class="input-field !py-2.5 text-sm" @change="onTypeChange">
            <option value="FIXED">满减券</option>
            <option value="PERCENT">折扣券</option>
          </select>
        </div>
        <div>
          <label for="coupon-desc" class="label-text">使用说明（选填）</label>
          <textarea id="coupon-desc" name="couponDesc" v-model="couponForm.description" maxlength="200" rows="2" class="input-field !py-2.5 text-sm resize-none" placeholder="一句话说明使用范围"></textarea>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label for="coupon-threshold" class="label-text">使用门槛（元）</label>
            <input id="coupon-threshold" name="couponThreshold" v-model="couponForm.thresholdAmount" type="number" min="0" step="0.01" class="input-field !py-2.5 text-sm tabular-nums"
            :aria-invalid="couponErrors.thresholdAmount ? 'true' : undefined" :aria-describedby="couponErrors.thresholdAmount ? 'coupon-threshold-error' : undefined"
            @input="clearFieldError(couponErrors, 'thresholdAmount')" />
          <p v-if="couponErrors.thresholdAmount" id="coupon-threshold-error" class="field-error" role="alert">{{ couponErrors.thresholdAmount }}</p>
          </div>
          <div>
            <label for="coupon-value" class="label-text">{{ couponForm.type === 'PERCENT' ? '折扣（折，如 8.5）' : '减免金额（元）' }}</label>
            <input id="coupon-value" name="couponValue" v-model="couponForm.value" type="number" min="0.01" step="0.01" class="input-field !py-2.5 text-sm tabular-nums"
            :aria-invalid="couponErrors.value ? 'true' : undefined" :aria-describedby="couponErrors.value ? 'coupon-value-error' : undefined"
            @input="clearFieldError(couponErrors, 'value')" />
          <p v-if="couponErrors.value" id="coupon-value-error" class="field-error" role="alert">{{ couponErrors.value }}</p>
          </div>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label for="coupon-total" class="label-text">发放总量（张）</label>
            <input id="coupon-total" name="couponTotal" v-model="couponForm.totalCount" type="number" min="1" step="1" class="input-field !py-2.5 text-sm tabular-nums"
            :aria-invalid="couponErrors.totalCount ? 'true' : undefined" :aria-describedby="couponErrors.totalCount ? 'coupon-total-error' : undefined"
            @input="clearFieldError(couponErrors, 'totalCount')" />
          <p v-if="couponErrors.totalCount" id="coupon-total-error" class="field-error" role="alert">{{ couponErrors.totalCount }}</p>
          </div>
          <div>
            <label for="coupon-limit" class="label-text">每人限领（张）</label>
            <input id="coupon-limit" name="couponLimit" v-model="couponForm.perUserLimit" type="number" min="1" step="1" class="input-field !py-2.5 text-sm tabular-nums"
            :aria-invalid="couponErrors.perUserLimit ? 'true' : undefined" :aria-describedby="couponErrors.perUserLimit ? 'coupon-limit-error' : undefined"
            @input="clearFieldError(couponErrors, 'perUserLimit')" />
          <p v-if="couponErrors.perUserLimit" id="coupon-limit-error" class="field-error" role="alert">{{ couponErrors.perUserLimit }}</p>
          </div>
        </div>
        <div class="grid grid-cols-1 gap-3">
          <div>
            <label for="coupon-from" class="label-text">生效时间</label>
            <input id="coupon-from" name="couponFrom" v-model="couponForm.validFrom" type="datetime-local" class="input-field !py-2.5 text-sm"
            :aria-invalid="couponErrors.validFrom ? 'true' : undefined" :aria-describedby="couponErrors.validFrom ? 'coupon-from-error' : undefined"
            @input="clearFieldError(couponErrors, 'validFrom')" />
          <p v-if="couponErrors.validFrom" id="coupon-from-error" class="field-error" role="alert">{{ couponErrors.validFrom }}</p>
          </div>
          <div>
            <label for="coupon-until" class="label-text">失效时间</label>
            <input id="coupon-until" name="couponUntil" v-model="couponForm.validUntil" type="datetime-local" class="input-field !py-2.5 text-sm"
            :aria-invalid="couponErrors.validUntil ? 'true' : undefined" :aria-describedby="couponErrors.validUntil ? 'coupon-until-error' : undefined"
            @input="clearFieldError(couponErrors, 'validUntil')" />
          <p v-if="couponErrors.validUntil" id="coupon-until-error" class="field-error" role="alert">{{ couponErrors.validUntil }}</p>
          </div>
        </div>
        <button type="submit" class="btn-primary w-full" :disabled="couponSaving">{{ couponSaving ? '发放中…' : '创建并开始发放' }}</button>
        </fieldset>
      </form>

      <div>
        <div class="flex items-baseline justify-between gap-3">
          <h2 class="font-display text-lg font-semibold">已发放的优惠券</h2>
          <span class="text-xs text-muted tabular-nums">{{ couponList.length }} 种</span>
        </div>
        <div v-if="!couponList.length" class="mt-2 py-5 text-sm text-muted">
          还没有优惠券模板。左侧创建后会立即开放领取。
        </div>
        <div v-else class="mt-3 space-y-2.5">
          <article v-for="c in couponList" :key="c.id" class="card-surface flex flex-wrap items-start justify-between gap-4 p-4 sm:p-5">
            <div class="min-w-0 flex-1">
              <div class="flex flex-wrap items-center gap-x-2.5 gap-y-1">
                <h3 class="font-display text-[15px] font-semibold text-ink">{{ c.name }}</h3>
                <span class="text-xs" :class="c.phase === 'CLAIMABLE' ? 'text-preview-teal-text' : 'text-muted'">{{ c.phaseLabel }}</span>
              </div>
              <p class="mt-1 text-xs text-muted">
                {{ c.type === 'PERCENT' ? '折扣券' : '满减券' }} · {{ couponValueLabel(c) }} · {{ c.thresholdAmount > 0 ? `满 ¥${formatPrice(c.thresholdAmount)} 可用` : '无门槛' }}
              </p>
              <p class="mt-1.5 text-xs leading-relaxed text-muted tabular-nums">
                已领 {{ c.issuedCount }} / {{ c.totalCount }} 张 · 每人限领 {{ c.perUserLimit }} 张<br>
                {{ formatDateTime(c.validFrom) }} 至 {{ formatDateTime(c.validUntil) }}
              </p>
            </div>
          </article>
        </div>
      </div>
    </div>
  </div>
</template>
