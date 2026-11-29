<script setup>
// Kontak dan Lokasi (UC-02, KF-10). Tautan yang kosong tidak ditampilkan.
import { computed, onMounted } from 'vue'
import api from '../lib/api'
import { useMuat } from '../lib/useMuat'
import BaseButton from '../components/BaseButton.vue'
import StateLoading from '../components/StateLoading.vue'
import StateError from '../components/StateError.vue'

const profil = useMuat(() => api.get('/profil'))
const p = computed(() => profil.data.value?.data ?? null)

// Nomor tersimpan dalam format 62xxxxxxxxxx; tampilkan dengan awalan "+".
const nomor = computed(() => (p.value?.whatsapp ? `+${p.value.whatsapp}` : null))
const adaTautan = computed(() => !!(p.value?.whatsapp_url || p.value?.instagram_url || p.value?.shopee_url))

onMounted(() => profil.jalankan())
</script>

<template>
  <section class="bg-gradient-to-b from-ice to-white">
    <div class="wrap space-y-3 py-8 md:py-12">
      <h1 class="text-[28px] leading-tight sm:text-4xl">Kontak dan Lokasi</h1>
      <p class="max-w-2xl text-base text-ink lg:text-lg">
        Punya pertanyaan tentang produk? Hubungi Tani Casual lewat WhatsApp, atau kunjungi kami di Instagram dan Shopee.
      </p>
    </div>
  </section>

  <section class="py-8 md:py-12">
    <div class="wrap">
      <StateLoading v-if="profil.memuat.value && !p" pesan="Memuat kontak..." />
      <StateError v-else-if="profil.galat.value" :pesan="profil.galat.value.pesan" @ulang="profil.jalankan()" />

      <div v-else-if="p" class="grid gap-6 md:grid-cols-2 md:gap-12">
        <!-- Lokasi -->
        <div class="space-y-3">
          <h2 class="text-2xl">Lokasi</h2>
          <div class="flex items-start gap-3 rounded-[16px] border border-line bg-mist p-5">
            <span class="grid h-10 w-10 shrink-0 place-items-center rounded-full bg-sky-soft text-brand" aria-hidden="true">
              <svg viewBox="0 0 24 24" class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M12 21s7-6.2 7-12a7 7 0 10-14 0c0 5.8 7 12 7 12z" /><circle cx="12" cy="9" r="2.5" />
              </svg>
            </span>
            <div class="space-y-1">
              <p class="font-semibold text-navy">{{ p.nama_toko }}</p>
              <p class="whitespace-pre-line text-base text-ink">{{ p.lokasi || 'Jakarta Pusat' }}</p>
            </div>
          </div>
        </div>

        <!-- Tautan -->
        <div class="space-y-3">
          <h2 class="text-2xl">Hubungi Kami</h2>
          <p v-if="nomor" class="text-base text-ink">WhatsApp: <span class="font-semibold text-navy">{{ nomor }}</span></p>

          <div v-if="adaTautan" class="flex flex-col gap-3">
            <BaseButton v-if="p.whatsapp_url" :href="p.whatsapp_url" varian="wa" ukuran="lg" blok>
              Chat via WhatsApp
            </BaseButton>
            <BaseButton v-if="p.instagram_url" :href="p.instagram_url" varian="outline" ukuran="lg" blok>
              Instagram
            </BaseButton>
            <BaseButton v-if="p.shopee_url" :href="p.shopee_url" varian="shopee" ukuran="lg" blok>
              Toko di Shopee
            </BaseButton>
          </div>
          <p v-else class="text-base text-ink">Informasi kontak belum diisi. Silakan kembali lagi nanti.</p>
        </div>
      </div>
    </div>
  </section>
</template>
