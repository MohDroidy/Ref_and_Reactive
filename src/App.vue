<template>
    <div>
        <label for="firstName">Voornaam:</label>
        <input id="firstName" v-model="person.firstName" type="text" placeholder="Typ je naam..." />
    </div>

    <br />

    <div>
        <button @click="incrementClicks">Klik mij!</button>
        <button @click="changeCountry('Nederland')">Nederland</button>
        <button @click="changeCountry('België')">België</button>
    </div>

    <br />

    <div>
        <p>Aantal kliks: {{ clicks }}</p>
        <p>Voornaam: {{ person.firstName }}</p>
        <p>Land: {{ person.country }}</p>
    </div>
</template>

<script setup>
import {ref, reactive} from 'vue';

const clicks = ref(0);

const person = reactive({firstName: '', country: ''});

function incrementClicks() {
    clicks.value++;
}

function changeCountry(newCountry) {
    person.country = newCountry;
}
</script>
