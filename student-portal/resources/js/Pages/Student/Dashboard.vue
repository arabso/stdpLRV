<template>
  <DashboardLayout title="Dashboard" current-route="/dashboard" :user="user">
    <!-- Welcome Section -->
    <div class="mb-8">
      <h2 class="text-2xl font-bold text-gray-900 dark:text-white">Welcome back, {{ user.name }}! 👋</h2>
      <p class="text-gray-600 dark:text-gray-400 mt-1">Here's what's happening with your academic journey.</p>
    </div>

    <!-- Stats Grid -->
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
      <StatCard 
        title="Current GPA" 
        :value="stats.gpa" 
        subtitle="Out of 4.0"
        icon-bg-class="bg-green-100 dark:bg-green-900"
      >
        <template #icon>
          <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6 text-green-600 dark:text-green-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
        </template>
      </StatCard>
      
      <StatCard 
        title="Credits Earned" 
        :value="stats.credits" 
        subtitle="Out of 120 required"
        icon-bg-class="bg-blue-100 dark:bg-blue-900"
      >
        <template #icon>
          <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6 text-blue-600 dark:text-blue-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
          </svg>
        </template>
      </StatCard>
      
      <StatCard 
        title="Attendance" 
        :value="stats.attendance" 
        subtitle="This semester"
        :trend="5"
        icon-bg-class="bg-purple-100 dark:bg-purple-900"
      >
        <template #icon>
          <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6 text-purple-600 dark:text-purple-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
          </svg>
        </template>
      </StatCard>
      
      <StatCard 
        title="Pending Fees" 
        :value="`$${stats.pendingFees}`" 
        subtitle="Next due: Jan 15"
        icon-bg-class="bg-orange-100 dark:bg-orange-900"
      >
        <template #icon>
          <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6 text-orange-600 dark:text-orange-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
        </template>
      </StatCard>
    </div>

    <!-- Main Content Grid -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
      <!-- Quick Actions & Courses -->
      <div class="lg:col-span-2 space-y-6">
        <!-- Quick Actions -->
        <div class="card">
          <h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-4">Quick Actions</h3>
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-4">
            <a href="/results" class="flex flex-col items-center p-4 rounded-xl bg-primary-50 dark:bg-primary-900/20 hover:bg-primary-100 dark:hover:bg-primary-900/30 transition-colors cursor-pointer">
              <svg xmlns="http://www.w3.org/2000/svg" class="w-8 h-8 text-primary-600 dark:text-primary-400 mb-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
              </svg>
              <span class="text-sm font-medium text-gray-700 dark:text-gray-300">Results</span>
            </a>
            <a href="/payments" class="flex flex-col items-center p-4 rounded-xl bg-green-50 dark:bg-green-900/20 hover:bg-green-100 dark:hover:bg-green-900/30 transition-colors cursor-pointer">
              <svg xmlns="http://www.w3.org/2000/svg" class="w-8 h-8 text-green-600 dark:text-green-400 mb-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 10h18M7 15h1m4 0h1m-7 4h12a3 3 0 003-3V8a3 3 0 00-3-3H6a3 3 0 00-3 3v8a3 3 0 003 3z" />
              </svg>
              <span class="text-sm font-medium text-gray-700 dark:text-gray-300">Payments</span>
            </a>
            <a href="#" class="flex flex-col items-center p-4 rounded-xl bg-purple-50 dark:bg-purple-900/20 hover:bg-purple-100 dark:hover:bg-purple-900/30 transition-colors cursor-pointer">
              <svg xmlns="http://www.w3.org/2000/svg" class="w-8 h-8 text-purple-600 dark:text-purple-400 mb-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
              </svg>
              <span class="text-sm font-medium text-gray-700 dark:text-gray-300">Schedule</span>
            </a>
            <a href="#" class="flex flex-col items-center p-4 rounded-xl bg-orange-50 dark:bg-orange-900/20 hover:bg-orange-100 dark:hover:bg-orange-900/30 transition-colors cursor-pointer">
              <svg xmlns="http://www.w3.org/2000/svg" class="w-8 h-8 text-orange-600 dark:text-orange-400 mb-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
              </svg>
              <span class="text-sm font-medium text-gray-700 dark:text-gray-300">Courses</span>
            </a>
          </div>
        </div>

        <!-- Current Courses -->
        <div class="card">
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-lg font-semibold text-gray-900 dark:text-white">Current Courses</h3>
            <a href="#" class="text-sm text-primary-600 hover:text-primary-700 font-medium">View All</a>
          </div>
          <div class="space-y-4">
            <div v-for="course in courses" :key="course.id" class="flex items-center justify-between p-4 bg-gray-50 dark:bg-gray-700/50 rounded-xl">
              <div class="flex items-center gap-4">
                <div :class="['w-12 h-12 rounded-lg flex items-center justify-center', course.colorClass]">
                  <span class="text-white font-bold">{{ course.code.substring(0, 2) }}</span>
                </div>
                <div>
                  <h4 class="font-medium text-gray-900 dark:text-white">{{ course.name }}</h4>
                  <p class="text-sm text-gray-500 dark:text-gray-400">{{ course.code }} • {{ course.credits }} credits</p>
                </div>
              </div>
              <div class="text-right">
                <span :class="['px-3 py-1 rounded-full text-xs font-medium', getStatusBadge(course.status)]">
                  {{ course.status }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Sidebar: Notifications & Activities -->
      <div class="space-y-6">
        <!-- Notifications -->
        <div class="card">
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-lg font-semibold text-gray-900 dark:text-white">Notifications</h3>
            <span class="px-2 py-1 bg-red-100 dark:bg-red-900 text-red-600 dark:text-red-400 text-xs font-medium rounded-full">{{ notifications.length }}</span>
          </div>
          <div class="space-y-3">
            <div v-for="notification in notifications" :key="notification.id" class="flex gap-3 p-3 rounded-lg hover:bg-gray-50 dark:hover:bg-gray-700/50 transition-colors cursor-pointer">
              <div :class="['w-2 h-2 mt-2 rounded-full flex-shrink-0', notification.read ? 'bg-gray-300 dark:bg-gray-600' : 'bg-primary-500']"></div>
              <div class="flex-1 min-w-0">
                <p class="text-sm font-medium text-gray-900 dark:text-white truncate">{{ notification.title }}</p>
                <p class="text-xs text-gray-500 dark:text-gray-400 mt-1">{{ notification.message }}</p>
                <p class="text-xs text-gray-400 dark:text-gray-500 mt-2">{{ notification.time }}</p>
              </div>
            </div>
          </div>
          <button class="w-full mt-4 text-sm text-primary-600 hover:text-primary-700 font-medium">
            View all notifications
          </button>
        </div>

        <!-- Recent Activity -->
        <div class="card">
          <h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-4">Recent Activity</h3>
          <div class="relative">
            <div class="absolute left-4 top-0 bottom-0 w-0.5 bg-gray-200 dark:bg-gray-700"></div>
            <div class="space-y-4">
              <div v-for="activity in activities" :key="activity.id" class="relative pl-10">
                <div :class="['absolute left-2 w-5 h-5 rounded-full border-2 flex items-center justify-center', activity.iconBg]">
                  <component :is="activity.icon" class="w-2.5 h-2.5" />
                </div>
                <p class="text-sm text-gray-900 dark:text-white">{{ activity.description }}</p>
                <p class="text-xs text-gray-500 dark:text-gray-400 mt-1">{{ activity.time }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </DashboardLayout>
</template>

<script setup>
import DashboardLayout from '@/Layouts/DashboardLayout.vue';
import StatCard from '@/Components/StatCard.vue';

const user = {
  name: 'John Doe',
  email: 'john.doe@university.edu',
  avatar: 'https://ui-avatars.com/api/?name=John+Doe&background=3b82f6&color=fff'
};

const stats = {
  gpa: '3.85',
  credits: 84,
  attendance: '92%',
  pendingFees: 1250
};

const courses = [
  { id: 1, name: 'Data Structures', code: 'CS301', credits: 4, status: 'In Progress', colorClass: 'bg-blue-500' },
  { id: 2, name: 'Database Systems', code: 'CS302', credits: 3, status: 'In Progress', colorClass: 'bg-green-500' },
  { id: 3, name: 'Web Development', code: 'CS303', credits: 3, status: 'Completed', colorClass: 'bg-purple-500' },
  { id: 4, name: 'Operating Systems', code: 'CS304', credits: 4, status: 'In Progress', colorClass: 'bg-orange-500' }
];

const notifications = [
  { id: 1, title: 'Assignment Due', message: 'CS301 Assignment 3 is due tomorrow', time: '2 hours ago', read: false },
  { id: 2, title: 'Payment Received', message: 'Your payment of $500 has been processed', time: '1 day ago', read: false },
  { id: 3, title: 'Grade Posted', message: 'Your midterm grade for CS302 is now available', time: '2 days ago', read: true },
  { id: 4, title: 'Class Cancelled', message: 'CS304 class cancelled on Friday', time: '3 days ago', read: true }
];

const activities = [
  { id: 1, description: 'Submitted assignment for CS301', time: 'Today, 10:30 AM', iconBg: 'bg-green-100 border-green-500', icon: CheckIcon },
  { id: 2, description: 'Paid tuition fee for Spring 2024', time: 'Yesterday, 3:45 PM', iconBg: 'bg-blue-100 border-blue-500', icon: DollarIcon },
  { id: 3, description: 'Registered for CS305 course', time: 'Dec 15, 2024', iconBg: 'bg-purple-100 border-purple-500', icon: BookIcon },
  { id: 4, description: 'Updated profile information', time: 'Dec 10, 2024', iconBg: 'bg-orange-100 border-orange-500', icon: UserIcon }
];

function getStatusBadge(status) {
  const badges = {
    'In Progress': 'bg-blue-100 text-blue-800 dark:bg-blue-900 dark:text-blue-200',
    'Completed': 'bg-green-100 text-green-800 dark:bg-green-900 dark:text-green-200',
    'Pending': 'bg-yellow-100 text-yellow-800 dark:bg-yellow-900 dark:text-yellow-200'
  };
  return badges[status] || 'bg-gray-100 text-gray-800';
}

// Icon components
function CheckIcon() {
  return h('svg', { xmlns: 'http://www.w3.org/2000/svg', viewBox: '0 0 24 24', fill: 'currentColor' }, [
    h('path', { fillRule: 'evenodd', d: 'M12.516 2.17a.75.75 0 00-1.032 0 11.209 11.209 0 01-7.877 3.08.75.75 0 00-.722.515A12.74 12.74 0 002.25 9.75c0 5.942 4.064 10.933 9.563 12.348a.749.749 0 00.374 0c5.499-1.415 9.563-6.406 9.563-12.348 0-1.352-.272-2.636-.759-3.807a.75.75 0 00-.722-.515 11.208 11.208 0 01-7.877-3.08zM12 4.695c2.435.09 4.662.98 6.396 2.376A11.22 11.22 0 0112 18.75a11.22 11.22 0 01-6.396-11.679A9.71 9.71 0 0112 4.695z', clipRule: 'evenodd' })
  ]);
}

function DollarIcon() {
  return h('svg', { xmlns: 'http://www.w3.org/2000/svg', viewBox: '0 0 24 24', fill: 'currentColor' }, [
    h('path', { fillRule: 'evenodd', d: 'M12 2.25c-5.385 0-9.75 4.365-9.75 9.75s4.365 9.75 9.75 9.75 9.75-4.365 9.75-9.75S17.385 2.25 12 2.25zM12.75 6a.75.75 0 00-1.5 0v.816a3.836 3.836 0 00-1.72.756c-.712.566-1.112 1.35-1.112 2.178 0 .829.4 1.612 1.113 2.178.502.4 1.102.647 1.719.756v2.978a2.536 2.536 0 01-.839-.61.75.75 0 00-1.06 1.06c.593.593 1.343.95 2.15 1.04V18a.75.75 0 001.5 0v-.81a4.124 4.124 0 001.821-.749c.745-.559 1.179-1.344 1.179-2.191 0-.847-.434-1.632-1.179-2.191a4.122 4.122 0 00-1.821-.75V8.35a2.742 2.742 0 01.921.66.75.75 0 001.06-1.06c-.63-.63-1.427-1.006-2.28-1.08V6z', clipRule: 'evenodd' })
  ]);
}

function BookIcon() {
  return h('svg', { xmlns: 'http://www.w3.org/2000/svg', viewBox: '0 0 24 24', fill: 'currentColor' }, [
    h('path', { d: 'M11.25 4.533A9.707 9.707 0 006 3a9.735 9.735 0 00-3.25.555.75.75 0 00-.5.707v14.25a.75.75 0 001 .707A8.237 8.237 0 016 18.75c1.995 0 3.823.707 5.25 1.886V4.533zM12.75 20.636A8.214 8.214 0 0118 18.75c.966 0 1.89.166 2.75.47a.75.75 0 001-.708V4.262a.75.75 0 00-.5-.707A9.735 9.735 0 0018 3a9.707 9.707 0 00-5.25 1.533v16.103z' })
  ]);
}

function UserIcon() {
  return h('svg', { xmlns: 'http://www.w3.org/2000/svg', viewBox: '0 0 24 24', fill: 'currentColor' }, [
    h('path', { fillRule: 'evenodd', d: 'M7.5 6a4.5 4.5 0 119 0 4.5 4.5 0 01-9 0zM3.751 20.105a8.25 8.25 0 0116.498 0 .75.75 0 01-.437.695A18.683 18.683 0 0112 22.5c-2.786 0-5.433-.608-7.812-1.7a.75.75 0 01-.437-.695z', clipRule: 'evenodd' })
  ]);
}

import { h } from 'vue';
</script>
