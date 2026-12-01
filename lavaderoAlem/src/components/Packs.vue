<script setup>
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

</script>

<template>
    
    <section class="min-h-screen bg-neutral-950">

        <div class="flex flex-col mx-auto justify-center text-center items-center gap-5 px-4">

            <div v-for="pack in packs" :key="pack.servicio">

                <h2>{{ pack.servicio }}</h2>
                <ul>
                    <li>{{ pack.items }}</li>
                </ul>
            </div>

        </div>
    </section>

</template>