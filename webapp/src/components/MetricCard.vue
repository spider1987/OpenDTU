<template>
    <article class="metric-card" :class="`metric-card--${tone}`">
        <div class="metric-card__label">{{ label }}</div>
        <div class="metric-card__value">
            {{ value }}
            <small v-if="unit" class="metric-card__unit">{{ unit }}</small>
        </div>
        <div v-if="$slots.meta" class="metric-card__meta">
            <slot name="meta" />
        </div>
    </article>
</template>

<script setup lang="ts">
withDefaults(
    defineProps<{
        label: string;
        value: string | number;
        unit?: string;
        tone?: 'primary' | 'success' | 'warning' | 'danger' | 'neutral';
    }>(),
    {
        unit: '',
        tone: 'primary',
    }
);
</script>
