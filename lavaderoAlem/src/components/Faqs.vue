<script setup>
import { faqs } from '@/data/faqs';
import { ref } from 'vue';
import { ChevronRight } from '@lucide/vue';

const cerrada = ref(false)

const alternar = (i) =>{
    if(cerrada.value === i){
        cerrada.value = false
    }else{
        cerrada.value = i
    }
}

</script>

<template>

    <section class="bg-neutral-950 bg-[radial-gradient(800px_400px_at_50%_0%,rgba(34,197,94,0.18),transparent)] py-20 text-white">

        <div class="flex flex-col mx-auto justify-center text-center items-center gap-5 px-4">
            <h2 class="titulo text-center text-3xl font-extrabold lg:text-5xl">Preguntas frecuentes</h2>
            <p class="texto text-white/40">Lo que mas nos consultan</p>
        </div>

        <div class="flex flex-col mx-auto mt-15  max-w-5xl  gap-5 lg:gap-8 px-4 " >

            <div v-for="(f, i) in faqs" :key="f.pregunta" >

                <div class="flex items-center justify-between rounded-xl border border-white/10 bg-white/5 p-5 transition duration-300 lg:hover:border-green-400 hover:cursor-pointer" @click="alternar(i)" >

                    <div class="flex flex-col" >
                        <h3 class="titulo font-semibold">{{ f.pregunta }}</h3>
                    </div>

                    <ChevronRight  :class="cerrada === i ? 'rotate-90' : ''"
                                        class="shrink-0 text-green-400 transition duration-300"/>
                </div>

                <div v-if="cerrada === i " class="mt-2 rounded-xl border-l-2 border-green-400 bg-white/5 px-5 py-4">

                    <p class="texto text-sm leading-relaxed text-white/70">{{ f.respuesta }}</p>
                </div>

            </div>

        </div>


    </section>
    


</template>