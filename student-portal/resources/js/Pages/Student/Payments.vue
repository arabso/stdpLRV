<template>
  <DashboardLayout title="Payment History" current-route="/payments" :user="user">
    <!-- Summary Cards -->
    <div class="grid grid-cols-1 sm:grid-cols-3 gap-6 mb-8">
      <div class="card bg-gradient-to-br from-green-500 to-green-600 text-white">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-green-100 text-sm">Total Paid</p>
            <p class="text-3xl font-bold mt-2">${{ stats.totalPaid.toLocaleString() }}</p>
            <p class="text-green-100 text-xs mt-1">This Academic Year</p>
          </div>
          <div class="w-14 h-14 bg-white/20 rounded-full flex items-center justify-center">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-7 h-7" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
          </div>
        </div>
      </div>

      <div class="card bg-gradient-to-br from-orange-500 to-orange-600 text-white">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-orange-100 text-sm">Pending</p>
            <p class="text-3xl font-bold mt-2">${{ stats.pending.toLocaleString() }}</p>
            <p class="text-orange-100 text-xs mt-1">Due by {{ stats.dueDate }}</p>
          </div>
          <div class="w-14 h-14 bg-white/20 rounded-full flex items-center justify-center">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-7 h-7" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
          </div>
        </div>
      </div>

      <div class="card bg-gradient-to-br from-blue-500 to-blue-600 text-white">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-blue-100 text-sm">Next Payment</p>
            <p class="text-3xl font-bold mt-2">${{ stats.nextPayment.toLocaleString() }}</p>
            <p class="text-blue-100 text-xs mt-1">Installment {{ stats.currentInstallment }}/4</p>
          </div>
          <div class="w-14 h-14 bg-white/20 rounded-full flex items-center justify-center">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-7 h-7" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2" />
            </svg>
          </div>
        </div>
      </div>
    </div>

    <!-- Filters and Actions -->
    <div class="card mb-6">
      <div class="flex flex-col sm:flex-row gap-4 items-center justify-between">
        <div class="flex flex-wrap gap-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">Filter by Status</label>
            <select v-model="filters.status" class="input-field">
              <option value="">All Status</option>
              <option value="paid">Paid</option>
              <option value="pending">Pending</option>
              <option value="failed">Failed</option>
            </select>
          </div>
          <div>
            <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">Year</label>
            <select v-model="filters.year" class="input-field">
              <option value="">All Years</option>
              <option value="2024">2024</option>
              <option value="2023">2023</option>
              <option value="2022">2022</option>
            </select>
          </div>
        </div>
        <button @click="makePayment" class="btn-primary flex items-center gap-2 mt-6 sm:mt-0">
          <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6m0 0v6m0-6h6m-6 0H6" />
          </svg>
          Make Payment
        </button>
      </div>
    </div>

    <!-- Payments Table -->
    <div class="card overflow-hidden">
      <DataTable :columns="tableColumns" :data="filteredPayments">
        <template #cell-reference="{ value }">
          <span class="font-mono text-sm text-gray-600 dark:text-gray-400">{{ value }}</span>
        </template>
        <template #cell-description="{ value }">
          <div>
            <p class="font-medium text-gray-900 dark:text-white">{{ value.title }}</p>
            <p class="text-xs text-gray-500 dark:text-gray-400">{{ value.subtitle }}</p>
          </div>
        </template>
        <template #cell-amount="{ value }">
          <span class="font-semibold text-gray-900 dark:text-white">${{ value.toLocaleString() }}</span>
        </template>
        <template #cell-date="{ value }">
          <span class="text-gray-600 dark:text-gray-400">{{ formatDate(value) }}</span>
        </template>
        <template #cell-status="{ value }">
          <span :class="getStatusBadge(value)">
            <span class="w-2 h-2 mr-1 inline-block rounded-full" :class="getStatusDotColor(value)"></span>
            {{ value }}
          </span>
        </template>
        <template #actions="{ row }">
          <div class="flex items-center justify-end gap-2">
            <button 
              @click="downloadReceipt(row)"
              :disabled="row.status !== 'Paid'"
              class="p-2 text-primary-600 hover:bg-primary-50 dark:hover:bg-primary-900/20 rounded-lg disabled:opacity-50 disabled:cursor-not-allowed transition-colors"
              title="Download Receipt"
            >
              <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
              </svg>
            </button>
            <button 
              @click="viewDetails(row)"
              class="p-2 text-gray-600 hover:bg-gray-100 dark:hover:bg-gray-700 rounded-lg transition-colors"
              title="View Details"
            >
              <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
              </svg>
            </button>
          </div>
        </template>
      </DataTable>
    </div>

    <!-- Payment Methods Info -->
    <div class="mt-6 card">
      <h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-4">Accepted Payment Methods</h3>
      <div class="grid grid-cols-2 sm:grid-cols-4 gap-4">
        <div class="flex items-center gap-3 p-4 bg-gray-50 dark:bg-gray-700/50 rounded-xl">
          <div class="w-10 h-10 bg-blue-100 dark:bg-blue-900 rounded-lg flex items-center justify-center">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6 text-blue-600 dark:text-blue-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 10h18M7 15h1m4 0h1m-7 4h12a3 3 0 003-3V8a3 3 0 00-3-3H6a3 3 0 00-3 3v8a3 3 0 003 3z" />
            </svg>
          </div>
          <span class="text-sm font-medium text-gray-700 dark:text-gray-300">Credit/Debit Card</span>
        </div>
        <div class="flex items-center gap-3 p-4 bg-gray-50 dark:bg-gray-700/50 rounded-xl">
          <div class="w-10 h-10 bg-green-100 dark:bg-green-900 rounded-lg flex items-center justify-center">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6 text-green-600 dark:text-green-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7h12m0 0l-4-4m4 4l-4 4m0 6H4m0 0l4 4m-4-4l4-4" />
            </svg>
          </div>
          <span class="text-sm font-medium text-gray-700 dark:text-gray-300">Bank Transfer</span>
        </div>
        <div class="flex items-center gap-3 p-4 bg-gray-50 dark:bg-gray-700/50 rounded-xl">
          <div class="w-10 h-10 bg-purple-100 dark:bg-purple-900 rounded-lg flex items-center justify-center">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6 text-purple-600 dark:text-purple-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 9V7a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2m2 4h10a2 2 0 002-2v-6a2 2 0 00-2-2H9a2 2 0 00-2 2v6a2 2 0 002 2zm7-5a2 2 0 11-4 0 2 2 0 014 0z" />
            </svg>
          </div>
          <span class="text-sm font-medium text-gray-700 dark:text-gray-300">Mobile Payment</span>
        </div>
        <div class="flex items-center gap-3 p-4 bg-gray-50 dark:bg-gray-700/50 rounded-xl">
          <div class="w-10 h-10 bg-orange-100 dark:bg-orange-900 rounded-lg flex items-center justify-center">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6 text-orange-600 dark:text-orange-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4" />
            </svg>
          </div>
          <span class="text-sm font-medium text-gray-700 dark:text-gray-300">Cash at Office</span>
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

const stats = {
  totalPaid: 8500,
  pending: 1250,
  dueDate: 'Jan 15, 2025',
  nextPayment: 1250,
  currentInstallment: 3
};

const filters = ref({
  status: '',
  year: ''
});

const tableColumns = ['Reference', 'Description', 'Amount', 'Date', 'Status'];

const payments = [
  { reference: 'PAY-2024-001234', description: { title: 'Tuition Fee - Fall 2024', subtitle: 'Semester tuition payment' }, amount: 3000, date: '2024-09-01', status: 'Paid', year: '2024' },
  { reference: 'PAY-2024-001567', description: { title: 'Tuition Fee - Spring 2024', subtitle: 'Semester tuition payment' }, amount: 3000, date: '2024-01-15', status: 'Paid', year: '2024' },
  { reference: 'PAY-2024-002103', description: { title: 'Lab Fee', subtitle: 'Computer lab access fee' }, amount: 250, date: '2024-09-05', status: 'Paid', year: '2024' },
  { reference: 'PAY-2024-002456', description: { title: 'Library Fee', subtitle: 'Annual library membership' }, amount: 150, date: '2024-09-05', status: 'Paid', year: '2024' },
  { reference: 'PAY-2024-003001', description: { title: 'Tuition Installment 3', subtitle: 'Fall 2024 installment' }, amount: 1250, date: '2024-12-01', status: 'Pending', year: '2024' },
  { reference: 'PAY-2023-004521', description: { title: 'Tuition Fee - Fall 2023', subtitle: 'Semester tuition payment' }, amount: 2850, date: '2023-09-01', status: 'Paid', year: '2023' },
  { reference: 'PAY-2023-004890', description: { title: 'Tuition Fee - Spring 2023', subtitle: 'Semester tuition payment' }, amount: 2850, date: '2023-01-15', status: 'Paid', year: '2023' },
  { reference: 'PAY-2023-005123', description: { title: 'Registration Fee', subtitle: 'Course registration' }, amount: 100, date: '2023-08-20', status: 'Paid', year: '2023' },
  { reference: 'PAY-2022-006789', description: { title: 'Tuition Fee - Fall 2022', subtitle: 'Semester tuition payment' }, amount: 2700, date: '2022-09-01', status: 'Paid', year: '2022' }
];

const filteredPayments = computed(() => {
  return payments.filter(p => {
    if (filters.value.status && p.status.toLowerCase() !== filters.value.status.toLowerCase()) return false;
    if (filters.value.year && p.year !== filters.value.year) return false;
    return true;
  });
});

function getStatusBadge(status) {
  const badges = {
    'Paid': 'badge-success',
    'Pending': 'badge-warning',
    'Failed': 'badge-danger'
  };
  return badges[status] || 'badge-info';
}

function getStatusDotColor(status) {
  const colors = {
    'Paid': 'bg-green-500',
    'Pending': 'bg-yellow-500',
    'Failed': 'bg-red-500'
  };
  return colors[status] || 'bg-gray-500';
}

function formatDate(dateString) {
  const date = new Date(dateString);
  return date.toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' });
}

function downloadReceipt(payment) {
  alert(`Downloading receipt for ${payment.reference}`);
}

function viewDetails(payment) {
  alert(`Viewing details for ${payment.reference}`);
}

function makePayment() {
  alert('Redirecting to payment gateway...');
}
</script>
