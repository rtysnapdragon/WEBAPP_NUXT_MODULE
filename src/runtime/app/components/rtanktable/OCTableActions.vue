<template>
  <div class="oc-table-actions">
    <RBtn
      v-for="(item, i) in inline"
      :key="item.key ?? item.label ?? i"
      :type="item.type"
      :icon="item.icon"
      :label="item.label"
      :color="item.color"
      :disabled="item.disabled"
      :loading="item.loading"
      :class="item.class"
      @click="run(item)"
    />

    <UPopover
      v-if="overflow.length"
      v-model:open="open"
      :content="{ align: 'end', sideOffset: 8 }"
      :ui="{ content: 'oc-popover' }"
    >
      <button type="button" class="oc-table-actions__more" :class="{ 'is-active': open }" :aria-label="$t('more')">
        <i class="ri-more-2-fill" />
      </button>

      <template #content>
        <div class="oc-table-actions__menu" role="menu">
          <button
            v-for="(item, i) in overflow"
            :key="item.key ?? item.label ?? i"
            type="button"
            role="menuitem"
            class="oc-table-actions__item"
            :disabled="item.disabled || item.loading"
            @click="run(item)"
          >
            <i :class="item.loading ? 'ri-loader-4-line animate-spin' : item.icon" />
            <span>{{ item.label }}</span>
          </button>
        </div>
      </template>
    </UPopover>
  </div>
</template>

<script setup>
// Toolbar buttons for the RTableTank header (#headerRight).
// Up to `max` buttons show inline; with more, the first `max - 1` stay inline and the
// rest move into a "more" (⋮) popup, so the toolbar never shows more than `max` controls.
//   items: [{ label, icon, type, color, disabled, loading, class, click }]
const props = defineProps({
  items: { type: Array, default: () => [] },
  max: { type: Number, default: 3 },
});
const emit = defineEmits(["click"]);
const open = ref(false);

const visible = computed(() => props.items.filter((i) => i && !i.hide));
const cut = computed(() => (visible.value.length > props.max ? props.max - 1 : visible.value.length));
const inline = computed(() => visible.value.slice(0, cut.value));
const overflow = computed(() => visible.value.slice(cut.value));

function run(item) {
  if (item.disabled || item.loading) return;
  open.value = false;
  item.click?.(item);
  emit("click", item.type, item);
}
</script>

<style lang="scss">
.oc-table-actions {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: var(--sp-2, 8px);

  /* Same size and surface as the reload / filter buttons */
  &__more {
    width: 36px;
    height: 36px;
    border-radius: 10px;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 16px;
    background: var(--rt-bg, var(--c-surface));
    color: var(--color-w-b-1);
    cursor: pointer;

    &.is-active {
      color: var(--c-accent, var(--color-primary));
    }
  }

  &__menu {
    min-width: 200px;
    padding: var(--sp-1, 4px);
    display: flex;
    flex-direction: column;
  }

  &__item {
    display: flex;
    align-items: center;
    gap: var(--sp-2, 8px);
    height: 36px;
    padding: 0 var(--sp-3, 12px);
    border-radius: 8px;
    font-size: 14px;
    text-align: left;
    color: var(--c-text);
    cursor: pointer;

    i {
      font-size: 16px;
      opacity: 0.8;
    }

    &:hover:not(:disabled) {
      background: color-mix(in srgb, var(--c-surface) 92%, currentColor);
    }

    &:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }
  }
}

.rty-content .oc-table-actions__more {
  background: var(--bg-wrapper);
}
</style>
