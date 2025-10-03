<script setup>
import VideoList from './components/VideoList.vue'
</script>

<template>
<div id="app">
  <header class="app-header">
  <h1>视频平台</h1>
  <p>使用Composition API实现的视频列表</p>
  </header>
<main class="app-main">
  <VideoList />
</main>
</div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background-color: #f5f5f5;
}

#app {
  min-height: 100vh;
  width: 100%;
}

.app-header {
  background: linear-gradient(135deg, #667eea 0%, #e9ebec 100%);
  color: white;
  padding: 40px 20px;
  text-align: center;
}

.app-header h1 {
  font-size: 2.5rem;
  margin-bottom: 10px;
  font-weight: 300;
}

.app-header p {
  font-size: 1.1rem;
  opacity: 0.9;
}

.app-main {
  width: 100%;
  max-width: none; /* 移除最大宽度限制 */
  margin: 0;
  padding: 20px 40px; /* 增加左右内边距 */
}
</style>
