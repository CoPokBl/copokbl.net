<script>
export default {
  name: 'FriendTile',
  props: {
    name: {
      type: String,
      required: true,
    },
    link: {
      type: String,
      required: true,
    },
    img: {
      type: String,
      required: true,
    },
  },
};
</script>

<template>
  <a class="p-3" :href="link" target="_blank" rel="noopener noreferrer">
    <div class="bg-dark rounded-5 align-content-center" style="width: 128px; height: 128px;">
      <img :src="img" alt="{{ name }}" width="100" height="100"/>
    </div>
  </a>
</template>

<style scoped>

</style>