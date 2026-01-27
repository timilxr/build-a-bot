<template>
  <header>
    <nav>
      <ul>
        <li class="nav-item">
          <img src="./assets/build-a-bot-logo.png" alt="logo" class="logo" /> Build-a-Bot
        </li>
      </ul>
    </nav>
  </header>
  <main>
    <RobotBuilder />
    <!-- <HelloWorld msg="Welcome to Your Vue.js App" /> -->
  </main>
</template>

<script>
// import HelloWorld from './home/HelloPage.vue';
import RobotBuilder from './build/RobotBuilder.vue';

export default {
  name: 'App',
  components: {
    // HelloWorld,
    RobotBuilder,
  },
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
}

body {
  background: linear-gradient(to bottom, #555, #999);
  background-attachment: fixed;
}

main {
  margin: 0 auto;
  padding: 30px;
  background-color: white;
  width: 1400px;
  min-height: 300px;
}
header {
  background-color: #999;
  width: 1460px;
  margin: 0 auto;
}
ul {
  display: flex;
  padding: 3px;
}
.nav-item {
  display: inline-block;
  padding: 5px 10px;
  border-right: 1px solid #bbb;
  font-size: 22px;
}
.logo {
  height: 30px;
  vertical-align: middle;
}
</style>
