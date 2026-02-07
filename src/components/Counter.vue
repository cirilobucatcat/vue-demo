<template>
    <div class="flex flex-col">
        <h3>Activity #1: <b>COUNTER</b></h3>
        <h2>Count state: {{ count }}</h2>
        <div class="flex gap-4">
            <!-- if you have multple changes, create a function -->
            <button @click="count++">+</button>
            <button @click="count--">-</button>
        </div>
    </div>
</template>
<script setup>
import { ref } from 'vue';

const count = ref(0)
</script>