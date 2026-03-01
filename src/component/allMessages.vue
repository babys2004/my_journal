<script setup lang="ts">
  import {useStore} from '@/stores/message.ts'
  const messageStore = useStore()
</script>

<template>
  <div>
    <div class=" items-center flex flex-col  w-full my-4 gap-2 h-20" v-for="value in messageStore.messages" :key="value.emojy">
      <div class=" w-full space-x-5 h-3/4 border p-3 flex">
        <svg width="100" height="100" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg" class="size-8" v-html="messageStore.emojys[value.emojy]"></svg>
        <span>{{ value.text }}</span>
      </div>
      <p class=" w-full text-right">{{ value.date.toLocaleDateString() + ' ' + value.date.toLocaleTimeString() }}</p>
    </div>
  </div>
</template>
