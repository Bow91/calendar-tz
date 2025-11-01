<script setup>
import CalendarComp from './components/CalendarComp.vue';
const s =(d) => console.log(d);

</script>

<template>
  <CalendarComp @select-date="s" selected-date="2023-10-1"/>
</template>

<style scoped></style>
