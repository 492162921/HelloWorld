<script setup>
import { ref } from 'vue'
import vueLogo from '../assets/vue.svg'

const nodeVersion = ref('v22.17.0')
const vueVersion = ref('3.5')

const relationships = [
  {
    title: '开发工具链',
    desc: 'Node.js 提供 npm 包管理器，用于安装 Vue、Vite 等依赖；Vite 等构建工具运行在 Node.js 环境中。',
  },
  {
    title: '本地开发服务器',
    desc: '运行 npm run dev 时，Vite 在 Node.js 上启动开发服务器，提供热更新（HMR）和模块编译。',
  },
  {
    title: '项目构建',
    desc: 'npm run build 时，Node.js 执行 Vite 将 Vue 组件编译、打包为浏览器可直接运行的静态文件。',
  },
  {
    title: '运行时分离',
    desc: 'Vue 应用最终运行在浏览器中；Node.js 仅用于开发阶段和构建，生产环境浏览器不需要 Node.js。',
  },
]
</script>

<template>
  <section id="center">
    <div class="hero">
      <img :src="vueLogo" class="vue-logo" alt="Vue logo" />
      <span class="plus">+</span>
      <span class="node-badge">Node.js</span>
    </div>

    <div class="intro">
      <h1>Vue 与 Node.js 的关系</h1>
      <p class="subtitle">
        Vue 是前端 UI 框架，Node.js 是 JavaScript 运行时。二者分工不同，但在现代前端开发中紧密协作。
      </p>
    </div>

    <div class="version-info">
      <span>当前环境：Node.js {{ nodeVersion }}</span>
      <span>Vue {{ vueVersion }}</span>
    </div>
  </section>

  <div class="ticks"></div>

  <section id="relationships">
    <h2>它们如何协作</h2>
    <div class="cards">
      <article v-for="item in relationships" :key="item.title" class="card">
        <h3>{{ item.title }}</h3>
        <p>{{ item.desc }}</p>
      </article>
    </div>
  </section>

  <div class="ticks"></div>

  <section id="flow">
    <h2>开发流程示意</h2>
    <div class="flow-diagram">
      <div class="flow-step">
        <code>npm install</code>
        <span>Node.js 下载依赖</span>
      </div>
      <div class="flow-arrow">→</div>
      <div class="flow-step">
        <code>npm run dev</code>
        <span>Vite 启动开发服务</span>
      </div>
      <div class="flow-arrow">→</div>
      <div class="flow-step">
        <code>编写 .vue 文件</code>
        <span>Vue 组件开发</span>
      </div>
      <div class="flow-arrow">→</div>
      <div class="flow-step">
        <code>npm run build</code>
        <span>打包为静态资源</span>
      </div>
      <div class="flow-arrow">→</div>
      <div class="flow-step highlight">
        <code>浏览器</code>
        <span>用户访问页面</span>
      </div>
    </div>
  </section>

  <div class="ticks"></div>
  <section id="spacer"></section>
</template>

<style scoped>
.hero {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 8px;
}

.vue-logo {
  height: 64px;
  width: 64px;
}

.plus {
  font-size: 32px;
  color: var(--text);
  font-weight: 300;
}

.node-badge {
  font-family: var(--mono);
  font-size: 20px;
  padding: 8px 16px;
  border-radius: 8px;
  background: var(--accent-bg);
  color: var(--accent);
  border: 2px solid var(--accent-border);
}

.intro {
  max-width: 640px;
}

.subtitle {
  font-size: 18px;
  line-height: 1.6;
  color: var(--text);
}

.version-info {
  display: flex;
  gap: 24px;
  font-family: var(--mono);
  font-size: 14px;
  color: var(--text);
  margin-top: 8px;
}

#relationships,
#flow {
  padding: 32px;
  text-align: left;
}

#relationships h2,
#flow h2 {
  text-align: center;
  margin-bottom: 24px;
}

.cards {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 16px;
}

.card {
  padding: 20px;
  border: 1px solid var(--border);
  border-radius: 8px;
  background: var(--code-bg);
}

.card h3 {
  margin: 0 0 8px;
  font-size: 18px;
  color: var(--text-h);
}

.card p {
  font-size: 15px;
  line-height: 1.5;
}

.flow-diagram {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 12px;
}

.flow-step {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  padding: 12px 16px;
  border: 1px solid var(--border);
  border-radius: 8px;
  min-width: 120px;
}

.flow-step.highlight {
  background: var(--accent-bg);
  border-color: var(--accent-border);
}

.flow-step span {
  font-size: 13px;
  color: var(--text);
}

.flow-arrow {
  font-size: 20px;
  color: var(--accent);
}

@media (max-width: 1024px) {
  .cards {
    grid-template-columns: 1fr;
  }

  .flow-diagram {
    flex-direction: column;
  }

  .flow-arrow {
    transform: rotate(90deg);
  }

  #relationships,
  #flow {
    padding: 24px 20px;
  }
}
</style>
