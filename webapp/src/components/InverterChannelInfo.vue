<template>
    <div
        class="card card-table channel-card"
        :class="{
            'border-info': channelType == 'AC',
            'border-secondary': channelType == 'INV',
        }"
    >
        <div v-if="channelType == 'INV'" class="card-header text-bg-secondary">
            {{ $t('inverterchannelinfo.General') }}
        </div>

        <div v-if="channelType == 'DC'" class="card-header">
            <template v-if="channelData.name.u != ''">{{ channelData.name.u }}</template>
            <template v-else>{{ $t('inverterchannelinfo.String', { num: channelNumber + 1 }) }}</template>
        </div>

        <div v-if="channelType == 'AC'" class="card-header text-bg-info">
            {{ $t('inverterchannelinfo.Phase', { num: channelNumber + 1 }) }}
        </div>

        <div class="table-responsive">
            <table class="table table-striped table-hover channel-table">
                <tbody>
                    <tr
                        v-for="field in visibleProperties"
                        :key="`prop-${field.key}`"
                        :class="{ 'channel-primary-value': field.key === 'Power' || field.key === 'Power DC' }"
                    >
                        <th scope="row">{{ $t('inverterchannelproperty.' + field.key) }}</th>
                        <td class="value">
                            {{
                                $n(field.property.v, 'decimal', {
                                    minimumFractionDigits: field.property.d,
                                    maximumFractionDigits: field.property.d,
                                })
                            }}
                        </td>
                        <td class="unit">{{ field.property.u }}</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>
</template>

<script lang="ts">
import type { InverterStatistics, ValueObject } from '@/types/LiveDataStatus';
import { defineComponent, type PropType } from 'vue';

export default defineComponent({
    props: {
        channelData: { type: Object as PropType<InverterStatistics>, required: true },
        channelType: { type: String, required: true },
        channelNumber: { type: Number, required: true },
    },
    computed: {
        visibleProperties(): Array<{ key: string; property: ValueObject }> {
            return Object.entries(this.channelData)
                .filter((entry): entry is [string, ValueObject] => entry[0] !== 'name' && entry[1] !== undefined)
                .map(([key, property]) => ({ key, property }));
        },
    },
});
</script>
