<template>
  <div class="contact-container">
    <h1>Контакты</h1>
    <div class="contact-info">
      <p>Email: info@example.com</p>
      <p>Телефон: +7 (952) 891 77 52</p>
    </div>
    <div class="form-container">
      <h3>Форма обратной связи</h3>
      <form @submit.prevent="handleSubmit">
        <input type="text" v-model="name" placeholder="Ваше имя">
        <input type="email" v-model="email" placeholder="Email">
        <textarea v-model="message" placeholder="Сообщение"></textarea>
        <button type="submit">Отправить</button>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Contact',
  data() {
    return {
      name: '',
      email: '',
      message: ''
    }
  },
  methods: {
    handleSubmit() {
      alert(`Спасибо, ${this.name}! Сообщение отправлено.`)
      this.name = ''
      this.email = ''
      this.message = ''
    }
  }
}
</script>

<style scoped>
.contact-container {
  padding: 20px;
  text-align: center;
}
.contact-info {
  background-color: #f5f5f5;
  padding: 20px;
  border-radius: 8px;
  margin: 20px auto;
  max-width: 400px;
}
.form-container {
  max-width: 400px;
  margin: 0 auto;
  padding: 20px;
  background-color: #e8f4f0;
  border-radius: 8px;
}
input, textarea {
  width: 100%;
  margin: 10px 0;
  padding: 8px;
}
textarea {
  height: 100px;
}
button {
  background-color: #42b983;
  color: white;
  border: none;
  padding: 10px 20px;
  cursor: pointer;
}
</style>