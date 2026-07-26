<template>
  <section class="nomads-showcase-section">
    <div class="showcase-header">
      <div class="header-left">
        <h2 class="showcase-title">智能出题与组卷考题实战模板库</h2>
        <p class="showcase-subtitle">精选选择题组、填空题、主观论述与期末套卷，点击“一键套用”快速命题</p>
      </div>
      <span class="showcase-badge">已收录 {{ showcaseItems.length }} 个命题出题模板</span>
    </div>

    <div class="showcase-grid">
      <div 
        v-for="item in showcaseItems" 
        :key="item.id" 
        class="glass-card showcase-card"
      >
        <div class="card-header">
          <span class="scenario-tag">{{ item.tag }}</span>
          <span class="usage-count">{{ item.usageCount }} 次命题</span>
        </div>

        <div class="card-content">
          <h3 class="item-title">{{ item.title }}</h3>
          <p class="item-prompt">“{{ item.prompt }}”</p>
        </div>

        <div class="card-action">
          <button class="apply-btn" @click="applyTemplate(item)">
            <span>一键套用</span>
            <svg class="arrow-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="5" y1="12" x2="19" y2="12"></line>
              <polyline points="12 5 19 12 12 19"></polyline>
            </svg>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed } from 'vue';

const emit = defineEmits<{
  (e: 'apply-template', payload: { prompt: string; questionType?: string; educationLevel?: string }): void;
}>();

export interface ShowcaseItem {
  id: string;
  tag: string;
  title: string;
  prompt: string;
  questionType?: string;
  educationLevel?: string;
  usageCount: string;
}

const showcaseItems = computed<ShowcaseItem[]>(() => [
  {
    id: 'chuti-1',
    tag: '高考物理',
    title: '牛顿运动定律与受力分析选择题组',
    prompt: '为高中高考物理命制 5 道单选与 3 道多选题，考查斜面传送带受力分析与牛顿第二定律，含干扰项分析。',
    questionType: '标准单项与多项选择题组',
    educationLevel: '高中高考',
    usageCount: '58.4k'
  },
  {
    id: 'chuti-2',
    tag: '中考语文',
    title: '初中语文文言文对比阅读主观大题',
    prompt: '选取两段初中课内外文言文进行对比阅读命题，设计实词解释、句子翻译及主题思想对比分析，拆解踩分要点。',
    questionType: '阅读理解与综合主观论述题',
    educationLevel: '初中中考',
    usageCount: '49.1k'
  },
  {
    id: 'chuti-3',
    tag: '大学期末',
    title: '计算机数据结构二叉树与图算法套卷',
    prompt: '命制大学计算机专业《数据结构》期末测试卷，涵盖二叉树遍历填空、哈夫曼树构造计算题及 Dijkstra 算法手写题。',
    questionType: '单元/期末综合测验套卷',
    educationLevel: '大学本科/考研',
    usageCount: '41.8k'
  },
  {
    id: 'chuti-4',
    tag: '小学数学',
    title: '五年级分数乘除法易错应用填空题',
    prompt: '针对小学五年级数学分数的再认识与乘除法，设计 8 道梯度填空题，突出单位 1 的确定与易错陷阱解析。',
    questionType: '填空题与名词解释大纲',
    educationLevel: '小学阶段',
    usageCount: '63.2k'
  },
  {
    id: 'chuti-5',
    tag: '教资考证',
    title: '教师资格证教育心理学案例分析大题',
    prompt: '命制一道教师资格证笔试教育心理学案例分析大题，给出课堂学生行为冲突情境，要求结合动机理论拆解答题点。',
    questionType: '阅读理解与综合主观论述题',
    educationLevel: '职业资格考证',
    usageCount: '37.9k'
  },
  {
    id: 'chuti-6',
    tag: '考研英语',
    title: '考研英语一长难句翻译与阅读选项陷阱',
    prompt: '抽取学术文章长难句命制翻译题，并设计一道阅读理解细节推断题，详细拆解同义替换与偷换概念干扰项。',
    questionType: '标准单项与多项选择题组',
    educationLevel: '大学本科/考研',
    usageCount: '52.6k'
  }
]);

function applyTemplate(item: ShowcaseItem) {
  emit('apply-template', {
    prompt: item.prompt,
    questionType: item.questionType,
    educationLevel: item.educationLevel
  });
}
</script>

<style scoped>
.nomads-showcase-section {
  margin-top: 2rem;
  width: 100%;
}

.showcase-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 1.25rem;
  padding-bottom: 0.75rem;
  border-bottom: 1px solid var(--card-border);
}

.showcase-title {
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--text-primary);
  background: var(--primary-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.showcase-subtitle {
  font-size: 0.825rem;
  color: var(--text-secondary);
  margin-top: 0.25rem;
}

.showcase-badge {
  font-size: 0.75rem;
  color: #a5b4fc;
  background: rgba(99, 102, 241, 0.12);
  border: 1px solid rgba(99, 102, 241, 0.25);
  padding: 4px 10px;
  border-radius: 20px;
}

.showcase-grid {
  display: grid;
  grid-template-columns: repeat(1, 1fr);
  gap: 1.25rem;
}

@media (min-width: 640px) {
  .showcase-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .showcase-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

.showcase-card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  height: 100%;
  padding: 1.25rem;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid var(--card-border);
  border-radius: 14px;
  transition: all 0.25s ease;
}

.showcase-card:hover {
  background: rgba(255, 255, 255, 0.05);
  border-color: rgba(99, 102, 241, 0.4);
  transform: translateY(-3px);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.4);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.75rem;
}

.scenario-tag {
  font-size: 0.75rem;
  font-weight: 600;
  padding: 3px 8px;
  border-radius: 6px;
  background: rgba(168, 85, 247, 0.15);
  color: #c084fc;
  border: 1px solid rgba(168, 85, 247, 0.3);
}

.usage-count {
  font-size: 0.75rem;
  color: var(--text-secondary);
}

.card-content {
  margin-bottom: 1rem;
  flex: 1;
}

.item-title {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 0.4rem;
}

.item-prompt {
  font-size: 0.825rem;
  color: var(--text-secondary);
  line-height: 1.45;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
  font-style: italic;
}

.card-action {
  padding-top: 0.75rem;
  border-top: 1px solid rgba(255, 255, 255, 0.04);
}

.apply-btn {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 0.5rem 1rem;
  background: rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.3);
  border-radius: 8px;
  color: #a5b4fc;
  font-size: 0.825rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.showcase-card:hover .apply-btn {
  background: var(--primary-gradient);
  border-color: transparent;
  color: white;
}

.arrow-icon {
  width: 14px;
  height: 14px;
  transition: transform 0.2s ease;
}

.apply-btn:hover .arrow-icon {
  transform: translateX(3px);
}
</style>
