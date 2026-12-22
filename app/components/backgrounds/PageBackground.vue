<template>
  <TresCanvas window-size class="canvas">
    <CloudsAndStarsBackground />
  </TresCanvas>
</template>

<script lang="ts" setup>
import { TresCanvas } from '@tresjs/core';
import CloudsAndStarsBackground from '~/components/backgrounds/CloudsAndStarsBackground.vue';
</script>
