<template>
  <q-layout view="lHh Lpr lFf">
    <q-header elevated>
      <q-toolbar>
        <q-btn flat dense round icon="menu" aria-label="Menu" @click="toggleLeftDrawer" />

        <q-toolbar-title> Quasar App - MT21001 - FPI - 2025 </q-toolbar-title>

        <div>Quasar v{{ $q.version }}</div>
      </q-toolbar>
    </q-header>

    <q-drawer v-model="leftDrawerOpen" show-if-above bordered>
      <q-list>
        <q-item-label header> Essential Links </q-item-label>

        <EssentialLink v-for="link in linksList" :key="link.title" v-bind="link" />
        
      </q-list>
    </q-drawer>

    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>

<script setup>
import { ref } from 'vue'
import EssentialLink from 'components/EssentialLink.vue'

const linksList = [
  {
    title: 'Repositorio del Proyecto',
    caption: 'GitHub',
    icon: 'code',
    link: 'https://github.com/mt21001-Student-UES/Ejercicios_Quasar_FPI_2025',
  },
  {
    title: 'Home',
    caption: 'Página principal',
    icon: 'home',
    to: '/',
  },
  {
    title: 'Ejercicio Grid Quasar',
    caption: 'Equipo de Fútbol',
    icon: 'sports_soccer',
    to: '/equipo',
  },
]

const leftDrawerOpen = ref(false)

function toggleLeftDrawer() {
  leftDrawerOpen.value = !leftDrawerOpen.value
}
</script>
