<template>
  <table class="r2-table">
    <thead>
      <tr>
        <th rowspan="2" class="w-[2px] px-2">No</th>
        <th rowspan="2">Bidang Urusan / Perangkat Daerah</th>
        <th rowspan="2" class="px-7">Program/Kegiatan/Sub Kegiatan</th>
        <th class="px-7">RKPD/Renja (Tahun {{ tahun }})</th>
        <th class="px-7">APBD (Tahun {{ tahun }})</th>
        <th colspan="2" class="px-7">Konsistensi RKPD/Renja - APBD</th>
        <th colspan="2" class="px-7">Konsistensi RPJMD - RKPD/Renja</th>
        <th colspan="2" class="px-7">Konsistensi Renstra - RKPD/Renja</th>
      </tr>
      <tr>
        <th>Pagu Anggaran</th>
        <th>Pagu Anggaran</th>
        <template v-for="key in selisihKeys" :key="key">
          <th>Selisih Pagu Anggaran</th>
          <th>Status</th>
        </template>
      </tr>
      <tr>
        <th v-for="n in 11" :key="n">({{ n }})</th>
      </tr>
    </thead>
    <tbody>
      <template v-for="group in data.groups" :key="group.no">
        <tr v-for="(line, index) in group.lines" :key="index" :class="rowClass[line.level]">
          <template v-if="index === 0">
            <td :rowspan="group.lines.length">{{ group.no }}</td>
            <td :rowspan="group.lines.length" class="text-left">{{ group.entitas }}</td>
          </template>
          <td class="text-left" :class="indentClass[line.level]">
            <span class="text-gray-500">{{ line.kode }}</span> {{ line.nama }}
          </td>
          <td><RupiahCell :value="line.rkpd" /></td>
          <td><RupiahCell :value="line.apbd" /></td>
          <template v-for="key in selisihKeys" :key="key">
            <template v-if="line.selisih[key] === null">
              <td>-</td>
              <td>-</td>
            </template>
            <template v-else>
              <td><RupiahCell :value="line.selisih[key]" /></td>
              <td :class="line.selisih[key] === 0 ? 'text-green-700' : 'text-red-600'">
                {{ line.selisih[key] === 0 ? 'Sama' : 'Tidak Sama' }}
              </td>
            </template>
          </template>
        </tr>
      </template>
    </tbody>
    <tfoot v-if="data.groups.length" class="font-semibold">
      <tr v-for="row in footerRows" :key="row.key">
        <td colspan="5" class="text-right">{{ row.label }}</td>
        <template v-for="key in selisihKeys" :key="key">
          <td></td>
          <td :class="row.class">{{ totals[key][row.key] }}</td>
        </template>
      </tr>
    </tfoot>
  </table>
</template>

<script setup>
import { computed } from 'vue';
import RupiahCell from './RupiahCell.vue';

const props = defineProps({
  data: { type: Object, required: true },
  entityLabel: { type: String, default: '' },
  tahun: { type: Number, default: null },
});

const selisihKeys = ['rkpd_apbd', 'rpjmd_rkpd', 'renstra_rkpd'];
const rowClass = { program: 'font-semibold', kegiatan: '', sub_kegiatan: 'text-gray-700' };
const indentClass = { program: '', kegiatan: 'pl-4', sub_kegiatan: 'pl-8' };

const footerRows = [
  { key: 'konsisten', label: 'Jumlah Konsisten', class: 'text-green-700' },
  { key: 'inkonsisten', label: 'Jumlah Inkonsisten', class: 'text-red-600' },
];

// Jumlah baris "Sama" (selisih 0) dan "Tidak Sama" per pembanding; baris tanpa pembanding (null) tidak dihitung.
const totals = computed(() => {
  const result = Object.fromEntries(selisihKeys.map((key) => [key, { konsisten: 0, inkonsisten: 0 }]));
  props.data.groups.forEach((group) =>
    group.lines.forEach((line) =>
      selisihKeys.forEach((key) => {
        const value = line.selisih?.[key];
        if (value === null || value === undefined) return;
        result[key][value === 0 ? 'konsisten' : 'inkonsisten']++;
      }),
    ),
  );
  return result;
});
</script>
