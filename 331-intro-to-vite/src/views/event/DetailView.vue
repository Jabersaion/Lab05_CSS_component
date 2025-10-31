<script setup lang="ts">
import { type Event } from '@/types'
import { useMessageStore } from '@/stores/message'
import { storeToRefs } from 'pinia'

const props = defineProps<{
  event: Event
}>()

const store = useMessageStore()
const { message } = storeToRefs(store)
</script>

<template>
  <div>
    <div id="flashMessage" v-if="message">
      <h4>{{ message }}</h4>
    </div>
    <p>{{ props.event.time }} on {{ props.event.date }} @ {{ props.event.location }}</p>
    <p>{{ props.event.description }}</p>
  </div>
</template>