<script setup>
import { ref, onMounted } from "vue";

const apiKey = "cfa09c27d7f46d4bfc16b8162a900133";
const apiUrl = "https://api.openweathermap.org/data/2.5/weather";

const city = ref("");
const meteo = ref(null);
const erreur = ref(false);
const loading = ref(false);

// Fonction pour récupérer les données de l'API
const Recuperer = async () => {
  if (!city.value) return;

  loading.value = true;
  erreur.value = false;

  try {
    const response = await fetch(
      `${apiUrl}?q=${city.value}&appid=${apiKey}&units=metric&lang=fr`
    );

    if (!response.ok) {
      erreur.value = true;
      meteo.value = null;
      loading.value = false;
      return;
    }

    const data = await response.json();
    meteo.value = data;

    // Stocker en localStorage
    localStorage.setItem("weatherData", JSON.stringify(data));
    localStorage.setItem("weatherCity", city.value);
  } catch (e) {
    erreur.value = true;
  } finally {
    loading.value = false;
  }
};

// Charger les données depuis localStorage au démarrage
onMounted(() => {
  const storedData = localStorage.getItem("weatherData");
  const storedCity = localStorage.getItem("weatherCity");
  if (storedData && storedCity) {
    meteo.value = JSON.parse(storedData);
    city.value = storedCity;
  }
});
</script>

<template>
  <div
    class="min-h-screen flex flex-col items-center justify-center bg-gray-100 fa"
  >
    <!-- Input -->
    <div class="mb-6">
      <h1 class="text-center">WeatherApp</h1>

      <div>
        <input
          v-model="city"
          type="text"
          placeholder="Entrez une ville"
          class="p-3 rounded-lg shadow-md"
          @keyup.enter="Recuperer"
        />
      </div>
    </div>

    <div v-if="erreur" style="color: white" class="mb-4">
      Veuillez entrer une ville valide.
    </div>

    <div v-if="loading" class="text-white">Chargement...</div>

    <div v-if="meteo" class="text-center pa">
      <div style="font-size: 40px">{{ meteo.name }}</div>

      <div>
        <img
          class="mx-auto animate-spin-slow"
          :src="`https://openweathermap.org/img/wn/${meteo.weather[0].icon}@2x.png`"
        />
      </div>

      <div class="px-4 py-3 border-b-[0.5px] border-gray-500">
        {{ meteo.weather[0].description }}
      </div>

      <div
        class="px-4 py-3 border-b-[0.5px] border-gray-500"
        style="font-size: 35px"
      >
        {{ meteo.main.temp }} °C
      </div>

      <div
        class="flex justify-between items-center px-4 py-3 border-b-[0.5px] border-gray-500"
      >
        <span>Min/Max</span>
        <span>{{ meteo.main.temp_min }} / {{ meteo.main.temp_max }} °C</span>
      </div>

      <div
        class="flex justify-between items-center px-4 py-3 border-b-[0.5px] border-gray-500"
      >
        <span>Humidité</span>
        <span>{{ meteo.main.humidity }} %</span>
      </div>

      <div class="flex justify-between items-center px-4 py-3">
        <span>vitesse Vent</span>
        <span>{{ meteo.wind.speed }} m/s</span>
      </div>
    </div>
    <div class="flex justify-between items-center" style="margin-top: 10px">
      <svg
        style="background-color: blue"
        xmlns="http://www.w3.org/2000/svg"
        width="1em"
        height="1em"
        viewBox="0 0 24 24"
      >
        <!-- Icon from BoxIcons Logo by Atisa - https://creativecommons.org/licenses/by/4.0/ -->
        <path
          fill="currentColor"
          d="M13.397 20.997v-8.196h2.765l.411-3.209h-3.176V7.548c0-.926.258-1.56 1.587-1.56h1.684V3.127A22 22 0 0 0 14.201 3c-2.444 0-4.122 1.492-4.122 4.231v2.355H7.332v3.209h2.753v8.202z"
        />
      </svg>
      <svg
        style="background-color: cornflowerblue"
        xmlns="http://www.w3.org/2000/svg"
        width="1em"
        height="1em"
        viewBox="0 0 24 24"
      >
        <!-- Icon from BoxIcons Logo by Atisa - https://creativecommons.org/licenses/by/4.0/ -->
        <path
          fill="currentColor"
          d="M19.633 7.997c.013.175.013.349.013.523c0 5.325-4.053 11.461-11.46 11.461c-2.282 0-4.402-.661-6.186-1.809c.324.037.636.05.973.05a8.07 8.07 0 0 0 5.001-1.721a4.04 4.04 0 0 1-3.767-2.793c.249.037.499.062.761.062c.361 0 .724-.05 1.061-.137a4.03 4.03 0 0 1-3.23-3.953v-.05c.537.299 1.16.486 1.82.511a4.02 4.02 0 0 1-1.796-3.354c0-.748.199-1.434.548-2.032a11.46 11.46 0 0 0 8.306 4.215c-.062-.3-.1-.611-.1-.923a4.026 4.026 0 0 1 4.028-4.028c1.16 0 2.207.486 2.943 1.272a8 8 0 0 0 2.556-.973a4.02 4.02 0 0 1-1.771 2.22a8 8 0 0 0 2.319-.624a8.7 8.7 0 0 1-2.019 2.083"
        />
      </svg>

      <svg
        xmlns="http://www.w3.org/2000/svg"
        width="1em"
        height="1em"
        viewBox="0 0 24 24"
      >
        <!-- Icon from BoxIcons Logo by Atisa - https://creativecommons.org/licenses/by/4.0/ -->
        <circle cx="4.983" cy="5.009" r="2.188" fill="currentColor" />
        <path
          fill="currentColor"
          d="M9.237 8.855v12.139h3.769v-6.003c0-1.584.298-3.118 2.262-3.118c1.937 0 1.961 1.811 1.961 3.218v5.904H21v-6.657c0-3.27-.704-5.783-4.526-5.783c-1.835 0-3.065 1.007-3.568 1.96h-.051v-1.66zm-6.142 0H6.87v12.139H3.095z"
        />
      </svg>

      <svg
        style="background-color: darkmagenta"
        xmlns="http://www.w3.org/2000/svg"
        width="1em"
        height="1em"
        viewBox="0 0 24 24"
      >
        <!-- Icon from BoxIcons Logo by Atisa - https://creativecommons.org/licenses/by/4.0/ -->
        <path
          fill="currentColor"
          d="M11.999 7.377a4.623 4.623 0 1 0 0 9.248a4.623 4.623 0 0 0 0-9.248m0 7.627a3.004 3.004 0 1 1 0-6.008a3.004 3.004 0 0 1 0 6.008"
        />
        <circle cx="16.806" cy="7.207" r="1.078" fill="currentColor" />
        <path
          fill="currentColor"
          d="M20.533 6.111A4.6 4.6 0 0 0 17.9 3.479a6.6 6.6 0 0 0-2.186-.42c-.963-.042-1.268-.054-3.71-.054s-2.755 0-3.71.054a6.6 6.6 0 0 0-2.184.42a4.6 4.6 0 0 0-2.633 2.632a6.6 6.6 0 0 0-.419 2.186c-.043.962-.056 1.267-.056 3.71s0 2.753.056 3.71c.015.748.156 1.486.419 2.187a4.6 4.6 0 0 0 2.634 2.632a6.6 6.6 0 0 0 2.185.45c.963.042 1.268.055 3.71.055s2.755 0 3.71-.055a6.6 6.6 0 0 0 2.186-.419a4.6 4.6 0 0 0 2.633-2.633c.263-.7.404-1.438.419-2.186c.043-.962.056-1.267.056-3.71s0-2.753-.056-3.71a6.6 6.6 0 0 0-.421-2.217m-1.218 9.532a5 5 0 0 1-.311 1.688a3 3 0 0 1-1.712 1.711a5 5 0 0 1-1.67.311c-.95.044-1.218.055-3.654.055c-2.438 0-2.687 0-3.655-.055a5 5 0 0 1-1.669-.311a3 3 0 0 1-1.719-1.711a5.1 5.1 0 0 1-.311-1.669c-.043-.95-.053-1.218-.053-3.654s0-2.686.053-3.655a5 5 0 0 1 .311-1.687c.305-.789.93-1.41 1.719-1.712a5 5 0 0 1 1.669-.311c.951-.043 1.218-.055 3.655-.055s2.687 0 3.654.055a5 5 0 0 1 1.67.311a3 3 0 0 1 1.712 1.712a5.1 5.1 0 0 1 .311 1.669c.043.951.054 1.218.054 3.655s0 2.698-.043 3.654z"
        />
      </svg>
    </div>
  </div>
</template>

<style scoped>
.fa {
  background-color: rgba(0, 0, 0, 0.8);
}
.pa {
  width: 300px;
  margin: 0 auto;
  text-align: center;
  padding: 20px;
  background-color: #f5f5f5;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.3);
  border-radius: 5px;
}
input[type="text"] {
  width: 300px;
  padding: 10px;
  margin: 10px 0;
  border: 1px solid #ccc;
  border-radius: 5px;
  background-color: #f5f5f5;
}
h1 {
  color: #f5f5f5;
  font-size: 40px;
}
img {
  height: 180px;
  width: 200px;
  padding: 0;
}
svg {
  width: 40px;
  height: 40px;
  border: 2px solid gray;
  border-radius: 50%;
  padding: 10px;
  font-size: 24px;
  color: gray;
  margin: 5px;
  color: white;
}
@keyframes spin-slow {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(180deg);
  }
}
.animate-spin-slow {
  animation: spin-slow 3s linear infinite;
}
</style>
