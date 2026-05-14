<template>
  <div class="about-container">
    <h1>О нас</h1>
    <p>Информация</p>
    <div class="info">
      <h2>Технологии</h2>
      <ul>
        <li>Vue 3</li>
        <li>Vue Router</li>
        <li>Vite</li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  name: 'About'
}
</script>

<style scoped>
.about-container {
  padding: 20px;
  text-align: center;
}
.info {
  text-align: left;
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  background-color: #e8f4f0;
  border-radius: 8px;
}
h1 {
  color: #42b983;
}
</style>