<template>
<nav class="fixed top-0 left-0 w-full bg-white shadow z-50">
<div class="max-w-6xl mx-auto flex justify-between items-center p-6">
  <!-- Logo -->
  <div class="flex items-center">
    <img src="/img/logo.png" alt="Logo SMART TECH" class="h-10 w-auto" />
  </div>


<ul class="hidden md:flex space-x-6 font-semibold">
<li><a href="#hero" class="hover:text-[#009FE3]">Accueil</a></li>
<li><a href="#services" class="hover:text-[#009FE3]">Services</a></li>
<li><a href="#about" class="hover:text-[#009FE3]">À propos</a></li>
<li><a href="#contact" class="hover:text-[#009FE3]">Contact</a></li>
</ul>


<div class="md:hidden">
<select onchange="location.href=this.value" class="p-2 border rounded">
<option value="#hero">Menu</option>
<option value="#services">Services</option>
<option value="#about">À propos</option>
<option value="#contact">Contact</option>
</select>
</div>
</div>
</nav>
</template>


<script>
export default { name: 'Navbar' }
</script>