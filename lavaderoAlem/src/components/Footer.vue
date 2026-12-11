<script setup>

const wsp = "https://wa.me/5491154139603?text=Hola!%20Quiero%20reservar%20un%20turno"

</script>

<template>

    <footer class=" bg-linear-to-b from-neutral-950 via-green-950/30 to-neutral-950 text-white py-20">

        <div class="flex flex-col gap-5 mx-auto px-3 justify-center text-center items-center">

            <div class="flex justify-center gap-4  px-3 py-2 bg-white/10 backdrop-opacity-10 w-fit mx-auto rounded-2xl border-green-200 border-2 titulo text-center items-center lg:text-2xl">

                <span class="relative flex h-3 w-3">
                    <span class="absolute inline-flex h-full w-full animate-ping rounded-full bg-green-400 opacity-75"></span>
                    <span class="relative inline-flex h-3 w-3 rounded-full bg-green-500"></span>
                </span>

                <h2>Turnos abiertos esta semana</h2>
            </div>
            
            <h2 class="titulo text-4xl font-extrabold lg:text-7xl">Dejá tu auto como nuevo</h2>
            <p class="texto mx-auto max-w-xl text-lg text-white/60 lg:text-2xl">Escribinos con tu modelo y el pack que querés. Te confirmamos turno y valor sin compromiso</p>
            <a :href="wsp" target="_blank" class="titulo p-3 rounded-lg text-black bg-green-500 w-fit  mt-4 lg:mt-0 lg:self-auto transition duration-300 lg:hover:bg-green-400 lg:hover:scale-105 lg:hover:shadow-lg lg:hover:shadow-green-500/50 lg:text-lg lg:hover:cursor-pointer">Escribir por WhatsApp</a>

            <div class="flex items-center justify-center gap-10">
                    <a href="https://www.instagram.com/lavaautos.alem/" target="_blank" class="flex h-12 w-12 items-center justify-center rounded-full border border-white/10 bg-white/5 transition duration-300 lg:hover:-translate-y-1 lg:hover:border-green-400 lg:hover:shadow-lg lg:hover:shadow-green-500/30">
                        <img src="../assets/images/instagram.png" alt="Instagram" class="h-6 w-6 object-contain">
                    </a>
                    <a href="https://www.tiktok.com/@lavaautos.alem" target="_blank" class="flex h-12 w-12 items-center justify-center rounded-full border border-white/10 bg-white/5 transition duration-300 lg:hover:-translate-y-1 lg:hover:border-green-400 lg:hover:shadow-lg lg:hover:shadow-green-500/30">
                        <img src="../assets/images/tik-tok.png" alt="TikTok" class="h-6 w-6 object-contain">
                    </a>
            </div>
        </div>

        <div class="mx-auto mt-8 flex max-w-6xl flex-col items-center gap-1 px-4 text-xs text-white/40 lg:flex-row lg:justify-center">
            <p>Hecho por <a href="https://www.instagram.com/joacocamachoo" target="_blank" class="hover:text-green-400">JoaquinCamacho</a></p>
        </div>


    </footer>

</template>