<template>
  <div class="home-container">
    <h1>Главная страница</h1>
    <p>Добро пожаловать</p>
    <div class="content">
      <h2>О приложении</h2>
      <p>Это приложение (SPA).</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Home'
}
</script>

<style scoped>
.home-container {
  padding: 20px;
  text-align: center;
}
.content {
  margin-top: 30px;
  padding: 20px;
  background-color: #f5f5f5;
  border-radius: 8px;
}
h1 {
  color: #42b983;
}
</style>