<template>
    <div>
        <h1>{{ title }}</h1>
        <p>{{ content }}</p>
    </div>
</template>
<script setup>
defineProps({
    title: String,
    content: String
})
</script>
<style scoped>
div {
    padding: 10px;
    max-width: 300px;
    height: 400px;
    border: 1px solid black;
    border-radius: 8px;
}
</style>