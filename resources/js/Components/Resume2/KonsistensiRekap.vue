<template>
  <table class="r2-table">
    <thead>
      <tr>
        <th class="w-[2px] px-2">No</th>
        <th class="px-7">Uraian</th>
        <th class="px-7">Jumlah Konsisten</th>
        <th class="px-7">Jumlah Inkonsisten</th>
        <th class="px-7">Total</th>
        <th class="px-7">Persentase Konsisten</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(row, index) in rows" :key="row.label">
        <td>{{ index + 1 }}</td>
        <td class="text-left">{{ row.label }}</td>
        <td class="font-semibold text-green-700">{{ row.konsisten }}</td>
        <td class="font-semibold text-red-600">{{ row.inkonsisten }}</td>
        <td>{{ row.konsisten + row.inkonsisten }}</td>
        <td>{{ persen(row) }}</td>
      </tr>
    </tbody>
  </table>
</template>

<script setup>
defineProps({
  // [{ label, konsisten, inkonsisten }]
  rows: { type: Array, required: true },
});

function persen({ konsisten, inkonsisten }) {
  const total = konsisten + inkonsisten;
  if (!total) return '-';
  return `${((konsisten / total) * 100).toLocaleString('id-ID', { maximumFractionDigits: 2 })}%`;
}
</script>
