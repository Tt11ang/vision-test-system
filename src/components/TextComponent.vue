<template>
  <div class="text-component" :class="style">
    {{ content }}
  </div>
</template>

<script setup>
defineProps({
  content: String,
  style: {
    type: String,
    default: 'default'
  }
})
</script>

<style scoped>
.text-component {
  font-size: 16px;
  line-height: 1.5;
}

.text-component.title {
  font-size: 24px;
  font-weight: bold;
}

.text-component.paragraph {
  font-size: 16px;
  color: #666;
}
</style>