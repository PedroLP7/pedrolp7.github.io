<script setup>
import Menu from './components/Menu.vue'
import Airin from './components/airin.vue'
import 'bootstrap/dist/css/bootstrap.min.css';


</script>

<template>

  <link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Kanit:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap" rel="stylesheet">
<!-- <p class="text-center" id="main"> PEDRO LOPEZ PEREZ , WEB DEVELOPER</p> -->

    <Airin v-if="isAirinRoute" />
    <Menu v-else-if="showMenu" @showMenuProyects="handleShowProyects" @ChangeMode="handleMode()" />
    <!-- <MenuProyects v-if="showMenuProyects" @showProyects="handleProyects"  /> -->

    
   

 

</template>


<script>
export default {
  name: 'App',
  components: {
    Menu,
    Airin,
   
  },
  data() {
    return {
      isAirinRoute: window.location.pathname.replace(/\/+$/, '') === '/airin',
      showMenuProyects : false,
      showMenu :true,
      lightsC : Boolean
    }
  },
  methods: {
    handleShowProyects(showMenuProyects) {
      console.log("DATO YA EN EL APP.VUE"+ showMenuProyects);
      
        if (showMenuProyects) {
          this.showMenuProyects = true;
          this.showMenu = false;
        } else {
          this.showMenuProyects = false;
          this.showMenu = true;
          
        }

      
      
    },
    handleProyects(showMenu) {
      console.log("dato que viene del menu de proyectos"+ showMenu);
      
        if (showMenu) {
          this.showMenuProyects = false;
          this.showMenu = true;
        } else {
          this.showMenuProyects = true;
          this.showMenu = false;
          
        }

      
      
    },
    handleMode(lights){
      if(lights){
        this.lightsC = true;
      }else{
        this.lightsC = false;
      }
      console.log("modo de luces"+ this.lightsC);

     
    }
  }
}
</script>
<style>


</style>
