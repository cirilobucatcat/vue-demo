<template>
    <div class="flex flex-col">
        <h3>Activity #1: <b>To Do Lists</b></h3>
        <div class="flex">
            <input type="text" v-model="todo.task" name="todo" id="todo">
            <button @click="isEditing ? updateTodo(todo.id) : addTodo()">{{ isEditing ? 'Update' : 'Add' }}</button>
        </div>
        <ul class="list">
            <li v-for="todo in todos" :key="todo.id" class="flex gap-4" :class="{ 'completed': todo.isCompleted }">
                <input type="checkbox" v-model="todo.isCompleted" :name="`todos_${todo.id}`" :id="`todos.${todo.id}`">
                <label :for="`todos.${todo.id}`">{{ todo.task }}</label>
                <button @click="deleteTodo(todo.id)">X</button>
                <button @click="editTodo(todo.id)">Edit</button>
            </li>
        </ul>
    </div>
</template>
<script setup>
import { ref } from 'vue';

const intialTodoValues = {
    id: crypto.randomUUID(),
    task: '',
    isCompleted: false
}
const todo = ref(intialTodoValues);

const isEditing = ref(false);
const todos = ref([
    {
        id: crypto.randomUUID(),
        task: 'Todo 1',
        isCompleted: false
    },
    {
        id: crypto.randomUUID(),
        task: 'Todo 2',
        isCompleted: false
    },
    {
        id: crypto.randomUUID(),
        task: 'Todo 3',
        isCompleted: true
    },
]);

const addTodo = () => {
    todos.value.unshift({ ...todo.value })
    todo.value = {
        ...todo.value,
        todo: '',
        isCompleted: false
    }
}

const deleteTodo = (id) => {
    todos.value = todos.value.filter((todo) => todo.id !== id);
}

const editTodo = (id) => {
    let foundTodo = todos.value.find(todo => todo.id === id);
    if (!foundTodo) return console.log('Todo not found');

    let todosIndex = todos.value.indexOf(foundTodo);
    todo.value = { ...todos.value[todosIndex] }
    isEditing.value = true
}

const updateTodo = (id) => {
    let foundTodo = todos.value.find(todo => todo.id === id);
    if (!foundTodo) return console.log('Todo not found');

    let todosIndex = todos.value.indexOf(foundTodo);

    todos.value[todosIndex] = {
        ...foundTodo,
        task: todo.value.task
    }

    todo.value = { ...intialTodoValues, task: '' }
    isEditing.value = false

}
</script>