<template>
  <DashboardLayout title="Academic Results" current-route="/results" :user="user">
    <!-- GPA Summary Cards -->
    <div class="grid grid-cols-1 sm:grid-cols-3 gap-6 mb-8">
      <div class="card bg-gradient-to-br from-green-500 to-green-600 text-white">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-green-100 text-sm">Current GPA</p>
            <p class="text-4xl font-bold mt-2">{{ gpa.current }}</p>
            <p class="text-green-100 text-xs mt-1">This Semester</p>
          </div>
          <div class="w-16 h-16 bg-white/20 rounded-full flex items-center justify-center">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-8 h-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
          </div>
        </div>
      </div>

      <div class="card bg-gradient-to-br from-blue-500 to-blue-600 text-white">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-blue-100 text-sm">CGPA</p>
            <p class="text-4xl font-bold mt-2">{{ gpa.cumulative }}</p>
            <p class="text-blue-100 text-xs mt-1">Overall Performance</p>
          </div>
          <div class="w-16 h-16 bg-white/20 rounded-full flex items-center justify-center">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-8 h-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6" />
            </svg>
          </div>
        </div>
      </div>

      <div class="card bg-gradient-to-br from-purple-500 to-purple-600 text-white">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-purple-100 text-sm">Total Credits</p>
            <p class="text-4xl font-bold mt-2">{{ stats.totalCredits }}</p>
            <p class="text-purple-100 text-xs mt-1">Earned / {{ stats.requiredCredits }} Required</p>
          </div>
          <div class="w-16 h-16 bg-white/20 rounded-full flex items-center justify-center">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-8 h-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
            </svg>
          </div>
        </div>
      </div>
    </div>

    <!-- Filters -->
    <div class="card mb-6">
      <div class="flex flex-col sm:flex-row gap-4 items-center justify-between">
        <div class="flex flex-wrap gap-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">Session</label>
            <select v-model="filters.session" class="input-field">
              <option value="">All Sessions</option>
              <option value="2024">2024</option>
              <option value="2023">2023</option>
              <option value="2022">2022</option>
              <option value="2021">2021</option>
            </select>
          </div>
          <div>
            <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">Semester</label>
            <select v-model="filters.semester" class="input-field">
              <option value="">All Semesters</option>
              <option value="spring">Spring</option>
              <option value="summer">Summer</option>
              <option value="fall">Fall</option>
            </select>
          </div>
        </div>
        <button @click="downloadTranscript" class="btn-primary flex items-center gap-2 mt-6 sm:mt-0">
          <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
          </svg>
          Download Transcript
        </button>
      </div>
    </div>

    <!-- Results Table -->
    <div class="card overflow-hidden">
      <DataTable :columns="tableColumns" :data="filteredResults">
        <template #cell-course="{ value }">
          <span class="font-medium text-gray-900 dark:text-white">{{ value }}</span>
        </template>
        <template #cell-grade="{ value, row }">
          <span :class="['px-3 py-1 rounded-lg text-sm font-bold', getGradeColor(value)]">
            {{ value }}
          </span>
        </template>
        <template #cell-status="{ value }">
          <span :class="getStatusBadge(value)">
            {{ value }}
          </span>
        </template>
        <template #cell-gpa="{ value }">
          <span class="font-semibold">{{ value }}</span>
        </template>
      </DataTable>
    </div>

    <!-- Semester Summary -->
    <div class="mt-6 grid grid-cols-1 md:grid-cols-2 gap-6">
      <div class="card">
        <h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-4">Performance Overview</h3>
        <div class="space-y-4">
          <div class="flex items-center justify-between">
            <span class="text-gray-600 dark:text-gray-400">Courses Passed</span>
            <span class="font-semibold text-green-600 dark:text-green-400">{{ stats.passed }}</span>
          </div>
          <div class="flex items-center justify-between">
            <span class="text-gray-600 dark:text-gray-400">Courses Failed</span>
            <span class="font-semibold text-red-600 dark:text-red-400">{{ stats.failed }}</span>
          </div>
          <div class="flex items-center justify-between">
            <span class="text-gray-600 dark:text-gray-400">Courses In Progress</span>
            <span class="font-semibold text-blue-600 dark:text-blue-400">{{ stats.inProgress }}</span>
          </div>
          <div class="pt-4 border-t border-gray-200 dark:border-gray-700">
            <div class="flex items-center justify-between">
              <span class="font-medium text-gray-900 dark:text-white">Overall Standing</span>
              <span class="px-3 py-1 bg-green-100 dark:bg-green-900 text-green-800 dark:text-green-200 rounded-full text-sm font-medium">Good Standing</span>
            </div>
          </div>
        </div>
      </div>

      <div class="card">
        <h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-4">Grade Distribution</h3>
        <div class="space-y-3">
          <div v-for="item in gradeDistribution" :key="item.grade" class="flex items-center gap-3">
            <span class="w-8 text-sm font-medium text-gray-700 dark:text-gray-300">{{ item.grade }}</span>
            <div class="flex-1 h-3 bg-gray-200 dark:bg-gray-700 rounded-full overflow-hidden">
              <div :class="['h-full rounded-full transition-all duration-500', item.color]" :style="{ width: item.percentage + '%' }"></div>
            </div>
            <span class="text-sm text-gray-600 dark:text-gray-400 w-12 text-right">{{ item.count }}</span>
          </div>
        </div>
      </div>
    </div>
  </DashboardLayout>
</template>

<script setup>
import DashboardLayout from '@/Layouts/DashboardLayout.vue';
import DataTable from '@/Components/DataTable.vue';
import { ref, computed } from 'vue';

const user = {
  name: 'John Doe',
  email: 'john.doe@university.edu',
  avatar: 'https://ui-avatars.com/api/?name=John+Doe&background=3b82f6&color=fff'
};

const gpa = {
  current: '3.85',
  cumulative: '3.72'
};

const stats = {
  totalCredits: 84,
  requiredCredits: 120,
  passed: 24,
  failed: 2,
  inProgress: 4
};

const filters = ref({
  session: '',
  semester: ''
});

const tableColumns = ['Course Code', 'Course Name', 'Credits', 'Grade', 'Points', 'Status'];

const results = [
  { courseCode: 'CS301', courseName: 'Data Structures', credits: 4, grade: 'A', points: 4.0, status: 'Pass', semester: 'fall', session: '2024' },
  { courseCode: 'CS302', courseName: 'Database Systems', credits: 3, grade: 'A-', points: 3.7, status: 'Pass', semester: 'fall', session: '2024' },
  { courseCode: 'CS303', courseName: 'Web Development', credits: 3, grade: 'B+', points: 3.3, status: 'Pass', semester: 'fall', session: '2024' },
  { courseCode: 'CS304', courseName: 'Operating Systems', credits: 4, grade: 'IP', points: 0, status: 'In Progress', semester: 'fall', session: '2024' },
  { courseCode: 'CS201', courseName: 'Algorithms', credits: 4, grade: 'A', points: 4.0, status: 'Pass', semester: 'spring', session: '2024' },
  { courseCode: 'CS202', courseName: 'Computer Networks', credits: 3, grade: 'B+', points: 3.3, status: 'Pass', semester: 'spring', session: '2024' },
  { courseCode: 'CS203', courseName: 'Software Engineering', credits: 3, grade: 'A-', points: 3.7, status: 'Pass', semester: 'spring', session: '2024' },
  { courseCode: 'MATH201', courseName: 'Linear Algebra', credits: 3, grade: 'B', points: 3.0, status: 'Pass', semester: 'spring', session: '2024' },
  { courseCode: 'CS101', courseName: 'Programming Fundamentals', credits: 4, grade: 'A', points: 4.0, status: 'Pass', semester: 'fall', session: '2023' },
  { courseCode: 'CS102', courseName: 'Digital Logic', credits: 3, grade: 'A-', points: 3.7, status: 'Pass', semester: 'fall', session: '2023' },
  { courseCode: 'MATH101', courseName: 'Calculus I', credits: 4, grade: 'B+', points: 3.3, status: 'Pass', semester: 'fall', session: '2023' },
  { courseCode: 'ENG101', courseName: 'English Composition', credits: 3, grade: 'A', points: 4.0, status: 'Pass', semester: 'fall', session: '2023' }
];

const filteredResults = computed(() => {
  return results.filter(r => {
    if (filters.value.session && r.session !== filters.value.session) return false;
    if (filters.value.semester && r.semester !== filters.value.semester) return false;
    return true;
  });
});

const gradeDistribution = [
  { grade: 'A', count: 8, percentage: 53, color: 'bg-green-500' },
  { grade: 'A-', count: 3, percentage: 20, color: 'bg-green-400' },
  { grade: 'B+', count: 3, percentage: 20, color: 'bg-blue-400' },
  { grade: 'B', count: 1, percentage: 7, color: 'bg-yellow-400' }
];

function getGradeColor(grade) {
  const colors = {
    'A': 'bg-green-100 text-green-800 dark:bg-green-900 dark:text-green-200',
    'A-': 'bg-green-100 text-green-700 dark:bg-green-900 dark:text-green-300',
    'B+': 'bg-blue-100 text-blue-800 dark:bg-blue-900 dark:text-blue-200',
    'B': 'bg-yellow-100 text-yellow-800 dark:bg-yellow-900 dark:text-yellow-200',
    'C': 'bg-orange-100 text-orange-800 dark:bg-orange-900 dark:text-orange-200',
    'F': 'bg-red-100 text-red-800 dark:bg-red-900 dark:text-red-200',
    'IP': 'bg-gray-100 text-gray-800 dark:bg-gray-700 dark:text-gray-200'
  };
  return colors[grade] || 'bg-gray-100 text-gray-800';
}

function getStatusBadge(status) {
  const badges = {
    'Pass': 'badge-success',
    'Fail': 'badge-danger',
    'In Progress': 'badge-info'
  };
  return badges[status] || 'badge-info';
}

function downloadTranscript() {
  alert('Transcript download initiated!');
}
</script>
