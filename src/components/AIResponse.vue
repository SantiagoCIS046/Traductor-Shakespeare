<script setup>
import { defineProps } from "vue";

const props = defineProps({
  response: {
    type: String,
    required: true,
  },
});
</script>

<template>
  <div class="ai-bubble">
    {{ response }}
  </div>
</template>

<style scoped>
.ai-bubble {
  max-width: 70%;
  padding: 10px 15px;
  background: linear-gradient(
    135deg,
    var(--bubble-ai) 0%,
    var(--accent-purple) 100%
  );
  color: var(--text-primary);
  border-radius: 20px 20px 20px 5px;
  border: 2px solid var(--bubble-outline);
  box-shadow: 0 2px 4px var(--shadow-soft);
  font-family: "Georgia", serif;
  font-size: 16px;
  line-height: 1.5;
  position: relative;
}

.ai-bubble::after {
  content: "";
  position: absolute;
  bottom: -10px;
  left: 20px;
  width: 0;
  height: 0;
  border-left: 10px solid transparent;
  border-right: 10px solid transparent;
  border-top: 10px solid var(--bubble-outline);
}

@media (max-width: 768px) {
  .ai-bubble {
    max-width: 80%;
    font-size: 14px;
  }
}
</style>
