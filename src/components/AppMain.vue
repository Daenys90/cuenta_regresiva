<template>
    <div class="contenedor">
        <h1>Días para que se vaya Kast</h1>
        
        <div v-if="terminado" class="mensaje-final">
            <h2>¡Por fin se va!</h2>
        </div>

        <div v-else class="tiempo">
            <div class="bloque">
                <span class="numero">{{ dias }}</span>
                <span class="etiqueta">Días</span>
            </div>

            <div class="bloque">
                <span class="numero">{{ horas }}</span>
                <span class="etiqueta">Horas</span>
            </div>

            <div class="bloque">
                <span class="numero">{{ minutos }}</span>
                <span class="etiqueta">Minutos</span>
            </div>

            <div class="bloque">
                <span class="numero">{{ segundos }}</span>
                <span class="etiqueta">Segundos</span>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'; // Faltaba importar los ciclos de vida

const fechaDestino = new Date(2030, 2, 11, 11, 0, 0).getTime();

const dias = ref(0);
const horas = ref(0);
const minutos = ref(0);
const segundos = ref(0);
const terminado = ref(false);

let intervalo;

const actualizarCuentaRegresiva = () => {
    const ahora = new Date().getTime();
    const distancia = fechaDestino - ahora;

    if (distancia < 0){
        terminado.value = true;
        clearInterval(intervalo);
        return;
    }
    
    dias.value = Math.floor(distancia / (1000 * 60 * 60 * 24));
    horas.value = Math.floor((distancia % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
    minutos.value = Math.floor((distancia % (1000 * 60 * 60)) / (1000 * 60));
    segundos.value = Math.floor((distancia % (1000 * 60)) / 1000);
}; // ¡Faltaba esta llave para cerrar la función!

// Faltaba decirle a Vue que inicie el temporizador al cargar la página
onMounted(() => {
    actualizarCuentaRegresiva();
    intervalo = setInterval(actualizarCuentaRegresiva, 1000);
});

onUnmounted(() => {
    clearInterval(intervalo);
});
</script>

<style scoped>
.contenedor {
    text-align: center;
    font-family: 'Poppins', sans-serif;
    padding: 20px;  
}

.tiempo {
    display: flex;
    justify-content: center;
    gap: 20px;
    margin-top: 20px;
}

.bloque {
    display: flex;
    flex-direction: column;
    background-color: #f0f0f0;
    padding: 15px 20px;
    border-radius: 8px;
    min-width: 80px;
}

.numero {
    font-size: 2rem;
    font-weight: bold;
    color: #333;
}

.etiqueta {
    font-size: 0.9rem;
    color: #666;
    text-transform: uppercase;
}

.mensaje-final {
    color: #e74c3c;
    margin-top: 20px;
}
</style>