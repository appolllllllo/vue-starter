<template>
    <div v-if="modelValue" class="u-modal-overlay">
        <div class="u-modal">
            <div class="u-modal-header">
                <h2>{{ title }}</h2>
                <button class="u-modal-close" @click="close">X</button>
            </div>

            <div class="u-modal-content">
                <slot></slot>
            </div>
        </div>
    </div>
</template>

<script setup>
defineProps({
    modelValue: {
        type: Boolean,
        required: true
    },
    title: {
        type: String,
        required: true
    }
});

const emit=defineEmits(["update:modelValue"]);

function close() {
    emit('update:modelValue', false);
}
</script>

<style scoped>
.u-modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.7);
    backdrop-filter: blur(4px);
    display: flex;
    align-items: center;
    justify-content: center;
}

.u-modal {
    background: #1a1a1a;
    color: #fff;
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 8px;
    padding: 24px;
    min-width: 400px;    
}

.u-modal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
}

.u-modal-header h2 {
    margin: 0;
    font-size: 1.5rem;
    font-weight: 600;
}

.u-modal-close {
    background: none;
    border: none;
    color: #fff;
    font-size: 1.2rem;
    cursor: pointer;
    padding: 4px 8px;
    border-radius: 4px;
    transition: background 0.2s ease;
}

.u-modal-close:hover {
    background: rgba(255, 255, 255, 0.1);
}
</style>