<script setup lang="ts">
import { ref } from 'vue';
import type { Task } from './types';

const newTask = ref<Task["text"]>();

const emit = defineEmits(['submit'])

function addTask(){
    emit("submit", newTask.value);
    newTask.value = "";
}
</script>

<template>
    <div class="input-row">
        <input class="input" v-model="newTask" placeholder="Что сделать?">
        <button class="btn-add" @click="addTask">Добавить</button>
    </div>
</template>

<style scoped>
.input-row {
    display: flex;
    gap: 10px;
    margin-bottom: 24px;
}

.input {
    flex: 1;
    min-width: 0;
    padding: 12px 16px;
    font-family: inherit;
    font-size: 15px;
    color: #fff;
    background: rgba(255, 255, 255, 0.04);
    border: 1px solid rgba(255, 255, 255, 0.12);
    border-radius: 10px;
    outline: none;
    transition: border-color 0.2s, background 0.2s;
}

.input::placeholder {
    color: rgba(255, 255, 255, 0.35);
}

.input:focus {
    border-color: rgba(255, 255, 255, 0.4);
    background: rgba(255, 255, 255, 0.06);
}

.btn-add {
    padding: 12px 22px;
    font-family: inherit;
    font-size: 15px;
    font-weight: 500;
    color: #000;
    background: #fff;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    white-space: nowrap;
    transition: opacity 0.2s, transform 0.1s;
}

.btn-add:hover {
    opacity: 0.85;
}

.btn-add:active {
    transform: scale(0.98);
}
</style>