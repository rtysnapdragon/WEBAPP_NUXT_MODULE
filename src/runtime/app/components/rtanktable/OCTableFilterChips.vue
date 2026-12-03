<template>
  <div v-if="chips.length" class="oc-filter-chips">
    <span v-for="c in chips" :key="c.key" class="oc-filter-chip">
      <span class="oc-filter-chip__label">{{ c.label }}:</span>
      <strong>{{ c.text }}</strong>
      <button type="button" class="oc-filter-chip__remove" :aria-label="$t('clear')" @click="remove(c.key)">
        <i class="ri-close-line" />
      </button>
    </span>
    <button v-if="chips.length > 1" type="button" class="oc-filter-chips__clear" @click="clearAll">
      {{ $t("clear_all") }}
    </button>
  </div>
</template>

<script setup>
// Active filters from <OCTableFilter> shown as removable chips (#headerApplyFilter slot).
// Same `fields` and v-model as OCTableFilter.
const props = defineProps({ fields: { type: Array, default: () => [] } });
const model = defineModel({ type: Object, default: () => ({}) });

const chips = computed(() =>
  props.fields
    .filter((f) => model.value?.[f.key] != null)
    .map((f) => {
      const v = model.value[f.key];
      return { key: f.key, label: f.label, text: f.items?.find((i) => i.value === v)?.label ?? v };
    }),
);

function remove(key) {
  model.value = { ...model.value, [key]: null };
}

function clearAll() {
  const next = { ...model.value };
  for (const f of props.fields) next[f.key] = null;
  model.value = next;
}
</script>

<style lang="scss">
.oc-filter-chips {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: var(--sp-2, 8px);

  &__clear {
    font-size: 12px;
    color: var(--c-accent, var(--color-primary));
    cursor: pointer;
  }
}

.oc-filter-chip {
  display: inline-flex;
  align-items: center;
  gap: var(--sp-1, 4px);
  height: 28px;
  padding: 0 6px 0 10px;
  border-radius: 999px;
  font-size: 12px;
  background: var(--rt-bg, var(--c-surface));
  color: var(--color-w-b-1);

  &__label {
    opacity: 0.7;
  }

  &__remove {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 18px;
    height: 18px;
    border-radius: 999px;
    cursor: pointer;

    &:hover {
      background: color-mix(in srgb, var(--rt-bg, var(--c-surface)) 85%, currentColor);
    }
  }
}

.rty-content .oc-filter-chip {
  background: var(--bg-wrapper);
}
</style>
