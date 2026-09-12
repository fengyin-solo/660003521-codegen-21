<template>
  <div class="bg-slate-800 rounded-lg p-4 border border-slate-700">
    <div class="flex items-center justify-between mb-3">
      <h3 class="text-sm font-bold text-slate-400">复杂度趋势</h3>
      <button @click="store.clearHistory" class="text-xs text-slate-500 hover:text-red-400 transition-colors">清空记录</button>
    </div>
    <div class="grid grid-cols-4 gap-3 text-sm mb-3">
      <div class="bg-slate-900 rounded p-2 text-center"><div class="text-xs text-slate-500 mb-1">分析次数</div><div class="text-cyan-400 font-bold">{{ stats.count }}</div></div>
      <div class="bg-slate-900 rounded p-2 text-center"><div class="text-xs text-slate-500 mb-1">平均分</div><div class="text-green-400 font-bold">{{ stats.avg }}</div></div>
      <div class="bg-slate-900 rounded p-2 text-center"><div class="text-xs text-slate-500 mb-1">最高分</div><div class="text-purple-400 font-bold">{{ stats.max }}</div></div>
      <div class="bg-slate-900 rounded p-2 text-center"><div class="text-xs text-slate-500 mb-1">异常峰值</div><div class="font-bold" :class="stats.anomalies ? 'text-red-400' : 'text-slate-500'">{{ stats.anomalies }}</div></div>
    </div>
    <div ref="chartRef" class="w-full" style="height: 220px"></div>
    <div v-if="recentAnomalies.length" class="mt-3 space-y-1">
      <div class="text-xs text-slate-500">异常峰值（超过 均值 + 2σ 阈值 {{ stats.threshold }}）</div>
      <div v-for="a in recentAnomalies" :key="a.seq" class="text-xs flex items-center gap-2 bg-red-900/20 border border-red-800 rounded p-2">
        <span class="text-red-400">▲</span>
        <span class="text-red-300 font-mono whitespace-nowrap">#{{ a.seq }} · 分数 {{ a.complexity }}</span>
        <span class="text-slate-500 truncate">{{ a.sql }}</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch, onMounted, onBeforeUnmount, nextTick } from 'vue'
import * as echarts from 'echarts'
import { useSQLStore } from '../store/sql'

const store = useSQLStore()
const chartRef = ref<HTMLDivElement | null>(null)
let chart: echarts.ECharts | null = null
let resizeObserver: ResizeObserver | null = null

const stats = computed(() => store.trendStats)
const recentAnomalies = computed(() => store.history.filter(h => h.isAnomaly).slice(-5).reverse())

function render() {
  if (!chartRef.value) return
  if (!chart) chart = echarts.init(chartRef.value)
  const records = store.history

  chart.setOption({
    grid: { left: 36, right: 16, top: 28, bottom: 24 },
    legend: {
      top: 0,
      right: 0,
      textStyle: { color: '#94a3b8', fontSize: 10 },
      itemWidth: 14,
      itemHeight: 8,
    },
    tooltip: {
      trigger: 'axis',
      backgroundColor: '#0f172a',
      borderColor: '#334155',
      textStyle: { color: '#e2e8f0', fontSize: 12 },
      formatter: (params: any) => {
        const p = Array.isArray(params) ? params[0] : params
        const rec = records[p.dataIndex]
        if (!rec) return ''
        const flag = rec.isAnomaly ? ' <span style="color:#f87171">▲ 异常峰值</span>' : ''
        return `#${rec.seq} · ${rec.time}${flag}<br/>复杂度分数: <b>${rec.complexity}</b><br/><span style="color:#94a3b8">${rec.sql}</span>`
      },
    },
    xAxis: {
      type: 'category',
      data: records.map(h => '#' + h.seq),
      axisLine: { lineStyle: { color: '#475569' } },
      axisLabel: { color: '#94a3b8', fontSize: 10 },
    },
    yAxis: {
      type: 'value',
      minInterval: 1,
      splitLine: { lineStyle: { color: '#1e293b' } },
      axisLabel: { color: '#94a3b8', fontSize: 10 },
    },
    series: [
      {
        name: '复杂度',
        type: 'line',
        data: records.map(h => h.complexity),
        smooth: true,
        symbol: 'circle',
        symbolSize: 6,
        lineStyle: { color: '#06b6d4', width: 2 },
        itemStyle: { color: '#06b6d4' },
        areaStyle: { color: 'rgba(6, 182, 212, 0.08)' },
        markLine: {
          silent: true,
          symbol: 'none',
          data: [
            {
              yAxis: stats.value.avg,
              lineStyle: { color: '#22c55e', type: 'dashed' },
              label: { formatter: '均值 {c}', color: '#22c55e', fontSize: 10 },
            },
            ...(records.length >= 3
              ? [{
                  yAxis: stats.value.threshold,
                  lineStyle: { color: '#ef4444', type: 'dashed' as const },
                  label: { formatter: '阈值 {c}', color: '#ef4444', fontSize: 10 },
                }]
              : []),
          ],
        },
      },
      {
        name: '异常峰值',
        type: 'scatter',
        data: records.map(h => (h.isAnomaly ? h.complexity : null)),
        symbol: 'triangle',
        symbolSize: 14,
        itemStyle: { color: '#ef4444', shadowColor: 'rgba(239, 68, 68, 0.6)', shadowBlur: 8 },
        label: { show: true, position: 'top', color: '#f87171', fontSize: 10, fontWeight: 'bold' },
        z: 10,
      },
    ],
  }, true)
}

watch(() => store.history, () => nextTick(render), { deep: true })

onMounted(() => {
  nextTick(render)
  resizeObserver = new ResizeObserver(() => chart?.resize())
  if (chartRef.value) resizeObserver.observe(chartRef.value)
})

onBeforeUnmount(() => {
  resizeObserver?.disconnect()
  chart?.dispose()
  chart = null
})
</script>
