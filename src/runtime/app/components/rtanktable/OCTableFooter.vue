<template>
  <div class="oc-table-footer" v-if="options?.info || options?.paging">
    <div class="oc-table-footer__left">
      <slot name="footerLeft" />
      <div class="oc-table-footer__total" v-if="options?.info">
        <span>{{ $t("total_record") }}:</span>
        <strong>{{ total ?? 0 }}</strong>
      </div>
      <slot name="footerCenter" />
    </div>

    <div class="oc-table-footer__right" v-if="options?.paging">
      <div class="oc-table-footer__size" v-if="!options?.autoRows">
        <span class="oc-table-footer__size-label">{{ $t("show") }}</span>
        <USelect
          :model-value="selected"
          :items="options?.lengthMenu ?? [10, 25, 50, 100]"
          :disabled="loading"
          class="oc-table-footer__select"
          @update:model-value="onSize"
        />
      </div>
      <UPagination
        :page="page"
        :total="total ?? 0"
        :items-per-page="pageCount || 10"
        :sibling-count="1"
        :disabled="loading"
        show-edges
        color="neutral"
        variant="ghost"
        active-color="primary"
        active-variant="solid"
        :ui="{ root: 'oc-table-footer__pages', list: 'oc-table-footer__list' }"
        @update:page="onPage"
      />
    </div>
  </div>
</template>

<script setup>
// Footer rendered by RTableTank below the table: total count, page-size select and pagination.
// `page` / `selected` are RTableTank's page index (1-based) and page size; the events tell it to reload.
const props = defineProps(["pageCount", "total", "options", "loading"]);
const emit = defineEmits(["changePagination", "selectRecords"]);
const page = defineModel("page");
const selected = defineModel("selected");

function onPage(p) {
  if (p === page.value) return;
  page.value = p;
  emit("changePagination", p);
}

function onSize(v) {
  const n = Number(v);
  if (!n || n === selected.value) return;
  selected.value = n;
  emit("selectRecords", n);
}
</script>

<style lang="scss">
/* Same spacing scale as OCTableHeader: 8px between controls, 12px from the table. */
.oc-table-footer {
  --oc-gap: var(--sp-2, 8px);
  --oc-row-gap: var(--sp-3, 12px);

  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: var(--oc-row-gap) var(--oc-gap);
  padding-top: var(--oc-row-gap);
  font-size: 13px;

  &__left,
  &__right,
  &__size,
  &__total {
    display: flex;
    align-items: center;
    gap: var(--oc-gap);
  }

  &__total {
    gap: var(--sp-1, 4px);
    white-space: nowrap;
  }

  &__right {
    margin-left: auto;
    flex-wrap: wrap;
  }

  &__size-label {
    white-space: nowrap;
  }

  &__select {
    min-width: 72px;
    height: 36px;
    border-radius: 10px;
  }

  &__list {
    gap: var(--sp-1, 4px);
  }

  /* 36px squares, matching the reload button and search box in OCTableHeader */
  &__pages button,
  &__pages [data-slot="ellipsis"] {
    min-width: 36px;
    height: 36px;
    justify-content: center;
    border-radius: 10px;
  }

  /* The footer sits on the page background, so give its controls the table card's */
  /* surface (--rt-bg, set on .rt-wrapper) to read as the same family as the card. */
  &__pages button:not([aria-current="page"]),
  &__select {
    background: var(--rt-bg, var(--c-surface));
  }

  /* Active page: the app's brand accent (warm orange) instead of Nuxt UI "primary" (red) */
  &__pages button[aria-current="page"] {
    background: var(--c-accent, var(--color-primary));
    color: #fff;
    font-weight: 600;

    &:hover:not(:disabled) {
      background: color-mix(in srgb, var(--c-accent, var(--color-primary)) 88%, #000);
    }
  }

  &__pages button:not([aria-current="page"]):not(:disabled):hover {
    /* slight tint toward the text colour: darker in light mode, lighter in dark mode */
    background: color-mix(in srgb, var(--rt-bg, var(--c-surface)) 92%, currentColor);
  }

  @media (max-width: 768px) {
    flex-direction: column;
    align-items: stretch;

    &__left {
      justify-content: space-between;
    }

    &__right {
      margin-left: 0;
      justify-content: space-between;
    }

    &__pages {
      overflow-x: auto;
      scrollbar-width: none;

      &::-webkit-scrollbar {
        display: none;
      }
    }
  }
}

/* Inside an RContent card the card colour would hide these controls: use the wrapper colour there. */
.rty-content .oc-table-footer {
  .oc-table-footer__pages button:not([aria-current="page"]),
  .oc-table-footer__select {
    background: var(--bg-wrapper);
  }
}
</style>
