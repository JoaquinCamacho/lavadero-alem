<script setup>
import { ChevronRight } from '@lucide/vue';



const servicios =[
    { titulo: 'Recuperar el brillo de mi auto', subtitulo: 'La pintura se ve opaca o apagada.' },
    { titulo: 'Auto 0KM', subtitulo: 'Protegelo desde el primer día.' },
    { titulo: 'Quiero vender el auto', subtitulo: 'Que se vea impecable para venderlo mejor.' },
    { titulo: 'Mantenimiento de auto', subtitulo: 'Un lavado completo todos los meses.' }
]

</script>

<template>
    
    <section class="min-h-screen bg-neutral-950" id="mejora">

        <div class="flex flex-col mx-auto justify-center text-center items-center gap-5 px-4">
            <h5 class="p-3 bg-white/10 backdrop-opacity-10 w-fit rounded-2xl border-green-200 border-2 titulo">Encontrá tu servicio</h5>
            <h2 class="titulo text-center text-3xl font-extrabold lg:text-5xl">¿Qué le hace falta a tu auto?</h2>
            <p class="texto text-white/40">Contanos cómo lo ves hoy y te recomendamos el servicio justo.</p>
        </div>

        <div class="mx-auto mt-15 grid max-w-5xl grid-cols-1 gap-4 px-4 md:grid-cols-2 lg:grid-cols-3">

            <div
                v-for="servicio in servicios" :key="servicio.titulo" class="flex items-center justify-between rounded-xl border border-white/10 bg-white/5 p-5 transition duration-300 lg:hover:border-green-400 hover:cursor-pointer">
                <div class="flex flex-col">
                    <h3 class="titulo font-semibold">{{ servicio.titulo }}</h3>
                    <p class="texto mt-1 text-sm text-white/50">{{ servicio.subtitulo }}</p>

                </div>
                <ChevronRight class="text-green-400" />
                
            </div>

        </div>

    </section>

</template>