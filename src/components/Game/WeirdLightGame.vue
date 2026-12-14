<script>
import NumberTile from "@/components/Game/NumberTile.vue";
import WeirdLight from "@/components/Game/WeirdLight.vue";

export default {
  components: {NumberTile, WeirdLight},
  setup(props) {
    let defaultstate = [
      [false, false, false, false, false, false],
      [false, false, false, false, false, false],
      [false, false, false, false, false, false],
      [false, false, false, false, false, false],
      [false, false, false, false, false, false],
      [false, false, false, false, false, false],
    ];
    let state = structuredClone(defaultstate);
    
    let ykey = [0,0,0,0,0,0];
    let xkey = [0,0,0,0,0,0];

    for (let i = 0; i < 6; i++) {
      for (let j = 0; j < 6; j++) {
        state[i][j] = Math.random() < 0.5;
      }
    }

    for (let i = 0; i < 6; i++) {
      xkey[i] = sumcol(i);
      ykey[i] = sumrow(i);
    }
    
    state = structuredClone(defaultstate);
    
    function sumrow(i) {
      let sum = 0;
      for (let j = 0; j < 6; j++) {
        if (state[i][j]) {
          sum++;
        }
      }
      return sum;
    }
    
    function sumcol(j) {
      let sum = 0;
      for (let i = 0; i < 6; i++) {
        if (state[i][j]) {
          sum++;
        }
      }
      return sum;
    }
    
    function checkwin() {
      for (let i = 0; i < 6; i++) {
        if (sumrow(i) !== ykey[i] || sumcol(i) !== xkey[i]) {
          console.log("not won because " + i + ". Row: " + sumrow(i) + " vs " + ykey[i] + ". Col: " + sumcol(i) + " vs " + xkey[i]);
          return false;
        }
      }
      return true;
    }
    
    function clickedat(x, y) {
      console.log(x, y);
      state[x-1][y-1] = !state[x-1][y-1];
      
      if (checkwin()) {
        console.log("You win!");
        props.onwin();
      }
    }

    return {
      state: state,
      clickedat: clickedat,
      ykey: ykey,
      xkey: xkey
    };
  },

  name: 'WeirdLightGame',
  props: {
    onwin: {
      type: Function,
      required: true,
    },
  }
}
</script>

<template>
  <table>
    <tr>
      <NumberTile v-for="i in 7" :key="i" :text="i === 1 ? '' : xkey[i-2]"/>
    </tr>
    <tr v-for="i in 6" :key="i">
      <NumberTile :text="ykey[i-1]"/>
      <WeirdLight v-for="j in 6" :key="j" :igotclicked="() => clickedat(i, j)"/>
    </tr>
  </table>
</template>
