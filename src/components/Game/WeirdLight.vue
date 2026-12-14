<script>
import { ref } from "vue";

export default {
  setup() {
    let state = ref(false);
    
    function change() {
      state.value = !state.value;
      console.log(state.value);
    }
    
    return {
      state: state,
      change: change
    };
  },

  name: 'WeirdLight',
  props: {
    igotclicked: {
      type: Function,
      required: true,
    },
  }
}
</script>

<template>
  <button v-if="state" class="btn btn-light rounded-0" style="width:120px; height:120px;" @click="change(); igotclicked();"></button>
  <button v-else class="btn btn-dark rounded-0" style="width:120px; height:120px;" @click="change(); igotclicked();"></button>
</template>
