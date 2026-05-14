<template>
  <div id="app">
    <header class="header">
      <h1>Моё Vue Приложение</h1>
    </header>

    <nav class="nav-menu">
      <RouterLink to="/" class="nav-link">Главная</RouterLink>
      <RouterLink to="/about" class="nav-link">О нас</RouterLink>
      <RouterLink to="/contact" class="nav-link">Контакты</RouterLink>
      <RouterLink to="/services" class="nav-link">Услуги</RouterLink>
    </nav>

    <main class="main-content">
      <RouterView />
    </main>

    <footer class="footer">
      <p>© 2026</p>
    </footer>
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.header {
  background-color: #2c3e50;
  color: white;
  text-align: center;
  padding: 20px;
}

.nav-menu {
  background-color: #34495e;
  padding: 15px;
  display: flex;
  justify-content: center;
  gap: 20px;
}

.nav-link {
  color: white;
  text-decoration: none;
  padding: 8px 16px;
  border-radius: 4px;
}

.nav-link:hover {
  background-color: #42b983;
}

.nav-link.router-link-active {
  background-color: #42b983;
}

.main-content {
  flex: 1;
  padding: 20px;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
}

.footer {
  background-color: #2c3e50;
  color: white;
  text-align: center;
  padding: 15px;
}
</style>