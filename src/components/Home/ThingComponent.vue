<script>
export default {
  name: 'ThingComponent',
  props: {
    title: {
      type: String,
      required: true,
    },
  },
};
</script>

<template>
  <div class="p-4">
    <div class="bg-dark border-1 border-light p-3 rounded-4 d-flex flex-column" style="width: 250px">
      <div class="justify-content-center" style="width: 100%">
        <h1>{{ title }}</h1>
      </div>
      
      <p>Hello World</p>
    </div>
  </div>
</template>

<style scoped>

</style>
