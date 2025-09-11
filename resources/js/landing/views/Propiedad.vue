<template>
    <div>
        <BloqueImagenes :imagenes="propiedad.imagenes"></BloqueImagenes>
        <BloqueDetallePropiedad :propiedad="propiedad" :propiedades_destacadas="propiedades"></BloqueDetallePropiedad>
        <Whatsapp v-show="whatsapp.estado" :whatsapp="whatsapp"/>
    </div>
</template>
<script>
import servicesPropiedades from '../mixins/propiedades/servicesPropiedades';
import servicesAgentes from '../mixins/agentes/servicesAgentes';
import servicesWhatsapp from "../mixins/whatsapp/servicesWhatsapp";

import BloqueImagenes from '../components/DetallePropiedad/BloqueImagenes.vue';
import BloqueDetallePropiedad from '../components/DetallePropiedad/BloqueDetallePropiedad.vue';
import Whatsapp from "../components/Whatsapp/Whatsapp.vue";

export default {
    mixins: [servicesPropiedades, servicesAgentes, servicesWhatsapp],
    components: {
        BloqueImagenes,
        BloqueDetallePropiedad,
        Whatsapp,
    },
    props: ['propiedad'],
    created() {
        this.fetchAllPropiedades();
        this.fetchAllAgentes();
        this.fetchAllWhatsapp();
    },
}
</script>
