<template>
    <div>
        <header class="bg-dark bg-opacity-50 d-flex align-items-center justify-content-center">
            <div class="text-center text-white p-4 rounded">
                <h1 class="mb-2">Quiénes Somos</h1>
                <h2 class="mb-0 fw-light">Visión, Misión y Valores</h2>
            </div>
        </header>

        <div class="container mt-5 mb-5">
            <p class="text-muted fs-5">
                INFINITY, perteneciente al Grupo Empresarial Euro-Latín Group, ha puesto en el centro de
                sus prioridades, la entrega de Servicios Profesionales y Soluciones Integrales de alta calidad y
                excelencia
                en materia Inmobiliaria y Habitacional, destinadas a cubrir la más amplia gama de requerimientos y
                exigencias de nuestros Clientes al momento de Vender, Adquirir, Construir, Arrendar, Tramitar,
                Regularizar,
                Promocionar o Administrar un Bien Raíz.

                De esta manera, INFINITY se transforma en sinónimo de Protección, Eficiencia y Optimización de la
                Rentabilidad Patrimonial de nuestros Clientes, dentro de un marco Jurídico, Ético y Profesional, basado
                en
                la Confianza, Responsabilidad, Puntualidad y Cumplimiento de cada Compromiso contraído, con un servicio
                de
                apoyo permanente y atención personalizada por parte de nuestros Ejecutivos.
            </p>



            <div class="accordion" id="accordionExample">
                <div class="accordion-item">
                    <h2 class="accordion-header" id="headingOne">
                        <button class="accordion-button" type="button" data-bs-toggle="collapse"
                            data-bs-target="#collapseOne" aria-expanded="true" aria-controls="collapseOne">
                            <h4 class="mb-0">Visión</h4>
                        </button>
                    </h2>
                    <div id="collapseOne" class="accordion-collapse collapse show" aria-labelledby="headingOne"
                        data-bs-parent="#accordionExample">
                        <div class="accordion-body">
                            <p class="text-muted fs-5">
                                Ser una Empresa Líder por excelencia en el Sector Inmobiliario y de Inversiones, con un
                                amplio Portafolio de Servicios y Proyectos a disposición de nuestros Clientes, con una
                                extensa Cobertura de Mercado, operando sobre la base de la Confianza y Seriedad en la
                                búsqueda de ampliar el valor de sus inversiones y satisfacción de sus necesidades.
                            </p>
                        </div>
                    </div>
                </div>
                <div class="accordion-item">
                    <h2 class="accordion-header" id="headingTwo">
                        <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse"
                            data-bs-target="#collapseTwo" aria-expanded="false" aria-controls="collapseTwo">
                            <h4 class="mb-0">Misión</h4>
                        </button>
                    </h2>
                    <div id="collapseTwo" class="accordion-collapse collapse" aria-labelledby="headingTwo"
                        data-bs-parent="#accordionExample">
                        <div class="accordion-body">
                            <p class="text-muted fs-5">
                                Brindar un Servicio Integral de Calidad, basado en la Confianza, Responsabilidad,
                                Puntualidad y Cumplimiento, para la Adquisición, Venta, Construcción, Arriendo,
                                Tramitación,
                                Regularización, Promoción o Administración de un Bien Raíz, entregando Soluciones
                                Oportunas
                                y Eficientes a las necesidades de nuestros Clientes.
                            </p>
                            <p class="text-muted fs-5">

                                Entregar Asistencia y Orientación Profesional a la obtención de Financiamiento, Créditos
                                Hipotecarios, Trámites Legales y Jurídicos, así como en Materia Comercial, de Gestión y
                                Marketing, mediante Asesorías Personalizadas y Especializadas.
                            </p>
                            <p class="text-muted fs-5">
                                Poner a disposición de nuestros Clientes, un Equipo de Profesionales con experiencia en
                                otorgar Valor y Calidad de Servicio, en una esfera de Alto Compromiso Moral y Ético.
                            </p>
                            <p class="text-muted fs-5">
                                Disponer de Proyectos Inmobiliarios enfocados en la Calidad de Vida de las Personas,
                                buscando entregar la mejor relación Precio-Calidad, al tiempo de brindar una experiencia
                                de
                                compra de primer nivel.
                            </p>
                        </div>
                    </div>
                </div>
                <div class="accordion-item">
                    <h2 class="accordion-header" id="headingThree">
                        <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse"
                            data-bs-target="#collapseThree" aria-expanded="false" aria-controls="collapseThree">
                            <h4 class="mb-0">Valores Corporativos</h4>
                        </button>
                    </h2>
                    <div id="collapseThree" class="accordion-collapse collapse" aria-labelledby="headingThree"
                        data-bs-parent="#accordionExample">
                        <div class="accordion-body">
                            <ul class="list-group list-group-flush">
                                <li class="list-group-item text-muted fs-5">Confianza</li>
                                <li class="list-group-item text-muted fs-5">Profesionalismo</li>
                                <li class="list-group-item text-muted fs-5">Responsabilidad</li>
                                <li class="list-group-item text-muted fs-5">Excelencia</li>
                                <li class="list-group-item text-muted fs-5">Puntualidad</li>
                                <li class="list-group-item text-muted fs-5">Eficacia</li>
                                <li class="list-group-item text-muted fs-5">Compromiso</li>
                                <li class="list-group-item text-muted fs-5">Satisfacción</li>
                                <li class="list-group-item text-muted fs-5">Integridad</li>
                                <li class="list-group-item text-muted fs-5">Orientación al Cliente</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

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
</style>
