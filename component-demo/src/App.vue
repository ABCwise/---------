<template>
  <div id="app">
    <Movie v-for="movie in movies" :key="movie.id" :title="movie.title" :rating="movie.rating"></Movie>
<Hello></Hello>
<p>11111111</p>
</div>
</template>

<script>
import Hello from './components/Hello.vue';
import Movie from './components/Movie.vue';
export default {
  name: 'App',
  data:function(){
return{
   movies:[
    {id:1,title:333,rating:3.3},
    {id:2,title:343,rating:3.4},
    {id:3,title:353,rating:3.5}
   ]
}
  },
  mounted:function(){
console.log("APP组件挂载")
  },
  components: {
    Movie,
    Hello
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
