<template>
    <p>Total price with tax: $ {{ priceWithTax }}</p>
</template>
<script setup>
import { computed, ref } from 'vue';


const price = ref(1)

const priceWithTax = computed(() => {
    return price.value * 100
});

</script>