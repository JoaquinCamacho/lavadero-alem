<script setup>
import { Star, Quote, Car } from '@lucide/vue'
import { personas } from '@/data/testimonios';
</script>

<template>

    <section id="testimonios" class="bg-linear-to-b from-neutral-950 to-green-950 text-white py-10">

        <div class="flex flex-col mx-auto justify-center text-center items-center gap-5 px-4 py-10">

            <h2 class="p-3 bg-white/10 backdrop-opacity-10 w-fit rounded-2xl border-green-200 border-2 titulo">Testimonios</h2>
            <p class="titulo text-center text-3xl font-extrabold lg:text-5xl">Algunos de nuestros clientes que nos visitan</p>
        </div>


        <div class="flex snap-x snap-mandatory gap-4 overflow-x-auto px-4 pb-4 scrollbar-width:none lg:mx-auto lg:grid lg:max-w-6xl lg:grid-cols-3 lg:overflow-visible lg:pb-0">

            <div
                v-for="p in personas"
                :key="p.texto"
                class="relative flex w-80 shrink-0 snap-center flex-col gap-4 overflow-hidden rounded-2xl border border-white/10 bg-white/5 p-6 transition duration-300 lg:hover:-translate-y-1 lg:hover:border-green-400 lg:hover:shadow-lg lg:hover:shadow-green-500/30"
            >

                <Quote :size="90" class="absolute -right-2 -top-2 text-green-500/10" />

                <div class="relative flex gap-1 text-amber-400">
                    <Star v-for="n in 5" :key="n" :size="18" fill="currentColor" />
                </div>

                <p class="texto relative flex-1 leading-relaxed text-white/80">“{{ p.texto }}”</p>

                <div class="relative flex items-center gap-3 border-t border-white/10 pt-4">
                    <div class="flex h-11 w-11 shrink-0 items-center justify-center rounded-full bg-green-500 text-black">
                        <Car :size="22" />
                    </div>
                    <div>
                        <p class="titulo font-semibold">{{ p.auto }}</p>
                        <p class="texto text-sm text-green-300">Cliente del lavadero</p>
                    </div>
                </div>

            </div>
        </div>

    </section>

</template>