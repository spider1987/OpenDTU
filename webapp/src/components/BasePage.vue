<template>
    <main :class="[{ 'container-xxl': !isWideScreen, 'container-fluid': isWideScreen }, 'app-page']">
        <div class="page-header">
            <div class="row mb-3">
                <div :class="'align-content-center ' + (showReload ? 'col-10' : 'col-12')">
                    <h1 class="mb-0 page-title">
                        {{ title }}
                        <span
                            v-if="showWebSocket"
                            class="connection-marker"
                            :class="{
                                onlineMarker: isWebsocketConnected,
                                offlineMarker: !isWebsocketConnected,
                            }"
                            role="status"
                            :title="$t(isWebsocketConnected ? 'home.Connected' : 'home.Disconnected')"
                        >
                            <span class="visually-hidden">{{
                                $t(isWebsocketConnected ? 'home.Connected' : 'home.Disconnected')
                            }}</span>
                        </span>
                    </h1>
                </div>
                <div class="col-2 align-content-center" v-if="showReload">
                    <button
                        type="button"
                        class="float-end btn btn-outline-primary fs-5"
                        @click="$emit('reload')"
                        v-tooltip
                        :title="$t('base.Reload')"
                    >
                        <BIconArrowClockwise />
                    </button>
                </div>
            </div>
        </div>

        <div class="page-loading" v-if="isLoading" aria-live="polite">
            <div class="spinner-border spinner-border-sm" role="status">
                <span class="visually-hidden">{{ $t('base.Loading') }}</span>
            </div>
            <span>{{ $t('base.Loading') }}</span>
        </div>

        <template v-if="!isLoading">
            <slot />
        </template>
    </main>
</template>

<script lang="ts">
import { defineComponent } from 'vue';
import { BIconArrowClockwise } from 'bootstrap-icons-vue';
import PullToRefresh from 'pulltorefreshjs';

export default defineComponent({
    components: {
        BIconArrowClockwise,
    },
    props: {
        title: { type: String, required: true },
        isLoading: { type: Boolean, required: false, default: false },
        isWideScreen: { type: Boolean, required: false, default: false },
        isWebsocketConnected: { type: Boolean, required: false, default: false },
        showWebSocket: { type: Boolean, required: false, default: false },
        showReload: { type: Boolean, required: false, default: false },
    },
    mounted() {
        if (navigator.maxTouchPoints > 0 || window.matchMedia('(pointer: coarse)').matches) {
            PullToRefresh.init({
                mainElement: 'body',
                instructionsPullToRefresh: this.$t('base.Pull'),
                instructionsReleaseToRefresh: this.$t('base.Release'),
                instructionsRefreshing: this.$t('base.Refreshing'),
                onRefresh: () => {
                    this.$emit('reload');
                },
            });
        }
    },
    unmounted() {
        PullToRefresh.destroyAll();
    },
});
</script>

<style scoped>
:deep(.ptr--text) {
    color: var(--bs-primary-text-emphasis) !important;
}
:deep(.ptr--icon) {
    color: var(--bs-primary-text-emphasis) !important;
}

.connection-marker {
    display: inline-flex;
    width: 0.65rem;
    height: 0.65rem;
    margin-left: 0.45rem;
    vertical-align: middle;
    border-radius: 50%;
}

.offlineMarker {
    background: var(--app-status-danger);
}

.onlineMarker {
    background: var(--app-status-success);
}

.onlineMarker::after {
    content: '';
    position: absolute;
    width: 0.65rem;
    height: 0.65rem;
    background: var(--app-status-success);
    border-radius: 50%;
    animation: connection-pulse 2.5s ease-out infinite;
}
</style>
