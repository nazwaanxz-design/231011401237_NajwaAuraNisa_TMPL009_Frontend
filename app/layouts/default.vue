<template>
  <div class="min-h-screen flex bg-gray-100">

    <!-- Sidebar -->
    <aside class="w-64 bg-purple-700 text-white p-5">

      <h1 class="text-2xl font-bold mb-10">
        Dashboard
      </h1>

      <nav class="flex flex-col gap-3">

        <NuxtLink
          to="/"
          class="hover:bg-purple-600 p-3 rounded-xl"
        >
          Home
        </NuxtLink>

        <NuxtLink
          to="/dashboard"
          class="hover:bg-purple-600 p-3 rounded-xl"
        >
          Dashboard
        </NuxtLink>

        <NuxtLink
          to="/products"
          class="hover:bg-purple-600 p-3 rounded-xl"
        >
          Products
        </NuxtLink>

      </nav>

    </aside>

    <!-- Content -->
    <main class="flex-1 p-8">
      <slot />
    </main>

  </div>
</template>