<template>
    <ion-item lines="full">


        <ion-label  >
            <div class="label-small">Rank</div>
            <div class="data-large">{{ coin.rank }}</div>
        </ion-label>

        <ion-label >
            <div class="label-small">{{ coin.name }}</div>
            <div class="data-large symbol-text">{{ coin.symbol }}</div>

        </ion-label>

        <ion-label  >
            <div class="label-small">USD</div>
            <div class="data-large">{{ formattedPrice }}</div>
        </ion-label>
    </ion-item>
</template>

<script setup lang="ts">
import { IonItem, IonLabel } from '@ionic/vue';
import { computed } from 'vue';
import type { CoinLoreTicker } from '@/types/coinlore';

const props = defineProps<{ coin: CoinLoreTicker }>();

const formattedPrice = computed(() => {
    const n = Number(props.coin.price_usd);
    return isNaN(n)
        ? props.coin.price_usd
        : n.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 8 });
});
</script>

<style scoped>

.label-small {
    font-size: 0.75em;
    color: var(--ion-color-medium);
    font-weight: 500;
    margin-bottom: 2px;
}

.data-large {
    font-size: 1.4em;
    font-weight: bold;
}
</style>
