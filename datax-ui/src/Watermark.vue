<template>
  <div v-if="visible" class="watermark">
<!--    <div class="main">试运行版</div>-->
<!--    <div class="sub">有效期至2026-05-31</div>-->
  </div>
</template>

<script>
export default {
  name: 'Watermark',
  data() {
    return {
      visible: true // 可以后续改成接口控制
    }
  }
}
</script>

<style scoped>
.watermark {
  position: fixed;
  right: 20px;
  bottom: 20px;
  z-index: 9999;
  pointer-events: none; /* 不挡点击 */
  text-align: right;
  opacity: 0.4;
}

.main {
  font-size: 46px;
  font-weight: bold;
  color: #000;
}

.sub {
  font-size: 20px;
  color: #000;
}
</style>
