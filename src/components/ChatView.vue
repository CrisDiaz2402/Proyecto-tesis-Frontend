<template>
  <div class="flex h-full bg-gray-900 text-white overflow-hidden">

    <div class="w-1/2 h-full">
      <TresCanvas clear-color="#111827" shadows>
        <TresPerspectiveCamera :position="[0, 1.7, 1.3]" :look-at="[0, 1.65, 0]" :fov="45" />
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

    <div class="w-1/2 h-full flex flex-col border-l border-gray-700">

      <div ref="mensajesRef" class="flex-1 overflow-y-auto p-4 space-y-3">
        <div
          v-for="(msg, i) in mensajes"
          :key="i"
          class="flex"
          :class="msg.role === 'user' ? 'justify-end' : 'justify-start'"
        >
          <div
            class="max-w-xs lg:max-w-md px-4 py-2 rounded-2xl text-sm leading-relaxed break-words"
            :class="msg.role === 'user'
              ? 'bg-blue-600 text-white rounded-br-sm'
              : 'bg-gray-700 text-gray-100 rounded-bl-sm'"
          >
            {{ msg.text }}
          </div>
        </div>

        <div v-if="esperando" class="flex justify-start">
          <div class="bg-gray-700 px-4 py-3 rounded-2xl rounded-bl-sm flex space-x-1 items-center">
            <span class="w-2 h-2 bg-gray-400 rounded-full animate-bounce" style="animation-delay: 0ms"></span>
            <span class="w-2 h-2 bg-gray-400 rounded-full animate-bounce" style="animation-delay: 150ms"></span>
            <span class="w-2 h-2 bg-gray-400 rounded-full animate-bounce" style="animation-delay: 300ms"></span>
          </div>
        </div>
      </div>

      <div class="flex items-center gap-2 p-3 border-t border-gray-700 bg-gray-800">
        <input
          v-model="inputTexto"
          type="text"
          placeholder="Escribe un mensaje..."
          class="flex-1 bg-gray-700 text-white placeholder-gray-400 rounded-full px-4 py-2 text-sm outline-none focus:ring-2 focus:ring-blue-500"
          @keydown.enter="enviarMensaje(inputTexto)"
        />

        <button
          @click="toggleAudio"
          class="flex-shrink-0 w-10 h-10 rounded-full flex items-center justify-center transition-colors"
          :class="escuchando ? 'bg-red-600 animate-pulse' : 'bg-gray-700 hover:bg-gray-600'"
          title="Grabar voz"
        >
          <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 text-white" viewBox="0 0 24 24" fill="currentColor">
            <path d="M12 1a4 4 0 0 1 4 4v6a4 4 0 0 1-8 0V5a4 4 0 0 1 4-4z"/>
            <path d="M19 10a1 1 0 0 0-2 0 5 5 0 0 1-10 0 1 1 0 0 0-2 0 7 7 0 0 0 6 6.92V19H9a1 1 0 0 0 0 2h6a1 1 0 0 0 0-2h-2v-2.08A7 7 0 0 0 19 10z"/>
          </svg>
        </button>

        <button
          @click="enviarMensaje(inputTexto)"
          class="flex-shrink-0 w-10 h-10 rounded-full bg-blue-600 hover:bg-blue-500 flex items-center justify-center transition-colors"
          title="Enviar mensaje"
        >
          <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 text-white" viewBox="0 0 24 24" fill="currentColor">
            <path d="M2.01 21L23 12 2.01 3 2 10l15 2-15 2z"/>
          </svg>
        </button>
      </div>

    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, nextTick } from 'vue'
import { TresCanvas } from '@tresjs/core'
import TheAvatar from './avatar/TheAvatar.vue'

const mensajes = ref<{ role: 'user' | 'bot'; text: string }[]>([])
const inputTexto = ref('')
const esperando = ref(false)
const escuchando = ref(false)
const estaHablando = ref(false)
const mensajesRef = ref<HTMLDivElement | null>(null)

const RASA_URL = import.meta.env.VITE_RASA_URL ?? 'http://localhost:5005'

async function scrollAbajo() {
  await nextTick()
  if (mensajesRef.value) {
    mensajesRef.value.scrollTop = mensajesRef.value.scrollHeight
  }
}

function hablarTexto(texto: string) {
  if (!window.speechSynthesis) return
  window.speechSynthesis.cancel()
  const utterance = new SpeechSynthesisUtterance(texto)
  utterance.lang = 'es-ES'
  estaHablando.value = true
  utterance.onend = () => { estaHablando.value = false }
  utterance.onerror = () => { estaHablando.value = false }
  window.speechSynthesis.speak(utterance)
}

async function enviarMensaje(texto: string) {
  if (!texto.trim() || esperando.value) return
  mensajes.value.push({ role: 'user', text: texto })
  inputTexto.value = ''
  esperando.value = true
  await scrollAbajo()

  try {
    const res = await fetch(`${RASA_URL}/webhooks/rest/webhook`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ sender: 'usuario', message: texto })
    })
    const data = await res.json()
    const respuesta = data.map((d: any) => d.text).filter(Boolean).join(' ')
    const textoBot = respuesta || 'Sin respuesta.'
    mensajes.value.push({ role: 'bot', text: textoBot })
    hablarTexto(textoBot)
  } catch {
    const textoError = 'Error de conexión con el asistente.'
    mensajes.value.push({ role: 'bot', text: textoError })
    hablarTexto(textoError)
  } finally {
    esperando.value = false
    await scrollAbajo()
  }
}

function toggleAudio() {
  const SpeechRecognition =
    (window as any).SpeechRecognition || (window as any).webkitSpeechRecognition
  if (!SpeechRecognition) {
    alert('Tu navegador no soporta reconocimiento de voz.')
    return
  }
  const rec = new SpeechRecognition()
  rec.lang = 'es-ES'
  rec.interimResults = false
  escuchando.value = true
  rec.start()
  rec.onresult = (e: any) => {
    const texto = e.results[0][0].transcript
    enviarMensaje(texto)
  }
  rec.onend = () => { escuchando.value = false }
  rec.onerror = () => { escuchando.value = false }
}
</script>
