<template>
    <input
    class="u-input"
    :value="modelValue"
    :placeholder="placeholder"
    @input="handleInput">
</template>

<script setup>
defineProps({
    modelValue: {
        type: String,
        required: true
    },
    placeholder: {
        type: String,
        required: true
    }
})

const emit = defineEmits(["update:modelValue"]);

function handleInput(event) {
    const newValue = event.target.value;
    emit('update:modelValue', newValue);
}
</script>

<style scoped>
.u-input {
    width: 100%;
    padding: 12px 16px;
    background: #0d0d0d;
    color: #fff;
    font-size: 0.9rem;
    font-family: inherit;
    border: 1px solid rgba(255, 255, 255, 0.15);
    border-radius: 4px;
    outline: none;
    transition: border-color 0.3s ease, background 0.3s ease;
}

.u-input::placeholder {
    color: rgba(255, 255, 255, 0.4);
}

.u-input:hover {
    border-color: rgba(255, 255, 255, 0.3);
}

.u-input:focus {
    border-color: #c90000;
    background: #1a1a1a;
}
</style>