<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-buttons slot="start">
          <ion-back-button default-href="/home"></ion-back-button>
        </ion-buttons>
        <ion-title>Coin detail</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="detail" :fullscreen="true">
      <section class="card">
        <div v-if="loading" class="loading">Loading coin details...</div>
        <div v-else-if="error" class="error">{{ error }}</div>

        <div v-else class="body">
          <div class="top">
            <div class="symbol-big">{{ coin.symbol }}</div>
            <div class="meta">
              <h2>{{ coin.name }} <small class="rank">#{{ coin.rank }}</small></h2>
              <p class="desc">Price updates from Coinlore</p>
            </div>
          </div>

          <div class="prices">
            <div class="price-block">
              <div class="label">Price (USD)</div>
              <div class="val">{{ formatPrice(coin.price_usd) }}</div>
            </div>
            <div class="price-block">
              <div class="label">Price (IDR)</div>
              <div class="val" v-if="idrRate !== null">{{ formatIdr(coin.price_usd) }}</div>
              <div class="val muted" v-else>Rate unavailable <ion-button fill="clear" size="small" @click="reloadRate">Retry</ion-button></div>
            </div>
          </div>

          <div class="changes">
            <div class="c">1h: <span :class="{'positive': coin.percent_change_1h>=0, 'negative': coin.percent_change_1h<0}">{{ coin.percent_change_1h }}%</span></div>
            <div class="c">24h: <span :class="{'positive': coin.percent_change_24h>=0, 'negative': coin.percent_change_24h<0}">{{ coin.percent_change_24h }}%</span></div>
            <div class="c">7d: <span :class="{'positive': coin.percent_change_7d>=0, 'negative': coin.percent_change_7d<0}">{{ coin.percent_change_7d }}%</span></div>
          </div>

          <div class="meta-stats">
            <div>Market Cap: <strong>{{ formatMarket(coin.market_cap_usd) }}</strong></div>
            <div>Supply: <strong>{{ coin.tsupply || coin.tsupply }}</strong></div>
            <div>Volume (24h): <strong>{{ formatMarket(coin.volume24) }}</strong></div>
          </div>
        </div>
      </section>
    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import { defineComponent } from 'vue'
import { IonContent, IonHeader, IonPage, IonTitle, IonToolbar, IonButtons, IonBackButton, IonButton } from '@ionic/vue'

export default defineComponent({
  name: 'CoinDetail',
  components: { IonContent, IonHeader, IonPage, IonTitle, IonToolbar, IonButtons, IonBackButton, IonButton },
  data() {
    return {
      coin: {} as any,
      loading: true,
      error: '',
      idrRate: null as number | null
    }
  },
  methods: {
    formatPrice(v: string | number) {
      const n = Number(v || 0)
      return n.toLocaleString('en-US', { style: 'currency', currency: 'USD' })
    },
    formatMarket(v: string | number) {
      const n = Number(v || 0)
      return n ? n.toLocaleString('en-US') : '—'
    },
    // Format price in IDR: round UP to nearest Indonesian rupiah and hide decimal digits
    // Use Math.round for normal rounding or Math.floor to round down instead
    formatIdr(priceUsd: string | number) {
      const n = Number(priceUsd || 0)
      if (!this.idrRate) return '—'
      const idr = Math.ceil(n * this.idrRate)
      return idr.toLocaleString('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0, maximumFractionDigits: 0 })
    },
    async loadDetails() {
      this.loading = true
      this.error = ''
      try {
        const id = this.$route.params.id
        const res = await fetch(`https://api.coinlore.net/api/ticker/?id=${id}`)
        const json = await res.json()
        if (Array.isArray(json) && json[0]) this.coin = json[0]
        const r = await fetch('https://api.frankfurter.app/latest?from=USD&to=IDR')
        const j = await r.json()
        if (j && j.rates && j.rates.IDR) this.idrRate = Number(j.rates.IDR)
      } catch (err: any) {
        console.error(err)
        this.error = 'Failed to load coin details.'
      } finally {
        this.loading = false
      }
    },
    async reloadRate() {
      try {
        const res = await fetch('https://api.frankfurter.app/latest?from=USD&to=IDR')
        const j = await res.json()
        if (j && j.rates && j.rates.IDR) this.idrRate = Number(j.rates.IDR)
      } catch (err) {
        console.warn('Failed to reload IDR rate', err)
        this.idrRate = null
      }
    }
  },
  mounted() {
    this.loadDetails()
  }
})
</script>

<style scoped>
.detail { --background: var(--bg-primary); color: var(--text-primary); }
.card { margin: 18px; padding: 18px; background: var(--gradient-card); border-radius: 12px; box-shadow: var(--shadow-md); }
.top { display:flex; gap:14px; align-items:center }
.symbol-big { width:72px; height:72px; display:flex; align-items:center; justify-content:center; border-radius:12px; font-weight:700; font-size:22px; background: linear-gradient(180deg, rgba(255,255,255,0.04), rgba(255,255,255,0.02)); }
.meta h2 { margin:0; }
.rank { color:var(--text-secondary); font-size:12px; margin-left:6px }
.prices { display:flex; gap:18px; margin-top:18px }
.price-block { background: rgba(255,255,255,0.02); padding:12px; border-radius:8px }
.label { color:var(--text-secondary); font-size:12px }
.val { font-weight:700; margin-top:6px }
.changes { display:flex; gap:12px; margin-top:12px }
.c span.positive { color: var(--success-light) }
.c span.negative { color: var(--danger-red) }
.meta-stats { margin-top:18px; color:var(--text-secondary); display:flex; gap:18px; flex-wrap:wrap }
.loading, .error { padding: 12px; color: var(--text-secondary); }
</style>
