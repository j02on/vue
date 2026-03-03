<script setup lang="ts">
import { computed } from 'vue';

const props = defineProps<{
  modelValue: string;
  type?: string;
  placeholder?: string;
  label?: string;
  width?: number;
}>();

const emit = defineEmits<{
  (e: 'update:modelValue', value: string): void;
}>();

const wrapperStyle = computed(() => ({
  width: props.width ? `${props.width}px` : '100%',
}));
</script>

<template>
  <div class="input-wrapper" :style="wrapperStyle">
    <div class="label">{{ label }}</div>
    <input
      class="input"
      :style="wrapperStyle"
      :type="type || 'text'"
      :placeholder="placeholder"
      :value="modelValue"
      @input="
        emit('update:modelValue', ($event.target as HTMLInputElement).value)
      "
    />
  </div>
</template>

<style scoped>
.input-wrapper {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.label {
  font-size: 12px;
  font-weight: 400;
  color: var(--gray-900);
}

.input {
  font-size: 12px;
  font-weight: 400;
  color: var(--gray-900);
  padding: 12px 16px;
  border-radius: 10px;
  border: 1px solid var(--gray-100);
}

.input::placeholder {
  color: var(--gray-200);
}
</style>
