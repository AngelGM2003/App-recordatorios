<template>
    <div class="app">
        <h1>Proyecto Vue.js - Angel Granados Montoro</h1>
        <input type="text" v-model="newTodo" placeholder="¿Que quieres recordar?" @keydown.enter="addTodo">

        <div class="bar">
            <span class="counter">
                {{ pending }} tareas pendientes de {{ total }}
            </span>

            <a href="#" class="clear" @click.prevent="clearCompleted">
                × Borrar tareas completadas
            </a>
        </div>
        <TransitionGroup name="list" tag="ul">
            <li v-for="todo in sortedTodos" :key="todo.id" :class="{ done: todo.done }" class="item">

                <button class="check" @click="toggleTodo(todo)">
                    <span v-if="todo.done" class="checkMark">✓</span>
                </button>


                <div class="content">
                    <div class="title">{{ todo.text }}</div>

                    <div class="meta">
                        <span class="label">Prioridad:</span>

                        <button class="pill" :class="{ active: todo.priority === 'Low' }"
                            @click="setPriority(todo, 'Low')">
                            Low
                        </button>
                        <button class="pill" :class="{ active: todo.priority === 'Normal' }"
                            @click="setPriority(todo, 'Normal')">
                            Normal
                        </button>
                        <button class="pill" :class="{ active: todo.priority === 'High' }"
                            @click="setPriority(todo, 'High')">
                            High
                        </button>

                        <span class="dot">•</span>
                        <span class="time">Añadido {{ timeAgo(todo.createdAt) }}</span>
                    </div>
                </div>

                <!-- botón borrar derecha -->
                <button class="remove" @click="removeTodo(todo)">−</button>
            </li>
        </TransitionGroup>
    </div>

</template>

<script setup>
import { ref, computed, watch } from 'vue';
const STORAGE_KEY = 'todos-vue-angel';

const newTodo = ref('');
const todos = ref(JSON.parse(localStorage.getItem(STORAGE_KEY)) || []);
const total = computed(() => todos.value.length);

const pending = computed(() => {
    return todos.value.filter(todo => !todo.done).length;
});

const sortedTodos = computed(() => {
    return [...todos.value].sort((a, b) => {
        return priorityWeight(b.priority) - priorityWeight(a.priority);
    });
});

watch(
    todos,
    (newTodos) => {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(newTodos));
    },
    { deep: true }
);

function addTodo() {
    if (newTodo.value.trim() === '') return;
    todos.value.push({
        id: Date.now(),
        text: newTodo.value.trim(),
        done: false,
        priority: 'Normal',
        createdAt: Date.now()
    });
    newTodo.value = '';
}

function toggleTodo(todo) {
    todo.done = !todo.done;
}

function removeTodo(todo) {
    todos.value = todos.value.filter(t => t.id !== todo.id);
}

function clearCompleted() {
    todos.value = todos.value.filter(todo => !todo.done);
}

function setPriority(todo, priority) {
    todo.priority = priority;
}

function priorityWeight(p) {
    if (p === 'High') return 3;
    if (p === 'Normal') return 2;
    return 1;
}

function timeAgo(timestamp) {
    const diff = Date.now() - timestamp;

    const seconds = Math.floor(diff / 1000);
    if (seconds < 60) {
        return `hace ${seconds} segundo${seconds === 1 ? '' : 's'}`;
    }

    const minutes = Math.floor(seconds / 60);
    if (minutes < 60) {
        return `hace ${minutes} minuto${minutes === 1 ? '' : 's'}`;
    }

    const hours = Math.floor(minutes / 60);
    if (hours < 24) {
        return `hace ${hours} hora${hours === 1 ? '' : 's'}`;
    }

    const days = Math.floor(hours / 24);
    return `hace ${days} día${days === 1 ? '' : 's'}`;
}
</script>