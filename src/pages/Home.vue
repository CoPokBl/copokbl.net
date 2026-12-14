<script>
import Languages from "@/components/Home/Languages.vue";
import Technologies from "@/components/Home/Technologies.vue";
import ThingComponent from "@/components/Home/ThingComponent.vue";
import WeirdLightGame from "@/components/Game/WeirdLightGame.vue";
import {ref} from "vue";
import FriendTile from "@/components/FriendTile.vue";

export default {
  components: {FriendTile, Languages, Technologies, ThingComponent, WeirdLightGame},
  methods: {
    onwin() {
      window.alert("you won!");
    }
  },
  setup() {
    let bypass_mobile = ref(false);
    
    function toggle_mobile() {
      bypass_mobile.value = !bypass_mobile.value;
    }
    
    return {
      bypass_mobile: bypass_mobile,
      toggle_mobile: toggle_mobile
    };
  }
};

</script>

<template>
  <main>
    <div class="d-flex flex-column text-center pt-5 pb-5">
      <h1>Hello, I'm Zane</h1>
      <br>
      <p class="description">
        I'm an Australian software engineer with a passion for programming and computing.
        Online you may know me as CoPokBl.
      </p>
    </div>

    <hr class="pb-0">

    <br>
    
    <!-- Desktop version -->
    <div class="d-flex flex-column text-center desktop">
      <p>Here's a fun game, I won't tell you the goal, just work it out. It'll tell you when you win.</p>
      <WeirdLightGame :onwin="onwin"/>
    </div>
    
    <!-- Mobile version -->
    <div class="d-flex flex-column text-center mobile">
      <p>There's usually a game here but it looks really bad on mobile. It might be better to just <a href="/projects">check out my projects</a>.</p>
      <button v-if="!bypass_mobile" class="btn btn-info" @click="toggle_mobile()">Click here to see it anyway</button>
      <button v-if="bypass_mobile" class="btn btn-info" @click="toggle_mobile()">Click here to spare you eyes</button>
      <div v-if="bypass_mobile" class="pt-3">
        <WeirdLightGame :onwin="onwin"/>
      </div>
    </div>
    
    <hr/>

    <div class="d-flex flex-column text-center pt-3 pb-3">
      <h5>Check out my friends</h5>
      <div class="d-flex flex-row justify-content-center flex-wrap">
        <FriendTile img="/peeps/cal.png" link="https://adamflore.com" name="Calcilore"/>
        <FriendTile img="/peeps/ven.png" link="https://ventriximo.github.io/" name="VentrixIMO"/>
        <FriendTile img="/peeps/mic.png" link="https://iordanou.net" name="Michael"/>
      </div>
    </div>
    
  </main>
</template>

<style scoped>
  .description {
    font-size: 1.5em;
  }

  .full-row {
    width: 90%;
    margin-left: 10%;
  }

  .experience-element {
    width: 40%;
    margin-left: 1%;
  }

  .mobile-experience-element {
    width: 90%;
    margin-left: 5%;
    justify-content: center;
    text-align: center;
    padding: 1rem;
  }
</style>
