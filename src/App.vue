<script setup>
import { ref } from 'vue'
import cubeCover from './assets/cube-cover.webp'
import rideCover from './assets/ride-cover.webp'
import rideCode from './assets/ride-wechat.jpg'
import sundayIcon from './assets/sunday-icon.png'

const rideDialog = ref(null)

const projects = [
  {
    id: 'cube',
    category: '网页应用',
    name: '在线魔方',
    description: '在线转动魔方，或录入实体魔方的状态，跟着步骤复原。',
    cover: cubeCover,
    coverAlt: '在线魔方封面，展示实体魔方和手机上的复原界面',
    url: 'https://sunday-web.github.io/online-magic-cube/',
  },
  {
    id: 'ride',
    category: '微信小程序',
    name: '骑迹 · 骑行记录',
    description: '记录每一次骑行，回看路线和数据，也可以生成骑行海报。',
    cover: rideCover,
    coverAlt: '骑迹封面，展示骑行轨迹、里程统计和骑行海报',
  },
]
</script>

<template>
  <div class="shell">
    <header class="site-header">
      <a class="brand" href="/" aria-label="Sunday，主页">
        <img :src="sundayIcon" alt="" width="29" height="29">
        <span>Sunday</span>
      </a>
      <a class="github-link" href="https://github.com/Sunday-web">
        GitHub <span aria-hidden="true">↗</span>
      </a>
    </header>

    <main class="main-content">
      <h1>Sunday 的项目<span class="title-dot" aria-hidden="true"></span></h1>
      <p class="intro">把兴趣做成可以上手体验的小项目。</p>

      <div class="project-grid">
        <article
          v-for="project in projects"
          :key="project.id"
          class="project-card"
          :aria-labelledby="`project-${project.id}`"
        >
          <div class="project-cover" :class="`project-cover--${project.id}`">
            <img :src="project.cover" :alt="project.coverAlt" width="1086" height="1448">
          </div>
          <div class="project-content">
            <p class="project-category">{{ project.category }}</p>
            <h2 :id="`project-${project.id}`">{{ project.name }}</h2>
            <p class="project-description">{{ project.description }}</p>
            <a v-if="project.url" class="project-action" :href="project.url">
              打开在线魔方 <span aria-hidden="true">↗</span>
            </a>
            <button
              v-else
              class="project-action"
              type="button"
              aria-haspopup="dialog"
              aria-controls="ride-dialog"
              @click="rideDialog.showModal()"
            >
              微信扫码体验 <span aria-hidden="true">↗</span>
            </button>
          </div>
        </article>
      </div>
    </main>

    <dialog id="ride-dialog" ref="rideDialog" class="scan-dialog" aria-labelledby="scan-heading" aria-describedby="scan-instructions">
      <form method="dialog" class="scan-dialog-close">
        <button type="submit" aria-label="关闭小程序码" autofocus>×</button>
      </form>
      <h2 id="scan-heading">骑迹 · 骑行记录</h2>
      <p id="scan-instructions">用微信扫一扫，或在微信内长按识别。</p>
      <img :src="rideCode" alt="骑迹骑行记录微信小程序码" width="344" height="344">
    </dialog>
  </div>
</template>
