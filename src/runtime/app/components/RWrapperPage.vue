<template>
  <div class="r-wrapper-page" :class="props.class">
    <slot></slot>
  </div>
</template>

<script setup>
const props = defineProps(["class"]);
</script>

<style lang="scss" scoped>
.r-wrapper-page {
  display: flex;
  flex-direction: column;
  padding: 0px 20px 20px 20px;
  border-radius: 12px;
  grid-gap: var(--sp-3, 16px);
  height: calc(100dvh - 70px);

  /* A table with options.fill (or any child marked .r-page-fill) sizes itself from */
  /* this box, so fill the layout's scroll area exactly instead of guessing heights. */
  &:has(.rt-fill, .r-page-fill) {
    height: 100% !important;
    box-sizing: border-box;
  }

  /* RContent card (.r-content, or .rty-content before the rename) or an RTableTank inside: */
  /* an even 10px frame on the left, right and bottom. */
  &:has(.r-content, .rty-content, .rt-wrapper, .r-page-fill) {
    padding-left: 10px;
    padding-right: 10px;
    padding-bottom: 10px;
  }
}

@media (max-width: 768px) {
  .r-wrapper-page {
    padding: 0px 14px 20px 14px;
    grid-gap: 12px !important;
    height: calc(100dvh - 114px) !important;

    &:has(.r-content, .rty-content, .rt-wrapper, .r-page-fill) {
      padding-left: 10px;
      padding-right: 10px;
      padding-bottom: 10px;
    }
  }
}
</style>