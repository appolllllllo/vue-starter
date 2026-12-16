<script setup>

import { ref } from 'vue';

import UButton from '@/components/registration-page/UButton.vue';
import UInput from '@/components/registration-page/UInput.vue';
import UForm from '@/components/registration-page/UForm.vue';
import UModal from '@/components/registration-page/UModal.vue';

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

const formFields = [
    { key: 'name', placeholder: 'ФИО'},
    { key: 'phone', placeholder: 'Телефон'},
    { key: 'email', placeholder: 'Email'}
];
</script>

<template>
    <div class="page-container">
        <div class="content-wrapper">
            <div v-if="isDataSaved" class="user-data">
                <div class="user-data__row">
                    <span class="user-data__label">ФИО:</span>
                    <span class="user-data__value">{{ savedData.name }}</span>
                </div>
                <div class="user-data__row">
                    <span class="user-data__label">Телефон:</span>
                    <span class="user-data__value">{{ savedData.phone }}</span>
                </div>
                <div class="user-data__row">
                    <span class="user-data__label">Email:</span>
                    <span class="user-data__value">{{ savedData.email }}</span>
                </div>
            </div>

            <UButton @click="openModal" label="Зарегистрироваться"/>
        </div>
    </div>

    <UModal v-model="isModalOpen" title="Регистрация">
        <UForm>
            <UInput
                v-for="field in formFields"
                :key="field.key"
                v-model="formData[field.key]" 
                :placeholder="field.placeholder"
            />
        </UForm>
        <UButton @click="saveData" label="Сохранить" />
    </UModal>
</template>

<style scoped>
.page-container {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
}

.content-wrapper {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 32px;
}

.user-data {
    background: #1a1a1a;
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 8px;
    padding: 24px;
    min-width: 350px;
}

.user-data__row {
    display: flex;
    margin-bottom: 12px;
    font-size: 0.9rem;
}

.user-data__row:last-child {
    margin-bottom: 0;
}

.user-data__label {
    color: rgba(255, 255, 255, 0.5);
    min-width: 100px;
}

.user-data__value {
    color: #fff;
    font-weight: 500;
}

:deep(.u-modal .u-button) {
    padding: 12px 28px;
    font-size: 0.75rem;
    letter-spacing: 2px;
}

:deep(.u-modal-content) {
    display: flex;
    flex-direction: column;
    gap: 16px;
}
</style>