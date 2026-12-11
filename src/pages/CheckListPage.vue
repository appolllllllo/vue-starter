<script setup lang="ts">
import { ref, watch } from 'vue';
import CheckList from '@/components/check-list-page/CheckList.vue';
</script>

<template>
    <CheckList/>
</template>

<style scoped>
.container {
    max-width: 440px;
    margin: 60px auto;
}
</style>