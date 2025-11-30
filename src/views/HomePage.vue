<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-button slot="start" fill="clear" size="default" title="Reload exchange rates" @click="loadIdrRate">&circlearrowright;</ion-button>
        <ion-title>Crypto List</ion-title>
        <ion-buttons slot="end">
          <ion-item lines="none" class="toggle-item">
            <ion-label class="toggle-label">USD</ion-label>
            <ion-toggle :checked="currency === 'IDR'" @ionChange="onToggleCurrency" />
            <ion-label class="toggle-label">IDR</ion-label>
          </ion-item>
        </ion-buttons>
      </ion-toolbar>
    </ion-header>

    <ion-content class="listing" :fullscreen="true">
      <section class="list-card">
        <div v-if="loading" class="loading">Loading latest prices…</div>

        <ion-list v-else>
          <ion-item v-if="error" lines="none">{{ error }}</ion-item>

          <ion-item class="row-item" v-for="coin in pagedCoins" :key="coin.id" button @click="openDetail(coin.id)">
            <ion-grid class="row-grid ion-no-padding">
              <ion-row class="row-inner" no-padding>
                <ion-col size-xs="2" size-sm="1" class="col-rank">{{ coin.rank }}</ion-col>
                <ion-col size-xs="5" size-sm="6" class="col-name">
                  <div class="name-wrap">
                    <div class="symbol">{{ coin.symbol }}</div>
                    <div class="fullname">{{ coin.name }}</div>
                  </div>
                </ion-col>
                <ion-col size-xs="2" size-sm="2" class="col-change" no-padding>
                  <TriangleIndicator :percent="coin.percent_change_24h" />
                </ion-col>
                <ion-col v-if="currency==='USD'" size-xs="3" size-sm="3" class="col-price">
                  {{ formatPrice(coin.price_usd) }}
                </ion-col>
                <ion-col v-else size-xs="3" size-sm="3" class="col-price-idr">
                  <div v-if="idrRate !== null">{{ formatIdr(coin.price_usd) }}</div>
                  <div v-else class="muted">rate unavailable</div>
                </ion-col>
              </ion-row>
            </ion-grid>
          </ion-item>
        </ion-list>
        
        <!-- Pagination controls -->
        <div class="pagination" v-if="totalPages > 1">
          <button class="pager" :disabled="currentPage === 1" @click="prevPage">Prev</button>
          <button v-for="p in pageNumbers" :key="p" :class="['pager', {active: p===currentPage}]" @click="goToPage(p)">{{p}}</button>
          <button class="pager" :disabled="currentPage === totalPages" @click="nextPage">Next</button>
        </div>
      </section>
    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import { defineComponent } from 'vue'
// (Options API) router is accessed via this.$router; no direct useRouter import required
import {
  IonContent,
  IonHeader,
  IonPage,
  IonTitle,
  IonToolbar,
  IonGrid,
  IonRow,
  IonCol,
  IonButtons,
  IonItem,
  IonToggle,
  IonLabel,
  IonList,
  IonButton
} from '@ionic/vue'
import TriangleIndicator from '../components/TriangleIndicator.vue'

export default defineComponent({
  name: 'HomePage',
  components: { IonContent, IonHeader, IonPage, IonTitle, IonToolbar, IonGrid, IonRow, IonCol, IonButtons, IonItem, IonToggle, IonLabel, IonList, IonButton, TriangleIndicator },
  data() {
    return {
      coins: [] as Array<any>,
      idrRate: null as number | null,
      currentPage: 1,
      itemsPerPage: 10,
      loading: true,
      error: '',
      currency: 'USD' as 'USD' | 'IDR'
    }
  },
  computed: {
    totalPages(): number {
      return Math.max(1, Math.ceil(this.coins.length / this.itemsPerPage))
    },
    pageNumbers(): number[] {
      return Array.from({ length: this.totalPages }, (_, i) => i + 1)
    },
    pagedCoins(): Array<any> {
      const start = (this.currentPage - 1) * this.itemsPerPage
      return this.coins.slice(start, start + this.itemsPerPage)
    }
  },
  methods: {
    formatPrice(v: string | number) {
      const n = Number(v || 0)
      return n.toLocaleString('en-US', { style: 'currency', currency: 'USD' })
    },
    async load() {
      this.loading = true
      this.error = ''
      try {
        const res = await fetch('https://api.coinlore.net/api/tickers/')
        const json = await res.json()
        const data = Array.isArray(json.data) ? json.data : []
        this.coins = data
      } catch (err: any) {
        console.error(err)
        this.error = 'Failed to fetch crypto datas. Try again later.'
      } finally {
        this.loading = false
      }
    },
    async loadIdrRate() {
      // attempt a couple of retries to be more robust
      const tries = 2
      for (let i = 0; i < tries; i++) {
        try {
          const res = await fetch('https://api.frankfurter.app/latest?from=USD&to=IDR')
          const json = await res.json()
          if (json && json.rates && json.rates.IDR) {
            this.idrRate = Number(json.rates.IDR)
            return
          }
        } catch (err) {
          console.warn('Attempt', i + 1, 'failed to load USD->IDR rate', err)
        }
        // wait a bit before retrying
        await new Promise((r) => setTimeout(r, 300 * (i + 1)))
      }
      this.idrRate = null
    },
    prevPage() {
      if (this.currentPage > 1) this.currentPage--
    },
    nextPage() {
      if (this.currentPage < this.totalPages) this.currentPage++
    },
    goToPage(p: number) {
      if (p >= 1 && p <= this.totalPages) this.currentPage = p
    },
    openDetail(id: string | number) {
      this.$router.push({ name: 'CoinDetail', params: { id: String(id) } })
    },
    // Format price in IDR: round UP to nearest Indonesian rupiah and hide decimal digits
    // If you want to round normally use Math.round instead of Math.ceil
    formatIdr(priceUsd: string | number) {
      const n = Number(priceUsd || 0)
      if (!this.idrRate) return '—'
      // round up (always ceil) to remove fractional cents
      const idr = Math.ceil(n * this.idrRate)
      return idr.toLocaleString('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0, maximumFractionDigits: 0 })
    },
    onToggleCurrency(ev: any) {
      const checked = ev?.detail?.checked
      this.currency = checked ? 'IDR' : 'USD'
      if (this.currency === 'IDR' && !this.idrRate) this.loadIdrRate()
    }
  },
  async mounted() {
    await Promise.all([this.load(), this.loadIdrRate()])
  }
})
</script>

<style scoped>
.listing {
  --background: var(--bg-primary);
  color: var(--text-primary);
}
.list-card {
  margin: 6px;
  padding: 6px;
  background: var(--gradient-card);
  border-radius: 12px;
  box-shadow: var(--shadow-md);
}

.row-grid {
  padding: 6px 0
}
.row-inner {
  display: flex;
  align-items: center;
  width: 100%
}

.col-rank {
  text-align: center;
  color: var(--text-secondary);
  font-weight: 700
}
.col-name {
  flex: 1 1 auto;
  min-width: 90px;
  overflow: hidden
}
.col-change {
  flex: 0 0 40px;
  display: flex;
  align-items: center;
  justify-content: center
}
.col-price {
  flex: 0 0 110px;
  text-align: right;
  font-weight: 700
}
.col-price-idr {
  flex: 0 0 130px;
  text-align: right
}

.toggle-item {
  display: flex;
  gap: 6px;
  align-items: center;
  background: transparent;
}
.toggle-label {
  color: var(--text-secondary);
  font-size: 12px
}

.rows {
  margin: 0
}
.row-item {
  border-bottom: 1px solid var(--border-light);
}
.row-item:last-child {
  border-bottom: none;
}

.col-name .name-wrap {
  display: flex;
  gap: 10px;
  align-items: center;
  overflow: hidden
}
.symbol {
  width: 40px;
  height: 40px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(180deg, rgba(255,255,255,0.04), rgba(255,255,255,0.02));
  font-weight: 700;
  color:var(--text-primary);
}
.fullname {
  color: var(--text-primary);
  font-weight: 600;
}

.col-change {
  display: flex;
  gap: 8px;
  align-items: center
}
.col-change span.positive {
  color: var(--success-light);
}
.col-change span.negative {
  color: var(--danger-red);
}
.col-price {
  text-align: right;
  font-weight: 600;
  color: var(--text-primary);
}

.loading, .error {
  padding: 14px;
  color: var(--text-secondary);
}

.pagination {
  display: flex;
  gap: 8px;
  justify-content: center;
  padding: 12px 0;
}
.pager {
  background: transparent;
  border: 1px solid var(--border-medium);
  color: var(--text-secondary);
  padding: 6px 10px;
  border-radius: 6px;
  cursor: pointer
}
.pager.active {
  background: var(--accent-cyan);
  color: var(--text-on-accent);
  border-color: var(--accent-cyan)
}
.pager:disabled {
  opacity:0.45;
  cursor: not-allowed
}

.row-item ion-grid {
  cursor: pointer
}

/* Responsive adjustments */
@media (max-width: 600px) {
  .col-rank {
    flex: 0 0 36px
  }
  .col-price, .col-price-idr {
    flex: 0 0 95px;
    font-size: 13px
  }
  .col-name {
    min-width: 60px
  }
}

/* Hide USD when IDR visible on narrow screens to avoid overflow */
@media (max-width: 520px) {
}
</style>
