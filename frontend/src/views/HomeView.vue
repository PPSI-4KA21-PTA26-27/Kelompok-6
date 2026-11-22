<script setup>
import { computed, onMounted } from 'vue'
import api from '../lib/api'
import { KATEGORI } from '../lib/kategori'
import { useMuat } from '../lib/useMuat'
import heroFoto from '../assets/hero.jpg'
import ProductCard from '../components/ProductCard.vue'
import StateLoading from '../components/StateLoading.vue'
import StateError from '../components/StateError.vue'
import StateEmpty from '../components/StateEmpty.vue'
import BaseButton from '../components/BaseButton.vue'

// Teks cadangan bila profil dari server belum terisi (sama dengan desain).
const PROFIL_CADANGAN =
  'Tani Casual adalah usaha kecil penjualan pakaian dan sepatu bergaya casual di Jakarta Pusat, dikelola langsung oleh pemiliknya. Lihat produk di katalog, lalu pesan via WhatsApp atau beli di Shopee.'

const profil = useMuat(() => api.get('/profil'))
// Backend belum punya penanda "unggulan": tampilkan 4 produk terbaru.
const unggulan = useMuat(() => api.get('/produk', { params: { urut: 'terbaru', per_halaman: 4 } }))

const dataProfil = computed(() => profil.data.value?.data ?? null)
// Keunggulan dari server; bila kosong, pakai teks cadangan agar blok tetap tampil.
const KEUNGGULAN_CADANGAN = [
  'Pakaian dan sepatu casual pilihan',
  'Bisa tanya langsung lewat WhatsApp',
  'Pembelian COD atau lewat Shopee',
]
const keunggulan = computed(() =>
  dataProfil.value?.keunggulan?.length ? dataProfil.value.keunggulan : KEUNGGULAN_CADANGAN,
)
// Kategori dari produk aktif; bila belum ada, pakai daftar tetap.
const kategori = computed(() =>
  dataProfil.value?.kategori?.length ? dataProfil.value.kategori : KATEGORI,
)
const waUrl = computed(() => (dataProfil.value?.whatsapp ? dataProfil.value.whatsapp_url : null))

onMounted(() => {
  profil.jalankan()
  unggulan.jalankan()
})
</script>

<template>
  <!-- Hero -->
  <section class="bg-gradient-to-b from-ice to-white">
    <div class="wrap flex flex-col gap-6 py-8 md:flex-row md:items-center md:gap-14 md:py-14">
      <div class="flex flex-1 flex-col items-start gap-4">
        <h1 class="text-[28px] leading-tight sm:text-4xl lg:text-[52px] lg:leading-[64px]">
          Pakaian Casual untuk Keseharian
        </h1>
        <p class="text-base text-ink lg:text-lg">
          Jaket, celana, sepatu, dan topi bergaya casual pilihan dari Jakarta Pusat.
        </p>
        <BaseButton ke="/katalog" ukuran="lg">Lihat Katalog</BaseButton>
      </div>

      <!-- Frame foto: hero.jpg punya margin putih bawaan, jadi di-crop lewat CSS agar hanya foto jaket
           yang tampil, utuh di mobile/tablet/laptop. Rasio kotak = rasio area foto (956:616). -->
      <div class="order-first w-full rounded-[20px] bg-white p-2 shadow-hero sm:p-3 md:order-last md:w-[44%] md:shrink-0 lg:w-[560px]">
        <div class="aspect-[956/616] w-full overflow-hidden rounded-[14px] bg-sky-soft">
          <img
            :src="heroFoto"
            alt="Koleksi pakaian Tani Casual"
            width="1120"
            height="770"
            class="block h-auto max-w-none"
            style="width: 117.15%; margin-left: -8.58%; margin-top: -6.28%"
          />
        </div>
      </div>
    </div>
  </section>

  <!-- Tentang Kami -->
  <section class="bg-mist py-8 md:py-12">
    <div class="wrap space-y-3">
      <h2 class="text-2xl md:text-[32px]">Tentang Kami</h2>
      <p class="text-base leading-relaxed text-ink">{{ dataProfil?.profil || PROFIL_CADANGAN }}</p>
    </div>
  </section>

  <!-- Keunggulan (KF-01) -->
  <section class="py-8 md:py-12">
    <div class="wrap space-y-5">
      <h2 class="text-2xl md:text-[32px]">Keunggulan Kami</h2>
      <ul class="grid gap-3 sm:grid-cols-3 sm:gap-6">
        <li
          v-for="(k, i) in keunggulan"
          :key="i"
          class="flex items-start gap-3 rounded-[16px] border border-line bg-white p-4"
        >
          <span class="mt-0.5 flex h-6 w-6 shrink-0 items-center justify-center rounded-full bg-sky-soft text-brand" aria-hidden="true">
            <svg viewBox="0 0 24 24" class="h-4 w-4" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M5 13l4 4L19 7" /></svg>
          </span>
          <span class="text-base text-ink">{{ k }}</span>
        </li>
      </ul>
    </div>
  </section>

  <!-- Kategori (KF-01) -->
  <section class="bg-mist py-8 md:py-12">
    <div class="wrap space-y-5">
      <h2 class="text-2xl md:text-[32px]">Kategori Produk</h2>
      <div class="flex flex-wrap gap-3">
        <RouterLink
          v-for="k in kategori"
          :key="k"
          :to="{ name: 'katalog', query: { kategori: k } }"
          class="rounded-full border border-line bg-white px-6 py-3 text-sm font-semibold text-navy transition-colors hover:border-brand hover:text-brand"
        >
          {{ k }}
        </RouterLink>
      </div>
    </div>
  </section>

  <!-- Produk Unggulan -->
  <section class="py-8 md:py-12">
    <div class="wrap space-y-5">
      <h2 class="text-2xl md:text-[32px]">Produk Unggulan</h2>

      <StateLoading v-if="unggulan.memuat.value" pesan="Memuat produk..." />
      <StateError v-else-if="unggulan.galat.value" :pesan="unggulan.galat.value.pesan" @ulang="unggulan.jalankan()" />
      <StateEmpty
        v-else-if="!unggulan.data.value?.data?.length"
        judul="Produk belum tersedia"
        pesan="Belum ada produk saat ini. Coba lagi nanti."
      />
      <div v-else class="grid grid-cols-2 gap-3 pb-3 sm:gap-6 lg:grid-cols-4">
        <ProductCard v-for="p in unggulan.data.value.data" :key="p.id" :produk="p" />
      </div>

      <div class="flex">
        <BaseButton ke="/katalog" varian="outline" ukuran="lg" class="flex-1 sm:flex-none">Lihat Semua Produk</BaseButton>
      </div>
    </div>
  </section>

  <!-- Ajakan kontak -->
  <section class="bg-brand py-8 md:py-12">
    <div class="wrap flex flex-col items-start gap-3.5 md:items-center md:text-center">
      <h2 class="text-xl text-white md:text-2xl">Ingin tahu lebih lanjut tentang produk kami?</h2>
      <div class="flex w-full flex-col gap-3 sm:w-auto sm:flex-row">
        <BaseButton ke="/kontak" varian="terang" ukuran="lg">Kenali Tani Casual</BaseButton>
        <!-- Tombol WhatsApp (KF-02): disembunyikan bila nomor belum diisi. -->
        <BaseButton v-if="waUrl" :href="waUrl" varian="wa" ukuran="lg">Hubungi via WhatsApp</BaseButton>
      </div>
    </div>
  </section>
</template>
