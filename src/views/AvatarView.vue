<template>
  <div class="w-full h-screen bg-gray-900 relative select-none">

    <!-- Botones centrados abajo -->
    <div class="absolute bottom-10 left-1/2 -translate-x-1/2 z-10 flex gap-4">
      <button
        @click="hablar"
        :disabled="estaHablando"
        class="px-8 py-3 bg-blue-600 text-white font-bold rounded-xl text-lg shadow-lg hover:bg-blue-500 disabled:opacity-50 disabled:cursor-not-allowed transition-all"
      >
        Hablar
      </button>
      <button
        @click="silenciar"
        :disabled="!estaHablando"
        class="px-8 py-3 bg-red-600 text-white font-bold rounded-xl text-lg shadow-lg hover:bg-red-500 disabled:opacity-50 disabled:cursor-not-allowed transition-all"
      >
        Silenciar
      </button>
    </div>

    <!-- Canvas 3D -->
    <TresCanvas window-size clear-color="#111827" shadows>
      <TresPerspectiveCamera :position="[0, 1.7, 1.3]" :look-at="[0, 1.65, 0]" :fov="45" />
      <OrbitControls :target="[0, 1.65, 0]" enable-damping />
      <TresAmbientLight :intensity="1.5" />
      <TresDirectionalLight :position="[2, 4, 5]" :intensity="2" cast-shadow />
      <Suspense>
        <TheAvatar :is-speaking="estaHablando" />
        <template #fallback>
          <TresMesh :position="[0, 1.5, 0]">
            <TresBoxGeometry />
            <TresMeshBasicMaterial color="gray" wireframe />
          </TresMesh>
        </template>
      </Suspense>
    </TresCanvas>

  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { TresCanvas } from '@tresjs/core'
import { OrbitControls } from '@tresjs/cientos'
import TheAvatar from '@/components/avatar/TheAvatar.vue'

const estaHablando = ref(false)

const hablar = () => {
  estaHablando.value = true
}

const silenciar = () => {
  estaHablando.value = false
}
</script>
