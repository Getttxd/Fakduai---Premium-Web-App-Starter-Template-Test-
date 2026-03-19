<script setup lang="ts">
import { ref, reactive } from 'vue'
import avatar1 from '@images/avatars/avatar-1.png'
import { useSEO } from '@/composables/useSEO'

// Configure SEO for this page
useSEO({
  title: 'My Profile - Admin Dashboard',
  description: 'View and edit your user profile information, personal details, and account settings.',
  keywords: ['profile', 'account', 'user', 'settings', 'dashboard'],
})

const isEditing = ref(false)
const isSaving = ref(false)

const profileData = reactive({
  firstName: 'John',
  lastName: 'Doe',
  email: 'john.doe@example.com',
  phone: '+1 (555) 123-4567',
  company: 'Fakduai Inc.',
  location: 'San Francisco, CA',
  bio: 'Passionate about creating amazing user experiences and building great products.',
  role: 'Admin',
  joinDate: '2023-01-15',
})

const formData = reactive({ ...profileData })

const startEditing = () => {
  isEditing.value = true
  Object.assign(formData, profileData)
}

const cancelEditing = () => {
  isEditing.value = false
}

const saveProfile = async () => {
  isSaving.value = true
  try {
    // Simulate API call
    await new Promise(resolve => setTimeout(resolve, 1000))
    Object.assign(profileData, formData)
    isEditing.value = false
    console.log('Profile saved:', profileData)
  } finally {
    isSaving.value = false
  }
}
</script>

<template>
  <div class="profile-page">
    <!-- Header -->
    <div class="mb-8">
      <h1 class="text-3xl font-bold mb-2">My Profile</h1>
      <p class="text-gray-600">Manage your personal information and account settings</p>
    </div>

    <!-- Profile Avatar Card -->
    <VCard class="mb-6">
      <VCardText class="pt-6">
        <div class="flex flex-col items-center gap-4 mb-6">
          <VAvatar :image="avatar1" size="120" />
          <div class="text-center">
            <h2 class="text-xl font-bold">
              {{ profileData.firstName }} {{ profileData.lastName }}
            </h2>
            <VChip size="small" color="primary" variant="tonal">
              {{ profileData.role }}
            </VChip>
          </div>
        </div>
      </VCardText>
    </VCard>

    <!-- Profile Information Card -->
    <VCard class="mb-6">
      <VCardTitle class="d-flex justify-space-between align-center">
        <span>Personal Information</span>
        <div v-if="!isEditing" class="flex gap-2">
          <VBtn
            size="small"
            color="primary"
            @click="startEditing"
          >
            Edit Profile
          </VBtn>
        </div>
      </VCardTitle>
      <VDivider />
      <VCardText class="pt-6">
        <div v-if="!isEditing" class="space-y-6">
          <!-- Display Mode -->
          <div class="grid grid-cols-2 gap-6">
            <div>
              <p class="text-sm text-gray-500 mb-1">First Name</p>
              <p class="text-base font-medium">{{ profileData.firstName }}</p>
            </div>
            <div>
              <p class="text-sm text-gray-500 mb-1">Last Name</p>
              <p class="text-base font-medium">{{ profileData.lastName }}</p>
            </div>
            <div>
              <p class="text-sm text-gray-500 mb-1">Email</p>
              <p class="text-base font-medium">{{ profileData.email }}</p>
            </div>
            <div>
              <p class="text-sm text-gray-500 mb-1">Phone</p>
              <p class="text-base font-medium">{{ profileData.phone }}</p>
            </div>
            <div>
              <p class="text-sm text-gray-500 mb-1">Company</p>
              <p class="text-base font-medium">{{ profileData.company }}</p>
            </div>
            <div>
              <p class="text-sm text-gray-500 mb-1">Location</p>
              <p class="text-base font-medium">{{ profileData.location }}</p>
            </div>
          </div>

          <div>
            <p class="text-sm text-gray-500 mb-1">Bio</p>
            <p class="text-base">{{ profileData.bio }}</p>
          </div>

          <VDivider />

          <div class="grid grid-cols-2 gap-6">
            <div>
              <p class="text-sm text-gray-500 mb-1">Role</p>
              <p class="text-base font-medium">{{ profileData.role }}</p>
            </div>
            <div>
              <p class="text-sm text-gray-500 mb-1">Join Date</p>
              <p class="text-base font-medium">{{ profileData.joinDate }}</p>
            </div>
          </div>
        </div>

        <div v-else class="space-y-4">
          <!-- Edit Mode -->
          <div class="grid grid-cols-2 gap-4">
            <VTextField
              v-model="formData.firstName"
              label="First Name"
              outlined
              dense
            />
            <VTextField
              v-model="formData.lastName"
              label="Last Name"
              outlined
              dense
            />
          </div>

          <VTextField
            v-model="formData.email"
            label="Email"
            type="email"
            outlined
            dense
          />

          <VTextField
            v-model="formData.phone"
            label="Phone"
            outlined
            dense
          />

          <div class="grid grid-cols-2 gap-4">
            <VTextField
              v-model="formData.company"
              label="Company"
              outlined
              dense
            />
            <VTextField
              v-model="formData.location"
              label="Location"
              outlined
              dense
            />
          </div>

          <VTextarea
            v-model="formData.bio"
            label="Bio"
            outlined
            dense
            rows="4"
          />

          <!-- Action Buttons -->
          <div class="flex gap-3 pt-4">
            <VBtn
              color="primary"
              :loading="isSaving"
              @click="saveProfile"
            >
              Save Changes
            </VBtn>
            <VBtn
              variant="outlined"
              @click="cancelEditing"
            >
              Cancel
            </VBtn>
          </div>
        </div>
      </VCardText>
    </VCard>
  </div>
</template>

<style scoped>
.profile-page {
  padding: 1.5rem;
}

.space-y-4 > div + div {
  margin-top: 1rem;
}

.space-y-6 > div + div {
  margin-top: 1.5rem;
}

.grid {
  display: grid;
}

.grid-cols-2 {
  grid-template-columns: repeat(2, minmax(0, 1fr));
}

@media (max-width: 768px) {
  .grid-cols-2 {
    grid-template-columns: 1fr;
  }
}
</style>
