
<script setup>
import { ref, onBeforeUnmount } from 'vue';
import PhaserCanvas from './components/PhaserCanvas.vue';

const zonaActiva = ref(null);
const monitorProper = ref(null);
const segonsSala = ref(0);

let intervalSala = null;

function canviZona(zona) {
  console.log('Canvi de zona:', zona);
  zonaActiva.value = zona;

  if (intervalSala) {
    clearInterval(intervalSala);
    intervalSala = null;
  }

  segonsSala.value = 0;

  if (zona !== null) {
    intervalSala = setInterval(() => {
      segonsSala.value++;
    }, 1000);
  }
}

function canviMonitor(monitor) {
  monitorProper.value = monitor;
}

function formatTemps(segons) {
  const minuts = Math.floor(segons / 60);
  const restants = segons % 60;

  return `${minuts}:${restants.toString().padStart(2, '0')}`;
}

onBeforeUnmount(() => {
  if (intervalSala) {
    clearInterval(intervalSala);
  }
});
</script>

<template>
  <main
    style="
      display: flex;
      gap: 20px;
      padding: 20px;
      font-family: sans-serif;
      background: #0f172a;
      min-height: 100vh;
      align-items: flex-start;
    "
  >
    <PhaserCanvas
      @canvi-zona="canviZona"
      @a-prop-monitor="canviMonitor"
    />

    <aside
      style="
        width: 280px;
        background: #1e293b;
        color: white;
        padding: 18px;
        border-radius: 12px;
      "
    >
      <h3>Estat de Proximitat</h3>

      <div
        v-if="zonaActiva"
        style="
          background: #065f46;
          border: 2px solid #10b981;
          padding: 14px;
          border-radius: 8px;
        "
      >
        <strong>Dins de: {{ zonaActiva.nom }}</strong>

        <p style="margin: 8px 0 0; color: #a7f3d0;">
          Temps dins de la sala: {{ formatTemps(segonsSala) }}
        </p>

        <p style="margin: 6px 0 0; font-size: 13px; color: #a7f3d0;">
          Àudio de sala actiu (llest per Fase 4)
        </p>
      </div>

      <div
        v-else
        style="
          background: #334155;
          padding: 14px;
          border-radius: 8px;
        "
      >
        <strong>Passadís / Zona comuna</strong>

        <p style="margin: 6px 0 0; font-size: 13px; color: #cbd5e1;">
          Sense conversa activa
        </p>
      </div>

      <div
        v-if="monitorProper"
        style="
          background: #1d4ed8;
          border: 2px solid #60a5fa;
          padding: 14px;
          margin-top: 14px;
          border-radius: 8px;
        "
      >
        <strong>A prop de: {{ monitorProper.titol }}</strong>
      </div>

      <p style="margin-top: 16px; font-size: 12px; color: #94a3b8;">
        Controls: WASD o Fletxes per moure George.
        <br />
        Shift: Sprint.
      </p>
    </aside>
  </main>
</template>
