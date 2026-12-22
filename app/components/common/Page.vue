<template>
  <div class="page">
    <div class="page-content">
      <slot name="header" />
      <slot />
    </div>

    <PageBackground />
  </div>
</template>

<script lang="ts" setup>
import { HEADER_HEIGHT_IN_PX } from '~/helpers/commonHelpers';
import PageBackground from '~/components/backgrounds/PageBackground.vue';

const headerHeight = `${HEADER_HEIGHT_IN_PX}px`;
</script>

<style lang="scss" scoped>
.page {
  background: $cl-neutral-950;
  padding: 32px;
  box-sizing: border-box;
  min-height: calc(100vh - v-bind(headerHeight));
  position: relative;

  @media (min-width: $breakpoint-small-device) {
    gap: 64px;
    grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  }
}

.page-content {
  position: absolute;
  z-index: 2;
  width: calc(100% - 64px);
}
</style>
