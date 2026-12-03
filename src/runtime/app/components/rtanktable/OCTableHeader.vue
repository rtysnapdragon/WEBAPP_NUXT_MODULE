<template>
  <div class="oc-table-header" v-if="hasContent">
    <div class="oc-table-header__left">
      <slot name="headerLeft" />
      <RBtnReload v-if="options?.reload ?? true" @onClick="emit('reload')" />
      <button
        v-if="options?.selectToggle && canSelect"
        type="button"
        class="oc-table-header__icon-btn"
        :class="{ 'is-active': selectOn }"
        :title="selectOn ? $t('cancel') : $t('select')"
        :aria-label="$t('select')"
        :aria-pressed="selectOn"
        @click="selectOn = !selectOn"
      >
        <i :class="selectOn ? 'ri-checkbox-multiple-fill' : 'ri-checkbox-multiple-line'" />
      </button>
      <RInputSearch
        v-if="options?.searching ?? true"
        v-model.trim="searching"
        class="oc-table-header__search"
        :class="options?.classSearch"
        :autofocus="false"
        @on-cancel="emit('clearSearch')"
        @keydown.enter.prevent="emit('searchTable', searching)"
      />
      <slot name="headerCenter" />
    </div>
    <div class="oc-table-header__right" v-if="$slots.headerRight">
      <slot name="headerRight" />
    </div>
    <!-- Active filter chips: own full-width row under the toolbar (hidden while empty) -->
    <div class="oc-table-header__chips" v-if="$slots.headerApplyFilter">
      <slot name="headerApplyFilter" />
    </div>
  </div>
</template>

<script setup>
// Toolbar rendered by RTableTank above the table: reload + search, plus the
// headerLeft / headerCenter / headerApplyFilter / headerRight slots.
// Live search is debounced by RTableTank's watch on `searching`; Enter searches immediately.
const props = defineProps(["options", "canSelect"]);
const emit = defineEmits(["searchTable", "clearSearch", "reload"]);
const selected = defineModel("selected");
const searching = defineModel("searching");
const selectOn = defineModel("selectOn", { default: false }); // options.selectToggle
const slots = useSlots();

const options = computed(() => props.options);
const hasContent = computed(() =>
  (options.value?.reload ?? true) || (options.value?.searching ?? true) ||
  ["headerLeft", "headerCenter", "headerApplyFilter", "headerRight"].some((s) => slots[s]),
);
</script>

<style lang="scss">
/* One spacing scale: 8px between controls, 12px between rows and before the table */
/* (12px matches RContent's own gap, so the card reads evenly top to bottom). */
.oc-table-header {
  --oc-gap: var(--sp-2, 8px);
  --oc-row-gap: var(--sp-3, 12px);

  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: var(--oc-row-gap) var(--oc-gap);
  /* no bottom padding: the table container's own 12px margin-top is the header→table gap */

  &__left,
  &__right {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: var(--oc-gap);
  }

  &__right {
    margin-left: auto;
  }

  &__chips {
    flex-basis: 100%;

    /* OCTableFilterChips renders nothing when no filter is active */
    &:empty {
      display: none;
    }
  }

  /* Reload + search sit on the page background: give them the table card's surface */
  /* (--rt-bg, set on .rt-wrapper), same as the OCTableFooter controls. */
  /* !important + extra class to beat RInputSearch's own `.input-search` !important rule. */
  .oc-table-header__left .rty-btn-reload {
    background: var(--rt-bg, var(--c-surface));
  }

  /* Icon-only toggle (select mode): same size and surface as the reload button */
  .oc-table-header__icon-btn {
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
  }

  .oc-table-header__search .input-search {
    background: var(--rt-bg, var(--c-surface)) !important;
  }

  /* Toolbar buttons in #headerRight: secondary actions on the card surface too; */
  /* "add" stays the solid primary action. */
  .oc-table-header__right .r-btn-action.solid:not(.add) {
    background: var(--rt-bg, var(--c-surface));
    color: var(--c-text);

    &:hover {
      background: color-mix(in srgb, var(--rt-bg, var(--c-surface)) 92%, currentColor);
    }
  }

  @media (max-width: 768px) {
    flex-direction: column;
    align-items: stretch;

    &__left {
      flex-wrap: nowrap;
    }

    &__search {
      flex: 1;
      width: auto !important;
      min-width: 0;
    }

    &__right {
      margin-left: 0;
      justify-content: flex-end;
    }
  }
}

/* Inside an RContent card the card colour would hide these controls: use the wrapper colour there. */
.rty-content .oc-table-header {
  .oc-table-header__left .rty-btn-reload,
  .oc-table-header__icon-btn {
    background: var(--bg-wrapper);
  }

  .oc-table-header__search .input-search {
    background: var(--bg-wrapper) !important;
  }
}

/* Popups opened from the table header (OCTableFilter, OCTableActions ⋮ menu): */
/* same surface as the table card, with a soft shadow. Doubled class beats Nuxt UI's */
/* own bg / ring / shadow utilities on the popover content. */
.oc-popover.oc-popover {
  background: var(--c-surface);
  border: none;
  border-radius: 12px;
  box-shadow:
    0 12px 32px rgb(0 0 0 / 0.12),
    0 2px 6px rgb(0 0 0 / 0.06);
  --tw-ring-shadow: 0 0 #0000; /* drop Nuxt UI's ring too: the shadow alone frames the popup */
}

.dark .oc-popover.oc-popover {
  box-shadow:
    0 12px 32px rgb(0 0 0 / 0.5),
    0 2px 6px rgb(0 0 0 / 0.3);
}
</style>
