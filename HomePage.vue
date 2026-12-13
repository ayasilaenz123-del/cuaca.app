<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content>
      <ion-item>
        <ion-select label="Tanggal" v-model="tanggalDipilih">
          <ion-select-option v-for="t in daftarTanggal" :key="t" :value="t">
            {{ formatTanggal(t) }}
          </ion-select-option>
        </ion-select>
      </ion-item>

      <div v-if="memuat" class="ion-padding ion-text-center">
        <ion-spinner />
      </div>

      <div v-else-if="pesanError" class="ion-padding ion-text-center">
        <p>{{ pesanError }}</p>
        <ion-button @click="ambilData">Coba lagi</ion-button>
      </div>

      <ion-list v-else>
        <ion-item v-for="item in dataTampil" :key="item.time">
          <ion-label>{{ item.time.split('T')[1] }} WIB</ion-label>
          <ion-note slot="end">{{ item.suhu }} °C</ion-note>
        </ion-item>
      </ion-list>
    </ion-content>
  </ion-page>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import {
  IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonItem, IonList,
  IonLabel, IonNote, IonSelect, IonSelectOption, IonSpinner, IonButton
} from '@ionic/vue'

const URL_API = 'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m&timezone=Asia%2FJakarta'

const daftarCuaca = ref([])
const tanggalDipilih = ref('')
const memuat = ref(true)
const pesanError = ref('')

const daftarTanggal = computed(() =>
  [...new Set(daftarCuaca.value.map(item => item.time.split('T')[0]))]
)

const dataTampil = computed(() =>
  daftarCuaca.value.filter(item => item.time.startsWith(tanggalDipilih.value))
)

function formatTanggal(tanggal) {
  return new Date(tanggal + 'T00:00:00').toLocaleDateString('id-ID', {
    weekday: 'long', day: 'numeric', month: 'long', year: 'numeric'
  })
}

async function ambilData() {
  memuat.value = true
  pesanError.value = ''
  try {
    const respons = await fetch(URL_API)
    if (!respons.ok) throw new Error('Kode HTTP ' + respons.status)
    const data = await respons.json()

    daftarCuaca.value = data.hourly.time.map((waktu, i) => ({
      time: waktu,
      suhu: data.hourly.temperature_2m[i]
    }))
    tanggalDipilih.value = daftarTanggal.value[0]
  } catch (error) {
    pesanError.value = 'Gagal memuat data: ' + error.message
  } finally {
    memuat.value = false
  }
}

onMounted(ambilData)
</script>
