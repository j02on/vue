<script setup lang="ts">
import { computed } from 'vue';

const props = withDefaults(
  defineProps<{
    color?: string;
    width?: string;
    backgroundColor?: string;
    borderColor?: string;
  }>(),
  {
    backgroundColor: 'var(--blue-400)',
    color: 'var(--gray-0)',
    borderColor: 'transparent',
  },
);

const emit = defineEmits<{
  (e: 'update:modelValue', value: string): void;
}>();

const wrapperStyle = computed(() => ({
  width: props.width ?? '100%',
  backgroundColor: props.backgroundColor,
  color: props.color,
  border: `1px solid ${props.borderColor}`,
}));
</script>

<template>
  <button id="button" :style="wrapperStyle">
    <slot />
  </button>
</template>

<style scoped>
#button {
  padding: 14px 40px;
  border-radius: 12px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 16px;
  cursor: pointer;
}
</style>
