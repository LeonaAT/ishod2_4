
<template>
  <q-page padding>
    <h3>Zbrojimo</h3>

    <div class="q-pa-md">
      <div class="q-gutter-md" style="max-width: 300px">

        <q-input
          v-model.number="broj1"
          type="number"
          label="Unesi prvi broj"
        />

        <q-input
          v-model.number="broj2"
          type="number"
          label="Unesi drugi broj"
        />

        <q-btn
          color="deep-orange"
          glossy
          label="Zbroji"
          @click="zbroji"
        />

        <h5>Rezultat: {{ zbroj }}</h5>

      </div>
    </div>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const broj1 = ref(0)
const broj2 = ref(0)
const zbroj = ref(0)

function zbroji() {
  zbroj.value = broj1.value + broj2.value
}
</script>
