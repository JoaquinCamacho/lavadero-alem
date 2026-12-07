<script setup>
import { Check } from '@lucide/vue'
import {packs} from '../data/packs.js'

</script>

<template>
    
        <section id="packs" class="bg-neutral-950 py-15 text-white">

            <div class="mx-auto max-w-7xl px-4">

                <h2 class="titulo text-center text-3xl font-extrabold lg:text-5xl">Elegí tu pack</h2>
                    <p class="texto mx-auto mt-3 max-w-xl text-center text-white/50">
                    Del mantenimiento completo a la corrección de pintura.
                    </p>

                    <div class="mt-14 grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-4">

                        <div v-for="pack in packs" :key="pack.servicio" :id="pack.servicio.toLowerCase()" :class="pack.destacado ? 'border-2 border-amber-400 brillo-oro lg:hover:-translate-y-2' : 'border border-white/10 lg:hover:-translate-y-2 lg:hover:border-green-400 lg:hover:shadow-xl lg:hover:shadow-green-500/30'" class="group relative flex flex-col rounded-2xl bg-white/5 p-6 transition duration-300">
                                <span
                                    v-if="pack.destacado"
                                    class="titulo absolute -top-3 left-1/2 -translate-x-1/2 whitespace-nowrap rounded-full bg-amber-400 px-4 py-1 text-xs font-bold text-black"
                                    >
                                    ★ El más elegido
                                </span>


                        <div class="pointer-events-none absolute inset-0 rounded-2xl bg-linear-to-b from-green-500/0 to-green-500/10 opacity-0 transition duration-300 group-hover:opacity-100"></div>

                            <h3 class="titulo relative text-2xl font-extrabold">{{ pack.servicio }}</h3>

                        <div class="relative my-4 h-0.5 w-10 bg-green-500 transition-all duration-300 group-hover:w-24"></div>

                        <ul class="relative flex-1 space-y-3">
                            <li v-for="item in pack.items" :key="item" class="texto flex items-start gap-2 text-sm text-white/70">
                            <Check :size="18" class="mt-0.5 shrink-0 text-green-400" />
                            {{ item }}
                            </li>
                        </ul>

                        <a
                            :href="pack.wsp"
                            target="_blank"
                            rel="noopener"
                            class="titulo relative mt-6 rounded-lg bg-green-500 p-3 text-center font-semibold text-black transition duration-300 hover:bg-green-400"
                        >
                            Consultar
                        </a>
                        </div>

                    </div>
            </div>
    </section>

</template>