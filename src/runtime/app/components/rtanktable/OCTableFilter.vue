<template>
  <UPopover v-model:open="open" :content="{ align: 'start', sideOffset: 8 }" :ui="{ content: 'oc-popover' }">
    <button
      type="button"
      class="oc-filter-btn"
      :class="{ 'is-active': count > 0 }"
      :title="$t('filter')"
      :aria-label="$t('filter')"
    >
      <i class="ri-equalizer-2-line" />
      <span v-if="count" class="oc-filter-btn__badge">{{ count }}</span>
    </button>

    <template #content>
      <div class="oc-filter-panel">
        <div class="oc-filter-panel__head">
          <span>{{ $t("filter") }}</span>
          <button type="button" class="oc-filter-panel__close" :aria-label="$t('close')" @click="open = false">
            <i class="ri-close-line" />
          </button>
        </div>

        <div v-for="f in fields" :key="f.key" class="oc-filter-panel__field">
          <label>{{ f.label }}</label>
          <USelect v-model="draft[f.key]" :items="withAll(f.items)" class="w-full" />
        </div>

        <div class="oc-filter-panel__foot">
          <RBtn type="cancel" size="s" :no-icon="true" :label="$t('reset')" @click="reset" />
          <RBtn type="apply" size="s" :no-icon="true" :label="$t('apply')" @click="apply" />
        </div>
      </div>
    </template>
  </UPopover>
</template>

<script setup>
// Icon-only filter button for the RTableTank header (#headerLeft, next to reload).
// Opens a popup with one select per field; values only apply on "Apply".
// Pair with <OCTableFilterChips> (#headerApplyFilter) to show the active filters.
//   fields: [{ key, label, items: [{ label, value }] }]
//   v-model: { [key]: value | null }  (null = no filter)
const props = defineProps({ fields: { type: Array, default: () => [] } });
const model = defineModel({ type: Object, default: () => ({}) });
const { t } = useI18n();

const ALL = "__all__"; // select items can't hold null, so "All" uses a sentinel
const open = ref(false);
const draft = reactive({});

const count = computed(() => props.fields.filter((f) => model.value?.[f.key] != null).length);
const withAll = (items = []) => [{ label: t("all"), value: ALL }, ...items];

// Load the applied values into the form each time the popup opens
watch(open, (v) => {
  if (!v) return;
  for (const f of props.fields) draft[f.key] = model.value?.[f.key] ?? ALL;
});

function apply() {
  const next = { ...model.value };
  for (const f of props.fields) next[f.key] = draft[f.key] === ALL ? null : draft[f.key];
  model.value = next;
  open.value = false;
}

function reset() {
  for (const f of props.fields) draft[f.key] = ALL;
}
</script>

<style lang="scss">
/* Same size and surface as RBtnReload in OCTableHeader */
.oc-filter-btn {
  position: relative;
  width: 36px;
  height: 36px;
  border-radius: 10px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 15px;
  background: var(--rt-bg, var(--c-surface));
  color: var(--color-w-b-1);
  cursor: pointer;

  &.is-active {
    color: var(--c-accent, var(--color-primary));
  }

  &__badge {
    position: absolute;
    top: -4px;
    right: -4px;
    min-width: 16px;
    height: 16px;
    padding: 0 4px;
    border-radius: 999px;
    font-size: 10px;
    line-height: 16px;
    text-align: center;
    background: var(--c-accent, var(--color-primary));
    color: #fff;
  }
}

.rty-content .oc-filter-btn {
  background: var(--bg-wrapper);
}

.oc-filter-panel {
  width: 260px;
  padding: var(--sp-3, 12px);
  display: flex;
  flex-direction: column;
  gap: var(--sp-3, 12px);

  &__head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    font-size: 14px;
    font-family: var(--font-500);
  }

  &__close {
    display: flex;
    cursor: pointer;
    font-size: 18px;
  }

  &__field {
    display: flex;
    flex-direction: column;
    gap: var(--sp-1, 4px);

    label {
      font-size: 12px;
      color: var(--c-muted, inherit);
    }
  }

  &__foot {
    display: flex;
    justify-content: flex-end;
    gap: var(--sp-2, 8px);
  }
}
</style>
