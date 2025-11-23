<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>Coin Lore</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <ion-refresher slot="fixed" @ionRefresh="handleRefresh">
        <ion-refresher-content />
      </ion-refresher>

      <ion-list>
        <ion-item lines="none" v-if="loading">
          <ion-label>Loading...</ion-label>
        </ion-item>

        <ion-item lines="none" v-if="error">
          <ion-label color="danger">{{ error }}</ion-label>
        </ion-item>

        <coin-item v-for="c in coins" :key="c.id" :coin="c" />
      </ion-list>

    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
/*

Mohon maaf sebelumnya, audio recording laptop saya bermasalah. 
video recording tidak menggunakan audio

NIM: 044839906
NAMA: TRI SUBEKTI WIBOWO
TUGAS 3: PEMROGRAMAN BERBASIS PERANGKAT BERGERAK 

Membuat aplikasi CoinLore dengan menggunakan api https://api.coinlore.net/api/tickers/

1. buat coinlore.ts untuk mapping format json data dari https://api.coinlore.net/api/tickers/
2. buat component CoinItem.vue sebagai component pada saat looping data
3. buat AppPage.vue untuk menampilkan data keseluruhan page
4. seting route: "/" buat AppPage.vue untuk route defaultnya
5. run di browser
6. run di android real device. 
Mirroring real device di android studio menggunakan Device Mirroring



Sekian terima kasih
*/
import {
  IonContent,
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonList,
  IonItem,
  IonLabel,
  IonRefresher,
  IonRefresherContent
} from '@ionic/vue';
import { onMounted, ref } from 'vue';

import CoinItem from '@/components/CoinItem.vue';
import type { CoinLoreResponse, CoinLoreTicker } from '@/types/coinlore';

const coins = ref<CoinLoreTicker[]>([]);
const loading = ref(false);
const error = ref<string | null>(null);

async function fetchCoins() {
  loading.value = true;
  error.value = null;
  try {
    const res = await fetch('https://api.coinlore.net/api/tickers/');
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const json = (await res.json()) as CoinLoreResponse;
    coins.value = json.data.map(c => ({
      ...c,
      rank: Number(c.rank)
    }));
  } catch (e: any) {
    error.value = `Failed to load data: ${e?.message ?? 'Unknown error'}`;
  } finally {
    loading.value = false;
  }
}

function handleRefresh(ev: CustomEvent) {//menggunakan ionic pull-to-refresh untuk memperbarui data
  fetchCoins()
    .finally(() => {
      
      // @ts-ignore
      ev.target.complete();
    });
}

onMounted(fetchCoins);
</script>

<style scoped>
#container {
  text-align: center;
  
  position: absolute;
  left: 0;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
}

#container strong {
  font-size: 20px;
  line-height: 26px;
}

#container p {
  font-size: 16px;
  line-height: 22px;
  
  color: #8c8c8c;
  
  margin: 0;
}

#container a {
  text-decoration: none;
}
</style>
