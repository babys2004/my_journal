<template>
  <div class="  h-100 border p-4">
    <textarea v-model="info.text" class=" border h-2/3 w-full p-3 resize-none"></textarea>
    <div  class=" border h-15 flex justify-around items-center">
      <div :class="info.emojy == key ? ' opacity-70' : ''" v-on:click="info.emojy = key" v-for="(value,key) in message.emojys" :key="value">
        <svg width="100" height="100" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg" class=" size-10" v-html="value"></svg>
      </div>
    </div>
    <div class="flex justify-between items-center  pt-2">
      <p class=" ml-5 text-red-600">{{ errorMessage }}</p>
      <button @click="handleSave" class=" bg-green-800 py-2 px-4 rounded-full hover:bg-green-700 transition-colors duration-200">Remember</button>
    </div>
  </div>
</template>
<script setup lang="ts">
import {  reactive,ref } from 'vue';
import type note from '@/types/general.ts'
import { useStore } from '@/stores/message';

  const message = useStore()

  const info = reactive<note>({
    emojy:1,
    text:'',
    date: new Date()
  })
  const errorMessage = ref<string>('')
  const emit = defineEmits<{
    (e: 'save', entry: {
      text: string
      emojy: number
      date: Date
    }): void
  }>()
const handleSave = () => {
  errorMessage.value = ' '
  if(info.text == ''){
    errorMessage.value = 'Text empty !'
    return
  }
  emit('save', {
    text: info.text,
    emojy: info.emojy,
    date: new Date()
  })
  info.emojy = 0;
  info.text = ''
}
</script>
