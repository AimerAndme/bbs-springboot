# bbs-vue3-ui 布局与辅助组件（布局 / 侧边栏 / Markdown / 消息 / 通用）

> 注：`<style>` 样式块已省略，保留完整 `<script>` 与 `<template>`。

# 分组：`src/components/layout/`

## AppHeader.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/layout/AppHeader.vue`
- **引用 API 模块**: `@/api/auth`
- **引用子组件**: `./MobileNav.vue`, `./NavMenu.vue`, `@/components/message/MessageDropdown.vue`
- **引用 Store**: `@/stores/app`, `@/stores/user`

```vue
<template>
  <a-layout-header class="app-header">
    <div class="main-header">
      <div class="header-left">
        <div v-if="!app.collapsed" class="header-logo" @click="goHome">
          <img src="@/assets/img/logo-lanse.png" alt="南生论坛" />
        </div>
        <NavMenu v-if="!app.collapsed" />
        <MobileNav v-else />
      </div>

      <div class="header-right">
        <!-- 搜索 -->
        <div class="header-search">
          <a-input
            v-model:value="keyword"
            :placeholder="$t('common.searchPlaceholder')"
            class="header-search-input"
            @press-enter="onSearch(keyword)"
          >
            <template #suffix>
              <SearchOutlined class="header-search-icon" @click="onSearch(keyword)" />
            </template>
          </a-input>
        </div>

        <!-- 写文章 -->
        <div v-if="user.isLogin && !app.collapsed" class="header-item" @click="router.push('/write')">
          <span class="header-text">{{ $t('common.writeArticle') }}</span>
        </div>

        <!-- 管理端 -->
        <div v-if="!user.isLogin && !app.collapsed" class="header-item" @click="openManage">
          <span class="header-text">{{ $t('common.management') }}</span>
        </div>

        <!-- 主题色 -->
        <a-dropdown :trigger="['click']" placement="bottomRight" overlay-class-name="theme-color-dropdown">
          <div class="header-item">
            <i class="iconfont icon-theme" :style="{ color: app.themeColor }"></i>
          </div>
          <template #overlay>
            <div class="theme-color-panel">
              <p class="theme-color-title">{{ $t('common.themeColor') }}</p>
              <div class="theme-color-options">
                <button
                  v-for="color in app.colorOptions"
                  :key="color"
                  type="button"
                  class="theme-color-item"
                  :style="{ background: color }"
                  @click="app.setThemeColor(color)"
                >
                  <CheckOutlined v-if="app.themeColor === color" class="theme-color-check" />
                </button>
              </div>
            </div>
          </template>
        </a-dropdown>

        <!-- 消息通知 -->
        <div v-if="user.isLogin" class="header-item">
          <a-dropdown :trigger="['click']" placement="bottomRight" overlay-class-name="header-message-dropdown">
            <a-badge :count="messageCount" :overflow-count="99" class="header-badge">
              <i class="iconfont icon-bell"></i>
            </a-badge>
            <template #overlay>
              <MessageDropdown />
            </template>
          </a-dropdown>
        </div>

        <!-- 头像 -->
        <div v-if="user.isLogin" class="header-item">
          <a-dropdown :trigger="['click']" placement="bottomRight">
            <div class="header-avatar">
              <a-avatar v-if="user.picture" :src="user.picture" :size="32" />
              <img v-else :src="defaultAvatar" alt="头像" class="default-avatar" />
            </div>
            <template #overlay>
              <a-menu @click="onUserMenuClick">
                <a-menu-item key="write">
                  <i class="iconfont icon-writeArticle"></i>
                  {{ $t('common.writeArticle') }}
                </a-menu-item>
                <a-menu-item key="profile">
                  <i class="iconfont icon-user-picture"></i>
                  {{ $t('common.profile') }}
                </a-menu-item>
                <a-menu-divider />
                <a-menu-item key="settings">
                  <i class="iconfont icon-setUp"></i>
                  {{ $t('common.setUp') }}
                </a-menu-item>
                <a-menu-item key="about">
                  <i class="iconfont icon-about"></i>
                  {{ $t('common.about') }}
                </a-menu-item>
                <a-menu-divider />
                <a-menu-item key="manage">
                  <i class="iconfont icon-setUp"></i>
                  {{ $t('common.management') }}
                </a-menu-item>
                <a-menu-divider />
                <a-menu-item key="logout">
                  <i class="iconfont icon-quit"></i>
                  {{ $t('common.logOut') }}
                </a-menu-item>
              </a-menu>
            </template>
          </a-dropdown>
        </div>

        <!-- 语言切换 -->
        <div v-if="!app.collapsed" class="header-item header-language" @click="app.toggleLocale()">
          <GlobalOutlined />
          <span class="header-text">{{ app.locale === 'en_US' ? '中' : 'En' }}</span>
        </div>

        <!-- 登录 -->
        <div v-if="!user.isLogin" class="header-item header-item-login">
          <a-button class="login-button" @click="user.openLogin()">{{ $t('common.login') }}</a-button>
        </div>
      </div>
    </div>
  </a-layout-header>
</template>

<script setup>
import { computed, ref, watch } from 'vue'
import { useRouter } from 'vue-router'
import { CheckOutlined, GlobalOutlined, SearchOutlined } from '@ant-design/icons-vue'
import NavMenu from './NavMenu.vue'
import MobileNav from './MobileNav.vue'
import MessageDropdown from '@/components/message/MessageDropdown.vue'
import authApi from '@/api/auth'
import { errorText, message } from '@/utils/feedback'
import { useAppStore } from '@/stores/app'
import { useUserStore } from '@/stores/user'
import defaultAvatar from '@/assets/img/default_avatar.png'

const props = defineProps({
  searchContent: { type: String, default: '' }
})
const emit = defineEmits(['search'])

const app = useAppStore()
const user = useUserStore()
const router = useRouter()

const keyword = ref(props.searchContent)

const messageCount = computed(() => Number(user.systemNotifyCount || 0) + Number(user.taskNotifyCount || 0))

watch(
  () => props.searchContent,
  (value) => {
    keyword.value = value
  }
)

function goHome() {
  router.push('/')
}

function onSearch(value) {
  const text = (value || '').trim()
  router.push({ path: '/search', query: text ? { query: text } : {} })
  emit('search', text)
}

function openManage() {
  window.open(app.manageDomain, '_blank')
}

function onUserMenuClick({ key }) {
  switch (key) {
    case 'write':
      router.push('/write')
      break
    case 'profile':
      window.open(router.resolve(`/user/${user.userId}`).href, '_blank')
      break
    case 'settings':
      router.push('/settings/profile')
      break
    case 'about':
      window.open(router.resolve('/about').href, '_blank')
      break
    case 'manage':
      openManage()
      break
    case 'logout':
      logout()
      break
    default:
      break
  }
}

async function logout() {
  try {
    await authApi.logout()
    user.reset()
    window.location.reload()
  } catch (error) {
    message.error(errorText(error, '退出登录失败'))
  }
}
</script>

<!-- <style> omitted for graph clarity -->
```

## AppLayout.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/layout/AppLayout.vue`
- **引用子组件**: `./AppHeader.vue`, `@/components/common/FloatingActions.vue`
- **引用 Store**: `@/stores/app`

```vue
<template>
  <a-layout class="app-layout">
    <AppHeader class="page-header" :search-content="searchContent" @search="(value) => emit('search', value)" />
    <a-layout-content>
      <main class="page-main" :class="mainClass" :style="mainStyle">
        <slot />
      </main>
    </a-layout-content>
    <FloatingActions v-if="!app.collapsed && showActions" />
  </a-layout>
</template>

<script setup>
import { computed } from 'vue'
import AppHeader from './AppHeader.vue'
import FloatingActions from '@/components/common/FloatingActions.vue'
import { useAppStore } from '@/stores/app'

const props = defineProps({
  searchContent: { type: String, default: '' },
  // 内容区最大宽度，传 0 表示占满
  maxWidth: { type: [Number, String], default: 1100 },
  // 小屏时去掉左右内边距
  fluid: { type: Boolean, default: false },
  showActions: { type: Boolean, default: true }
})
const emit = defineEmits(['search'])

const app = useAppStore()

const mainClass = computed(() => ({
  'page-main--narrow': Number(props.maxWidth) === 900,
  'page-main--full': Number(props.maxWidth) === 0
}))

const mainStyle = computed(() => {
  if (Number(props.maxWidth) === 0) {
    return app.collapsed && props.fluid ? { maxWidth: '100%' } : {}
  }
  return { maxWidth: typeof props.maxWidth === 'number' ? `${props.maxWidth}px` : props.maxWidth }
})
</script>
```

## MobileNav.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/layout/MobileNav.vue`
- **引用 Store**: `@/stores/app`, `@/stores/user`

```vue
<template>
  <div class="mobile-nav">
    <MenuUnfoldOutlined class="mobile-nav-trigger" @click="visible = true" />
    <a-drawer title="Nan's BBS" placement="left" :width="240" :open="visible" :closable="false" @close="visible = false">
      <a-menu mode="inline" @click="onClick">
        <a-menu-item key="home">{{ $t('common.home') }}</a-menu-item>
        <a-menu-item key="label">{{ $t('common.label') }}</a-menu-item>
        <a-menu-item key="resource">{{ $t('common.resource') }}</a-menu-item>
        <a-menu-item key="authors">{{ $t('common.authorList') }}</a-menu-item>
        <a-menu-item key="comments">{{ $t('common.commentDonate') }}</a-menu-item>
        <a-menu-item v-if="user.isLogin" key="write">{{ $t('common.writeArticle') }}</a-menu-item>
        <a-menu-divider />
        <a-menu-item key="manage">{{ $t('common.management') }}</a-menu-item>
        <a-menu-item key="source">{{ $t('common.sourceCode') }}</a-menu-item>
        <a-menu-item key="about">{{ $t('common.about') }}</a-menu-item>
        <a-menu-divider />
        <a-menu-item key="locale">
          <GlobalOutlined />
          <span style="padding-left: 6px">{{ app.locale === 'en_US' ? '中文' : 'English' }}</span>
        </a-menu-item>
      </a-menu>
    </a-drawer>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { GlobalOutlined, MenuUnfoldOutlined } from '@ant-design/icons-vue'
import { useAppStore } from '@/stores/app'
import { useUserStore } from '@/stores/user'

const app = useAppStore()
const user = useUserStore()
const router = useRouter()
const visible = ref(false)

const routes = {
  home: '/',
  label: '/label',
  resource: '/resource',
  authors: '/recommended',
  comments: '/commentDonate',
  write: '/write',
  about: '/about'
}

function onClick({ key }) {
  visible.value = false
  if (key === 'locale') {
    app.toggleLocale()
    return
  }
  if (key === 'manage') {
    window.open(app.manageDomain, '_blank')
    return
  }
  if (key === 'source') {
    window.open('https://github.com/maliangnansheng/bbs-springboot', '_blank')
    return
  }
  if (routes[key]) router.push(routes[key])
}
</script>

<!-- <style> omitted for graph clarity -->
```

## NavMenu.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/layout/NavMenu.vue`

```vue
<template>
  <div class="header-nav">
    <a-menu :selected-keys="selectedKeys" mode="horizontal" @click="onClick">
      <a-menu-item key="home">{{ $t('common.home') }}</a-menu-item>
      <a-menu-item key="label">{{ $t('common.label') }}</a-menu-item>
      <a-menu-item key="resource">{{ $t('common.resource') }}</a-menu-item>
      <a-sub-menu key="source">
        <template #title>{{ $t('common.sourceCode') }}</template>
        <a-menu-item key="github-backend">
          <a href="https://github.com/maliangnansheng/bbs-springboot" target="_blank" rel="noopener">
            <i class="iconfont icon-GitHub source-icon"></i>
            <b>{{ $t('common.backEnd') }}</b>{{ $t('common.sourceCode') }}
          </a>
        </a-menu-item>
        <a-menu-item key="github-frontend">
          <a href="https://github.com/maliangnansheng/bbs-vue-ui" target="_blank" rel="noopener">
            <i class="iconfont icon-GitHub source-icon"></i>
            <b>{{ $t('common.frontEnd') }}</b>{{ $t('common.sourceCode') }}
          </a>
        </a-menu-item>
        <a-menu-divider />
        <a-menu-item key="gitee-backend">
          <a href="https://gitee.com/maliangnansheng/bbs-springboot" target="_blank" rel="noopener">
            <i class="iconfont icon-gitee gitee-icon"></i>
            <b>{{ $t('common.backEnd') }}</b>{{ $t('common.sourceCode') }}
          </a>
        </a-menu-item>
        <a-menu-item key="gitee-frontend">
          <a href="https://gitee.com/maliangnansheng/bbs-vue-ui" target="_blank" rel="noopener">
            <i class="iconfont icon-gitee gitee-icon"></i>
            <b>{{ $t('common.frontEnd') }}</b>{{ $t('common.sourceCode') }}
          </a>
        </a-menu-item>
      </a-sub-menu>
      <a-menu-item key="about">{{ $t('common.about') }}</a-menu-item>
    </a-menu>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

const selectedKeys = computed(() => {
  switch (route.name) {
    case 'home':
    case 'search':
      return ['home']
    case 'label':
    case 'labelDetail':
      return ['label']
    case 'resource':
      return ['resource']
    case 'about':
      return ['about']
    default:
      return []
  }
})

function onClick({ key }) {
  if (key === 'home') router.push('/')
  if (key === 'label') router.push('/label')
  if (key === 'resource') router.push('/resource')
  if (key === 'about') router.push('/about')
}
</script>

<!-- <style> omitted for graph clarity -->
```

# 分组：`src/components/aside/`

## AuthorCard.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/aside/AuthorCard.vue`
- **引用 API 模块**: `@/api/user`
- **引用 Store**: `@/stores/app`

```vue
<template>
  <div v-if="data && data.id" class="author-card side-card">
    <div class="author-info" @click="openUser">
      <a-avatar :size="46" :src="data.picture || defaultAvatar" />
      <div class="author-meta">
        <div class="author-name">
          <span>{{ data.name }}</span>
          <img :src="levelIcon(data.level)" alt="等级" />
        </div>
        <div v-if="data.intro" class="author-intro">{{ data.intro }}</div>
      </div>
    </div>

    <a-divider class="author-divider" />

    <div class="author-stat">
      <div class="stat-icon" :style="{ background: app.themeColor }">
        <i class="iconfont icon-like" style="color: #fff; font-size: 12px"></i>
      </div>
      <span>{{ $t('common.getLikes') + ' ' + (data.likeCount || 0) }}</span>
    </div>
    <div class="author-stat">
      <div class="stat-icon" :style="{ background: app.themeColor }">
        <i class="iconfont icon-eye" style="color: #fff; font-size: 12px"></i>
      </div>
      <span>{{ $t('common.articleRead') + ' ' + (data.readCount || 0) }}</span>
    </div>
  </div>
</template>

<script setup>
import { computed, onMounted, ref, watch } from 'vue'
import { useRouter } from 'vue-router'
import userApi from '@/api/user'
import { levelIcon } from '@/utils'
import { toastError } from '@/utils/feedback'
import { useAppStore } from '@/stores/app'
import defaultAvatar from '@/assets/img/default_avatar.png'

const props = defineProps({
  userId: { type: Number, default: 0 }
})

const router = useRouter()
const app = useAppStore()
const data = ref({})

const currentId = computed(() => props.userId)

function openUser() {
  if (!data.value.id) return
  window.open(router.resolve(`/user/${data.value.id}`).href, '_blank')
}

async function load() {
  if (!currentId.value) return
  try {
    const res = await userApi.getUserInfo({ userId: currentId.value })
    data.value = res.data || {}
  } catch (error) {
    toastError(error, '作者信息加载失败')
  }
}

watch(currentId, load)

onMounted(load)
</script>

<!-- <style> omitted for graph clarity -->
```

## DonateCard.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/aside/DonateCard.vue`
- **引用 Store**: `@/stores/app`

```vue
<template>
  <div class="side-card donate-card">
    <header class="side-card-header">{{ $t('common.friendDonate') }}</header>
    <a-divider class="side-card-divider" />

    <div class="donate-text">
      <small>{{ $t('common.donateContent1') }}</small>
      <br />
      <small>{{ $t('common.donateContent2') }}</small>
    </div>

    <!-- 境外收款 -->
    <div v-if="app.locale !== 'zh_CN'" class="donate-overseas">
      <p><b>Where can I send money?</b></p>
      <small>Alipay Cooperative overseas remittance platform: </small>
      <a href="https://remit.alipay.com" target="_blank" rel="noopener">https://remit.alipay.com</a>
      <p><b>What information should I fill in at the money transfer platform?</b></p>
      <small>Alipay ID: </small>
      <span :style="{ color: app.themeColor }">m15680982093_1@163.com</span>
      <br />
      <small>Last Name: </small>
      <span :style="{ color: app.themeColor }">MA</span>
      <br />
      <small>First Name: </small>
      <span :style="{ color: app.themeColor }">LIANG</span>
    </div>

    <!-- 中文收款码 -->
    <a-tabs v-else size="small" class="donate-tabs">
      <a-tab-pane key="custom" tab="随意">
        <img src="https://aid.nansin.top/default/donate-weixin-custom.png" alt="微信赞赏码" />
      </a-tab-pane>
      <a-tab-pane key="99" tab="😏">
        <img src="https://aid.nansin.top/default/donate-weixin-99.png" alt="微信赞赏码" />
      </a-tab-pane>
      <a-tab-pane key="20" tab="20 元">
        <img src="https://aid.nansin.top/default/donate-weixin-20.png" alt="微信赞赏码" />
      </a-tab-pane>
      <a-tab-pane key="10" tab="10 元">
        <img src="https://aid.nansin.top/default/donate-weixin-10.png" alt="微信赞赏码" />
      </a-tab-pane>
    </a-tabs>
  </div>
</template>

<script setup>
import { useAppStore } from '@/stores/app'

const app = useAppStore()
</script>

<!-- <style> omitted for graph clarity -->
```

## FollowStats.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/aside/FollowStats.vue`
- **引用 API 模块**: `@/api/user`

```vue
<template>
  <div class="follow-stats side-card">
    <div class="stat">
      <span>{{ $t('common.follow') }}</span>
      <b>{{ data.followCount || 0 }}</b>
    </div>
    <a-divider type="vertical" />
    <div class="stat">
      <span>{{ $t('common.fan') }}</span>
      <b>{{ data.fanCount || 0 }}</b>
    </div>
  </div>
</template>

<script setup>
import { onMounted, reactive } from 'vue'
import userApi from '@/api/user'
import { toastError } from '@/utils/feedback'

const props = defineProps({
  userId: { type: Number, default: 0 }
})

const data = reactive({ followCount: 0, fanCount: 0 })

onMounted(async () => {
  if (!props.userId) return
  try {
    const res = await userApi.getFollowCount({ userId: props.userId })
    Object.assign(data, res.data || {})
  } catch (error) {
    toastError(error, '关注数据加载失败')
  }
})
</script>

<!-- <style> omitted for graph clarity -->
```

## HotAuthors.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/aside/HotAuthors.vue`
- **引用 API 模块**: `@/api/user`

```vue
<template>
  <div v-if="list.length" class="side-card">
    <header class="side-card-header">🎖️ {{ $t('common.authorList') }}</header>
    <a-divider class="side-card-divider" />
    <a-list item-layout="horizontal" :data-source="list" :split="false">
      <template #renderItem="{ item }">
        <a-list-item class="author-item" @click="openUser(item.id)">
          <a-list-item-meta :description="item.intro">
            <template #title>
              <span class="author-title">
                <span>{{ item.name }}</span>
                <img :src="levelIcon(item.level)" alt="等级" @click.stop="openBook" />
              </span>
            </template>
            <template #avatar>
              <a-avatar :src="item.picture || defaultAvatar" />
            </template>
          </a-list-item-meta>
        </a-list-item>
      </template>
    </a-list>
    <a-divider class="side-card-divider" />
    <div class="side-card-more" @click="openFullList">
      <a>
        {{ $t('common.fullList') }}
        <RightOutlined />
      </a>
    </div>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import { useRouter } from 'vue-router'
import { RightOutlined } from '@ant-design/icons-vue'
import userApi from '@/api/user'
import { levelIcon } from '@/utils'
import { toastError } from '@/utils/feedback'
import defaultAvatar from '@/assets/img/default_avatar.png'

const router = useRouter()
const list = ref([])

function openUser(id) {
  window.open(router.resolve(`/user/${id}`).href, '_blank')
}

function openBook() {
  window.open(router.resolve('/book').href, '_blank')
}

function openFullList() {
  window.open(router.resolve('/recommended').href, '_blank')
}

onMounted(async () => {
  try {
    const res = await userApi.getHotAuthorsList({ currentPage: 1, pageSize: 3 })
    list.value = res.data.list || []
  } catch (error) {
    toastError(error, '作者榜加载失败')
  }
})
</script>

<!-- <style> omitted for graph clarity -->
```

## LatestComments.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/aside/LatestComments.vue`
- **引用 API 模块**: `@/api/comment`

```vue
<template>
  <div v-if="list.length" class="side-card">
    <header class="side-card-header">{{ $t('common.latestComment') }}</header>
    <a-divider class="side-card-divider" />
    <a-list item-layout="horizontal" :data-source="list" :split="false">
      <template #renderItem="{ item }">
        <a-list-item class="comment-item" @click="openComment(item)">
          <a-list-item-meta>
            <template #avatar>
              <a-avatar :src="item.picture || defaultAvatar" />
            </template>
            <template #description>
              <span class="comment-text" v-html="item.content"></span>
            </template>
          </a-list-item-meta>
        </a-list-item>
      </template>
    </a-list>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import { useRouter } from 'vue-router'
import commentApi from '@/api/comment'
import { toastError } from '@/utils/feedback'
import defaultAvatar from '@/assets/img/default_avatar.png'

const router = useRouter()
const list = ref([])

function openComment(item) {
  window.open(router.resolve(`/detail/${item.articleId}#reply-${item.id}`).href, '_blank')
}

onMounted(async () => {
  try {
    const res = await commentApi.getLatestComment({ currentPage: 1, pageSize: 6 })
    list.value = res.data.list || []
  } catch (error) {
    toastError(error, '最新评论加载失败')
  }
})
</script>

<!-- <style> omitted for graph clarity -->
```

## PersonalAchievement.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/aside/PersonalAchievement.vue`
- **引用 Store**: `@/stores/app`

```vue
<template>
  <div v-if="data && data.points !== undefined" class="achievement-card side-card">
    <header class="side-card-header">
      <i class="iconfont icon-achievement" :style="{ color: app.themeColor }"></i>
      {{ $t('common.personalAchievement') }}
    </header>
    <a-divider class="side-card-divider" />

    <div v-for="item in items" :key="item.key" class="achievement-item" @click="item.key === 'points' ? openBook() : null">
      <div class="achievement-icon" :style="{ background: app.themeColor }">
        <i class="iconfont" :class="item.icon" style="color: #fff; font-size: 12px"></i>
      </div>
      <span>{{ item.label + ' ' + item.value }}</span>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { useRouter } from 'vue-router'
import { useAppStore } from '@/stores/app'
import { translate as t } from '@/i18n'

const props = defineProps({
  data: { type: Object, default: () => ({}) }
})

const app = useAppStore()
const router = useRouter()

const items = computed(() => [
  { key: 'like', icon: 'icon-like', label: t('common.getLikes'), value: props.data.likeCount || 0 },
  { key: 'read', icon: 'icon-eye', label: t('common.articleRead'), value: props.data.readCount || 0 },
  { key: 'points', icon: 'icon-rise', label: t('common.nanshengValue'), value: props.data.points || 0 }
])

function openBook() {
  window.open(router.resolve('/book').href, '_blank')
}
</script>

<!-- <style> omitted for graph clarity -->
```

## ProjectIntro.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/aside/ProjectIntro.vue`
- **引用 API 模块**: `@/api/article`
- **引用 Store**: `@/stores/app`

```vue
<template>
  <div class="project-intro">
    <img src="@/assets/img/about-nsbbs.png" alt="南生论坛" class="project-banner" />
    <div class="project-avatar">
      <a-avatar :size="80" :src="avatarImage" />
    </div>
    <p class="project-desc">{{ $t('common.projectIntro') }}</p>

    <a-divider class="project-divider">{{ $t('common.commonCount') }}</a-divider>

    <div class="project-stats">
      <div v-for="stat in stats" :key="stat.key" class="project-stat">
        <p>{{ stat.label }}</p>
        <a-badge
          v-if="stat.key !== 'carousel'"
          :count="stat.value"
          :overflow-count="9999999"
          :number-style="{ backgroundColor: app.themeColor }"
        />
        <a-switch
          v-else
          :checked="app.isCarousel === 1"
          size="small"
          @change="(checked) => app.setCarousel(checked ? 1 : 0)"
        />
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, onMounted, reactive } from 'vue'
import articleApi from '@/api/article'
import { toastError } from '@/utils/feedback'
import { useAppStore } from '@/stores/app'
import { translate as t } from '@/i18n'
import avatarImage from '@/assets/img/nan.jpg'

const app = useAppStore()
const data = reactive({ articleCount: 0, commentCount: 0, visitCount: 0 })

const stats = computed(() => [
  { key: 'article', label: t('common.article'), value: data.articleCount },
  { key: 'comment', label: t('common.comment'), value: data.commentCount },
  { key: 'visit', label: t('common.visit'), value: data.visitCount },
  { key: 'carousel', label: t('common.carousel'), value: 0 }
])

onMounted(async () => {
  try {
    const res = await articleApi.getArticleCommentVisitTotal()
    Object.assign(data, res.data || {})
  } catch (error) {
    toastError(error, '统计数据加载失败')
  }
})
</script>

<!-- <style> omitted for graph clarity -->
```

## RelatedArticles.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/aside/RelatedArticles.vue`
- **引用 API 模块**: `@/api/article`
- **引用 Store**: `@/stores/app`

```vue
<template>
  <div v-if="list.length" class="side-card">
    <header class="side-card-header">
      <i class="iconfont icon-relat-article" :style="{ color: app.themeColor }"></i>
      {{ $t('common.relatArtilce') }}
    </header>
    <a-divider class="side-card-divider" />
    <a-list item-layout="horizontal" :data-source="list" :split="false">
      <template #renderItem="{ item }">
        <a-list-item class="related-item" @click="openDetail(item.id)">
          <a-list-item-meta :description="relatedMeta(item)">
            <template #title>
              <span class="related-title">{{ item.title }}</span>
            </template>
          </a-list-item-meta>
        </a-list-item>
      </template>
    </a-list>
  </div>
</template>

<script setup>
import { onMounted, ref, watch } from 'vue'
import { useRouter } from 'vue-router'
import articleApi from '@/api/article'
import { toastError } from '@/utils/feedback'
import { useAppStore } from '@/stores/app'
import { translate as t } from '@/i18n'

const props = defineProps({
  labelIds: { type: Array, default: () => [] }
})

const router = useRouter()
const app = useAppStore()
const list = ref([])

function relatedMeta(item) {
  const count = item.articleCountDTO || {}
  return `${count.likeCount} ${t('common.like')} · ${count.commentCount} ${t('common.comment')}`
}

function openDetail(id) {
  window.open(router.resolve(`/detail/${id}`).href, '_blank')
}

async function load() {
  if (!props.labelIds.length) {
    list.value = []
    return
  }
  try {
    const res = await articleApi.getArticleList({
      currentPage: 1,
      pageSize: 4,
      labelIds: props.labelIds.join(',')
    })
    list.value = res.data.list || []
  } catch (error) {
    toastError(error, '相关文章加载失败')
  }
}

watch(() => props.labelIds.join(','), load)

onMounted(load)
</script>

<!-- <style> omitted for graph clarity -->
```

## SiteFooterInfo.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/aside/SiteFooterInfo.vue`

```vue
<template>
  <div class="site-footer">
    <div class="site-footer-links">
      <a-tooltip placement="bottom" :title="$t('common.getTheWord')">
        <div class="footer-link" @click="openDesignDoc">{{ $t('common.designDocument') }}</div>
      </a-tooltip>
      <a class="footer-link" href="https://www.bilibili.com/video/BV1he4y1C7rk" target="_blank" rel="noopener">
        {{ $t('common.userGuidance') }}
      </a>
      <a class="footer-link" href="https://juejin.cn/" target="_blank" rel="noopener">{{ $t('common.links') }}</a>
      <a class="footer-link" href="/about" target="_blank">{{ $t('common.about') }}</a>
    </div>
    <div class="site-footer-copyright">
      版权 ©
      <a href="/" target="_blank">南生论坛</a>
      丨
      <a href="https://beian.miit.gov.cn" target="_blank" rel="noopener">蜀ICP备19014736号-1</a>
    </div>
  </div>
</template>

<script setup>
function openDesignDoc() {
  window.open(
    'https://76.nansin.top/doc/%E5%8D%97%E7%94%9F%E8%AE%BA%E5%9D%9B%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0.doc',
    '_blank'
  )
}
</script>

<!-- <style> omitted for graph clarity -->
```

# 分组：`src/components/markdown/`

## MarkdownPreview.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/markdown/MarkdownPreview.vue`

```vue
<template>
  <MdPreview
    :id="editorId"
    :model-value="content"
    preview-theme="github"
    code-theme="github"
    :md-heading-id="headingId"
    :no-mermaid="true"
    :no-echarts="true"
    class="markdown-preview"
  />
</template>

<script setup>
import { MdPreview } from 'md-editor-v3'
import 'md-editor-v3/lib/preview.css'
import { markdownHeadingId } from '@/utils/markdown'

defineProps({
  content: { type: String, default: '' },
  editorId: { type: String, default: 'article-preview' }
})

const headingId = markdownHeadingId
</script>

<!-- <style> omitted for graph clarity -->
```

## TableOfContents.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/markdown/TableOfContents.vue`

```vue
<template>
  <div class="toc-card side-card">
    <header class="side-card-header">{{ $t('common.toc') }}</header>
    <a-divider class="side-card-divider" />
    <div class="toc-body">
      <MdCatalog
        :editor-id="editorId"
        :md-heading-id="headingId"
        :scroll-element="'#app'"
        :scroll-element-offset-top="80"
        :offset-top="10"
      />
    </div>
  </div>
</template>

<script setup>
import { MdCatalog } from 'md-editor-v3'
import { markdownHeadingId } from '@/utils/markdown'

defineProps({
  editorId: { type: String, default: 'article-preview' }
})

const headingId = markdownHeadingId
</script>

<!-- <style> omitted for graph clarity -->
```

# 分组：`src/components/message/`

## MessageDropdown.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/message/MessageDropdown.vue`
- **引用 API 模块**: `@/api/message`
- **引用 Store**: `@/stores/app`, `@/stores/user`

```vue
<template>
  <div class="message-panel" @click.stop>
    <a-tabs v-model:active-key="activeKey" size="small" @change="load">
      <a-tab-pane v-for="tab in tabs" :key="tab.key">
        <template #tab>
          <span>
            {{ tab.title }}
            <span v-if="tab.count" class="message-tab-count">({{ tab.count }})</span>
          </span>
        </template>

        <div class="message-list">
          <a-empty v-if="!isLoading && !lists[tab.key].length" description="暂无消息" />
          <div v-for="item in lists[tab.key]" :key="item.id" class="message-item">
            <img class="message-icon" :src="tab.key === 'task' ? notificationIcon : messageIcon" alt="" />
            <div class="message-content">
              <a-tooltip :title="item.message">
                <div class="message-text">{{ item.message }}</div>
              </a-tooltip>
              <div class="message-time">{{ datetime(item.createTime) }}</div>
            </div>
          </div>
        </div>

        <div class="message-footer">
          <a :class="{ disabled: !lists[tab.key].length }" @click.prevent="markAllRead(tab.type)">
            {{ $t('common.makeAllRead') }}
          </a>
          <a @click.prevent="viewMore">{{ $t('common.more') }}</a>
        </div>
      </a-tab-pane>
    </a-tabs>
  </div>
</template>

<script setup>
import { computed, onMounted, reactive, ref } from 'vue'
import messageApi from '@/api/message'
import { datetime } from '@/utils'
import { toastError } from '@/utils/feedback'
import { useAppStore } from '@/stores/app'
import { useUserStore } from '@/stores/user'
import messageIcon from '@/assets/img/message/header-message.svg'
import notificationIcon from '@/assets/img/message/notification.svg'

const app = useAppStore()
const user = useUserStore()

const activeKey = ref('task')
const isLoading = ref(false)
const lists = reactive({ task: [], message: [] })

const tabs = computed(() => [
  { key: 'task', type: 0, title: '任务提醒', count: Number(user.taskNotifyCount || 0) },
  { key: 'message', type: 1, title: '公告通知', count: Number(user.systemNotifyCount || 0) }
])

async function load(key = activeKey.value) {
  const tab = tabs.value.find((item) => item.key === key) || tabs.value[0]
  isLoading.value = true
  try {
    const res = await messageApi.getMessageList({ current: 1, size: 10, type: tab.type, isRead: false })
    lists[tab.key] = res.data.list || []
  } catch (error) {
    toastError(error, '消息加载失败')
  } finally {
    isLoading.value = false
  }
}

async function markAllRead(type) {
  try {
    await messageApi.makeAllRead({ type })
    await load(activeKey.value)
  } catch (error) {
    toastError(error, '操作失败')
  }
}

function viewMore() {
  window.open(`${app.manageDomain}/messages`, '_blank')
}

onMounted(() => {
  load(activeKey.value)
})
</script>

<!-- <style> omitted for graph clarity -->
```

# 分组：`src/components/common/`

## CustomEmpty.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/common/CustomEmpty.vue`

```vue
<template>
  <div id="custom-empty">
    <div class="container">
      <div class="avatar">
        <a-avatar :size="50" style="background: #f0f2f5" />
        <div class="username">
          <p></p>
          <div></div>
        </div>
      </div>
      <div class="content"></div>
      <div class="comment">
        <p></p>
        <div></div>
      </div>
    </div>
    <br />
  </div>
</template>

<script setup></script>

<!-- <style> omitted for graph clarity -->
```

## FloatingActions.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/common/FloatingActions.vue`
- **引用 Store**: `@/stores/app`, `@/stores/user`

```vue
<template>
  <div class="floating-actions">
    <a-tooltip placement="left" :title="$t('common.backToTop')">
      <div class="floating-action" @click="backToTop">
        <i class="iconfont icon-backTop" :style="{ color: app.themeColor }"></i>
      </div>
    </a-tooltip>

    <a-tooltip placement="left" :title="$t('common.feedback')">
      <div class="floating-action" @click="openFeedback">
        <i class="iconfont icon-bug" style="color: red"></i>
      </div>
    </a-tooltip>

    <a-tooltip placement="left" :title="$t('common.githubCode')">
      <div class="floating-action" @click="openExternal('https://github.com/maliangnansheng/bbs-springboot')">
        <i class="iconfont icon-GitHub" style="color: #000"></i>
      </div>
    </a-tooltip>

    <a-tooltip placement="left" :title="$t('common.giteeCode')">
      <div class="floating-action" @click="openExternal('https://gitee.com/maliangnansheng/bbs-springboot')">
        <i class="iconfont icon-gitee" style="color: #c71d23"></i>
      </div>
    </a-tooltip>
  </div>
</template>

<script setup>
import { useAppStore } from '@/stores/app'
import { useUserStore } from '@/stores/user'

const app = useAppStore()
const user = useUserStore()

function backToTop() {
  const container = document.querySelector('#app')
  if (container) container.scrollTo({ top: 0, behavior: 'smooth' })
}

function openExternal(url) {
  window.open(url, '_blank')
}

function openFeedback() {
  if (!user.isLogin) {
    user.openLogin()
    return
  }
  window.open(`${app.manageDomain}/createFeedback`, '_blank')
}
</script>

<!-- <style> omitted for graph clarity -->
```

## LogoUploader.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/common/LogoUploader.vue`

```vue
<template>
  <a-upload
    list-type="picture-card"
    :file-list="fileList"
    :custom-request="customRequest"
    :preview="false"
    accept=".jpg, .jpeg, .png"
    @change="onChange"
    @remove="onRemove"
  >
    <div v-if="!fileList.length">
      <PlusOutlined />
      <div class="upload-text">Upload</div>
    </div>
  </a-upload>
</template>

<script setup>
import { ref, watch } from 'vue'
import { PlusOutlined } from '@ant-design/icons-vue'
import { MAX_IMAGE_SIZE } from '@/utils'
import { message } from '@/utils/feedback'
import { translate as t } from '@/i18n'

const props = defineProps({
  // 已上传成功的图片地址
  url: { type: String, default: '' },
  // 上传方法，接收 FormData，返回 { data: 图片地址 }
  uploader: { type: Function, required: true }
})
const emit = defineEmits(['update:url'])

const fileList = ref([])

watch(
  () => props.url,
  (value) => {
    if (value) {
      fileList.value = [{ uid: '-1', name: 'logo', status: 'done', url: value }]
    } else if (fileList.value.length && fileList.value[0].status === 'done') {
      fileList.value = []
    }
  },
  { immediate: true }
)

function onChange({ fileList: list }) {
  fileList.value = list
}

async function customRequest({ file, onSuccess, onError }) {
  if (file.size > MAX_IMAGE_SIZE) {
    message.warning(t('common.avatarSizeTip'))
    fileList.value = []
    onError?.(new Error('size'))
    return
  }
  const data = new FormData()
  data.append('logo', file)
  try {
    const res = await props.uploader(data)
    fileList.value = [{ uid: file.uid, name: file.name, status: 'done', url: res.data }]
    emit('update:url', res.data)
    onSuccess?.(res)
  } catch (error) {
    fileList.value = []
    message.error(error.desc || '上传失败')
    onError?.(error)
  }
}

function onRemove() {
  fileList.value = []
  emit('update:url', '')
}
</script>

<!-- <style> omitted for graph clarity -->
```

# 分组：`src/components/concern/`

## CarouselBanner.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/concern/CarouselBanner.vue`
- **引用 API 模块**: `@/api/carousel`

```vue
<template>
  <a-carousel v-if="list.length" class="carousel-banner" arrows draggable>
    <div v-for="item in list" :key="item.id" class="carousel-item">
      <img :src="item.image" :alt="item.title || '轮播图'" />
    </div>
  </a-carousel>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import carouselApi from '@/api/carousel'
import { toastError } from '@/utils/feedback'

const list = ref([])

onMounted(async () => {
  try {
    const res = await carouselApi.getCarouselList()
    list.value = res.data || []
  } catch (error) {
    toastError(error, '轮播图加载失败')
  }
})
</script>

<!-- <style> omitted for graph clarity -->
```

# 分组：`src/components/books/`

## NanShengValue.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/books/NanShengValue.vue`
- **引用 Store**: `@/stores/app`

```vue
<template>
  <div id="nan-sheng-value" :style="app.collapsed ? 'padding: 10px 10px 0 10px;' : 'padding: 50px 50px 20px 50px;'">
    <div class="markdown-body">
      <h1>南生值、等级与权限说明</h1>
      <br />
      <h2>南生值</h2>
      <p>在南生论坛里我们会使用 <strong>南生值</strong> 来计算一个南友的累计贡献值，累计贡献值的目的是为了更好地回馈优质的用户，同时也借由他们生产的优质内容帮助到更多的南友们。您可以在您的个人主页上看到自己的南生值。</p>
      <h3>南生值的价值</h3>
      <ol>
        <li>南生值会影响到你发的文章的排序，南生值高且活跃的用户所生产的内容会被推荐给更多的用户</li>
        <li>南生值会影响你是否被推荐，越来越多的南友通过关注来消费内容，因而被推荐并获得关注可以有效地提高你的影响力</li>
        <li>南生值会有不同的权限，随着南生值的不断提高，越来越多的功能和权限会解锁，让你在南生论坛里畅行无阻</li>
      </ol>
      <h3>南生值如何计算</h3>
      <p>南生值的目的就是为了计算一名南友的累计贡献，而南生论坛的核心目的是去分享和学习有价值的内容，因而他与您分享的内容本身的价值直接相关：</p>
      <p style="color: red;">南生值 = 文章的阅读数 / 10 + 获得的点赞数</p>
      <code class="hljs language-!" lang="!">
        1、南生值只计算用户在南生论坛内的文章
        <br />
        2、南生值每天凌晨<span style="color: red;">1点</span>更新计算一次
        <br />
        3、如果作者删除了自己的文章，相应的南生值会被扣除，已经获得的权限也将被撤销
      </code>
      <br />
      <h2>等级与权限</h2>
      <table>
        <thead>
        <tr>
          <th>等级</th>
          <th>南生值下限</th>
          <th>南生值上限</th>
          <th>身份</th>
          <th>权限（继承）</th>
        </tr>
        </thead>
        <tbody>
        <tr>
          <td>
            <img style="width: 30px;" src="@/assets/img/level/Lv1.svg" alt="" />
          </td>
          <td>0</td>
          <td>99</td>
          <td>
            <img src="@/assets/img/level/badge-Lv1.svg" alt="" /> 新手
          </td>
          <td>基础功能</td>
        </tr>
        <tr>
          <td>
            <img style="width: 30px;" src="@/assets/img/level/Lv2.svg" alt="" />
          </td>
          <td>100</td>
          <td>299</td>
          <td>
            <img src="@/assets/img/level/badge-Lv2.svg" alt="" /> 麒麟儿
          </td>
          <td>今年必<span style="color: red;">脱单</span></td>
        </tr>
        <tr>
          <td>
            <img style="width: 30px;" src="@/assets/img/level/Lv3.svg" alt="" />
          </td>
          <td>300</td>
          <td>599</td>
          <td>
            <img src="@/assets/img/level/badge-Lv3.svg" alt="" /> 三好学生
          </td>
          <td>年入<span style="color: red;">百万</span></td>
        </tr>
        <tr>
          <td>
            <img style="width: 30px;" src="@/assets/img/level/Lv4.svg" alt="" />
          </td>
          <td>600</td>
          <td>999</td>
          <td>
            <img src="@/assets/img/level/badge-Lv4.svg" alt="" /> 技术贡献者
          </td>
          <td>可<span style="color: red;">置顶自己的文章</span>（首页置顶展示）</td>
        </tr>
        <tr>
          <td>
            <img style="width: 30px;" src="@/assets/img/level/Lv5.svg" alt="" />
          </td>
          <td>1000</td>
          <td>1499</td>
          <td>
            <img src="@/assets/img/level/badge-Lv5.svg" alt="" /> 优秀作者
          </td>
          <td>拥有<span style="color: red;">维护标签，维护资源导航</span>的权限</td>
        </tr>
        <tr>
          <td>
            <img style="width: 30px;" src="@/assets/img/level/Lv6.svg" alt="" />
          </td>
          <td>1500</td>
          <td>2099</td>
          <td>
            <img src="@/assets/img/level/badge-Lv6.svg" alt="" /> 共建者
          </td>
          <td>成为南生论坛共建者<span style="color: red;">(这就是你的项目)</span></td>
        </tr>
        </tbody>
      </table>
      <h3>刷南生值的惩罚</h3>
      <p>一经发现某一用户通过机器等手段刷点赞、阅读等数据，恶意提高自己的南生值，南生论坛作者在核实后会给予惩罚，<span style="color: red;">南生值归 0，撤销所有权限及身份。</span></p>
    </div>
  </div>
</template>

<script setup>
import { useAppStore } from '@/stores/app'

const app = useAppStore()
</script>

<!-- <style> omitted for graph clarity -->
```

