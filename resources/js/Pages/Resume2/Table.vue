<template>
  <AppLayout title="Resume" :breadcrumbs="breadcrumbs" :subtitle="description">
    <div class="mb-4 flex flex-col gap-3 lg:flex-row lg:items-end lg:justify-end">
      <div v-for="filter in filterOptions" :key="filter.name" class="w-full lg:w-auto lg:min-w-[220px]">
        <label :for="`r2-filter-${filter.name}`" class="mb-1 block text-xs font-medium text-gray-900">{{ filter.label }}</label>
        <select
          :id="`r2-filter-${filter.name}`"
          class="r2-select"
          :value="filters[filter.name]"
          @change="applyFilter(filter.param, $event.target.value)"
        >
          <option v-for="option in filter.options" :key="option.value" :value="option.value">{{ option.label }}</option>
        </select>
      </div>
      <button v-if="canExport" type="button" class="r2-btn-primary h-[38px]" @click="exportExcel">Excel</button>
    </div>

    <div v-if="rekapRows.length" class="mb-4">
      <h3 class="mb-2 text-sm font-semibold text-gray-900">Rekapitulasi Konsistensi</h3>
      <div ref="rekapWrapper" class="overflow-x-auto rounded-xl border border-gray-200 bg-white">
        <KonsistensiRekap :rows="rekapRows" />
      </div>
    </div>

    <div ref="tableWrapper" class="overflow-x-auto rounded-xl border border-gray-200 bg-white">
      <component :is="tableView.component" v-bind="tableView.props" :data="data" @show-list="openList" />
    </div>

    <ListModal :show="modal.show" :title="modal.title" :items="modal.items" @close="modal.show = false" />
  </AppLayout>
</template>

<script setup>
import { computed, reactive, ref } from 'vue';
import { router } from '@inertiajs/vue3';
import AppLayout from '@/Layouts/AppLayout.vue';
import ListModal from '@/Components/Resume2/ListModal.vue';
import KonsistensiRekap from '@/Components/Resume2/KonsistensiRekap.vue';
import JumlahTable from '@/Components/Resume2/JumlahTable.vue';
import RpjmdRkpdIndikatorTable from '@/Components/Resume2/RpjmdRkpdIndikatorTable.vue';
import RpjmdRkpdPaguTable from '@/Components/Resume2/RpjmdRkpdPaguTable.vue';
import RkpdApbdIndikatorTable from '@/Components/Resume2/RkpdApbdIndikatorTable.vue';
import RkpdApbdPaguTable from '@/Components/Resume2/RkpdApbdPaguTable.vue';
import RkpdApbdIndikatorGabunganTable from '@/Components/Resume2/RkpdApbdIndikatorGabunganTable.vue';
import HasilTujuanSasaranTable from '@/Components/Resume2/HasilTujuanSasaranTable.vue';
import HasilProgramAksiTable from '@/Components/Resume2/HasilProgramAksiTable.vue';
import HasilProgramPrioritasTable from '@/Components/Resume2/HasilProgramPrioritasTable.vue';
import HasilRealisasiTable from '@/Components/Resume2/HasilRealisasiTable.vue';
import HasilEvaluasiRkpdTable from '@/Components/Resume2/HasilEvaluasiRkpdTable.vue';
import HasilEvaluasiRenjaTable from '@/Components/Resume2/HasilEvaluasiRenjaTable.vue';
import RekapPermasalahanTable from '@/Components/Resume2/RekapPermasalahanTable.vue';

const props = defineProps({
  breadcrumbs: { type: Array, required: true },
  section: { type: String, required: true },
  tabel: { type: Number, required: true },
  description: { type: String, default: '' },
  filters: { type: Object, required: true },
  filterOptions: { type: Array, required: true },
  canExport: { type: Boolean, default: false },
  data: { type: Object, required: true },
});

const tableWrapper = ref(null);
const rekapWrapper = ref(null);
const modal = reactive({ show: false, title: '', items: [] });

const tahun = computed(() => props.filters.tahun);
const entityLabel = computed(() => (props.filters.filter === 'perangkat-daerah' ? 'Perangkat Daerah' : 'Bidang Urusan'));
const levelLabels = ['Program', 'Kegiatan', 'Sub Kegiatan'];

// Pilih komponen tabel beserta props-nya berdasarkan bagian dan nomor tabel.
const tableView = computed(() => {
  const t = props.tabel;
  const common = { tahun: tahun.value, entityLabel: entityLabel.value };

  switch (props.section) {
    case 'konsistensi-rpjmd-rkpd': {
      if (t <= 2) {
        return {
          component: JumlahTable,
          props: {
            ...common,
            unit: t === 1 ? 'Program' : 'Indikator Program',
            documents: [
              { key: 'rpjmd', label: 'RPJMD (2021-2026)' },
              { key: 'renstra', label: `Renstra (Tahun ${tahun.value})` },
              { key: 'rkpd', label: `RKPD/Renja (Tahun ${tahun.value})` },
            ],
            comparisons: [
              { key: 'rpjmd_renstra', label: 'Konsistensi RPJMD - Renstra' },
              { key: 'rpjmd_rkpd', label: 'Konsistensi RPJMD - RKPD/Renja' },
              { key: 'renstra_rkpd', label: 'Status Konsistensi Renstra - RKPD/Renja' },
            ],
          },
        };
      }
      return { component: t === 3 ? RpjmdRkpdIndikatorTable : RpjmdRkpdPaguTable, props: common };
    }
    case 'konsistensi-keg-rkpd-apbd': {
      if (t <= 3) {
        return {
          component: JumlahTable,
          props: {
            ...common,
            unit: levelLabels[t - 1],
            documents: [
              { key: 'rkpd', label: `RKPD/Renja (Tahun ${tahun.value})` },
              { key: 'apbd', label: `APBD (Tahun ${tahun.value})` },
            ],
            comparisons: [{ key: 'rkpd_apbd', label: 'Konsistensi RKPD/Renja - APBD' }],
          },
        };
      }
      if (t <= 9) {
        return {
          component: RkpdApbdIndikatorTable,
          props: { ...common, unit: levelLabels[(t - 4) % 3], withTarget: t >= 7 },
        };
      }
      if (t === 11) return { component: RkpdApbdIndikatorGabunganTable, props: common };
      return { component: RkpdApbdPaguTable, props: common };
    }
    case 'hasil-pelaksanaan-rkpd': {
      const components = [
        HasilTujuanSasaranTable,
        HasilProgramAksiTable,
        HasilProgramPrioritasTable,
        HasilRealisasiTable,
        HasilEvaluasiRkpdTable,
        HasilEvaluasiRenjaTable,
      ];
      return { component: components[t - 1], props: { tahun: tahun.value, tw: props.filters.tw } };
    }
    default:
      return { component: RekapPermasalahanTable, props: { groupLabel: t === 1 ? 'Perangkat Daerah' : 'Bidang Urusan' } };
  }
});

// Rekap jumlah konsisten (Sama) dan inkonsisten (Tidak Sama) untuk tabel 4-10 Konsistensi Keg RKPD - APBD.
const rekapRows = computed(() => {
  const t = props.tabel;
  if (props.section !== 'konsistensi-keg-rkpd-apbd' || t < 4) return [];

  if (t <= 9) {
    const row = { label: `Indikator ${levelLabels[(t - 4) % 3]}${t >= 7 ? ' dan Target' : ''}`, konsisten: 0, inkonsisten: 0 };
    (props.data.groups ?? []).forEach((group) =>
      group.items.forEach((item) =>
        item.lines.forEach((line) => {
          if (line.status === 'Sama') row.konsisten++;
          else row.inkonsisten++;
        }),
      ),
    );
    return [row];
  }

  // Tabel 11: akumulasi tabel 4 (program), 5 (kegiatan), dan 6 (sub kegiatan), lalu totalnya.
  if (t === 11) {
    const rows = levelLabels.map((label) => ({ label: `Indikator ${label}`, konsisten: 0, inkonsisten: 0 }));
    const index = { program: 0, kegiatan: 1, sub_kegiatan: 2 };
    (props.data.groups ?? []).forEach((group) =>
      group.items.forEach((item) =>
        item.lines.forEach((line) => {
          const row = rows[index[item.level]];
          if (line.status === 'Sama') row.konsisten++;
          else row.inkonsisten++;
        }),
      ),
    );
    rows.push({
      label: 'Total (Akumulasi Tabel 4, 5, dan 6)',
      konsisten: rows.reduce((sum, r) => sum + r.konsisten, 0),
      inkonsisten: rows.reduce((sum, r) => sum + r.inkonsisten, 0),
    });
    return rows;
  }

  // Tabel 10: per pembanding, dirinci per level; baris tanpa pembanding (selisih null) tidak dihitung.
  const comparisons = [
    ['rkpd_apbd', 'RKPD/Renja - APBD'],
    ['rpjmd_rkpd', 'RPJMD - RKPD/Renja'],
    ['renstra_rkpd', 'Renstra - RKPD/Renja'],
  ];
  const levels = [
    ['program', 'Program'],
    ['kegiatan', 'Kegiatan'],
    ['sub_kegiatan', 'Sub Kegiatan'],
  ];
  const lines = (props.data.groups ?? []).flatMap((group) => group.lines);
  return comparisons.flatMap(([key, cmpLabel]) =>
    levels.map(([level, levelLabel]) => {
      const row = { label: `Pagu ${levelLabel} — Konsistensi ${cmpLabel}`, konsisten: 0, inkonsisten: 0 };
      lines.forEach((line) => {
        if (line.level !== level) return;
        const selisih = line.selisih?.[key];
        if (selisih === null || selisih === undefined) return;
        if (selisih === 0) row.konsisten++;
        else row.inkonsisten++;
      });
      return row;
    }),
  );
});

function applyFilter(param, value) {
  const query = {};
  props.filterOptions.forEach((f) => {
    query[f.param] = props.filters[f.name];
  });
  query[param] = value;
  router.get(window.location.pathname, query, { preserveScroll: true });
}

function openList({ title, items }) {
  modal.title = title;
  modal.items = items;
  modal.show = true;
}

// Salin tabel untuk Excel dengan gaya inline (warna status, tebal, perataan, indentasi) seperti di layar,
// karena kelas Tailwind tidak terbawa ke file .xls.
function tableForExcel(table) {
  const clone = table.cloneNode(true);
  const sources = table.querySelectorAll('th, td');
  const targets = clone.querySelectorAll('th, td');
  sources.forEach((cell, index) => {
    const target = targets[index];
    const css = window.getComputedStyle(cell);
    const isHead = cell.tagName === 'TH';
    const styles = [
      'border:0.5pt solid #000000',
      'vertical-align:top',
      `text-align:${['left', 'right'].includes(css.textAlign) ? css.textAlign : 'center'}`,
      `font-weight:${isHead || Number(css.fontWeight) >= 600 ? 'bold' : 'normal'}`,
      isHead ? 'background:#3c8f4f;color:#ffffff' : `color:${css.color}`,
    ];
    // Warna latar baris (mis. program di tabel 11) ikut ke Excel; putih/transparan diabaikan.
    const bg = css.backgroundColor;
    if (!isHead && bg && !['transparent', 'rgba(0, 0, 0, 0)', 'rgb(255, 255, 255)'].includes(bg)) styles.push(`background:${bg}`);
    const indent = parseFloat(css.paddingLeft);
    if (!isHead && indent > 10) styles.push(`padding-left:${indent}px`);

    // Nilai rupiah: satu teks rata kanan "Rp. 1.234.567" (bukan dua span flex).
    const rupiah = target.querySelector('.r2-rupiah');
    if (rupiah) {
      target.textContent = Array.from(rupiah.children).map((el) => el.textContent.trim()).join(' ');
      styles[2] = 'text-align:right';
    }
    // Simpan sebagai teks agar angka berformat (titik ribuan, "1.01", dll.) tidak diubah Excel.
    styles.push('mso-number-format:"\\@"');
    target.setAttribute('style', styles.join(';'));
    target.removeAttribute('class');
  });
  clone.setAttribute('border', '1');
  return clone.outerHTML;
}

const escapeHtml = (text) =>
  String(text ?? '').replace(/[&<>"]/g, (c) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' })[c]);

// Ekspor tabel yang sedang tampil ke file .xls (HTML table yang dapat dibuka Excel).
function exportExcel() {
  const table = tableWrapper.value?.querySelector('table');
  if (!table) return;

  const title = props.breadcrumbs.map((b) => b.label).join(' / ');
  const filterInfo = props.filterOptions
    .map((f) => {
      const option = f.options.find((o) => String(o.value) === String(props.filters[f.name]));
      return `${f.label}: ${option?.label ?? props.filters[f.name]}`;
    })
    .join(' &nbsp;|&nbsp; ');

  const rekapTable = rekapWrapper.value?.querySelector('table');
  const rekapHtml = rekapTable
    ? `<p style="font-weight:bold">Rekapitulasi Jumlah Konsisten dan Inkonsisten</p>${tableForExcel(rekapTable)}<br>`
    : '';

  const html = `<html xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:x="urn:schemas-microsoft-com:office:excel">
<head><meta charset="UTF-8"><style>table{border-collapse:collapse;font-family:Calibri,Arial,sans-serif;font-size:11pt}th,td{padding:4px}</style></head>
<body>
<h3>${escapeHtml(title)}</h3>
<p>${escapeHtml(props.description)}</p>
<p>${filterInfo}</p>
${rekapHtml}
${tableForExcel(table)}
</body></html>`;

  const blob = new Blob(['﻿', html], { type: 'application/vnd.ms-excel' });
  const url = URL.createObjectURL(blob);
  const link = document.createElement('a');
  link.href = url;
  link.download = `resume2_${props.section}_tabel-${props.tabel}_${tahun.value ?? ''}.xls`;
  document.body.appendChild(link);
  link.click();
  link.remove();
  URL.revokeObjectURL(url);
}
</script>
