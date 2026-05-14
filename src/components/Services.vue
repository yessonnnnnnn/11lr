<template>
  <div class="services-container">
    <h1>Наши услуги</h1>
    <div class="services-list">
      <div v-for="(service, index) in services" :key="index" class="service-card">
        <h3>{{ service.title }}</h3>
        <p>{{ service.description }}</p>
        <span class="price">{{ service.price }}</span>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Services',
  data() {
    return {
      services: [
        { title: 'Веб-разработка',  price: 'от 50 000 ₽' },
        { title: 'Мобильная разработка', price: 'от 100 000 ₽' },
        { title: 'UI/UX дизайн', price: 'от 30 000 ₽' },
        { title: 'Консалтинг',  price: 'от 10 000 ₽' }
      ]
    }
  }
}
</script>

<style scoped>
.services-container {
  padding: 20px;
  text-align: center;
}
.services-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-top: 30px;
}
.service-card {
  background-color: #f5f5f5;
  padding: 20px;
  border-radius: 8px;
}
.price {
  background-color: #42b983;
  color: white;
  padding: 5px 10px;
  border-radius: 4px;
  display: inline-block;
}
</style>