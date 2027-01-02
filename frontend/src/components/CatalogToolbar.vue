<script setup lang="ts">
import { computed, nextTick, ref, watch } from 'vue'
import type { CatalogFilters } from '@/api/types'
import { SORT_OPTIONS } from '@/api/catalog'

const props = defineProps<{ filters: CatalogFilters }>()
const emit = defineEmits<{ change: [patch: Partial<CatalogFilters>] }>()

const minDraft = ref(props.filters.minPrice === undefined ? '' : String(props.filters.minPrice))
const maxDraft = ref(props.filters.maxPrice === undefined ? '' : String(props.filters.maxPrice))

// URL 被分享链接/清除筛选改变时，输入框跟着回填，避免出现「显示没筛但 URL 有值」的错觉。
watch(() => [props.filters.minPrice, props.filters.maxPrice], () => {
  minDraft.value = props.filters.minPrice === undefined ? '' : String(props.filters.minPrice)
  maxDraft.value = props.filters.maxPrice === undefined ? '' : String(props.filters.maxPrice)
  // URL 外部变更（分享链接/清除筛选）后旧错误不再对应当前输入，清掉不误标。
  minError.value = ''
  maxError.value = ''
  rangeError.value = ''
})

type Draft = number | 'invalid' | undefined

function parse(v: unknown): Draft {
  const s = String(v ?? '').trim()
  if (!s) return undefined
  const n = Number(s)
  if (!Number.isFinite(n) || n < 0) return 'invalid'
  return n
}

// 价格校验贴字段不只 toast（首页第十一轮，与后台/个人中心第十轮同口径）：
// 两边一次收集、错误落 .field-error 胶囊、聚焦首错、输入只清本字段。
const minError = ref('')
const maxError = ref('')
const rangeError = ref('')
const minInput = ref<HTMLInputElement | null>(null)
const maxInput = ref<HTMLInputElement | null>(null)

function onMinInput() {
  minError.value = ''
  rangeError.value = ''
}
function onMaxInput() {
  maxError.value = ''
  rangeError.value = ''
}

// 草稿与已应用区间不一致 = 有未应用修改，应用按钮升主钮强调，不加杂乱小字。
const priceDirty = computed(() => {
  const lo = parse(minDraft.value)
  const hi = parse(maxDraft.value)
  return lo !== props.filters.minPrice || hi !== props.filters.maxPrice
})

async function applyPrice() {
  const lo = parse(minDraft.value)
  const hi = parse(maxDraft.value)
  minError.value = lo === 'invalid' ? '最低价请填写不小于 0 的有效数字' : ''
  maxError.value = hi === 'invalid' ? '最高价请填写不小于 0 的有效数字' : ''
  rangeError.value = ''
  if (lo === 'invalid' || hi === 'invalid') {
    await nextTick()
    ;(lo === 'invalid' ? minInput.value : maxInput.value)?.focus()
    return
  }
  if (lo !== undefined && hi !== undefined && lo > hi) {
    rangeError.value = '最低价不能高于最高价，请重新输入'
    await nextTick()
    minInput.value?.focus()
    return
  }
  emit('change', { minPrice: lo, maxPrice: hi })
}

function clearPrice() {
  minDraft.value = ''
  maxDraft.value = ''
  minError.value = ''
  maxError.value = ''
  rangeError.value = ''
  emit('change', { minPrice: undefined, maxPrice: undefined })
}

const hasPrice = () => props.filters.minPrice !== undefined || props.filters.maxPrice !== undefined
    || minDraft.value !== '' || maxDraft.value !== ''
</script>

<template>
  <div class="mt-3 flex flex-col gap-2.5 xl:flex-row xl:items-center xl:justify-between">
    <!-- 排序胶囊 + 仅看有货开关：与分类胶囊同一套 pill 风格，移动端横向滚动不溢出 -->
    <div class="flex gap-1.5 overflow-x-auto pb-1 -mx-1 px-1 no-scrollbar" role="group" aria-label="排序与库存筛选">
      <button
        type="button"
        v-for="o in SORT_OPTIONS"
        :key="o.value"
        class="pill shrink-0 text-xs !px-3.5 !py-1.5"
        :class="filters.sort === o.value ? 'pill-active' : ''"
        :aria-pressed="filters.sort === o.value"
        @click="emit('change', { sort: o.value })"
      >{{ o.label }}</button>
      <span class="shrink-0 w-px bg-line/60 mx-1" aria-hidden="true"></span>
      <button
        type="button"
        class="pill shrink-0 text-xs !px-3.5 !py-1.5"
        :class="filters.inStockOnly ? 'pill-active' : ''"
        :aria-pressed="filters.inStockOnly"
        @click="emit('change', { inStockOnly: !filters.inStockOnly })"
      >仅看有货</button>
    </div>

    <!-- 价格区间：两个数字输入 + 应用 / 清除，移动端自动换行；校验错误贴字段下方胶囊 -->
    <div class="flex flex-col gap-1.5 text-xs text-muted" role="group" aria-labelledby="price-range-label">
      <div class="flex flex-wrap items-center gap-2">
        <span id="price-range-label" class="mr-1 shrink-0">价格区间</span>
        <label for="price-min-input" class="sr-only">最低价</label>
        <input id="price-min-input" ref="minInput" name="minPrice" v-model="minDraft" type="number" min="0" step="0.01" inputmode="decimal" placeholder="最低价"
          enterkeyhint="done" :aria-invalid="Boolean(minError || rangeError)"
          :aria-describedby="minError ? 'price-min-error' : rangeError ? 'price-range-error' : undefined"
          @input="onMinInput" @keydown.enter="applyPrice" class="input-field !w-24 !rounded-lg !px-3 !py-1.5 text-xs tabular-nums" />
        <span aria-hidden="true">—</span>
        <label for="price-max-input" class="sr-only">最高价</label>
        <input id="price-max-input" ref="maxInput" name="maxPrice" v-model="maxDraft" type="number" min="0" step="0.01" inputmode="decimal" placeholder="最高价"
          enterkeyhint="done" :aria-invalid="Boolean(maxError || rangeError)"
          :aria-describedby="maxError ? 'price-max-error' : rangeError ? 'price-range-error' : undefined"
          @input="onMaxInput" @keydown.enter="applyPrice" class="input-field !w-24 !rounded-lg !px-3 !py-1.5 text-xs tabular-nums" />
        <button type="button" :class="priceDirty ? 'btn-primary' : 'btn-ghost'" class="!px-3 !py-1.5 text-xs" aria-label="应用价格区间筛选" @click="applyPrice">应用</button>
        <button v-if="hasPrice()" type="button" class="pill text-xs !px-3 !py-1.5" aria-label="清除价格区间筛选" @click="clearPrice">清除</button>
        <span v-if="filters.minPrice !== undefined || filters.maxPrice !== undefined" class="text-xs tabular-nums" aria-live="polite">
          已筛选 ¥{{ filters.minPrice ?? 0 }} — {{ filters.maxPrice === undefined ? '不限' : '¥' + filters.maxPrice }}
        </span>
      </div>
      <div v-if="minError || maxError || rangeError" class="flex flex-wrap gap-2">
        <p v-if="minError" id="price-min-error" class="field-error !mt-0" role="alert">{{ minError }}</p>
        <p v-if="maxError" id="price-max-error" class="field-error !mt-0" role="alert">{{ maxError }}</p>
        <p v-if="rangeError" id="price-range-error" class="field-error !mt-0" role="alert">{{ rangeError }}</p>
      </div>
    </div>
  </div>
</template>

<style>
.no-scrollbar::-webkit-scrollbar { display: none; }
.no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
</style>
