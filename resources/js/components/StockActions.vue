<script setup lang="ts">
import FormModal from './FormModal.vue';
import UiIcon from './UiIcon.vue';

export type StockAction = 'consumption' | 'restock' | 'transfer-out' | 'transfer-in' | 'correction';

defineProps<{
    name: string;
    description?: string;
    location?: string;
    busy: boolean;
    canUse: boolean;
    canMoveOut: boolean;
    canMoveIn: boolean;
}>();
const open = defineModel<boolean>({ default: false });
const emit = defineEmits<{ useOne: []; select: [action: StockAction] }>();

function close(): void {
    open.value = false;
}

function select(action: StockAction): void {
    close();
    emit('select', action);
}
</script>

<template>
    <div class="flex items-center gap-2">
        <button type="button" class="action" :disabled="busy || !canUse" @click="emit('useOne')">Use 1</button>
        <button type="button" class="action" :aria-label="`More stock actions for ${name}${location ? ' at ' + location : ''}`" aria-haspopup="dialog" :disabled="busy" @click="open = true">
            <UiIcon name="more" :size="16" />
        </button>
        <FormModal v-if="open" :label="name" @close="close">
            <div class="p-5">
                <h2 class="text-xl font-semibold tracking-tight">{{ name }}</h2>
                <p v-if="description" class="mt-1 text-sm text-ink-muted">{{ description }}</p>
                <div class="options mt-3 divide-y divide-line">
                    <button type="button" :disabled="!canUse" @click="select('consumption')">Use quantity</button>
                    <button type="button" @click="select('restock')">Restock</button>
                    <button type="button" :disabled="!canMoveOut" @click="select('transfer-out')">Move out</button>
                    <button type="button" :disabled="!canMoveIn" @click="select('transfer-in')">Move in</button>
                    <button type="button" @click="select('correction')">Set count</button>
                    <slot :close="close" />
                </div>
                <div class="mt-4 text-right"><button type="button" class="action" @click="close">Close</button></div>
            </div>
        </FormModal>
    </div>
</template>

<style scoped>
@reference "../styles.css";
.action { @apply inline-flex min-h-9 items-center justify-center rounded-md border border-line bg-white px-3 text-sm font-medium hover:bg-surface-soft; }
.options :deep(button), .options :deep(a) { @apply block w-full rounded px-2 py-3 text-left text-sm font-medium hover:bg-surface-soft; }
button:disabled, .options :deep(button:disabled) { @apply cursor-not-allowed text-ink-muted opacity-50 hover:bg-transparent; }
</style>
