<template>
    <BasePage
        :title="$t('systeminfo.SystemInfo')"
        :isLoading="dataLoading"
        :isWideScreen="true"
        :show-reload="true"
        @reload="getSystemInfo"
    >
        <div class="system-info-shell">
            <section class="dashboard-metrics system-metrics" :aria-label="$t('systeminfo.SystemInfo')">
                <MetricCard
                    :label="$t('hardwareinfo.CpuTemperature')"
                    :value="$n(systemDataList.cputemp, 'celsius')"
                    tone="primary"
                />
                <MetricCard
                    :label="$t('heapdetails.TotalFree')"
                    :value="$n(Math.round(freeHeap / 1024), 'kilobyte')"
                    tone="success"
                />
                <MetricCard
                    :label="$t('heapdetails.LargestFreeBlock')"
                    :value="$n(Math.round(systemDataList.heap_max_block / 1024), 'kilobyte')"
                    tone="neutral"
                />
                <MetricCard :label="$t('firmwareinfo.Uptime')" :value="formattedUptime" tone="neutral" />
            </section>

            <div class="system-info-grid">
                <section class="system-panel">
                    <FirmwareInfo :systemStatus="systemDataList" v-model:allowVersionInfo="allowVersionInfo" />
                </section>
                <section class="system-panel">
                    <HardwareInfo :systemStatus="systemDataList" />
                </section>
                <section class="system-panel">
                    <MemoryInfo :systemStatus="systemDataList" />
                </section>
                <section class="system-panel">
                    <HeapDetails :systemStatus="systemDataList" />
                </section>
                <section class="system-panel">
                    <TaskDetails :taskDetails="systemDataList.task_details" />
                </section>
                <section class="system-panel">
                    <RadioInfo :systemStatus="systemDataList" />
                </section>
            </div>
        </div>
    </BasePage>
</template>

<script lang="ts">
import BasePage from '@/components/BasePage.vue';
import FirmwareInfo from '@/components/FirmwareInfo.vue';
import HardwareInfo from '@/components/HardwareInfo.vue';
import MemoryInfo from '@/components/MemoryInfo.vue';
import HeapDetails from '@/components/HeapDetails.vue';
import TaskDetails from '@/components/TaskDetails.vue';
import RadioInfo from '@/components/RadioInfo.vue';
import MetricCard from '@/components/MetricCard.vue';
import type { SystemStatus } from '@/types/SystemStatus';
import { authHeader, handleResponse } from '@/utils/authentication';
import { timestampToString } from '@/utils';
import { defineComponent } from 'vue';

export default defineComponent({
    components: {
        BasePage,
        FirmwareInfo,
        HardwareInfo,
        MemoryInfo,
        HeapDetails,
        TaskDetails,
        RadioInfo,
        MetricCard,
    },
    computed: {
        freeHeap(): number {
            return this.systemDataList.heap_total - this.systemDataList.heap_used;
        },
        formattedUptime(): string {
            const [count, time] = timestampToString(this.$i18n.locale, this.systemDataList.uptime, true);
            return this.$t('firmwareinfo.UptimeValue', { count, time });
        },
    },
    data() {
        return {
            dataLoading: true,
            systemDataList: {} as SystemStatus,
            allowVersionInfo: false,
        };
    },
    created() {
        this.allowVersionInfo = (localStorage.getItem('allowVersionInfo') || '0') == '1';
        this.getSystemInfo();
    },
    methods: {
        getSystemInfo() {
            this.dataLoading = true;
            fetch('/api/system/status', { headers: authHeader() })
                .then((response) => handleResponse(response, this.$emitter, this.$router))
                .then((data) => {
                    this.systemDataList = data;
                    this.dataLoading = false;
                    this.getUpdateInfo();
                });
        },
        getUpdateInfo() {
            if (this.systemDataList.git_hash === undefined) {
                return;
            }

            // If the left char is a "g" the value is the git hash (remove the "g")
            this.systemDataList.git_is_hash = this.systemDataList.git_hash?.substring(0, 1) == 'g';
            this.systemDataList.git_hash = this.systemDataList.git_is_hash
                ? this.systemDataList.git_hash?.substring(1)
                : this.systemDataList.git_hash;

            // Handle format "v0.1-5-gabcdefh"
            if (this.systemDataList.git_hash?.lastIndexOf('-') >= 0) {
                this.systemDataList.git_hash = this.systemDataList.git_hash.substring(
                    this.systemDataList.git_hash.lastIndexOf('-') + 2
                );
                this.systemDataList.git_is_hash = true;
            }

            if (!this.allowVersionInfo) {
                return;
            }

            const fetchUrl =
                'https://api.github.com/repos/tbnobody/OpenDTU/compare/' +
                this.systemDataList.git_hash +
                '...' +
                this.systemDataList.git_branch;

            fetch(fetchUrl)
                .then((response) => {
                    if (response.ok) {
                        return response.json();
                    }
                    throw new Error(this.$t('systeminfo.VersionError'));
                })
                .then((data) => {
                    if (data.total_commits > 0) {
                        this.systemDataList.update_text = this.$t('systeminfo.VersionNew');
                        this.systemDataList.update_status = 'text-bg-danger';
                        this.systemDataList.update_url = data.html_url;
                    } else {
                        this.systemDataList.update_text = this.$t('systeminfo.VersionOk');
                        this.systemDataList.update_status = 'text-bg-success';
                    }
                })
                .catch((error: Error) => {
                    this.systemDataList.update_text = error.message;
                    this.systemDataList.update_status = 'text-bg-secondary';
                });
        },
    },
    watch: {
        allowVersionInfo(allow: boolean) {
            localStorage.setItem('allowVersionInfo', allow ? '1' : '0');
            if (allow) {
                this.getUpdateInfo();
            }
        },
    },
});
</script>

<style scoped>
.system-info-shell {
    width: 100%;
    max-width: 100rem;
    margin-inline: auto;
}

.system-metrics {
    margin-bottom: 1rem;
}

.system-info-grid {
    columns: 2 34rem;
    column-gap: 1rem;
}

.system-panel {
    break-inside: avoid;
    margin-bottom: 1rem;
}

:deep(.system-panel .card-header.text-bg-primary) {
    color: var(--bs-body-color) !important;
    background: color-mix(in srgb, var(--bs-primary) 12%, var(--app-surface)) !important;
    border-left: 0.25rem solid var(--bs-primary);
}

:deep(.system-panel .table > :not(caption) > * > *) {
    padding: 0.65rem 0.9rem;
}

:deep(.system-panel .progress) {
    min-width: 8rem;
    height: 1rem;
    background: var(--app-border);
}

:deep(.system-panel .progress-bar) {
    min-width: 2.25rem;
    font-size: 0.65rem;
}

@media (max-width: 767.98px) {
    .system-metrics > :last-child {
        grid-column: 1 / -1;
    }

    .system-info-grid {
        columns: 1;
    }

    :deep(.system-panel .table) {
        font-size: 0.88rem;
    }
}
</style>
