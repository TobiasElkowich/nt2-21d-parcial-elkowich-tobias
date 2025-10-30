<template>
    <div class="mt-3 ml-3">
        <h1>Conversor de Temperatura</h1>
    </div>
    <div class="container-fluid mt-3" id="app">
        <label for="tempInput">Ingrese Temperatura en C°</label>
        <input type="text" class="form-control" v-model="temperaturaC" placeholder="Ingrese Temperatura C°" id="tempInput">

        <label for="tempF" class="mt-3">Temperatura en F</label>
        <input type="text" class="form-control" v-model="temperaturaF" placeholder="Ingrese Temperatura C° para calcular" id="tempF" disabled :style="{ color: colorTexto }">

        <label for="tempK" class="mt-3">Temperatura en K</label>
        <input type="text" class="form-control" v-model="temperaturaK" placeholder="Ingrese Temperatura C° para calcular" id="tempK" disabled :style="{ color: colorTexto }">
    </div>
    <div class="mt-3 ml-3">
        <p>Pregunta 1: (C) @click</p>
        <p>Pregunta 2: (C) Los espacios adelante y atrás en una entrada de texto</p>
        <p>Pregunta 3: (A) Definir el path y el componente activo para esa ruta</p>
    </div>
</template>
<script>
import { ref, computed } from 'vue';

export default {
    name: "Conversor",
    setup() {
        const temperaturaC = ref('')

        const temperaturaF = computed(() => {
            const v = temperaturaC.value
            if (v === '' || isNaN(Number(v))) return ''
            const num = Number(v)
            return (num * 9 / 5 + 32).toFixed(2)
        })

        const temperaturaK = computed(() => {
            const v = temperaturaC.value
            if (v === '' || isNaN(Number(v))) return ''
            const num = Number(v)
            return (num + 273.15).toFixed(2)
        })

        const colorTexto = computed(() => {
            const v = temperaturaC.value
            if (v === '' || isNaN(Number(v))) return 'none'
            const num = Number(v)
            let color = 'none'
            if(num <= 0){
                color = "blue"
            }else if(num < 15){
                color = "magenta"
            }else{
                color = "red"
            }
            return color
        })

        return {
            temperaturaC,
            temperaturaF,
            temperaturaK,
            colorTexto
        };
    }
};
</script>