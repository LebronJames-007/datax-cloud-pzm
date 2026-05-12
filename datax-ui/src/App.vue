<template>
  <div id="app">
    <router-view />
    <Watermark />
  </div>
</template>

<script>
export default {
  name: 'App',
  components: { Watermark }
}
import Watermark from "@/Watermark.vue";

</script>
