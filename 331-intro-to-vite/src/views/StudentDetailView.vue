<script setup lang="ts">
import { ref, onMounted } from 'vue'
import StudentService from '@/services/StudentService'

type Student = {
  id?: number
  studentId?: string
  name: string
  surname: string
  gpa: number
  image?: string
  penAmount?: number
  description?: string
}

const student = ref<Student | null>(null)
const imageSrc = ref<string | null>(null)
const loading = ref(true)
const error = ref<string | null>(null)

function sanitizeImage(url?: string) {
  if (!url) return null
  // 去除反引号和两侧空格
  return url.replace(/`/g, '').trim()
}

function handleImgError() {
  imageSrc.value = 'https://via.placeholder.com/300x200?text=No+Image'
}

onMounted(() => {
  StudentService.getStudent()
    .then((response) => {
      student.value = response.data
      imageSrc.value = sanitizeImage(response.data?.image)
    })
    .catch((err) => {
      console.error('加载学生详情失败:', err)
      error.value = '加载学生详情失败，已显示示例数据。'
      student.value = {
        name: '示例学生',
        surname: 'Sample',
        gpa: 3.5,
        description: '这是示例详情数据，因为无法连接到后端接口。'
      }
      imageSrc.value = null
    })
    .finally(() => {
      loading.value = false
    })
})
</script>

<template>
  <h1>Student Detail</h1>
  <div v-if="loading" class="text-sm text-gray-500">正在加载详情...</div>
  <div v-else class="card">
    <div v-if="error" class="text-sm text-yellow-600 mb-2">{{ error }}</div>
    <img v-if="imageSrc" :src="imageSrc" alt="Student image" @error="handleImgError" class="image" />
    <template v-if="student">
      <h2>{{ student.name }} {{ student.surname }}</h2>
      <p>ID: {{ student.studentId ?? student.id }}</p>
      <p>GPA: {{ student.gpa }}</p>
      <p v-if="student.penAmount !== undefined">Pens: {{ student.penAmount }}</p>
      <p v-if="student.description">{{ student.description }}</p>
    </template>
    <div v-else class="text-sm text-gray-500">暂无学生详情</div>
  </div>
</template>

<style scoped>
.card {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 12px;
  margin: 12px auto;
  width: 360px;
  box-shadow: rgba(0, 0, 0, 0.05) 0 2px 6px;
}
.image {
  width: 320px;
  height: auto;
  object-fit: cover;
  border-radius: 8px;
  margin-bottom: 12px;
}
</style>