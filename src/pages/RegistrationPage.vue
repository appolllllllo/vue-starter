<script setup>

import { ref } from 'vue';

const isModalOpen = ref(false);
const formData = ref({
    name: "",
    phone: "",
    email: ""
});

const savedData = ref({
    name: "",
    phone: "",
    email: ""
});

const isDataSaved = ref(false);

function openModal() {
    isModalOpen.value = true;
}

function closeModal() {
    isModalOpen.value = false;
}

function saveData() {
    savedData.value = { ...formData.value };
    isDataSaved.value = true;
    formData.value = { name: '', phone: '', email: '' };
    isModalOpen.value = false; 
}

</script>

<template>
    <div v-if="isDataSaved">
        <p>ФИО: {{ savedData.name }}</p>
        <p>Телефон: {{ savedData.phone }}</p>
        <p>Email: {{ savedData.email }}</p>
    </div>
    <button @click="openModal">Зарегистрироваться</button>
    <div v-if="isModalOpen">
        <input v-model="formData.name" placeholder="ФИО">
        <input v-model="formData.phone" placeholder="Телефон">
        <input v-model="formData.email" placeholder="Email">
        <button @click="saveData">Сохранить</button>
        <button @click="closeModal">X</button>
    </div>
</template>