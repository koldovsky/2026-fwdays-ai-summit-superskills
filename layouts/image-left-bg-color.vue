<script setup lang="ts">
import { computed } from "vue";
import { handleBackground } from "./layoutHelper";

type Props = {
  image?: string;
  class?: string;
  backgroundSize?: string;
  bgColor?: string;
};

const props = withDefaults(defineProps<Props>(), {
  backgroundSize: "cover",
  bgColor: "#ffffff",
});

const style = computed(() => {
  const bgStyle = handleBackground(props.image, false, props.backgroundSize);
  return {
    ...bgStyle,
    backgroundColor: props.bgColor,
  };
});
</script>

<template>
  <div class="grid grid-cols-2 w-full h-full auto-rows-fr bg-white">
    <div class="w-full h-full" :style="style" />
    <div class="slidev-layout default !bg-white" :class="props.class">
      <slot />
    </div>
  </div>
</template>
