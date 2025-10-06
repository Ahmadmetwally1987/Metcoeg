<script setup>
const props = defineProps({
  title: String,
  description: String,
  buttons: Array,
  contact: Object
});
</script>

<template>
  <div
    class="flex flex-col items-center px-10 py-10 mx-auto mb-20 text-center border-2 border-orange-500 border-dashed rounded-lg sm:px-20 sm:py-20">
    <h2 class="text-4xl font-bold text-balance text-zinc-800 sm:text-5xl" v-if="title">{{ title }}</h2>
    <p class="mt-4 text-lg text-zinc-600 sm:text-xl" v-if="description">
      {{ description }}
    </p>
    
    <!-- Contact Information -->
    <div v-if="contact" class="mt-8 p-6 bg-gradient-to-r from-orange-50 to-yellow-50 rounded-lg border border-orange-200">
      <div class="flex flex-col gap-4 text-lg text-zinc-700">
        <div v-if="contact.email" class="flex items-center justify-center gap-2">
          <span class="font-semibold">Email:</span>
          <a :href="`mailto:${contact.email}`" class="text-orange-600 hover:text-orange-800">{{ contact.email }}</a>
        </div>
        <div v-if="contact.phones" class="flex flex-col items-center gap-1">
          <span class="font-semibold">Mobile:</span>
          <div class="flex flex-col gap-1">
            <a v-for="phone in contact.phones" :key="phone" :href="`tel:${phone}`" class="text-orange-600 hover:text-orange-800">{{ phone }}</a>
          </div>
        </div>
        <div v-if="contact.location" class="flex items-center justify-center gap-2">
          <span class="font-semibold">Location:</span>
          <span class="text-zinc-700">{{ contact.location }}</span>
        </div>
      </div>
    </div>

    <div class="flex flex-wrap gap-4 mt-8">
      <div v-for="button of buttons">
        <NuxtLink v-if="button.label && button.url" :href="button.url"
          class="inline-flex px-6 py-3 text-white duration-300 bg-orange-600 rounded-sm hover:bg-orange-800 transition-color">
          {{ button.label }}</NuxtLink>
      </div>
    </div>
  </div>
</template>
