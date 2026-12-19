<script setup lang="ts">
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import SubjectHall from './SubjectHall.vue'
import SubjectWorkbench from './SubjectWorkbench.vue'

const route = useRoute()

const currentSubject = computed(() => {
  return (route.params.subject as string) || ''
})
</script>

<template>
  <div class="subject-hub-container">
    <transition name="fade" mode="out-in">
      <SubjectWorkbench
        v-if="currentSubject"
        :key="currentSubject"
        :subject="currentSubject"
      />
      <SubjectHall
        v-else
        key="hall"
      />
    </transition>
  </div>
</template>

<style scoped>
.subject-hub-container {
  width: 100%;
}
</style>
