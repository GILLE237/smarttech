<template>
  <section id="contact" class="bg-[#009FE3] text-white py-12">
    <div class="max-w-3xl mx-auto px-6">
      <h2 class="text-3xl font-bold mb-6 text-center">Contactez-nous</h2>

      <form @submit.prevent="sendWhatsApp" class="space-y-4">
        <!-- Nom -->
        <div>
          <label class="block mb-1 font-semibold">Nom</label>
          <input
            v-model="name"
            type="text"
            placeholder="Votre nom"
            class="w-full px-4 py-2 rounded-lg text-gray-800"
            required
          />
        </div>

        <!-- Email -->
        <div>
          <label class="block mb-1 font-semibold">Email</label>
          <input
            v-model="email"
            type="email"
            placeholder="Votre email"
            class="w-full px-4 py-2 rounded-lg text-gray-800"
            required
          />
        </div>

        <!-- Message -->
        <div>
          <label class="block mb-1 font-semibold">Message</label>
          <textarea
            v-model="message"
            placeholder="Votre message"
            rows="4"
            class="w-full px-4 py-2 rounded-lg text-gray-800"
            required
          ></textarea>
        </div>

        <!-- Bouton -->
        <button
          type="submit"
          class="w-full bg-[#F39200] text-white py-3 rounded-lg font-semibold hover:bg-[#d37e00] transition"
        >
          Envoyer via WhatsApp
        </button>
      </form>
    </div>
  </section>
</template>

<script setup>
import { ref } from "vue";

// Champs du formulaire
const name = ref("");
const email = ref("");
const message = ref("");

// Numéro WhatsApp de SMART TECH (exemple Cameroun : +2376xxxxxxx)
const whatsappNumber = "237696600256"; // ⚠️ Mets ton vrai numéro ici sans le +

function sendWhatsApp() {
  // Construire le texte du message
  const text = `Bonjour SMART TECH,%0A
Nom: ${name.value}%0A
Email: ${email.value}%0A
Message: ${message.value}`;

  // Construire l’URL WhatsApp
  const url = `https://wa.me/${whatsappNumber}?text=${text}`;

  // Ouvrir WhatsApp
  window.open(url, "_blank");
}
</script>
