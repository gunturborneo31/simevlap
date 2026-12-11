<template>
  <table class="r2-table">
    <thead>
      <tr>
        <th rowspan="2" class="w-[2px] px-2">No</th>
        <th rowspan="2" class="capitalize">{{ entityLabel }}</th>
        <th rowspan="2" class="px-7">Program/Kegiatan/Sub Kegiatan</th>
        <th class="px-7">RKPD/Renja (Tahun {{ tahun }})</th>
        <th class="px-7">APBD (Tahun {{ tahun }})</th>
        <th rowspan="2" class="px-7">Status Konsistensi RKPD/Renja - APBD</th>
      </tr>
      <tr>
        <th>Indikator</th>
        <th>Indikator</th>
      </tr>
      <tr>
        <th v-for="n in 6" :key="n">({{ n }})</th>
      </tr>
    </thead>
    <tbody>
      <template v-for="group in data.groups" :key="group.no">
        <template v-for="(item, iIndex) in group.items" :key="iIndex">
          <tr v-for="(line, lIndex) in item.lines" :key="lIndex" :class="rowClass[item.level]">
            <template v-if="iIndex === 0 && lIndex === 0">
              <td :rowspan="lineCount(group)">{{ group.no }}</td>
              <td :rowspan="lineCount(group)" class="text-left">{{ group.entitas }}</td>
            </template>
            <td v-if="lIndex === 0" :rowspan="item.lines.length" class="min-w-[260px] text-left" :class="[indentClass[item.level], bgClass[item.level]]">
              <span class="text-gray-500">{{ item.kode }}</span> {{ item.nama }}
            </td>
            <td class="min-w-[250px] text-left" :class="bgClass[item.level]">{{ line.rkpd?.indikator ?? 'Tidak Ada' }}</td>
            <td class="min-w-[250px] text-left" :class="bgClass[item.level]">{{ line.apbd?.indikator ?? 'Tidak Ada' }}</td>
            <td :class="[line.status === 'Sama' ? 'text-green-700' : 'text-red-600', bgClass[item.level]]">{{ line.status }}</td>
          </tr>
        </template>
      </template>
      <tr v-if="!data.groups.length">
        <td colspan="6">Tidak ada data yang ditemukan.</td>
      </tr>
    </tbody>
    <tfoot v-if="data.groups.length" class="font-semibold">
      <tr>
        <td colspan="5" class="text-right">Jumlah Konsisten</td>
        <td class="text-green-700">{{ totals.konsisten }}</td>
      </tr>
      <tr>
        <td colspan="5" class="text-right">Jumlah Inkonsisten</td>
        <td class="text-red-600">{{ totals.inkonsisten }}</td>
      </tr>
    </tfoot>
  </table>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
  data: { type: Object, required: true },
  entityLabel: { type: String, required: true },
  tahun: { type: Number, default: null },
});

const rowClass = { program: 'font-semibold', kegiatan: '', sub_kegiatan: 'text-gray-700' };
const indentClass = { program: '', kegiatan: 'pl-4', sub_kegiatan: 'pl-8' };
// Warna baris per level: program hijau muda, kegiatan kuning muda, sub kegiatan putih.
// Kolom No dan entitas (rowspan) tidak diwarnai agar tidak ikut warna program pertama.
const bgClass = { program: 'bg-[#e2f0d9]', kegiatan: 'bg-[#fff2cc]', sub_kegiatan: 'bg-white' };

const lineCount = (group) => group.items.reduce((sum, item) => sum + item.lines.length, 0);

// Akumulasi seluruh level: baris "Sama" = konsisten, selainnya inkonsisten.
const totals = computed(() => {
  const result = { konsisten: 0, inkonsisten: 0 };
  props.data.groups.forEach((group) =>
    group.items.forEach((item) =>
      item.lines.forEach((line) => {
        if (line.status === 'Sama') result.konsisten++;
        else result.inkonsisten++;
      }),
    ),
  );
  return result;
});
</script>
