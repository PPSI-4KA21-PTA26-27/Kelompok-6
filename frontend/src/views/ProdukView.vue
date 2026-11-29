<script setup>
// Detail Produk (UC-06, KF-07) dengan tombol WhatsApp (UC-05, KF-08) dan Shopee (UC-07, KF-09).
import { computed, ref, watch } from 'vue'
import { useRoute } from 'vue-router'
import api from '../lib/api'
import { formatRupiah, pecahUkuran } from '../lib/format'
import { useMuat } from '../lib/useMuat'
import BaseButton from '../components/BaseButton.vue'
import StateLoading from '../components/StateLoading.vue'
import StateError from '../components/StateError.vue'
import StateEmpty from '../components/StateEmpty.vue'

const route = useRoute()
const detail = useMuat((id) => api.get(`/produk/${id}`))

const produk = computed(() => detail.data.value?.data ?? null)
// Backend menjawab 404 untuk produk nonaktif, sudah dihapus, atau tidak ada (UC-06 2a).
const tidakTersedia = computed(() => detail.galat.value?.status === 404)
const ukuran = computed(() => pecahUkuran(produk.value?.ukuran))
const adaTombolBeli = computed(() => !!(produk.value?.whatsapp_url || produk.value?.shopee_url))
const fotoGagal = ref(false)

async function muat(id) {
  if (!id) return
  fotoGagal.value = false
  detail.data.value = null // jangan menampilkan produk sebelumnya selagi memuat
  await detail.jalankan(id)
  // Judul tab memuat nama produk, selama pengunjung masih berada di halaman ini.
  if (route.name === 'produk' && produk.value) {
    document.title = `${produk.value.nama} | Tani Casual`
  }
}

watch(() => route.params.id, muat, { immediate: true })
</script>

<template>
  <section class="py-6 md:py-10">
    <div class="wrap space-y-6">
      <!-- Breadcrumb -->
      <nav aria-label="Breadcrumb" class="flex flex-wrap items-center gap-2 text-sm text-ink">
        <RouterLink to="/" class="hover:text-brand">Beranda</RouterLink>
        <span aria-hidden="true">/</span>
        <RouterLink to="/katalog" class="hover:text-brand">Katalog</RouterLink>
        <template v-if="produk">
          <span aria-hidden="true">/</span>
          <span class="line-clamp-1 font-medium text-navy" aria-current="page">{{ produk.nama }}</span>
        </template>
      </nav>

      <StateLoading v-if="detail.memuat.value" pesan="Memuat produk..." />

      <StateEmpty
        v-else-if="tidakTersedia"
        judul="Produk tidak tersedia"
        pesan="Produk ini sudah tidak ditampilkan atau tidak ditemukan."
      >
        <BaseButton ke="/katalog">Kembali ke Katalog</BaseButton>
      </StateEmpty>

      <StateError
        v-else-if="detail.galat.value"
        :pesan="detail.galat.value.pesan"
        @ulang="muat(route.params.id)"
      />

      <div v-else-if="produk" class="grid gap-6 md:grid-cols-2 md:gap-12">
        <!-- Foto (satu foto per produk, sesuai SRS) -->
        <div class="aspect-square overflow-hidden rounded-[20px] bg-sky-soft shadow-hero">
          <img
            v-if="produk.foto_url && !fotoGagal"
            :src="produk.foto_url"
            :alt="produk.nama"
            class="h-full w-full object-cover"
            @error="fotoGagal = true"
          />
          <div v-else class="grid h-full w-full place-items-center text-sm text-ink">foto produk</div>
        </div>

        <!-- Info -->
        <div class="flex flex-col gap-4">
          <p class="text-xs font-medium uppercase text-ink">{{ produk.kategori }}</p>
          <h1 class="text-[28px] leading-tight sm:text-4xl">{{ produk.nama }}</h1>
          <p class="text-2xl font-bold text-brand">{{ formatRupiah(produk.harga) }}</p>

          <div v-if="ukuran.length" class="space-y-2">
            <h2 class="text-base">Ukuran</h2>
            <ul class="flex flex-wrap gap-2">
              <li
                v-for="u in ukuran"
                :key="u"
                class="rounded-full border border-line bg-mist px-4 py-1.5 text-sm font-medium text-navy"
              >
                {{ u }}
              </li>
            </ul>
          </div>

          <div v-if="produk.deskripsi" class="space-y-2">
            <h2 class="text-base">Deskripsi</h2>
            <p class="whitespace-pre-line text-base leading-relaxed text-ink">{{ produk.deskripsi }}</p>
          </div>

          <!-- Tombol disembunyikan bila nomor atau tautan kosong (UC-05 2a, UC-07 1a). -->
          <div class="mt-2 flex flex-col gap-3">
            <BaseButton v-if="produk.whatsapp_url" :href="produk.whatsapp_url" varian="wa" ukuran="lg" blok>
              Pesan via WhatsApp
            </BaseButton>
            <BaseButton v-if="produk.shopee_url" :href="produk.shopee_url" varian="shopee" ukuran="lg" blok>
              Beli di Shopee
            </BaseButton>
            <p v-if="!adaTombolBeli" class="text-sm text-ink">
              Informasi pembelian belum tersedia. Silakan lihat halaman
              <RouterLink to="/kontak" class="font-medium text-brand underline">Kontak</RouterLink>.
            </p>
            <BaseButton ke="/katalog" varian="outline" ukuran="lg" blok>Kembali ke Katalog</BaseButton>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
