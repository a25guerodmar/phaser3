
<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue';
import Phaser from 'phaser';
import OfficeScene from '../game/OfficeScene.js';

const emit = defineEmits(['canvi-zona', 'a-prop-monitor']);

const contenedor = ref(null);
let juego;

onMounted(() => {
  const escena = new OfficeScene();

  escena.onCanviZona = (zona) => {
    emit('canvi-zona', zona);
  };

  escena.onAPropMonitor = (monitor) => {
    emit('a-prop-monitor', monitor);
  };

  juego = new Phaser.Game({
    type: Phaser.AUTO,
    width: 640,
    height: 480,
    parent: contenedor.value,
    backgroundColor: '#1e293b',

    physics: {
      default: 'arcade',
      arcade: {
        debug: false,
        gravity: { y: 0 }
      }
    },

    scene: [escena]
  });
});

onBeforeUnmount(() => {
  if (juego) {
    juego.destroy(true);
  }
});
</script>

<template>
  <div ref="contenedor"></div>
</template>
