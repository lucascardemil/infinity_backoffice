<template>
    <div class="container pt-5 pb-5">
        <div class="row justify-content-center pb-5">
            <div class="col-auto">
                <p class="text-center texto-titulo">PROPIEDADES</p>
                <h2>Recomendado para ti</h2>
            </div>
        </div>

        <div class="d-flex flex-column flex-md-row mb-5">
            <div class="search-bar flex-column flex-md-row align-items-start align-items-md-center">
                <div class="search-section">
                    <label>Region</label>
                    <select class="form-select border-0" v-model="regionSeleccionada" @change="actualizarComunas">
                        <option value="" selected>Seleccione Region</option>
                        <option v-for="ubicacion in ubicaciones" :key="ubicacion.region" :value="ubicacion.region">
                            {{ ubicacion.region }}
                        </option>
                    </select>

                </div>
                <div class="search-section">
                    <label>Comuna</label>
                    <select class="form-select border-0" v-model="comunaSeleccionada">
                        <option value="" selected>Seleccione Comuna</option>
                        <option v-for="comunas in comunas" :key="comunas" :value="comunas">
                            {{ comunas }}
                        </option>
                    </select>

                </div>
                <div class="search-section">

                    <label>Tipo de Propiedad</label>
                    <select class="form-select border-0" v-model="tipoPropiedadSeleccionada">
                        <option value="" selected>Ver Todas</option>
                        <option v-for="tipo_propiedad in tipos_propiedades" :key="tipo_propiedad.id"
                            :value="tipo_propiedad.id">
                            {{ tipo_propiedad.nombre }}
                        </option>
                    </select>

                </div>
            </div>
            <template>
                <button class="search-btn-reset" @click="limpiarFiltros()"><i
                        class="bi bi-arrow-clockwise fs-3"></i></button>
                <button class="search-btn btn-base-dv" @click="buscarPropiedades">Buscar</button>
            </template>
        </div>

        <LoadingCardPropiedades v-if="loading"></LoadingCardPropiedades>
        <template v-else>
            <div v-if="obtenerPropiedadesPorTipo.length === 0" class="alert alert-warning" role="alert">
                No se encontraron propiedades que coincidan con los filtros seleccionados.
            </div>
            <div class="row row-cols-1 row-cols-sm-1 row-cols-md-2 row-cols-lg-3 row-cols-xl-3">
                <div class="col pb-3" v-for="propiedad in propiedadesParaMostrar">
                    <CardPropiedades :propiedad="propiedad"></CardPropiedades>
                </div>
            </div>
            <div class="row" v-if="obtenerPropiedadesPorTipo.length > propiedadesMostradas">
                <div class="col-12 text-center mt-12">
                    <button class="btn btn-base-dv" @click="verMasPropiedades">
                        Ver más propiedades
                    </button>
                </div>
            </div>
        </template>
    </div>
</template>
<script>
import CardPropiedades from '../CardPropiedades/CardPropiedades.vue';
import LoadingCardPropiedades from '../Cargando/LoadingCardPropiedades.vue';
import { formatoMiles } from '../../utils/formatoMiles';

export default {
    props: {
        propiedades: {
            type: Array,
            required: true,
        },
    },
    components: {
        CardPropiedades,
        LoadingCardPropiedades
    },
    data() {
        return {
            tipos_propiedades: [],
            ubicaciones: [],
            comunas: [],
            obtenerPropiedadesPorTipo: [],
            marcarBotonActivo: null,
            propiedadesMostradas: 12, // Mostrar 12 al inicio
            regionSeleccionada: '',
            comunaSeleccionada: '',
            tipoPropiedadSeleccionada: '',
            loading: false,
        };
    },
    computed: {
        propiedadesParaMostrar() {
            return this.obtenerPropiedadesPorTipo.slice(0, this.propiedadesMostradas);
        }
    },
    watch: {
        propiedades: {
            immediate: true,
            handler(propiedades) {
                if (!propiedades || propiedades.length === 0) {
                    return;
                }
                propiedades.forEach(propiedad => {
                    propiedad.valor_pesos = formatoMiles(propiedad.valor_pesos);
                });
                this.obtenerTipoPropiedades(propiedades);
                this.mostrarTodasPropiedades();
            },
        },
    },
    methods: {
        obtenerTipoPropiedades(propiedades) {
            const tiposUnicos = [];
            const regionesMap = {};

            propiedades.forEach((propiedad) => {
                if (!tiposUnicos.some(tipo => tipo.id === propiedad.tipo_propiedad.id)) {
                    tiposUnicos.push(propiedad.tipo_propiedad);
                }
                const region = propiedad.ubicacion.region;
                const comuna = propiedad.ubicacion.ciudad;
                if (!regionesMap[region]) {
                    regionesMap[region] = new Set();
                }
                regionesMap[region].add(comuna);
            });

            this.ubicaciones = Object.entries(regionesMap).map(([region, comunasSet]) => ({
                region,
                comunas: Array.from(comunasSet)
            }));

            this.tipos_propiedades = tiposUnicos;
        },

        mostrarTodasPropiedades() {
            this.marcarBotonActivo = 0;
            this.obtenerPropiedadesPorTipo = this.propiedades;
            this.propiedadesMostradas = 12;
        },

        verMasPropiedades() {
            this.propiedadesMostradas += 3;
        },

        actualizarComunas() {
            const ubicacionSeleccionada = this.ubicaciones.find(ubicacion => ubicacion.region === this.regionSeleccionada);
            this.comunas = ubicacionSeleccionada ? ubicacionSeleccionada.comunas : [];
        },

        buscarPropiedades() {
            this.loading = true;
            this.propiedadesMostradas = 12;

            setTimeout(() => {
                let filtradas = this.propiedades;

                if (this.regionSeleccionada) {
                    filtradas = filtradas.filter(
                        propiedad => propiedad.ubicacion.region === this.regionSeleccionada
                    );
                }

                if (this.comunaSeleccionada) {
                    filtradas = filtradas.filter(
                        propiedad => propiedad.ubicacion.ciudad === this.comunaSeleccionada
                    );
                }

                if (this.tipoPropiedadSeleccionada) {
                    filtradas = filtradas.filter(
                        propiedad => propiedad.tipo_propiedad.id === this.tipoPropiedadSeleccionada
                    );
                }

                this.obtenerPropiedadesPorTipo = filtradas;
                this.loading = false;
            }, 1000);
        },

        limpiarFiltros() {
            this.regionSeleccionada = '';
            this.comunaSeleccionada = '';
            this.tipoPropiedadSeleccionada = '';
            this.mostrarTodasPropiedades();
        }
    }
}
</script>