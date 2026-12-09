<template>
  <div id="app">
    <Header/>
    <Questions/>
  </div>
</template>

<script>
import Header from './components/atomic/organisms/Header'
import Questions from './components/atomic/organisms/Questions'

export default {
  components: {
    Header,
    Questions
  }
}
</script>

<style lang="scss">
@import './assets/variable';
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
body {
  color: $black;
  font-size: 16px;
  background: $blueLight;
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
a {
  color: inherit;
}
.container {
  max-width: 1024px;
  margin: auto;
  padding: 0 16px;
}
</style>



// WEBPACK FOOTER //
// src/App.vue