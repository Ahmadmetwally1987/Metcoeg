<script setup>
const menuitems = [
  {
    title: "Get Quote",
    url: "mailto:Info@Metco-eg.com",
  },
  {
    title: "Contact",
    url: "tel:010-444-88-633",
  },
];
</script>

<template>
  <Container>
    <header class="flex flex-row flex-wrap items-center justify-between my-4 gap-x-6 gap-y-4">
      <div class="flex items-center justify-between">
        <a href="/" class="text-2xl font-bold text-zinc-800">
          <span class="text-orange-500">🔥</span> METCO
        </a>
      </div>
      <nav class="flex w-auto">
        <ul class="flex flex-row gap-3 text-sm">
          <li v-for="item of menuitems">
            <a :href="item.url" class="flex px-3 py-2 text-orange-600 border border-orange-300 rounded-sm hover:text-orange-800 hover:bg-orange-50">
              {{ item.title }}
            </a>
          </li>
        </ul>
      </nav>
    </header>
  </Container>
</template>
