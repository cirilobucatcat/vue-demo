<template>
    <p 
        :class="{ active: isGreaterOrEqual100, inactive: totalValue <= 20 }"
        :style="{ fontSize: myValue + 'px'}"
    >My Text</p>
    <button @click="increment">+</button>
    <button @click="decrement">-</button>
</template>
<script setup>
import { computed, ref } from 'vue';


const myValue = ref(32)

const totalValue = computed(() => {
    return myValue.value + 2
})

const isGreaterOrEqual100 = computed(() => {
    return totalValue.value >= 100
})

function increment() {
    myValue.value++
}

function decrement() {
    myValue.value--
}
</script>
<style>
.active {
    color: green;
}
.inactive {
    color: red;
}
</style>