<script setup>
import { ChevronRight } from '@lucide/vue';
import { packs } from '@/data/packs';
import { ref } from 'vue';

const servicios =ref([
    { titulo: 'Recuperar el brillo de mi auto', subtitulo: 'La pintura se ve opaca o apagada.',paquete:packs[1],estado:false },
    { titulo: 'Auto 0KM', subtitulo: 'Protegelo desde el primer día.',paquete:packs[2],estado:false },
    { titulo: 'Quiero vender el auto', subtitulo: 'Que se vea impecable para venderlo mejor.',paquete:packs[0],estado:false },
    { titulo: 'Mantenimiento de auto', subtitulo: 'Un lavado completo todos los meses.',paquete:packs[3],estado:false },
    {titulo: 'Las ópticas están amarillentas', subtitulo: 'Los faros se ven opacos y sin transparencia.',paquete:packs[4],estado:false},
    {titulo:'Personalizado',subtitulo:'Buscas algo mas asemejado a lo tuyo', paquete:packs[5],estado:false}
])

const buscarServicio = (nombre) => packs.find((pack)=>pack.servicio === nombre)

</script>

<template>
    
    <section class="min-h-screen bg-neutral-950" id="mejora">

        <div class="flex flex-col mx-auto justify-center text-center items-center gap-5 px-4">
            <h5 class="p-3 bg-white/10 backdrop-opacity-10 w-fit rounded-2xl border-green-200 border-2 titulo">Encontrá tu servicio</h5>
            <h2 class="titulo text-center text-3xl font-extrabold lg:text-5xl">¿Qué le hace falta a tu auto?</h2>
            <p class="texto text-white/40">Contanos cómo lo ves hoy y te recomendamos el servicio justo.</p>
        </div>

        <div class="flex flex-col mx-auto mt-15  max-w-5xl  gap-4 px-4 ">

            <div v-for="servicio in servicios" :key="servicio.titulo"  >

                <div class="flex items-center justify-between rounded-xl border border-white/10 bg-white/5 p-5 transition duration-300 lg:hover:border-green-400 hover:cursor-pointer" @click="servicio.estado = !servicio.estado">


                    <div class="flex flex-col" >
                        <h3 class="titulo font-semibold">{{ servicio.titulo }}</h3>
                        <p class="texto mt-1 text-sm text-white/50">{{ servicio.subtitulo }}</p>
                    </div>

                        <ChevronRight  :class="servicio.estado ? 'rotate-90' : ''"
                                        class="text-green-400 transition duration-300"/>
                </div>

                <div v-if="servicio.estado" class="mt-2 rounded-2xl border border-green-400/50 bg-green-500/10 p-6 text-left">

                    <h2 class="titulo text-3xl font-extrabold">{{ servicio.paquete.servicio }}</h2>
                    <h4 class="titulo mt-1 text-lg font-semibold text-green-300">{{ servicio.paquete.resumen }}</h4>
                    <p class="texto mt-3 text-sm text-white/60">{{ servicio.paquete.descripcion }}</p>

                        <div class="mt-6 grid gap-6 border-t border-white/10 pt-6 md:grid-cols-2">

                            <div>
                                <h4 class="titulo mb-3 font-bold">¿Qué hacemos?</h4>
                                <ol class="texto list-decimal space-y-2 pl-5 text-sm text-white/70 marker:font-bold marker:text-green-400">
                                    <li v-for="paso in servicio.paquete.pasos" :key="paso">
                                    {{ paso }}
                                    </li>
                                </ol>
                            </div>

                            <div>
                                <h4 class="titulo mb-3 font-bold">Recomendado si</h4>
                                <ul class="texto space-y-2 text-sm text-white/70">
                                    <li v-for="item in servicio.paquete.recomendado" :key="item" class="flex items-start gap-2">
                                    <span class="text-green-400">✓</span>
                                    {{ item }}
                                    </li>
                                </ul>
                            </div>

                        </div>

                                <a
                                    :href="`#${servicio.paquete.servicio.toLowerCase()}`"
                                    class="titulo mt-6 inline-block font-semibold text-green-400 transition duration-300 hover:translate-x-1 hover:text-green-300"
                                >
                                    Ver todo lo que incluye {{ servicio.paquete.servicio }} ↓
                                </a>

                </div>

            </div>


        </div>

    </section>

</template>