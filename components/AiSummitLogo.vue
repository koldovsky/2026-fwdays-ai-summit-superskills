<script setup lang="ts">
type Props = {
  fixed?: boolean;
  height?: string;
};

withDefaults(defineProps<Props>(), {
  fixed: true,
  height: "32px",
});
</script>

<template>
  <div :class="fixed ? 'ai-summit-logo-fixed' : 'ai-summit-logo-inline'">
    <img
      src="/ai-summit-logo.png"
      alt="fwdays AI Summit"
      :style="{ height }"
    />
  </div>
</template>

<style scoped>
.ai-summit-logo-fixed {
  position: fixed;
  bottom: 12px;
  right: 24px;
  z-index: 10;
}

.ai-summit-logo-fixed img,
.ai-summit-logo-inline img {
  width: auto;
  display: block;
}
</style>
