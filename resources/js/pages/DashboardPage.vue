<script setup lang="ts">
import StockActions, { type StockAction } from '../components/StockActions.vue';
import FormModal from '../components/FormModal.vue';
import ListPagination from '../components/ListPagination.vue';
import NotesPanel from '../components/NotesPanel.vue';
import UiIcon from '../components/UiIcon.vue';
import { computed, onUnmounted, ref, watch } from 'vue';
import { useQuery } from '@tanstack/vue-query';
import { RouterLink } from 'vue-router';
import { getItems, type InventoryItem } from '../api/items';
import { buildLocationPath, compareLocationPaths, getActiveAlerts, type InventoryLevel, type InventoryAlert } from '../api/stock';
import { parseApiErrors } from '../lib/api-errors';
import { useActiveAlertsQuery, useBuySoonMutation, useLocationsQuery, useRecordMovementMutation, useResolveAlertMutation, useTriggeredLevelsQuery } from '../queries/stock';

const pageSize = 10;
const search = ref('');
const debouncedSearch = ref('');
const resultsPage = ref(1);
const selectedItem = ref<InventoryItem | null>(null);
const action = ref<StockAction | 'use-one' | null>(null);
const destinationId = ref('');
const moving = computed(() => action.value === 'transfer-out' || action.value === 'transfer-in');
const using = computed(() => action.value === 'consumption' || action.value === 'use-one');
const selectedLocationId = ref('');
const quantity = ref('1');
const confirmation = ref(false);
const actionError = ref('');
const success = ref('');
let searchTimeout: ReturnType<typeof setTimeout> | undefined;

const itemParams = computed(() => ({ search: debouncedSearch.value, page: resultsPage.value, perPage: pageSize }));
const emptyParams = computed(() => ({ page: 1, perPage: 10 }));
const lowParams = computed(() => ({ page: 1, perPage: 10 }));
const buySoonParams = computed(() => ({ page: 1, perPage: 10 }));
const itemQuery = useQuery({
    queryKey: computed(() => ['items', 'dashboard-search', itemParams.value]),
    queryFn: () => getItems(itemParams.value, 'inventory_levels.location'),
    enabled: computed(() => debouncedSearch.value.length > 0),
});
const inventoryCountQuery = useQuery({
    queryKey: ['items', 'dashboard-count'],
    queryFn: () => getItems({ search: '', page: 1, perPage: 10 }, ''),
});
const emptyQuery = useTriggeredLevelsQuery(emptyParams, 'empty');
const lowQuery = useTriggeredLevelsQuery(lowParams, 'low');
const activeAlertQuery = useActiveAlertsQuery(buySoonParams);
const locationsQuery = useLocationsQuery();
const movementMutation = useRecordMovementMutation();
const buySoonMutation = useBuySoonMutation();
const resolveMutation = useResolveAlertMutation();
const itemIds = computed(() => (itemQuery.data.value?.data ?? []).map((item) => item.id));
const itemAlertQuery = useQuery({
    queryKey: computed(() => ['inventory-alerts', 'active-by-visible-item', itemIds.value]),
    enabled: computed(() => itemIds.value.length > 0),
    queryFn: async () => {
        const results = await Promise.all(itemIds.value.map((id) => getItemsActiveAlert(id)));
        return new Map(results.filter((alert): alert is InventoryAlert => alert !== null).map((alert) => [alert.item.id, alert]));
    },
});

async function getItemsActiveAlert(itemId: string): Promise<InventoryAlert | null> {
    const response = await getActiveAlerts({ page: 1, perPage: pageSize }, itemId);
    return response.data[0] ?? null;
}

const levels = computed(() => (selectedItem.value?.inventory_levels ?? []) as InventoryLevel[]);
const positiveLevels = computed(() => levels.value.filter((level) => level.quantity > 0)
    .sort((first, second) => compareLocationPaths(first.location, second.location, locationsQuery.data.value ?? [])));
const locationOptions = computed(() => (locationsQuery.data.value ?? []).map((location) => ({
    location,
    path: buildLocationPath(location, locationsQuery.data.value ?? []),
})));
const actionLocationOptions = computed(() => using.value || moving.value
    ? positiveLevels.value.map((level) => ({
        location: level.location,
        path: buildLocationPath(level.location, locationsQuery.data.value ?? []),
        quantity: level.quantity,
    }))
    : locationOptions.value.map((option) => ({ ...option, quantity: null as number | null })));
const pending = computed(() => movementMutation.isPending.value || buySoonMutation.isPending.value || resolveMutation.isPending.value);
const emptyLevels = computed(() => emptyQuery.data.value?.data ?? []);
const lowLevels = computed(() => lowQuery.data.value?.data ?? []);
const activeAlerts = computed(() => activeAlertQuery.data.value?.data ?? []);
const firstLocation = computed(() => locationsQuery.data.value?.[0]);
const openReminderNoteIds = ref(new Set<string>());

watch(search, (value) => {
    if (searchTimeout) clearTimeout(searchTimeout);
    searchTimeout = setTimeout(() => {
        resultsPage.value = 1;
        debouncedSearch.value = value.trim();
    }, 300);
});

onUnmounted(() => { if (searchTimeout) clearTimeout(searchTimeout); });

function unitFor(count: number): string {
    const unit = selectedItem.value?.counting_unit ?? 'item';
    return count === 1 ? unit : selectedItem.value?.counting_unit_plural ?? unit;
}

function totalFor(item: InventoryItem): number {
    return item.total_quantity ?? item.inventory_levels?.reduce((total, level) => total + level.quantity, 0) ?? 0;
}

function canTransfer(item: InventoryItem): boolean {
    return Boolean(item.inventory_levels?.some(level => level.quantity > 0 && locationOptions.value.some(option => option.location.id !== level.location.id)));
}

function openAction(item: InventoryItem, nextAction: StockAction | 'use-one'): void {
    if (pending.value) return;
    selectedItem.value = item;
    action.value = nextAction;
    selectedLocationId.value = '';
    destinationId.value = '';
    quantity.value = nextAction === 'correction' ? '' : '1';
    confirmation.value = false;
    actionError.value = '';
    success.value = '';
}

function cancelAction(): void {
    selectedItem.value = null;
    action.value = null;
    confirmation.value = false;
    actionError.value = '';
}

const sourceQuantity = computed(() => positiveLevels.value.find(level => level.location.id === selectedLocationId.value)?.quantity);
const selectedPath = computed(() => locationOptions.value.find(option => option.location.id === selectedLocationId.value)?.path ?? 'the selected location');
const movementSummary = computed(() => {
    const location = selectedPath.value;
    const amount = `${quantity.value} ${unitFor(Number(quantity.value))}`;
    if (moving.value) {
        const destination = locationOptions.value.find(option => option.location.id === destinationId.value)?.path;
        return destination ? `Move ${amount} from ${location} to ${destination}.` : '';
    }
    if (using.value) return `Use ${amount} from ${location}.`;
    if (action.value === 'correction') return `Set count at ${location} to ${amount}.`;
    return `Restock ${amount} at ${location}.`;
});

async function submitMovement(): Promise<void> {
    if (pending.value) return;
    actionError.value = '';
    const item = selectedItem.value;
    if (!item || !action.value || !selectedLocationId.value || !confirmation.value) return;
    const amount = Number(quantity.value);
    if ((using.value || moving.value) && amount > (sourceQuantity.value ?? 0)) return;
    if (moving.value && (!destinationId.value || destinationId.value === selectedLocationId.value)) return;
    const location = { item_id: item.id, location_id: selectedLocationId.value };
    try {
        if (moving.value) {
            await movementMutation.mutateAsync({ movement_type: 'transfer', item_id: item.id, source_location_id: selectedLocationId.value, destination_location_id: destinationId.value, quantity: amount });
        } else if (action.value === 'correction') {
            await movementMutation.mutateAsync({ ...location, movement_type: 'correction', observed_quantity: amount });
        } else {
            await movementMutation.mutateAsync({ ...location, movement_type: using.value ? 'consumption' : 'restock', quantity: amount });
        }
        if (using.value) {
            success.value = `Used ${amount} ${unitFor(amount)} from ${selectedPath.value}.`;
        } else if (action.value === 'restock') {
            success.value = `Restocked ${amount} ${unitFor(amount)} at ${selectedPath.value}.`;
        } else {
            success.value = 'Stock updated.';
        }
        cancelAction();
    } catch (error) {
        const parsedErrors = parseApiErrors(error);
        actionError.value = parsedErrors.form || Object.values(parsedErrors.fields).join(' ') || 'The stock change could not be saved.';
    }
}

async function toggleBuySoon(item: NonNullable<typeof selectedItem.value>): Promise<void> {
    if (pending.value) return;
    actionError.value = '';
    try {
        const existing = itemAlertQuery.data.value?.get(item.id);
        if (existing) await resolveMutation.mutateAsync(existing.id);
        else await buySoonMutation.mutateAsync(item.id);
    } catch (error) {
        actionError.value = parseApiErrors(error).form || 'The Buy soon status could not be updated.';
    }
}

function retryQueries(): void {
    if (debouncedSearch.value.length > 0) void itemQuery.refetch();
    void inventoryCountQuery.refetch();
    void emptyQuery.refetch();
    void lowQuery.refetch();
    void activeAlertQuery.refetch();
}

function attentionRoute(status: 'empty' | 'low' | 'buy_soon'): { name: 'inventory'; query: { attentionStatus: string } } {
    return { name: 'inventory', query: { attentionStatus: status } };
}

function toggleAlertNotes(id: string, event: Event): void {
    const updated = new Set(openReminderNoteIds.value);
    if ((event.currentTarget as HTMLDetailsElement).open) updated.add(id);
    else updated.delete(id);
    openReminderNoteIds.value = updated;
}

</script>

<template>
    <section aria-labelledby="page-title">
        <div class="dashboard-pagehead flex flex-wrap items-end justify-between gap-4">
            <div>
                <h1 id="page-title" class="page-title">Dashboard</h1>
                <p class="mt-1 text-sm text-ink-muted">Inventory and household stock alerts</p>
            </div>
            <RouterLink
                :to="{ name: 'inventory', query: { create: '1' } }"
                class="inline-flex min-h-11 items-center gap-2 rounded-md bg-sage px-4 text-sm font-semibold text-white hover:bg-sage-dark focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-sage"
            >
                <UiIcon name="plus" :size="17" /> Add item
            </RouterLink>
        </div>

        <p v-if="success" class="mt-5 rounded-md border border-sage/20 bg-sage-soft px-4 py-3 text-sm font-medium text-sage-dark" role="status">{{ success }}</p>
        <p v-if="actionError" class="mt-5 rounded-md border border-rose-200 bg-rose-50 px-4 py-3 text-sm text-rose-800" role="alert">{{ actionError }}</p>

        <div class="dashboard-stats" aria-label="Household inventory summary">
            <RouterLink :to="{ name: 'inventory' }" class="dashboard-stat"><strong>{{ inventoryCountQuery.data.value?.meta.total ?? '—' }}</strong><span>Items in inventory</span></RouterLink>
            <RouterLink :to="attentionRoute('empty')" class="dashboard-stat"><strong>{{ emptyQuery.data.value?.meta.total ?? '—' }}</strong><span>Out-of-stock alerts</span></RouterLink>
            <RouterLink :to="attentionRoute('buy_soon')" class="dashboard-stat"><strong>{{ activeAlertQuery.data.value?.meta.total ?? '—' }}</strong><span>Buy-soon reminders</span></RouterLink>
        </div>

        <div class="dashboard-overview">
            <section class="dashboard-card" aria-labelledby="needs-attention-title">
                <header class="dashboard-card-header">
                    <div><h2 id="needs-attention-title">Needs attention</h2><p>Stock alerts across your household</p></div>
                    <RouterLink :to="attentionRoute('empty')" class="dashboard-card-action">View inventory</RouterLink>
                </header>
                <div class="attention-groups">
                    <section class="attention-group" aria-labelledby="empty-heading">
                        <header><h3 id="empty-heading">Out of stock</h3><RouterLink :to="attentionRoute('empty')">See all {{ emptyQuery.data.value?.meta.total ?? '' }}</RouterLink></header>
                        <p v-if="emptyQuery.isError.value" class="attention-state text-rose-700" role="alert">Out-of-stock alerts could not be loaded. <button class="underline" @click="emptyQuery.refetch()">Try again</button></p>
                        <p v-else-if="emptyQuery.isPending.value" class="attention-state" role="status">Loading…</p>
                        <p v-else-if="!emptyLevels.length" class="attention-state">Nothing is out of stock.</p>
                        <ul v-else class="attention-list">
                            <li v-for="level in emptyLevels.slice(0, 2)" :key="level.id">
                                <RouterLink :to="{ name: 'inventory-item', params: { item: level.item.id } }"><strong>{{ level.item.name }}</strong><span>{{ buildLocationPath(level.location, locationsQuery.data.value ?? []) }} · 0 {{ level.item.counting_unit }}</span></RouterLink>
                                <span class="attention-badge attention-badge-empty">Out of stock</span>
                            </li>
                        </ul>
                    </section>
                    <section class="attention-group" aria-labelledby="low-heading">
                        <header><h3 id="low-heading">Low stock</h3><RouterLink :to="attentionRoute('low')">See all {{ lowQuery.data.value?.meta.total ?? '' }}</RouterLink></header>
                        <p v-if="lowQuery.isError.value" class="attention-state text-rose-700" role="alert">Low-stock alerts could not be loaded. <button class="underline" @click="lowQuery.refetch()">Try again</button></p>
                        <p v-else-if="lowQuery.isPending.value" class="attention-state" role="status">Loading…</p>
                        <p v-else-if="!lowLevels.length" class="attention-state">No low stock alerts.</p>
                        <ul v-else class="attention-list">
                            <li v-for="level in lowLevels.slice(0, 2)" :key="level.id">
                                <RouterLink :to="{ name: 'inventory-item', params: { item: level.item.id } }"><strong>{{ level.item.name }}</strong><span>{{ buildLocationPath(level.location, locationsQuery.data.value ?? []) }} · {{ level.quantity }} {{ level.item.counting_unit }}</span></RouterLink>
                                <span class="attention-badge">Low stock</span>
                            </li>
                        </ul>
                    </section>
                    <section class="attention-group" aria-labelledby="buysoon-heading">
                        <header><h3 id="buysoon-heading">Buy soon</h3><RouterLink :to="attentionRoute('buy_soon')">See all {{ activeAlertQuery.data.value?.meta.total ?? '' }}</RouterLink></header>
                        <p v-if="activeAlertQuery.isError.value" class="attention-state text-rose-700" role="alert">Buy-soon reminders could not be loaded. <button class="underline" @click="activeAlertQuery.refetch()">Try again</button></p>
                        <p v-else-if="activeAlertQuery.isPending.value" class="attention-state" role="status">Loading…</p>
                        <p v-else-if="!activeAlerts.length" class="attention-state">Nothing marked to buy soon.</p>
                        <ul v-else class="attention-list buysoon-list">
                            <li v-for="alert in activeAlerts.slice(0, 2)" :key="alert.id">
                                <div class="attention-reminder-row">
                                    <RouterLink :to="{ name: 'inventory-item', params: { item: alert.item.id } }"><strong>{{ alert.item.name }}</strong><span>Marked for your next shop</span></RouterLink>
                                    <span class="attention-badge">Buy soon</span>
                                </div>
                                <details class="reminder-notes" @toggle="toggleAlertNotes(alert.id, $event)">
                                    <summary>Reminder notes</summary>
                                    <NotesPanel v-if="openReminderNoteIds.has(alert.id)" type="inventory-alerts" :context-id="alert.id" />
                                </details>
                            </li>
                        </ul>
                    </section>
                </div>
            </section>

            <section class="dashboard-card" aria-labelledby="quick-access-title">
                <header class="dashboard-card-header"><div><h2 id="quick-access-title">Quick access</h2><p>Go straight to a household area</p></div></header>
                <nav class="quick-access-list" aria-label="Quick access">
                    <RouterLink :to="{ name: 'inventory' }"><span class="quick-access-icon"><UiIcon name="box" :size="18" /></span><span><strong>Browse inventory</strong><small>Find and manage all items</small></span><UiIcon name="chevron" :size="16" /></RouterLink>
                    <RouterLink :to="{ name: 'catalog-locations' }"><span class="quick-access-icon"><UiIcon name="pin" :size="18" /></span><span><strong>Browse locations</strong><small>See your household storage</small></span><UiIcon name="chevron" :size="16" /></RouterLink>
                    <template v-if="firstLocation">
                        <RouterLink :to="{ name: 'location-intake', params: { location: firstLocation.id } }"><span class="quick-access-icon"><UiIcon name="plus" :size="18" /></span><span><strong>Add items at {{ firstLocation.name }}</strong><small>Start a shelf entry</small></span><UiIcon name="chevron" :size="16" /></RouterLink>
                        <RouterLink :to="{ name: 'location-count', params: { location: firstLocation.id } }"><span class="quick-access-icon"><UiIcon name="check" :size="18" /></span><span><strong>Count stock at {{ firstLocation.name }}</strong><small>Record a shelf count</small></span><UiIcon name="chevron" :size="16" /></RouterLink>
                    </template>
                    <RouterLink :to="{ name: 'activity' }"><span class="quick-access-icon"><UiIcon name="clock" :size="18" /></span><span><strong>Recent activity</strong><small>Review recent stock changes</small></span><UiIcon name="chevron" :size="16" /></RouterLink>
                </nav>
            </section>
        </div>

        <details class="dashboard-workflows">
            <summary>Search inventory and make stock changes</summary>
            <section class="mt-4 rounded-panel border border-line bg-white shadow-card" aria-labelledby="finder-title">
            <div class="border-b border-line p-5 sm:p-6">
                <h2 id="finder-title" class="sr-only">Find an item</h2>
                <label for="dashboard-search" class="sr-only">Find an item</label>
                <input
                    id="dashboard-search"
                    v-model="search"
                    type="search"
                    autocomplete="off"
                    placeholder="Search your supplies…"
                    class="min-h-12 w-full rounded-md border border-line bg-white px-4 text-base text-ink outline-none placeholder:text-ink-muted/70 focus:border-sage focus:ring-2 focus:ring-sage/20"
                >
            </div>
            <div v-if="itemQuery.isError.value" class="p-5 text-sm text-rose-700" role="alert">
                Search results could not be loaded.
                <button type="button" class="underline" @click="itemQuery.refetch()">Try again</button>
            </div>
            <div v-if="locationsQuery.isError.value" class="px-5 pb-4 text-sm text-rose-700" role="alert">
                Location paths could not be loaded.
                <button type="button" class="underline" @click="locationsQuery.refetch()">Try again</button>
            </div>
            <div v-else-if="debouncedSearch.length === 0" class="p-5 text-sm text-ink-muted">Type to search. Your complete inventory stays in Inventory.</div>
            <div v-else-if="itemQuery.isPending.value" class="p-5 text-sm text-ink-muted" role="status">Searching…</div>
            <div v-else-if="!itemQuery.data.value?.data.length" class="p-5 text-sm text-ink-muted">No items match “{{ debouncedSearch }}”.</div>
            <ul v-else class="divide-y divide-line" :aria-busy="itemQuery.isFetching.value">
                <li v-for="item in itemQuery.data.value.data" :key="item.id" class="grid gap-3 p-5 sm:grid-cols-[minmax(0,1fr)_auto] sm:items-center">
                    <div class="min-w-0">
                        <RouterLink
                            :to="{ name: 'inventory-item', params: { item: item.id } }"
                            class="font-semibold text-ink hover:text-sage-dark hover:underline"
                        >
                            {{ item.name }}
                        </RouterLink>
                        <p class="mt-1 text-sm text-ink-muted">
                            <span v-if="itemAlertQuery.data.value?.has(item.id)" class="mr-2 text-sage-dark">Buy soon · active</span>
                            {{ totalFor(item) }} {{ totalFor(item) === 1 ? item.counting_unit : item.counting_unit_plural ?? item.counting_unit }}
                        </p>
                        <p class="mt-1 text-xs leading-5 text-ink-muted">
                            {{ item.inventory_levels?.filter((level) => level.quantity > 0).map((level) => `${buildLocationPath(level.location, locationsQuery.data.value ?? [])} ${level.quantity}`).join(' · ') || 'No stock recorded' }}
                        </p>
                    </div>
                    <StockActions
                        :name="item.name" :busy="pending" :can-use="totalFor(item) > 0"
                        :can-move-out="canTransfer(item)" :can-move-in="canTransfer(item)"
                        @use-one="openAction(item, 'use-one')" @select="openAction(item, $event)"
                        v-slot="{ close }"
                    >
                        <button type="button" :disabled="itemAlertQuery.isPending.value || itemAlertQuery.isError.value" @click="close(); toggleBuySoon(item)">
                            {{ itemAlertQuery.data.value?.has(item.id) ? 'Resolve' : 'Buy soon' }}
                        </button>
                        <RouterLink :to="{ name: 'inventory-item', params: { item: item.id } }">Open item</RouterLink>
                    </StockActions>
                    <p v-if="itemAlertQuery.isError.value" class="text-sm text-rose-700 sm:col-span-2" role="alert">
                        Buy soon status could not be checked.
                        <button type="button" class="underline" @click="itemAlertQuery.refetch()">Retry status</button>
                    </p>
                </li>
            </ul>
            <ListPagination v-if="itemQuery.data.value" :meta="itemQuery.data.value.meta" :page="resultsPage" :busy="itemQuery.isFetching.value" singular="item" plural="items" @change="resultsPage = $event" />
            </section>
        </details>

        <FormModal v-if="selectedItem && action" label="Change stock" :busy="pending" @close="cancelAction">
            <section class="rounded-panel border border-line bg-white p-5 shadow-card sm:p-6" aria-labelledby="quick-action-title">
                <div class="flex items-start justify-between gap-3">
                    <div>
                        <p class="eyebrow">{{ selectedItem.name }}</p>
                        <h2 id="quick-action-title" class="mt-1 text-lg font-semibold text-ink">
                            {{ using ? 'Use stock' : moving ? 'Transfer stock' : action === 'correction' ? 'Set count' : 'Restock' }}
                        </h2>
                    </div>
                    <button type="button" :disabled="pending" class="text-sm text-ink-muted underline" @click="cancelAction">
                        Cancel
                    </button>
                </div>
                <p v-if="actionError" class="mt-4 text-sm text-rose-700" role="alert">{{ actionError }}</p>
                <form class="mt-4 grid gap-4 sm:grid-cols-2" @submit.prevent="submitMovement">
                    <div class="grid gap-2">
                        <label for="dashboard-location" class="text-sm font-medium text-ink">{{ moving ? 'Move from' : 'Location' }}</label>
                        <select id="dashboard-location" v-model="selectedLocationId" required class="min-h-11 rounded-md border border-line bg-white px-3 text-ink">
                            <option value="" disabled>Choose a location</option>
                            <option v-for="option in actionLocationOptions" :key="option.location.id" :value="option.location.id" :disabled="moving && option.location.id === destinationId">
                                {{ option.path }}{{ option.quantity !== null ? ` (${option.quantity} available)` : '' }}
                            </option>
                        </select>
                    </div>
                    <div v-if="moving" class="grid gap-2" :class="{ 'order-first': action === 'transfer-in' }">
                        <label for="dashboard-destination" class="text-sm font-medium">Move to</label>
                        <select id="dashboard-destination" v-model="destinationId" required class="min-h-11 rounded-md border border-line bg-white px-3 text-ink">
                            <option value="" disabled>Choose a destination</option>
                            <option v-for="option in locationOptions" :key="option.location.id" :value="option.location.id" :disabled="option.location.id === selectedLocationId || !positiveLevels.some(level => level.location.id !== option.location.id)">{{ option.path }}</option>
                        </select>
                    </div>
                    <div v-if="action !== 'use-one'" class="grid gap-2">
                        <label for="dashboard-quantity" class="text-sm font-medium text-ink">
                            {{ action === 'correction' ? 'New total on hand' : 'Quantity' }} ({{ selectedItem.counting_unit_plural ?? selectedItem.counting_unit }})
                        </label>
                        <input id="dashboard-quantity" v-model="quantity" type="number" :min="action === 'correction' ? 0 : 1" :max="using || moving ? sourceQuantity : 4294967295" step="1" required class="min-h-11 rounded-md border border-line px-3">
                    </div>
                    <div class="space-y-3 sm:col-span-2">
                        <p v-if="selectedLocationId" class="text-sm text-ink-muted" role="status">
                            {{ movementSummary }}
                        </p>
                        <label class="flex items-start gap-3 text-sm text-ink">
                            <input v-model="confirmation" type="checkbox" class="mt-1 size-4 accent-[var(--color-sage)]">
                            <span>Confirm this stock change at the selected location.</span>
                        </label>
                        <button type="submit" :disabled="pending || !selectedLocationId || (moving && !destinationId) || !confirmation" class="min-h-11 rounded-md bg-sage px-4 text-sm font-semibold text-white disabled:opacity-50">{{ pending ? 'Saving…' : 'Save stock change' }}</button>
                    </div>
                </form>
                <p v-if="locationsQuery.isError.value" class="mt-3 text-sm text-rose-700" role="alert">
                    Locations could not be loaded.
                    <button type="button" class="underline" @click="locationsQuery.refetch()">Try again</button>
                </p>
            </section>
        </FormModal>

        <button v-if="itemQuery.isError.value || inventoryCountQuery.isError.value || emptyQuery.isError.value || lowQuery.isError.value || activeAlertQuery.isError.value" type="button" class="mt-4 text-sm font-medium text-sage-dark underline" @click="retryQueries">Retry dashboard</button>
    </section>
</template>
