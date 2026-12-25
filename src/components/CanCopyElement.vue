<script lang="ts" setup>
import { copyElementText } from "../util/Util";
import { ref } from "vue";

const props = withDefaults(
  defineProps<{
    text: string;
  }>(),
  {
    text: "",
  },
);

const rootEl = ref<HTMLElement>();
const buttonText = ref("Copy");

const copy = () => {
  buttonText.value = "Copied!!";
  setTimeout(() => (buttonText.value = "Copy"), 2 * 1000);
  const el = rootEl.value?.querySelector(".copy .text");
  if (el) copyElementText(el);
};
</script>
<template>
  <div class="copy" @click="copy()" ref="rootEl">
    <span class="text">{{ text }}</span>
    <button>{{ buttonText }}</button>
  </div>
</template>
<style scoped>
.copy {
  text-align: center;
  cursor: pointer;
  background-color: #c4c4c4;
  display: flex;
  color: #141414;
  border-radius: 3px;
}

.copy .text {
  display: inline-block;
  width: auto;
  flex: 1;
  padding: 8px;
  font-weight: 800;
}

.copy button {
  margin: 0;
  border: 0;
  cursor: pointer;
  background-color: #fefefe;
  border-radius: 3px;
}
</style>
