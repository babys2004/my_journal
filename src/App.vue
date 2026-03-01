<script setup lang="ts">
  import AllMessages from "./component/allMessages.vue";
  import Message from "./component/message.vue";
  import { useStore} from "@/stores/message"
  import type note from "@/types/general"
  const messageStore = useStore()
  const getCustomMessage = (e:note):void => {
    messageStore.messages.push(e)
  }


</script>

<template>
  <div class=" bg-stone-800 flex-col gap-2 h-full min-h-screen   text-white flex pt-10 items-center ">
    <p class=" text-3xl">My journal</p>
    <div class=" w-130">
      <Message @save="getCustomMessage" />
      <AllMessages/>
    </div>
  </div>
</template>

