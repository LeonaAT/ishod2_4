# ishod2_4

git clone https://github.com/LeonaAT/ishod2_4.git

 cd frontend
 npm init quasar 

 cd quasar-project/
 quasar new page ZbrojPage
Unos 

  <h3>Zbrojimo</h3>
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

     
  </div>
</div>

Dugme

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

http://localhost:9000/#/Zbroj - link stranice  

npm install express cors body-parser
node index.js

![alt text](image.png)