<script setup>
import { ChevronRight } from '@lucide/vue';

const packs = [
    {servicio:'Bronce',
        items:[
            'Detallado interior y exterior',
            'Detallado de llantas',
            'Limpieza de tapizados',
            'Repasada de motor',
            'Acondicionado interior y exterior',
            'Aplicacion de cera liquida'
        ]
    },
    {
        servicio:'Plata',
            items:[

            'Detallado interior y exterior',
            'Detallado de llantas',
            'Acondicionado interior y exterior',
            'Repasada de motor',
            'Descontaminado de exterior',
            'Pulido de opticas',
            'Abrillantado de carroceria (hasta 4 meses)',
            'Aplicacion de cera liquida'
        ]
    },
    {
        servicio:'Oro',
            items:[
            
                'Detallado de interior y exterior',
                'Detallado de llantas',
                'Acondicionado interior y exterior',
                'Repasada de motor',
                'Pulido de opticas',
                'Correccion de pintura (3 pasos)',
                'Aplicacion de cera liquida'
            ]
    },
    {
        servicio:'Mantenimiento',
            items:[
                'Aspirado y perfumado',
                'Detallado con APC',
                'Acondicionado de plasticos y alfombras',
                'Bolsas para residuos',
                'Papel protector de alfombra',
                'Film protector de volante',
                'Lavado de carrocería al detalle',
                'Encerado completo',
                'Acondicionado de plasticos',
                'Revitalización de cubiertas'
            ]
    }
]

const servicios =[
    {titulo:'Recuperar el brillo de mi auto' },
    {titulo:'Auto 0KM'},
    {titulo:'Quiero vender el auto'},
    {titulo:'Mantenimiento de auto'}
]

</script>

<template>
    
    <section class="min-h-screen bg-neutral-950">

        <div class="flex flex-col mx-auto justify-center text-center items-center gap-5 px-4">
            <h5 class="p-3 bg-white/10 backdrop-opacity-10 w-fit rounded-2xl border-green-200 border-2 titulo">Encontrá tu servicio</h5>
            <h2 class="titulo text-center text-3xl font-extrabold lg:text-5xl">¿Qué le hace falta a tu auto?</h2>
            <p class="texto text-white/40">Contanos cómo lo ves hoy y te recomendamos el servicio justo.</p>
        </div>

        <div class="mx-auto mt-15 grid max-w-5xl grid-cols-1 gap-4 px-4 md:grid-cols-2 lg:grid-cols-3">

            <div
                v-for="servicio in servicios" :key="servicio.titulo" class="flex items-center justify-between rounded-xl border border-white/10 bg-white/5 p-5 transition duration-300 lg:hover:border-green-400 hover:cursor-pointer">
                <h3 class="titulo font-semibold">{{ servicio.titulo }}</h3>
                <ChevronRight class="text-green-400" />
                
            </div>

        </div>

    </section>

</template>