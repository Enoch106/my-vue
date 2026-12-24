<template>
  <div class="home">
    <h1>商城首页</h1>
    <p>购物车数量：<span class="count">{{ count }}</span></p>
    <a href="#" @click.prevent="goCart">进入购物车</a>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const count = ref(4)
function goCart() {
  alert('进入购物车，当前数量：' + count.value)
}
</script>

<style scoped>
.home { padding: 20px; font-family: sans-serif; }
.count { color: red; font-weight: bold; }
</style>
