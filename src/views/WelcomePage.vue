<template>
  <ion-page>
    <ion-content class="welcome-content" :fullscreen="true">
      <div class="splash">
        <div class="logo">&#128640;</div>
        <h1>Welcome to CryptoList</h1>
        <p>Loading latest prices…</p>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { IonContent, IonPage } from '@ionic/vue'

const router = useRouter()

// show splash then go to /home (listing)
onMounted(() => {
  // shorten splash to 1.5s (1500ms)
  setTimeout(() => router.replace('/home'), 1500)
})
</script>

<style scoped>
.welcome-content {
  --background: var(--bg-primary);
}

.splash {
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: var(--text-primary);
}

.logo {
  font-size: 48px;
  margin-bottom: 12px;
  text-shadow: var(--glow-cyan);
}

h1 {
  margin: 0;
  font-weight: 700;
  letter-spacing: 0.5px;
}

p {
  margin-top: 8px;
  color: var(--text-secondary);
}
</style>
