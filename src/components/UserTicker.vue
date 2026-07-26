<template>
  <div class="glass-card ticker-card">
    <div class="ticker-wrapper">
      <div v-for="(item, index) in tickerItems" :key="index" class="ticker-item">
        <span>{{ item.text }}</span>
        <span style="color: var(--success-color); font-weight: bold;">[出题生成完成]</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const tickerItems = ref([
  { text: '用户 138****9281 完成了高考物理牛顿运动定律中难度选择题组生成' },
  { text: '用户 177****4019 完成了初中语文古诗文对比阅读主观论述题' },
  { text: '用户 189****3320 完成了大学计算机网络 TCP/IP 协议期末组卷' },
  { text: '用户 131****8829 生成了小学数学分数乘除法易错填空题大纲' },
  { text: '用户 153****1290 完成了教师资格证教育学知识综合大题得分细则' },
]);
</script>
