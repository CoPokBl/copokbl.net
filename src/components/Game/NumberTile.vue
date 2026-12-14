<script>
export default {
  name: 'NumberTile',
  props: {
    text: {
      type: Number,
      required: true,
    },
  },
};
</script>

<template>
  <button class="btn btn-info rounded-0" style="width:120px; height:120px; font-size: 32px;">
    {{ text }}
  </button>
</template>
