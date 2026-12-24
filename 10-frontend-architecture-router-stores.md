# bbs-vue3-ui（南生论坛前端 Vue 3）架构、路由与状态管理

> 源仓库：`https://github.com/AimerAndme/bbs-vue3-ui`（分支：`master`）
> 技术栈：Vue 3 + Vite + Element Plus + Pinia + Vue Router + Axios，对接后端 `bbs-springboot`（`bbs-rest` `/api`）。

## 一、工程配置与入口

## package.json

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/package.json`

```json
{
  "name": "ns-bbs-vue3-ui",
  "version": "4.0.0",
  "private": true,
  "type": "module",
  "description": "南生论坛前端（Vue 3 + Vite + Ant Design Vue 4）",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "test:smoke": "node scripts/smoke.mjs",
    "test:e2e": "node scripts/e2e.mjs",
    "test:e2e:crud": "node scripts/e2e-crud.mjs",
    "test:e2e:extra": "node scripts/e2e-extra.mjs"
  },
  "dependencies": {
    "@ant-design/icons-vue": "^7.0.1",
    "ant-design-vue": "^4.2.6",
    "axios": "^1.21.1",
    "dayjs": "^1.11.23",
    "highlight.js": "^11.12.0",
    "katex": "^0.19.1",
    "md-editor-v3": "^7.1.1",
    "pinia": "^4.1.0",
    "vue": "^3.5.46",
    "vue-router": "^4.6.5"
  },
  "devDependencies": {
    "@eslint/js": "^10.0.1",
    "@vitejs/plugin-vue": "^6.0.11",
    "eslint": "^10.15.0",
    "eslint-plugin-vue": "^10.12.1",
    "globals": "^17.14.0",
    "less": "^4.9.1",
    "playwright": "^1.65.1",
    "unplugin-vue-components": "^32.1.0",
    "vite": "^8.3.8"
  },
  "engines": {
    "node": ">=20.19.0"
  }
}
```

## vite.config.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/vite.config.js`

```js
import { fileURLToPath, URL } from 'node:url'
import { defineConfig, loadEnv } from 'vite'
import vue from '@vitejs/plugin-vue'
import Components from 'unplugin-vue-components/vite'
import { AntDesignVueResolver } from 'unplugin-vue-components/resolvers'

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '')
  // 后端（bbs-springboot bbs-rest 模块）地址，context-path 为 /api
  const proxyTarget = env.VITE_PROXY_TARGET || 'http://localhost:7010'

  return {
    plugins: [
      vue(),
      // ant-design-vue 4.x 使用 CSS-in-JS，无需按需引入样式文件
      Components({
        dts: false,
        resolvers: [AntDesignVueResolver({ importStyle: false, resolveIcons: true })]
      })
    ],
    resolve: {
      alias: {
        '@': fileURLToPath(new URL('./src', import.meta.url))
      }
    },
    css: {
      preprocessorOptions: {
        less: {
          javascriptEnabled: true
        }
      }
    },
    server: {
      host: '127.0.0.1',
      port: 8082,
      proxy: {
        '/api': {
          target: proxyTarget,
          // 保留浏览器请求的 Host，后端据此写 cookie domain，
          // 否则用 127.0.0.1 访问时 cookie 会因 domain 不匹配而丢失
          changeOrigin: false
        }
      }
    },
    preview: {
      host: '127.0.0.1',
      port: 8082,
      // 本地预览打包产物时同样代理接口，方便验收
      proxy: {
        '/api': {
          target: proxyTarget,
          changeOrigin: false
        }
      }
    },
    build: {
      outDir: 'dist',
      assetsDir: 'static',
      sourcemap: false,
      chunkSizeWarningLimit: 2000,
      rollupOptions: {
        output: {
          // 交由 rolldown 自动拆分：路由级懒加载 + 依赖自动分包
          manualChunks(id) {
            if (!id.includes('node_modules')) return undefined
            if (id.includes('ant-design-vue') || id.includes('@ant-design')) return 'antd'
            if (id.includes('md-editor-v3') || id.includes('@vavt') || id.includes('markdown-it') || id.includes('highlight.js')) return 'editor'
            if (id.includes('node_modules/vue') || id.includes('vue-router') || id.includes('pinia')) return 'vue'
            return undefined
          }
        }
      }
    }
  }
})
```

## .env.development

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/.env.development`

```properties
# 后端服务地址（bbs-springboot 的 bbs-rest 模块，默认 7010 端口）
VITE_PROXY_TARGET=http://localhost:7010

# 管理端地址（顶部「管理端」入口）
VITE_MANAGE_DOMAIN=http://manage-test.nansin.top
```

## .env.production

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/.env.production`

```properties
# 生产环境接口前缀，默认与前端同域（由 Nginx 反向代理到后端）
VITE_API_BASE=

# 管理端地址
VITE_MANAGE_DOMAIN=http://manage-test.nansin.top
```

## main.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/main.js`
- **引用子组件**: `./App.vue`

```js
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import 'ant-design-vue/dist/reset.css'
import '@/styles/index.less'
import '@/assets/font/font.css'
import '@/assets/icon/iconfont.css'
import '@/utils/editor'
import App from './App.vue'
import router from './router'
import { translate } from './i18n'

const app = createApp(App)

app.use(createPinia())
app.use(router)
app.config.globalProperties.$t = translate

app.mount('#app')
```

## App.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/App.vue`
- **引用子组件**: `@/components/auth/AuthDialogs.vue`
- **引用 Store**: `@/stores/app`, `@/stores/user`

```vue
<template>
  <a-config-provider :locale="antdLocale" :theme="themeConfig">
    <router-view />
    <AuthDialogs />
  </a-config-provider>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, watch } from 'vue'
import { useRoute } from 'vue-router'
import zhCNLocale from 'ant-design-vue/es/locale/zh_CN'
import enUSLocale from 'ant-design-vue/es/locale/en_US'
import AuthDialogs from '@/components/auth/AuthDialogs.vue'
import { useAppStore } from '@/stores/app'
import { useUserStore } from '@/stores/user'
import { scrollPageTop } from '@/utils'

const app = useAppStore()
const user = useUserStore()
const route = useRoute()

// antd 组件语言包
const antdLocale = computed(() => (app.locale === 'en_US' ? enUSLocale : zhCNLocale))

// 主题色动态切换（ant-design-vue 4.x 使用 Design Token，无需再编译 less）
const themeConfig = computed(() => ({
  hashed: false,
  token: {
    colorPrimary: app.themeColor,
    colorLink: app.themeColor,
    borderRadius: 4
  }
}))

function handleResize() {
  app.updateViewport()
}

// 路由切换后确保滚动容器回到顶部
watch(
  () => route.fullPath,
  () => {
    scrollPageTop()
  }
)

watch(
  () => app.locale,
  (value) => {
    document.documentElement.lang = value === 'en_US' ? 'en' : 'zh-CN'
  },
  { immediate: true }
)

onMounted(() => {
  app.updateViewport()
  window.addEventListener('resize', handleResize)
  user.ensureUser()
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', handleResize)
})
</script>
```

## 二、前端路由定义（`src/router/index.js`）

## index.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/router/index.js`

```js
import { createRouter, createWebHistory } from 'vue-router'
import { scrollPageTop } from '@/utils'

const routes = [
  {
    path: '/',
    name: 'home',
    component: () => import('@/views/HomeView.vue')
  },
  {
    path: '/search',
    name: 'search',
    component: () => import('@/views/HomeView.vue')
  },
  {
    path: '/recommended',
    name: 'recommended',
    component: () => import('@/views/AuthorsView.vue')
  },
  {
    path: '/write',
    name: 'write',
    component: () => import('@/views/ArticleEditorView.vue')
  },
  {
    path: '/edit/:id',
    name: 'edit',
    component: () => import('@/views/ArticleEditorView.vue')
  },
  {
    path: '/detail/:id',
    name: 'detail',
    component: () => import('@/views/ArticleDetailView.vue')
  },
  {
    path: '/user/:id/:userCenterTab?',
    name: 'user',
    component: () => import('@/views/UserCenterView.vue')
  },
  {
    path: '/label',
    name: 'label',
    component: () => import('@/views/LabelView.vue')
  },
  {
    path: '/label/:id',
    name: 'labelDetail',
    component: () => import('@/views/LabelArticleView.vue')
  },
  {
    path: '/settings',
    component: () => import('@/views/SettingsView.vue'),
    children: [
      { path: '', redirect: '/settings/profile' },
      { path: 'profile', name: 'profile', component: () => import('@/views/settings/ProfileView.vue') },
      { path: 'account', name: 'account', component: () => import('@/views/settings/AccountView.vue') }
    ]
  },
  {
    path: '/resource',
    name: 'resource',
    component: () => import('@/views/ResourceView.vue')
  },
  {
    path: '/book',
    name: 'book',
    component: () => import('@/views/BookView.vue')
  },
  {
    path: '/about',
    name: 'about',
    component: () => import('@/views/AboutView.vue')
  },
  {
    path: '/commentDonate',
    name: 'commentDonate',
    component: () => import('@/views/CommentDonateView.vue')
  },
  {
    path: '/500',
    name: 'serverError',
    component: () => import('@/views/error/ServerErrorView.vue')
  },
  {
    path: '/:pathMatch(.*)*',
    name: 'notFound',
    component: () => import('@/views/error/NotFoundView.vue')
  }
]

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes,
  scrollBehavior(to, from, savedPosition) {
    if (savedPosition) return savedPosition
    // 页面滚动容器是 #app，这里同步复位
    scrollPageTop()
    return { top: 0 }
  }
})

export default router
```

## 三、Pinia 状态管理（`src/stores/`）

## app.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/stores/app.js`

```js
import { computed, ref } from 'vue'
import { defineStore } from 'pinia'

const THEME_STORAGE_KEY = 'themeColor'
const LANGUAGE_STORAGE_KEY = 'language'
const CAROUSEL_STORAGE_KEY = 'isCarousel'

const DEFAULT_THEME = '#13c2c2'

function detectLocale() {
  const saved = localStorage.getItem(LANGUAGE_STORAGE_KEY)
  if (saved === 'zh_CN' || saved === 'en_US') return saved
  return navigator.language === 'zh-CN' ? 'zh_CN' : 'en_US'
}

export const useAppStore = defineStore('app', () => {
  const width = ref(window.innerWidth)
  const height = ref(window.innerHeight)
  // 小屏：隐藏侧栏、使用抽屉菜单
  const collapsed = ref(window.innerWidth < 1000)
  // 更小屏：收紧页面边距
  const collapsedMax = ref(window.innerWidth < 1300)
  const themeColor = ref(localStorage.getItem(THEME_STORAGE_KEY) || DEFAULT_THEME)
  const colorOptions = ['#000000', '#3eaf7c', '#13c2c2', '#1869ff', '#722ed1', '#eb2f96']
  const locale = ref(detectLocale())
  // 1 启用首页轮播，0 关闭
  const isCarousel = ref(localStorage.getItem(CAROUSEL_STORAGE_KEY) === '0' ? 0 : 1)
  const userMaxLength = 10
  const manageDomain = ref(import.meta.env.VITE_MANAGE_DOMAIN || 'http://manage-test.nansin.top')

  const contentWidth = computed(() => (collapsed.value ? width.value - 120 : width.value - 314))
  const isPc = computed(() => width.value > 750)

  function updateViewport() {
    width.value = window.innerWidth
    height.value = window.innerHeight
    collapsed.value = window.innerWidth < 1000
    collapsedMax.value = window.innerWidth < 1300
  }

  function setThemeColor(color) {
    themeColor.value = color || DEFAULT_THEME
    localStorage.setItem(THEME_STORAGE_KEY, themeColor.value)
  }

  function setLocale(value) {
    locale.value = value === 'en_US' ? 'en_US' : 'zh_CN'
    localStorage.setItem(LANGUAGE_STORAGE_KEY, locale.value)
  }

  function toggleLocale() {
    setLocale(locale.value === 'zh_CN' ? 'en_US' : 'zh_CN')
  }

  function setCarousel(value) {
    isCarousel.value = Number(value) === 0 ? 0 : 1
    localStorage.setItem(CAROUSEL_STORAGE_KEY, String(isCarousel.value))
  }

  return {
    width,
    height,
    collapsed,
    collapsedMax,
    themeColor,
    colorOptions,
    locale,
    isCarousel,
    userMaxLength,
    manageDomain,
    contentWidth,
    isPc,
    updateViewport,
    setThemeColor,
    setLocale,
    toggleLocale,
    setCarousel
  }
})
```

## user.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/stores/user.js`
- **引用 API 模块**: `@/api/user`

```js
import { ref } from 'vue'
import { defineStore } from 'pinia'
import userApi from '@/api/user'

export const useUserStore = defineStore('user', () => {
  const isLogin = ref(false)
  const userId = ref(0)
  const picture = ref('')
  const isManage = ref(false)
  // 首页文章审核状态：enable / disabled / pendingReview
  const articleCheck = ref('enable')

  const loginVisible = ref(false)
  const registerVisible = ref(false)
  const mobileResetPasswordVisible = ref(false)
  const emailResetPasswordVisible = ref(false)

  const systemNotifyCount = ref(0)
  const taskNotifyCount = ref(0)

  function openLogin() {
    loginVisible.value = true
  }

  let accessPromise = null

  /** 拉取当前登录用户权限信息（未登录时后端返回 302，忽略即可） */
  async function fetchCurrentUser() {
    try {
      const res = await userApi.getCurrentUserAccess()
      if (res.code === 0 && res.data) {
        userId.value = res.data.userId
        isLogin.value = true
        isManage.value = (res.data.roles || []).some((role) => role.grade === 'NS_SUPER_ADMIN_ROLE')
      }
    } catch {
      // 未登录属正常情况，无需提示
      isLogin.value = false
    }
    return isLogin.value
  }

  /**
   * 确保已获取登录态（并发调用复用同一个请求）
   * 页面初始化时 App 与业务组件可能同时需要登录信息
   */
  function ensureUser() {
    if (isLogin.value && userId.value) return Promise.resolve(true)
    if (!accessPromise) {
      accessPromise = fetchCurrentUser().finally(() => {
        accessPromise = null
      })
    }
    return accessPromise
  }

  function reset() {
    isLogin.value = false
    userId.value = 0
    isManage.value = false
    picture.value = ''
    articleCheck.value = 'enable'
    systemNotifyCount.value = 0
    taskNotifyCount.value = 0
  }

  return {
    isLogin,
    userId,
    picture,
    isManage,
    articleCheck,
    loginVisible,
    registerVisible,
    mobileResetPasswordVisible,
    emailResetPasswordVisible,
    systemNotifyCount,
    taskNotifyCount,
    openLogin,
    fetchCurrentUser,
    ensureUser,
    reset
  }
})
```

## 四、组合式函数与工具（`src/composables/`、`src/utils/`）

## useInfiniteScroll.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/composables/useInfiniteScroll.js`

```js
import { onBeforeUnmount, onMounted } from 'vue'

/**
 * 滚动到底部自动加载更多
 * 注意：项目页面滚动容器为 #app（不是 window）
 * @param {Object} options
 * @param {import('vue').Ref<boolean>} options.hasNext 是否还有下一页
 * @param {import('vue').Ref<boolean>} options.loading 是否正在请求
 * @param {Function} options.onLoadMore 加载下一页
 * @param {Function|string} [options.container] 滚动容器（默认 #app）
 * @param {number} [options.offset] 触底阈值
 */
export function useInfiniteScroll({ hasNext, loading, onLoadMore, container, offset = 100 }) {
  let el = null

  function getContainer() {
    if (typeof container === 'function') return container()
    if (typeof container === 'string') return document.querySelector(container)
    return document.querySelector('#app')
  }

  function handler(event) {
    const target = event.target
    if (!target || !hasNext.value || loading.value) return
    const { scrollTop, scrollHeight, clientHeight } = target
    if (scrollHeight - scrollTop <= clientHeight + offset) {
      onLoadMore()
    }
  }

  function bind() {
    el = getContainer()
    if (el) el.addEventListener('scroll', handler, { passive: true })
  }

  function unbind() {
    if (el) el.removeEventListener('scroll', handler)
    el = null
  }

  onMounted(bind)
  onBeforeUnmount(unbind)

  return { bind, unbind }
}
```

## editor.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/utils/editor.js`

```js
import { config } from 'md-editor-v3'
import hljs from 'highlight.js/lib/common'
import katex from 'katex'
import 'highlight.js/styles/github.css'
import 'katex/dist/katex.min.css'

/**
 * md-editor-v3 默认从 unpkg CDN 拉取 highlight.js / katex，
 * 在离线或受限网络下会导致代码块无高亮、公式渲染失败。
 * 这里改为使用本地依赖实例，构建产物自带高亮样式与字体。
 */
config({
  editorExtensions: {
    highlight: {
      instance: hljs
    },
    katex: {
      instance: katex
    }
  }
})
```

## feedback.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/utils/feedback.js`
- **引用 API 模块**: `@/api/request`

```js
import { message, Modal } from 'ant-design-vue'
import { errorText } from '@/api/request'

export { message, errorText }

/** 统一错误提示 */
export function toastError(error, fallback) {
  message.error(errorText(error, fallback))
}

/**
 * 二次确认弹窗
 * @param {Object} options
 * @param {string} options.title 标题
 * @param {string} [options.content] 内容
 * @param {Function} options.onOk 确认回调
 */
export function confirmAction({ title, content, okText = '确定', cancelText = '取消', onOk, onCancel }) {
  return Modal.confirm({
    title,
    content,
    centered: true,
    okText,
    cancelText,
    async onOk() {
      if (typeof onOk === 'function') return onOk()
      return undefined
    },
    onCancel: typeof onCancel === 'function' ? onCancel : undefined
  })
}
```

## index.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/utils/index.js`

```js
import dayjs from 'dayjs'

const levelImages = import.meta.glob('../assets/img/level/Lv*.svg', { eager: true, import: 'default' })

const levelMap = Object.fromEntries(
  Object.entries(levelImages).map(([path, url]) => [path.split('/').pop().replace('.svg', ''), url])
)

/** 用户等级图标（Lv1 ~ Lv6） */
export function levelIcon(level) {
  const key = level ? String(level) : 'Lv1'
  return levelMap[key] || levelMap.Lv1
}

const badgeImages = import.meta.glob('../assets/img/level/badge-Lv*.svg', { eager: true, import: 'default' })

const badgeMap = Object.fromEntries(
  Object.entries(badgeImages).map(([path, url]) => [path.split('/').pop().replace('.svg', ''), url])
)

/** 身份徽章图标（badge-Lv1 ~ badge-Lv6） */
export function badgeIcon(level) {
  return badgeMap[`badge-Lv${level}`] || ''
}

/** 南生值对应的身份门槛（与书籍说明页保持一致） */
export const BADGE_LEVELS = [
  { min: 0, title: '新手' },
  { min: 100, title: '麒麟儿' },
  { min: 300, title: '三好学生' },
  { min: 600, title: '技术贡献者' },
  { min: 1000, title: '优秀作者' },
  { min: 1500, title: '共建者' }
]

/** 根据南生值计算当前身份等级（1~6） */
export function badgeLevel(points) {
  const value = Number(points || 0)
  let level = 1
  BADGE_LEVELS.forEach((item, index) => {
    if (value >= item.min) level = index + 1
  })
  return level
}

/** 时间显示：刚刚 / x分钟前 / 昨天 / x天前 ... 超过一年显示完整时间 */
export function showtime(time) {
  if (!time) return ''
  const date = typeof time === 'number' ? new Date(time) : new Date(String(time).replace(/-/g, '/'))
  if (Number.isNaN(date.getTime())) return String(time)

  const diff = (Date.now() - date.getTime()) / 1000
  const day = Math.floor(diff / 86400)

  if (Number.isNaN(day) || day < 0) {
    return dayjs(date).format('YYYY-MM-DD HH:mm:ss')
  }
  if (day === 0) {
    if (diff < 60) return '刚刚'
    if (diff < 120) return '1分钟前'
    if (diff < 3600) return `${Math.floor(diff / 60)}分钟前`
    if (diff < 7200) return '1小时前'
    return `${Math.floor(diff / 3600)}小时前`
  }
  if (day === 1) return '昨天'
  if (day < 7) return `${day}天前`
  if (day < 30) return `${Math.floor(day / 7)}周前`
  if (day < 365) return `${Math.floor(day / 30)}月前`
  return `${Math.floor(day / 365)}年前`
}

/** 完整时间 */
export function datetime(time) {
  if (!time) return ''
  const date = typeof time === 'number' ? new Date(time) : new Date(String(time).replace(/-/g, '/'))
  if (Number.isNaN(date.getTime())) return String(time)
  return dayjs(date).format('YYYY-MM-DD HH:mm:ss')
}

/** 判断文本是否超出容器宽度（用于 tooltip 展示） */
export function isClamp(event) {
  try {
    const width = event.target.clientWidth
    const originWidth = event.target.nextElementSibling.clientWidth
    return originWidth > width
  } catch {
    return false
  }
}

/** HTML 转义，避免用户内容被当作标签执行（防 XSS） */
export function escapeHtml(text) {
  if (text === null || text === undefined) return ''
  return String(text)
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#39;')
}

/** 评论等纯文本渲染：转义 + 换行 */
export function renderPlainText(text) {
  return escapeHtml(text).replace(/\r?\n/g, '<br />')
}

/** 图片大小限制：5M */
export const MAX_IMAGE_SIZE = 5 * 1024 * 1024

export function isImageTooLarge(file) {
  return Boolean(file) && file.size > MAX_IMAGE_SIZE
}

/** 滚动到页面顶部（页面滚动容器为 #app） */
export function scrollPageTop() {
  const app = document.querySelector('#app')
  if (app) app.scrollTop = 0
}

/** 平滑滚动到指定 id 元素 */
export function scrollToAnchor(id, options = {}) {
  if (!id) return
  const el = document.getElementById(id)
  if (el) el.scrollIntoView({ behavior: 'smooth', ...options })
}
```

## markdown.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/utils/markdown.js`

```js
/**
 * Markdown 标题锚点 id
 * 预览组件（MdPreview/MdEditor）与目录组件（MdCatalog）必须使用同一实现，
 * 否则目录点击无法定位到对应标题
 */
export function markdownHeadingId({ index }) {
  return `heading-${index}`
}

/** markdown 预览统一配置 */
export const markdownPreviewOptions = {
  previewTheme: 'github',
  codeTheme: 'github'
}
```

