<template>
    <div>
        <h1>{{ title }}</h1>
        <p v-if="disabledButton">Test 123</p>
        <button v-bind="value" @click="changeThis">{{ disabledButton ? 'The button is disabled' : 'Click me' }}</button>


        <form @submit.prevent="changeThis">
            <button>Test</button>
        </form>
    </div>
</template>

<script setup>
import { ref } from 'vue';

const value = ref({
    id: 'test',
    disabled: true
});

const title = ref('Title')

const disabledButton = ref(false)


const changeThis = () => {
    title.value = 'Test 2'
}
</script>