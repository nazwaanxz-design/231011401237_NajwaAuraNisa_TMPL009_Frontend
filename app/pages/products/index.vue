<script setup>
const products = ref([
  {
    id: 1,
    name: "Laptop",
    price: 12000000
  },
  {
    id: 2,
    name: "Mouse",
    price: 150000
  },
  {
    id: 3,
    name: "Keyboard",
    price: 350000
  }
])
</script>

<template>
  <div>

    <div class="flex justify-between items-center mb-5">

      <h1 class="text-3xl font-bold text-black">
        Products
      </h1>

      <button
        class="bg-purple-700 hover:bg-purple-800 text-white px-4 py-2 rounded-xl"
      >
        Tambah Product
      </button>

    </div>

    <div class="bg-white rounded-2xl shadow p-5">

      <table class="w-full text-black">

        <thead>
          <tr class="border-b">

            <th class="text-left py-3 text-gray-700">
              ID
            </th>

            <th class="text-left py-3 text-gray-700">
              Nama
            </th>

            <th class="text-left py-3 text-gray-700">
              Harga
            </th>

          </tr>
        </thead>

        <tbody>

          <tr
            v-for="product in products"
            :key="product.id"
            class="border-b hover:bg-gray-100"
          >

            <td class="py-3">
              {{ product.id }}
            </td>

            <td class="py-3 font-medium">
              {{ product.name }}
            </td>

            <td class="py-3">
              Rp {{ product.price }}
            </td>

          </tr>

        </tbody>

      </table>

    </div>

  </div>
</template>