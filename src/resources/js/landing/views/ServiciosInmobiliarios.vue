<template>
    <div>
        <header class="bg-dark bg-opacity-50 d-flex align-items-center justify-content-center">
            <div class="text-center text-white p-4 rounded">
                <h1 class="mb-2">Servicios Inmobiliarios</h1>
            </div>
        </header>

        <div class="container mt-5 mb-5">
            <section class="py-5">
                <div class="container">
                    <div class="row g-4">
                        <div v-for="(servicio, idx) in servicios" :key="idx" class="col-md-6 col-lg-4">
                            <div class="card border-0 shadow-lg h-100 card-hover" @click="abrirModal(servicio)">
                                <div class="card-body">
                                    <h5 class="card-title mb-0">{{ servicio.titulo }}</h5>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </section>
        </div>

        <!-- Modal -->
        <div v-if="modalAbierto" class="modal-backdrop-custom" @click.self="cerrarModal">
            <div class="modal-custom">
                <h4>{{ modalServicio.titulo }}</h4>
                <template v-if="Array.isArray(modalServicio.descripcion)">
                    <ul class="modal-custom-list">
                        <li class="text-muted fs-5" v-for="(item, i) in modalServicio.descripcion" :key="i">{{ item }}
                        </li>
                    </ul>
                    <template v-if="modalServicio.descripcionAdicional">
                        <h6 class="fs-5">Otros Servicios inmobiliarios:</h6>
                        <ul class="modal-custom-list">
                            <li class="text-muted fs-5"
                                v-for="(item, i) in modalServicio.descripcionAdicional['Otros Servicios inmobiliarios:']"
                                :key="i">{{ item }}</li>
                        </ul>
                    </template>
                </template>
                <template v-else>
                    <p class="text-muted fs-5">{{ modalServicio.descripcion }}</p>
                </template>
                <button class="btn btn-primary mt-3" @click="cerrarModal">Cerrar</button>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue'

const servicios = [
    {
        titulo: 'Búsqueda de Bienes Raíces',
        descripcion: 'Te ayudamos a encontrar la propiedad ideal según tus necesidades.'
    },
    {
        titulo: 'Gestión de Compra y Venta de Propiedades',
        descripcion: 'Asesoría completa en procesos de compra y venta de inmuebles.'
    },
    {
        titulo: 'Arriendo de Propiedades',
        descripcion: 'Facilitamos el proceso de arriendo de tu propiedad o búsqueda de arriendo.'
    },
    {
        titulo: 'Administración de Arriendos',
        descripcion: 'Gestionamos y administramos tus propiedades en arriendo.'
    },
    {
        titulo: 'Gestión y Asesoría en Apertura de Créditos Hipotecarios y Financiamiento',
        descripcion: 'Te orientamos en la obtención de créditos hipotecarios y financiamiento.'
    },
    {
        titulo: 'Gestión en el Corretaje de Propiedades',
        descripcion: 'Intermediamos en la compra, venta o arriendo de propiedades.'
    },
    {
        titulo: 'Servicio de Orientación para la Tasación de una Propiedad y Servicio de Tasación',
        descripcion: 'Te asesoramos y realizamos tasaciones profesionales.'
    },
    {
        titulo: 'Subdivisión Predial',
        descripcion: 'Asesoría en procesos de subdivisión de terrenos.'
    },
    {
        titulo: 'Asesoría Legal para el Estudio de Título de una Propiedad',
        descripcion: 'Revisamos y analizamos títulos de propiedad para tu seguridad jurídica.'
    },
    {
        titulo: 'Asesoría Legal en la orientación de Procesos Legales',
        descripcion: [
            'Revisión y Redacción de Escrituras Públicas.',
            'Revisión y Redacción de Contrato.',
            'Confección Promesa de Compra Venta y compraventa definitiva.',
            'Temas particulares y de controversia.',
            'Arrendamiento de un Bien Raíz.',
            'Partición de un Bien Raíz.',
            'Servicio de Apoyo y Gestión en el Proceso de Remate de un Bien Raíz (Demandado; Demandante y/o Comprador).',
            'Servicio de Apoyo Jurídico para la recuperación de un Inmueble.'
        ]
    },
    {
        titulo: 'Asesoría y apoyo en los trámites para la obtención de documentos de una propiedad',
        descripcion: 'Te ayudamos a gestionar y obtener documentos legales de tu propiedad.'
    },
    {
        titulo: 'Revisión de Antecedentes Financieros de Potenciales Clientes',
        descripcion: 'Analizamos antecedentes financieros para operaciones seguras.'
    },
    {
        titulo: 'Servicio de Marketing y Gestión Comercial de la Propiedad',
        descripcion: [
            "Confección de la Carpeta Técnica del Inmueble.",
            "Servicios Legales",
            "Asistencia en Promoción y Publicidad de un Bien Raíz.",
            "Servicio de Fotografía Profesional.",
            "Publicación en Portales Inmobiliarios.",
            "Publicación en Medios de Comunicación masiva.",
            "Publicidad en Página Web INFINITY y Redes Sociales.",
            "Cobranza de la renta del inmueble.",
            "Verificación y Control del Pago Arriendos Diarios y Mensuales",
        ],
        descripcionAdicional: {
            "Otros Servicios inmobiliarios:": [
                "Construcción",
                "Reparación",
                "Habilitación",
                "Remodelación",
                "Acondicionamiento"
            ]
        }
    },
    {
        titulo: 'Otros Temas Particulares y de Controversias',
        descripcion: 'Consultas y asesorías en temas particulares o controversias inmobiliarias.'
    }
]

const modalAbierto = ref(false)
const modalServicio = ref({ titulo: '', descripcion: '' })

function abrirModal(servicio) {
    modalServicio.value = servicio
    modalAbierto.value = true
}
function cerrarModal() {
    modalAbierto.value = false
}
</script>

<style scoped>
header {
    background-image: url('/images/quienes_somos.webp');
    background-size: cover;
    background-position: center;
    height: 300px;
}

header .text-center {
    background: rgba(0, 0, 0, 0.5);
    padding: 20px;
    border-radius: 10px;
}

.card-hover {
    transition: transform 0.2s, box-shadow 0.2s;
    cursor: pointer;
}

.card-hover:hover {
    transform: translateY(-8px) scale(1.03);
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.18);
    background: #f8f9fa;
}

/* Modal styles */
.modal-backdrop-custom {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: rgba(0, 0, 0, 0.5);
    z-index: 1050;
    display: flex;
    align-items: center;
    justify-content: center;
}

.modal-custom {
    background: #fff;
    padding: 2rem;
    border-radius: 12px;
    max-width: 500px;
    width: 100%;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
}

@media screen and (max-width: 425px) {
    .modal-custom {
        max-width: 400px;
    }

    .modal-custom-list {
        li {
            font-size: 16px !important;
        }
    }
}
</style>
