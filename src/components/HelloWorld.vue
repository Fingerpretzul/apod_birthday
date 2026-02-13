<template>
  <p> When were you born?</p>
  <input type="date" v-model="birthdate" />
  <p v-if="picture != ''"> Your birthday picture is: </p>
  <br v-if="picture == ''">
  <img v-if="picture" :src="picture" alt="Astronomy Picture of the Day" style="max-width: 600px;" />
  <p v-if="title != ''">{{ title }}</p>
  <p v-if="description != ''" class="description">{{ description }}</p>
  <br>


  <button v-on:click="fetchImage()">Get my astronomy picture</button>
</template>

<script>
export default {
  data() {
    return {
      picture: '',
      description: '',
      birthdate: '',
      title: ''
    }
  },

  methods: {
    async fetchImage() {
      const API_KEY = '4ey3yxWVwh2mcwnlYdG1oMBRY11y78ufnQ7nQGm8'
      const url = `https://api.nasa.gov/planetary/apod?api_key=${API_KEY}&date=${this.birthdate}`

      const response = await fetch(url)
      const data = await response.json()

      this.picture = data.hdurl
      this.title = data.title
      this.description = data.explanation
    }
  }
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
h3 {
  margin: 40px 0 0;
}
ul {
  list-style-type: none;
  padding: 0;
}
li {
  display: inline-block;
  margin: 0 10px;
}
a {
  color: #42b983;
}
.description {
  padding: 0 10vw;
}
</style>
