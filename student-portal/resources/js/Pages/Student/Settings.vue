<template>
  <DashboardLayout title="Account Settings" current-route="/settings" :user="user">
    <div class="max-w-4xl mx-auto space-y-6">
      <!-- Profile Section -->
      <div class="card">
        <h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-6">Profile Information</h3>
        <div class="flex flex-col sm:flex-row gap-6">
          <!-- Profile Photo -->
          <div class="flex-shrink-0">
            <div class="relative inline-block">
              <img 
                :src="profile.avatar || 'https://ui-avatars.com/api/?name=' + user.name + '&background=3b82f6&color=fff'" 
                alt="Profile"
                class="w-32 h-32 rounded-full object-cover border-4 border-primary-100 dark:border-primary-900"
              />
              <label for="avatar-upload" class="absolute bottom-0 right-0 w-10 h-10 bg-primary-600 hover:bg-primary-700 rounded-full flex items-center justify-center cursor-pointer transition-colors shadow-lg">
                <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z" />
                </svg>
                <input id="avatar-upload" type="file" accept="image/*" class="hidden" @change="handleAvatarUpload" />
              </label>
            </div>
            <p class="text-xs text-gray-500 dark:text-gray-400 mt-2 text-center">JPG, PNG or GIF. Max 2MB.</p>
          </div>

          <!-- Profile Form -->
          <div class="flex-1 grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">First Name</label>
              <input v-model="profile.firstName" type="text" class="input-field" placeholder="John" />
            </div>
            <div>
              <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">Last Name</label>
              <input v-model="profile.lastName" type="text" class="input-field" placeholder="Doe" />
            </div>
            <div class="sm:col-span-2">
              <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">Email Address</label>
              <input v-model="profile.email" type="email" class="input-field" placeholder="john@example.com" />
            </div>
            <div>
              <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">Phone Number</label>
              <input v-model="profile.phone" type="tel" class="input-field" placeholder="+1 (555) 000-0000" />
            </div>
            <div>
              <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">Student ID</label>
              <input v-model="profile.studentId" type="text" class="input-field bg-gray-50 dark:bg-gray-800" disabled />
            </div>
            <div class="sm:col-span-2">
              <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">Bio</label>
              <textarea v-model="profile.bio" rows="3" class="input-field" placeholder="Tell us about yourself..."></textarea>
            </div>
          </div>
        </div>
        <div class="mt-6 flex justify-end">
          <button @click="saveProfile" class="btn-primary">Save Changes</button>
        </div>
      </div>

      <!-- Password Change Section -->
      <div class="card">
        <h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-6">Change Password</h3>
        <form @submit.prevent="changePassword" class="space-y-4 max-w-md">
          <div>
            <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">Current Password</label>
            <div class="relative">
              <input 
                v-model="passwordForm.current" 
                :type="showCurrentPassword ? 'text' : 'password'" 
                class="input-field pr-10" 
                placeholder="••••••••"
              />
              <button 
                type="button"
                @click="showCurrentPassword = !showCurrentPassword"
                class="absolute right-3 top-1/2 -translate-y-1/2 text-gray-400 hover:text-gray-600"
              >
                <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
                </svg>
              </button>
            </div>
          </div>
          <div>
            <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">New Password</label>
            <input v-model="passwordForm.new" type="password" class="input-field" placeholder="••••••••" />
            <p class="text-xs text-gray-500 dark:text-gray-400 mt-1">Must be at least 8 characters long.</p>
          </div>
          <div>
            <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">Confirm New Password</label>
            <input v-model="passwordForm.confirm" type="password" class="input-field" placeholder="••••••••" />
          </div>
          <div class="flex justify-end">
            <button type="submit" :disabled="!canUpdatePassword" :class="[canUpdatePassword ? 'btn-primary' : 'btn-secondary opacity-50 cursor-not-allowed']">
              Update Password
            </button>
          </div>
        </form>
      </div>

      <!-- Security Preferences -->
      <div class="card">
        <h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-6">Security Preferences</h3>
        <div class="space-y-4">
          <div class="flex items-center justify-between p-4 bg-gray-50 dark:bg-gray-700/50 rounded-xl">
            <div class="flex items-center gap-4">
              <div class="w-10 h-10 bg-blue-100 dark:bg-blue-900 rounded-lg flex items-center justify-center">
                <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6 text-blue-600 dark:text-blue-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />
                </svg>
              </div>
              <div>
                <h4 class="font-medium text-gray-900 dark:text-white">Two-Factor Authentication</h4>
                <p class="text-sm text-gray-500 dark:text-gray-400">Add an extra layer of security</p>
              </div>
            </div>
            <label class="relative inline-flex items-center cursor-pointer">
              <input v-model="security.twoFactor" type="checkbox" class="sr-only peer" />
              <div class="w-11 h-6 bg-gray-200 peer-focus:outline-none peer-focus:ring-4 peer-focus:ring-primary-300 dark:peer-focus:ring-primary-800 rounded-full peer dark:bg-gray-700 peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all dark:border-gray-600 peer-checked:bg-primary-600"></div>
            </label>
          </div>

          <div class="flex items-center justify-between p-4 bg-gray-50 dark:bg-gray-700/50 rounded-xl">
            <div class="flex items-center gap-4">
              <div class="w-10 h-10 bg-green-100 dark:bg-green-900 rounded-lg flex items-center justify-center">
                <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6 text-green-600 dark:text-green-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 7a2 2 0 012 2m4 0a6 6 0 01-7.743 5.743L11 17H9v2H7v2H4a1 1 0 01-1-1v-2.586a1 1 0 01.293-.707l5.964-5.964A6 6 0 1121 9z" />
                </svg>
              </div>
              <div>
                <h4 class="font-medium text-gray-900 dark:text-white">Email Notifications</h4>
                <p class="text-sm text-gray-500 dark:text-gray-400">Receive important updates via email</p>
              </div>
            </div>
            <label class="relative inline-flex items-center cursor-pointer">
              <input v-model="security.emailNotifications" type="checkbox" class="sr-only peer" checked />
              <div class="w-11 h-6 bg-gray-200 peer-focus:outline-none peer-focus:ring-4 peer-focus:ring-primary-300 dark:peer-focus:ring-primary-800 rounded-full peer dark:bg-gray-700 peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all dark:border-gray-600 peer-checked:bg-primary-600"></div>
            </label>
          </div>

          <div class="flex items-center justify-between p-4 bg-gray-50 dark:bg-gray-700/50 rounded-xl">
            <div class="flex items-center gap-4">
              <div class="w-10 h-10 bg-purple-100 dark:bg-purple-900 rounded-lg flex items-center justify-center">
                <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6 text-purple-600 dark:text-purple-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                </svg>
              </div>
              <div>
                <h4 class="font-medium text-gray-900 dark:text-white">Active Sessions</h4>
                <p class="text-sm text-gray-500 dark:text-gray-400">{{ sessions.length }} devices currently logged in</p>
              </div>
            </div>
            <button @click="viewSessions" class="text-sm text-primary-600 hover:text-primary-700 font-medium">
              View All
            </button>
          </div>
        </div>
      </div>

      <!-- Danger Zone -->
      <div class="card border border-red-200 dark:border-red-900">
        <h3 class="text-lg font-semibold text-red-600 dark:text-red-400 mb-4">Danger Zone</h3>
        <p class="text-sm text-gray-600 dark:text-gray-400 mb-4">Once you delete your account, there is no going back. Please be certain.</p>
        <button @click="confirmDelete" class="px-4 py-2 bg-red-600 hover:bg-red-700 text-white rounded-lg transition-colors font-medium">
          Delete Account
        </button>
      </div>
    </div>
  </DashboardLayout>
</template>

<script setup>
import DashboardLayout from '@/Layouts/DashboardLayout.vue';
import { ref, computed } from 'vue';

const user = {
  name: 'John Doe',
  email: 'john.doe@university.edu',
  avatar: 'https://ui-avatars.com/api/?name=John+Doe&background=3b82f6&color=fff'
};

const profile = ref({
  firstName: 'John',
  lastName: 'Doe',
  email: 'john.doe@university.edu',
  phone: '+1 (555) 123-4567',
  studentId: 'STU-2021-001234',
  bio: 'Computer Science student passionate about web development and AI.',
  avatar: null
});

const passwordForm = ref({
  current: '',
  new: '',
  confirm: ''
});

const showCurrentPassword = ref(false);

const canUpdatePassword = computed(() => {
  return passwordForm.value.current && 
         passwordForm.value.new.length >= 8 && 
         passwordForm.value.new === passwordForm.value.confirm;
});

const security = ref({
  twoFactor: false,
  emailNotifications: true
});

const sessions = [
  { device: 'Chrome on Windows', location: 'New York, USA', lastActive: 'Now' },
  { device: 'Safari on iPhone', location: 'New York, USA', lastActive: '2 hours ago' }
];

function handleAvatarUpload(event) {
  const file = event.target.files[0];
  if (file) {
    if (file.size > 2 * 1024 * 1024) {
      alert('File size must be less than 2MB');
      return;
    }
    const reader = new FileReader();
    reader.onload = (e) => {
      profile.value.avatar = e.target.result;
    };
    reader.readAsDataURL(file);
  }
}

function saveProfile() {
  alert('Profile saved successfully!');
}

function changePassword() {
  if (!canUpdatePassword.value) return;
  alert('Password updated successfully!');
  passwordForm.value = { current: '', new: '', confirm: '' };
}

function viewSessions() {
  alert('Active sessions:\n' + sessions.map(s => `- ${s.device} (${s.location}) - ${s.lastActive}`).join('\n'));
}

function confirmDelete() {
  if (confirm('Are you sure you want to delete your account? This action cannot be undone.')) {
    alert('Account deletion initiated. Please contact support to complete this process.');
  }
}
</script>
