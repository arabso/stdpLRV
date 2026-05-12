<template>
  <div class="card">
    <div class="flex items-center justify-between">
      <div>
        <p class="text-sm text-gray-500 dark:text-gray-400">{{ title }}</p>
        <p class="text-2xl font-bold mt-1">{{ value }}</p>
        <p v-if="subtitle" class="text-xs text-gray-400 dark:text-gray-500 mt-1">{{ subtitle }}</p>
      </div>
      <div :class="['p-3 rounded-lg', iconBgClass]">
        <slot name="icon"></slot>
      </div>
    </div>
    <div v-if="trend" :class="['mt-4 text-sm', trend > 0 ? 'text-green-600' : 'text-red-600']">
      <span>{{ trend > 0 ? '↑' : '↓' }} {{ Math.abs(trend) }}% from last period</span>
    </div>
  </div>
</template>

<script setup>
defineProps({
  title: String,
  value: [String, Number],
  subtitle: String,
  trend: Number,
  iconBgClass: {
    type: String,
    default: 'bg-primary-100 dark:bg-primary-900'
  }
});
</script>
