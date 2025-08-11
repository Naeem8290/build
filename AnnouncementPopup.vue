<template>
  <vue-final-modal
    classes="modal-container"
    content-class="w-75 rounded-2"
    v-model="showAnnouncementPopup"
    :click-to-close="false"
    :esc-to-close="false"
    data-bs-backdrop="static"
  >
    <div class="bg-white p-4 border-5 rounded-4">
      <div class="modal-header mb-1 border-0">
        <h2 class="fw-bolder" style="font-size: 16px;">
          Announcement
        </h2>
        <div class="d-flex justify-content-end cursor-pointer">
          <span @click="closeModal()">❌</span>
        </div>
      </div>

      <div v-if="isLoading" class="text-center py-5">
        <div class="spinner-border text-success" role="status"></div>
      </div>

      <div v-else-if="recentAnnouncements.length">
        <div v-for="item in recentAnnouncements" :key="item.id" class="mb-3 border-bottom pb-2">
          <h5>{{ item.title }}</h5>
          <p v-html="item.description"></p>
        </div>
      </div>

      <div v-else class="text-center py-5">
        <p class="text-muted">No announcements available</p>
      </div>
    </div>
  </vue-final-modal>
</template>

<script setup lang="ts">
import { ref, computed, defineProps, onMounted } from 'vue'
import moment from 'moment'

interface Announcement {
  id: number
  title: string
  description: string
  created_at: string
}

const props = defineProps<{
  announcements?: Announcement[]
  apiUrl?: string
}>()

const showAnnouncementPopup = ref(true)
const isLoading = ref(false)
const announcementData = ref<Announcement[]>([])

const recentAnnouncements = computed(() => {
  if (!announcementData.value.length) return []
  const latestDate = moment.max(
    ...announcementData.value.map(a => moment(a.created_at))
  ).format('YYYY-MM-DD')
  return announcementData.value.filter(
    a => moment(a.created_at).format('YYYY-MM-DD') === latestDate
  )
})

const fetchData = async () => {
  if (props.announcements && props.announcements.length) {
    announcementData.value = props.announcements
    return
  }
  if (props.apiUrl) {
    isLoading.value = true
    try {
      const res = await fetch(props.apiUrl)
      announcementData.value = await res.json()
    } catch (err) {
      console.error('Error fetching announcements:', err)
    } finally {
      isLoading.value = false
    }
  }
}

const closeModal = () => {
  showAnnouncementPopup.value = false
}

onMounted(fetchData)
</script>
