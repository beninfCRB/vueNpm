<script setup>
import { ref } from "vue";

const pesan = ref("Selamat Datang VueJS versi 1");
const message = ref("Selamat Datang VueJS versi 2");

const url = ref("/public/images/lele.jpg");
const url2 = ref("/public/images/mangga.jpg");

const besar = ref("30px");
const sedang = ref("20px");
const kecil = ref("10px");

const isPenting = ref(true);

const namaKelas = ref("kelasAtas");
const namaKelas2 = ref("kelasBawah");

const makanans = ref([
  "images/lele.jpg",
  "images/jagung.jpg",
  "images/mangga.jpg",
]);

const makanans2 = ref([
  { url: "images/lele.jpg", nama: "Lele" },
  { url: "images/jagung.jpg", nama: "Jagung" },
  { url: "images/mangga.jpg", nama: "Mangga" },
]);

const daftarMakanan = ref([
  "Ayam Goreng",
  "Mie Ayam",
  "Pecel Lele",
  "Tahu Gejrot",
  "Mie Instan Kosan",
]);

const boolean = ref(true);

const manyFoods = ref([
  {
    name: "Kebab Meksiko",
    url: "https://belajaroracle.com/temp/images/img_burrito.svg",
  },
  {
    name: "Salad",
    url: "https://belajaroracle.com/temp/images/img_salad.svg",
  },
  {
    name: "Roti",
    url: "https://belajaroracle.com/temp/images/img_cake.svg",
  },
  {
    name: "Sop Ayam",
    url: "https://belajaroracle.com/temp/images/img_soup.svg",
  },
]);

const imgUrl = ref("https://belajaroracle.com/temp/images/img_pizza.svg");
</script>

<template>
  <div id="divSatu">
    {{ pesan }}
  </div>
  <div id="divDua">
    {{ message }}
    <br />
    {{ "Angka Acak :" + Math.ceil(Math.random() * 6) }}
  </div>
  <div id="bindImage">
    <img v-bind:src="url" />
    <img v-bind:src="url2" />
  </div>

  <div id="bindStyle">
    <div v-bind:style="{ fontSize: besar }">Text Ukuran Besar</div>
    <div v-bind:style="{ fontSize: sedang }">Text Ukuran Sedang</div>
    <div v-bind:style="{ fontSize: kecil }">Text Ukuran Kecil</div>
    <div
      v-bind:style="{ backgroundColor: isPenting ? 'lightcoral' : 'lightgray' }"
    >
      Background color
    </div>
  </div>

  <div id="bindClass">
    <div v-bind:class="[namaKelas, namaKelas2]">
      Contoh v-bind pada css kelas
    </div>
  </div>

  <ul v-for="x in daftarMakanan">
    <li>{{ x }}</li>
  </ul>

  <div id="forDua">
    <div>
      <img v-for="x in makanans" :src="x" width="100" />
    </div>
  </div>

  <div id="forKetiga">
    <div>
      <figure v-for="(x, index) in makanans2" :key="xindex">
        <img :src="x.url" width="100" />
        <figcaption>{{ index + 1 }}, {{ x.nama }}</figcaption>
      </figure>
    </div>
  </div>

  <div id="divSatu" class="p-4 space-y-8">
    <div v-show="boolean">Div v-show</div>
    <div v-show="boolean">Div v-if</div>
  </div>

  <br />
  <div id="divSatu">
    <img :src="imgUrl" />
    <ol>
      <li v-for="x in manyFoods" @click="imgUrl = x.url">{{ x.name }}</li>
    </ol>
  </div>
</template>

<style scoped>
#divSatu,
#divDua {
  display: inline-block;
  padding: 10px;
  font-size: x-large;
  background-color: lightgreen;
}

img {
  width: 20%;
}

.kelasAtas {
  background-color: aqua;
  font-size: large;
  color: red;
}

.kelasBawah {
  font-style: italic;
  font-weight: bold;
}
</style>
