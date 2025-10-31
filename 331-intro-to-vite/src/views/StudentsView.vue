<script setup lang="ts">
import { ref, onMounted } from 'vue'
import StudentService from '@/services/StudentService'

type Student = {
  id?: number
  name: string
  surname: string
  gpa: number
}

const students = ref<Student[] | null>(null)
const loading = ref(true)
const error = ref<string | null>(null)

const fallbackStudents: Student[] = [
  { name: 'Alice', surname: 'Wong', gpa: 3.7 },
  { name: 'Ben', surname: 'Chen', gpa: 3.2 },
  { name: 'Cindy', surname: 'Li', gpa: 3.9 }
]

onMounted(() => {
  StudentService.getStudents()
    .then((response) => {
      students.value = response.data
    })
    .catch((err) => {
      console.error('加载学生列表失败:', err)
      error.value = '加载学生列表失败，已显示示例数据。'
      students.value = fallbackStudents
    })
    .finally(() => {
      loading.value = false
    })
})
</script>

<template>
  <h1>Students</h1>
  <div v-if="loading" class="text-sm text-gray-500">正在加载...</div>
  <div v-else class="students">
    <div v-if="error" class="text-sm text-yellow-600 mb-2">{{ error }}</div>
    <RouterLink
      v-for="(student, index) in students || []"
      :key="student.id ?? index"
      class="card"
      :to="{ name: 'student-detail' }"
    >
      <h2>{{ student.name }} {{ student.surname }}</h2>
      <p>GPA: {{ student.gpa }}</p>
    </RouterLink>
    <div v-if="(students || []).length === 0" class="text-sm text-gray-500 mt-2">暂无学生数据</div>
  </div>
</template>

<style scoped>
.students {
  display: flex;
  flex-direction: column;
  align-items: center;
}
.card {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 12px;
  margin: 8px 0;
  width: 320px;
  box-shadow: rgba(0, 0, 0, 0.05) 0 2px 6px;
}
</style>