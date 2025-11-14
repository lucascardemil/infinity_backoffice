<template>
    <div class="whatsapp-chat">
        <div class="whatsapp-texto">
            <p class="mb-0 text-center">¿Necesitas ayuda?<br><strong>Chatea con nosotros</strong></p>
        </div>
        <a :href="whatsappUrl" target="_blank" class="whatsapp-icono">
            <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/WhatsApp.svg" alt="WhatsApp">
        </a>
    </div>
</template>

<script>
export default {
    props: {
        whatsapp: {
            type: Object,
            required: true
        }
    },
    data() {
        return {
            whatsappUrl: ''
        };
    },
    watch: {
        whatsapp: {
            handler(newVal) {
                this.whatsappUrl = `https://wa.me/${newVal.numero}?text=${encodeURIComponent(newVal.mensaje)}`;
            },
            deep: true
        }
    }
};
</script>

<style scoped>
.whatsapp-chat {
    position: fixed;
    bottom: 20px;
    right: 20px;
    display: flex;
    align-items: center;
    border-radius: 25px;
    padding: 8px 10px;
    z-index: 1000;
}

.whatsapp-texto {
    background-color: white;
    padding: 8px 20px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
    margin-right: 10px;
    font-size: 14px;
    color: #333;
    border-radius: 5px;
}

.whatsapp-icono img {
    width: 56px;
    height: 56px;
}
</style>
