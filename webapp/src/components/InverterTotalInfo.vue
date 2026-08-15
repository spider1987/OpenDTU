<template>
    <section class="dashboard-metrics" :aria-label="$t('home.SystemOverview')">
        <div class="col">
            <MetricCard
                :label="$t('invertertotalinfo.TotalPower')"
                :value="formatValue(totalData.Power)"
                :unit="totalData.Power.u"
                tone="primary"
            />
        </div>
        <div class="col">
            <MetricCard
                :label="$t('invertertotalinfo.TotalYieldDay')"
                :value="formatValue(totalData.YieldDay)"
                :unit="totalData.YieldDay.u"
                tone="success"
            />
        </div>
        <div class="col">
            <MetricCard
                :label="$t('invertertotalinfo.TotalYieldTotal')"
                :value="formatValue(totalData.YieldTotal)"
                :unit="totalData.YieldTotal.u"
                tone="neutral"
            />
        </div>
        <div class="col">
            <MetricCard
                :label="$t('home.ReachableInverters')"
                :value="`${reachableCount} / ${inverterCount}`"
                :tone="reachableCount === inverterCount && inverterCount > 0 ? 'success' : 'warning'"
            />
        </div>
    </section>
</template>

<script lang="ts">
import type { Total, ValueObject } from '@/types/LiveDataStatus';
import MetricCard from './MetricCard.vue';
import { defineComponent, type PropType } from 'vue';

export default defineComponent({
    components: {
        MetricCard,
    },
    props: {
        totalData: { type: Object as PropType<Total>, required: true },
        inverterCount: { type: Number, required: true },
        reachableCount: { type: Number, required: true },
    },
    methods: {
        formatValue(value: ValueObject): string {
            return this.$n(value.v, 'decimal', {
                minimumFractionDigits: value.d,
                maximumFractionDigits: value.d,
            });
        },
    },
});
</script>
