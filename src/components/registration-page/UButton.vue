<template>
        <button class="u-button" @click="emit('click')">{{ label }}</button>
</template>

<script setup>
defineProps({
    label: {
        type: String,
        required: true,
    }
});

const emit = defineEmits(["click"]);

</script>

<style scoped>

.u-button {
    display: inline-block;
    padding: 18px 52px;
    background: #c90000;
    color: #fff;
    text-decoration: none;
    font-size: 0.85rem;
    text-transform: uppercase;
    letter-spacing: 2.5px;
    font-weight: 600;
    border: 2px solid #c90000;
    cursor: pointer;
    transition: background 0.4s ease, color 0.4s ease, transform 0.4s ease;
}

.u-button:hover {
    background: transparent;
    color: #c90000;
    transform: translateY(-3px);
}

.u-button:focus-visible {
    outline: 2px solid #c90000;
    outline-offset: 3px;
}
</style>