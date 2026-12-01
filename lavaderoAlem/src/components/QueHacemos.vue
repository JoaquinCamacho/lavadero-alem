<script setup>

import interior from '../assets/images/interior.jpeg'
import exterior from '../assets/images/exteriorPulido.jpeg'
import mantenimiento from '../assets/images/lavadoMantenimiento.jpeg'

const queHacemos=[
    {servicio: 'Detallado interior', imagen:interior,texto:'Limpieza profunda de butacas, alfombras y tapizados. Acondicionado de cueros y plásticos' },
    {servicio:'Exterior y pulido', imagen:exterior,texto:'Lavado a mano, descontaminado y pulido para eliminar marcas y devolver el brillo.'},
    {servicio:'Lavado y mantenimiento', imagen:mantenimiento,texto:'Lavado a mano interior y exterior, limpieza de vidrios y llantas, y cera de protección para mantener tu auto impecable mes a mes.'}
]

</script>

<template>

    <section id="servicios" class="bg-neutral-950 bg-[radial-gradient(800px_400px_at_50%_0%,rgba(34,197,94,0.18),transparent)] py-20 text-white">

        <div class="mx-auto max-w-6xl px-4">

            <h2 class="titulo text-center text-3xl font-extrabold lg:text-5xl">¿Qué hacemos?</h2>
            <p class="texto mx-auto mt-3 max-w-xl text-center text-white/60 lg:text-xl">
                Tres servicios para que tu auto se vea y se sienta nuevo.
            </p>

        <div class="mt-12 grid gap-6 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="item in queHacemos" :key="item.servicio" class="overflow-hidden rounded-2xl border border-green-200/30 bg-white/5 transition duration-300 hover:scale-105 hover:shadow-lg hover:shadow-green-500/30">

                <img :src="item.imagen" :alt="item.servicio" class="aspect-video w-full object-cover" />

                <div class="p-5">
                    <h3 class="titulo text-xl font-bold">{{ item.servicio }}</h3>
                    <p class="mt-2 text-white/70 texto">{{ item.texto }}</p>
                </div>
            </div>

        </div>

    </div>

</section>


</template>