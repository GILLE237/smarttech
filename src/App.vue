```vue
<template>
<div class="min-h-screen">
<Navbar />
<main class="pt-20">
<Hero />
<Services />
<About />
<Contact />
</main>
<FooterSection />
</div>
</template>


<script>
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import Services from './components/Services.vue'
import About from './components/About.vue'
import Contact from './components/Contact.vue'
import FooterSection from './components/FooterSection.vue'


export default {
name: 'App',
components: { Navbar, Hero, Services, About, Contact, FooterSection }
}
</script>


<style>
/* Styles globaux si besoin */
</style>
```


---