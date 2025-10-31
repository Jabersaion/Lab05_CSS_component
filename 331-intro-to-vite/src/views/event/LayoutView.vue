<script setup lang="ts">
import { useEventStore } from '@/stores/event'
import { storeToRefs } from 'pinia'

const store = useEventStore()
const { event } = storeToRefs(store)
</script>

<template>
  <div v-if="event" class="event-layout">
    <h1>{{ event.title }}</h1>
    <nav class="event-nav">
      <RouterLink :to="{ name: 'event-detail-view', params: { id: event.id } }">Details</RouterLink>
      |
      <RouterLink :to="{ name: 'event-register-view', params: { id: event.id } }">Register</RouterLink>
      |
      <RouterLink :to="{ name: 'event-edit-view', params: { id: event.id } }">Edit</RouterLink>
    </nav>
    <RouterView :event="event" />
  </div>
</template>

<style scoped>
.event-layout {
  text-align: center;
}
.event-nav {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 12px;
  margin: 8px 0 16px;
}
.event-nav a {
  text-decoration: none;
  color: #2c3e50;
}
</style>