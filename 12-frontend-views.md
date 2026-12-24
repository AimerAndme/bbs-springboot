# bbs-vue3-ui 页面视图（`src/views/`）

> 注：为提升语义图谱抽取密度，`<style>` 样式块已省略，保留完整 `<script>` 逻辑、`<template>` 交互结构、组件引用与 API 调用。

## AboutView.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/views/AboutView.vue`
- **引用子组件**: `@/components/layout/AppLayout.vue`

```vue
<template>
  <AppLayout :max-width="800">
    <div class="about-view">
      <section class="about-section">
        <div class="about-block">
          <div class="about-title">我们的使命</div>
          <div class="about-sub">南生论坛，个人程序人生的点滴记录和时光储备。淡泊明志，宁静致远。珍惜原创，矢志不渝。</div>
        </div>

        <div class="about-block">
          <div class="about-title">我们的愿景</div>
          <div class="about-sub">
            让所有迷失方向的同学找到前进的小路<br />
            让需要提升技术的同学能有所收获<br />
            让同学们有一个学习知识、分享技术的地方
          </div>
        </div>

        <div class="about-block">
          <div class="about-title">作者</div>
          <div class="about-sub">马亮南生（maliangnansheng）</div>
          <img title="微信" src="https://aid.nansin.top/default/wx-mlns.png" width="50%" alt="微信" />
          <img title="QQ" src="https://aid.nansin.top/default/qq-mlns.jpg" width="50%" alt="QQ" />
        </div>

        <div class="about-block">
          <div class="about-title">源码地址</div>
          <div class="about-sub">
            后端源码(GitHub)：
            <a target="_blank" rel="noopener" href="https://github.com/maliangnansheng/bbs-springboot">bbs-springboot</a>
          </div>
          <div class="about-sub">
            前端源码(GitHub)：
            <a target="_blank" rel="noopener" href="https://github.com/maliangnansheng/bbs-vue-ui">bbs-vue-ui</a>
          </div>
          <div class="about-sub">
            后端源码(Gitee)：
            <a target="_blank" rel="noopener" href="https://gitee.com/maliangnansheng/bbs-springboot">bbs-springboot</a>
          </div>
          <div class="about-sub">
            前端源码(Gitee)：
            <a target="_blank" rel="noopener" href="https://gitee.com/maliangnansheng/bbs-vue-ui">bbs-vue-ui</a>
          </div>
        </div>

        <div class="about-block">
          <div class="about-title">学习路线</div>
          <div class="about-sub">
            <a target="_blank" rel="noopener" href="https://bbs.nansin.top/detail/158">Java学习路线</a>
            <br />
            <a target="_blank" rel="noopener" href="https://bbs.nansin.top/detail/159">前端学习路线</a>
          </div>
        </div>

        <div class="about-block">
          <div class="about-title">信息统一整理</div>
          <div class="about-sub">
            设计文档(论文)：
            <a
              target="_blank"
              rel="noopener"
              href="https://76.nansin.top/doc/%E5%8D%97%E7%94%9F%E8%AE%BA%E5%9D%9B%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0.doc"
            >
              南生论坛设计文档
            </a>
          </div>
          <div class="about-sub">
            日常迭代：
            <a target="_blank" rel="noopener" href="https://bbs.nansin.top/detail/122">南生论坛日常迭代</a>
          </div>
          <div class="about-sub about-warning">
            【商用】需看：
            <a target="_blank" rel="noopener" href="https://bbs.nansin.top/detail/171">南生运营的理念</a>
          </div>
          <div class="about-sub">
            安装部署教程：
            <br />
            <a target="_blank" rel="noopener" href="https://bbs.nansin.top/detail/44">【后端】安装部署教程</a>
            <br />
            <a target="_blank" rel="noopener" href="https://bbs.nansin.top/detail/45">【前端】安装部署教程</a>
          </div>
          <div class="about-sub">
            视频教程：
            <br />
            <a target="_blank" rel="noopener" href="https://www.bilibili.com/video/BV1pK411C7T4">南生论坛代码讲解视频</a>
            <br />
            <a target="_blank" rel="noopener" href="https://www.bilibili.com/video/BV1he4y1C7rk">南生论坛使用指南视频</a>
          </div>
        </div>
      </section>
    </div>
  </AppLayout>
</template>

<script setup>
import AppLayout from '@/components/layout/AppLayout.vue'
</script>

<!-- <style> omitted for graph clarity -->
```

## ArticleDetailView.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/views/ArticleDetailView.vue`
- **引用 API 模块**: `@/api/article`
- **引用子组件**: `@/components/article/ArticleBody.vue`, `@/components/article/ArticleSideActions.vue`, `@/components/aside/AuthorCard.vue`, `@/components/aside/HotAuthors.vue`, `@/components/aside/RelatedArticles.vue`, `@/components/aside/SiteFooterInfo.vue`, `@/components/comment/CommentSection.vue`, `@/components/common/CustomEmpty.vue`, `@/components/layout/AppLayout.vue`, `@/components/markdown/TableOfContents.vue`
- **引用 Store**: `@/stores/app`

```vue
<template>
  <AppLayout :max-width="1100">
    <div class="article-layout">
      <div v-if="!app.collapsed" class="side-actions-wrap">
        <ArticleSideActions ref="actionsRef" :article-id="articleId" @count="onCount" />
      </div>

      <a-row class="article-row">
        <a-col :span="app.collapsed ? 24 : 18" :class="{ 'main-column': !app.collapsed }">
          <CustomEmpty v-if="loading" />
          <template v-else>
            <ArticleBody :article="article" :preview-id="previewId" @refresh="load" />
            <div class="block-gap"></div>
            <CommentSection
              :article-id="articleId"
              :article-user-id="article ? article.createUser : 0"
              :comment-count="commentCount"
              @refresh-count="refreshCount"
            />
          </template>
        </a-col>

        <a-col v-if="!app.collapsed && article" :span="6">
          <AuthorCard :user-id="article ? article.createUser : 0" />
          <div class="block-gap"></div>
          <RelatedArticles :label-ids="labelIds" />
          <div class="block-gap"></div>
          <HotAuthors />
          <div class="block-gap"></div>
          <TableOfContents :editor-id="previewId" />
          <div class="block-gap"></div>
          <SiteFooterInfo />
        </a-col>
      </a-row>
    </div>
  </AppLayout>
</template>

<script setup>
import { computed, nextTick, onMounted, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import AppLayout from '@/components/layout/AppLayout.vue'
import ArticleBody from '@/components/article/ArticleBody.vue'
import ArticleSideActions from '@/components/article/ArticleSideActions.vue'
import CommentSection from '@/components/comment/CommentSection.vue'
import AuthorCard from '@/components/aside/AuthorCard.vue'
import RelatedArticles from '@/components/aside/RelatedArticles.vue'
import HotAuthors from '@/components/aside/HotAuthors.vue'
import TableOfContents from '@/components/markdown/TableOfContents.vue'
import SiteFooterInfo from '@/components/aside/SiteFooterInfo.vue'
import CustomEmpty from '@/components/common/CustomEmpty.vue'
import articleApi from '@/api/article'
import { toastError } from '@/utils/feedback'
import { useAppStore } from '@/stores/app'

const app = useAppStore()
const route = useRoute()
const router = useRouter()

const previewId = 'article-preview'
const articleId = computed(() => route.params.id)
const article = ref(null)
const loading = ref(true)
const commentCount = ref(0)
const actionsRef = ref(null)

const labelIds = computed(() => (article.value?.labelDTOS || []).map((item) => item.id))

async function load() {
  loading.value = true
  try {
    const res = await articleApi.getById({ id: articleId.value, isPv: true })
    article.value = res.data
    await nextTick()
    handleHash()
  } catch (error) {
    if (error.code === 4) {
      router.replace({
        name: 'notFound',
        params: { pathMatch: route.path.substring(1).split('/') }
      })
      return
    }
    toastError(error, '文章加载失败')
  } finally {
    loading.value = false
  }
}

function onCount(counts) {
  commentCount.value = Number(counts.commentCount || 0)
}

function refreshCount() {
  actionsRef.value?.load()
}

/** 处理地址栏锚点：评论定位、目录标题定位 */
function handleHash() {
  const hash = window.location.hash.replace('#', '')
  if (!hash) return
  // 评论区、正文均为异步渲染，最多重试 5 次（每次 400ms）
  let tries = 0
  const locate = () => {
    const target = document.getElementById(hash)
    if (!target) {
      tries += 1
      if (tries < 5) setTimeout(locate, 400)
      return
    }
    if (hash.startsWith('reply-')) {
      target.scrollIntoView({ behavior: 'smooth', block: 'center' })
      target.classList.add('selected-comment')
      setTimeout(() => target.classList.remove('selected-comment'), 8000)
    } else {
      target.scrollIntoView({ behavior: 'smooth' })
    }
  }
  setTimeout(locate, 400)
}

watch(
  () => route.params.id,
  () => {
    if (route.name === 'detail') load()
  }
)

onMounted(load)
</script>

<!-- <style> omitted for graph clarity -->
```

## ArticleEditorView.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/views/ArticleEditorView.vue`
- **引用 API 模块**: `@/api/article`
- **引用子组件**: `@/components/article/ArticlePublishPopover.vue`
- **引用 Store**: `@/stores/app`, `@/stores/user`

```vue
<template>
  <div id="write-article">
    <div class="write-toolbar">
      <a-input
        v-model:value="title"
        class="write-title"
        size="large"
        :maxlength="100"
        :placeholder="$t('common.enterArticleTitle')"
      />

      <ArticlePublishPopover
        v-if="ready"
        class="write-publish"
        :title="title"
        :markdown="markdown"
        :html="html"
        :default-label-ids="labelIds"
        :default-cover="coverUrl"
      />

      <SwapOutlined class="write-icon" :style="{ color: app.themeColor }" />

      <a-tooltip placement="bottom" :title="$t('common.homePage')">
        <a-avatar :size="46" :src="user.picture || defaultAvatar" class="write-avatar" @click="openHome" />
      </a-tooltip>
    </div>

    <div class="write-editor">
      <MdEditor
        v-if="ready"
        v-model="markdown"
        :toolbars="toolbars"
        :placeholder="$t('common.startEditing')"
        preview-theme="github"
        code-theme="github"
        :footers="['markdownTotal', '=', 'scrollSwitch']"
        :no-mermaid="true"
        :no-echarts="true"
        @on-upload-img="onUploadImg"
        @on-html-changed="onHtmlChanged"
      />
    </div>
  </div>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { MdEditor, allToolbar } from 'md-editor-v3'
import 'md-editor-v3/lib/style.css'
import { SwapOutlined } from '@ant-design/icons-vue'
import ArticlePublishPopover from '@/components/article/ArticlePublishPopover.vue'
import articleApi from '@/api/article'
import { MAX_IMAGE_SIZE } from '@/utils'
import { message, toastError } from '@/utils/feedback'
import { useAppStore } from '@/stores/app'
import { useUserStore } from '@/stores/user'
import { translate as t } from '@/i18n'
import defaultAvatar from '@/assets/img/default_avatar.png'

const app = useAppStore()
const user = useUserStore()
const route = useRoute()
const router = useRouter()

const title = ref('')
const markdown = ref('')
const html = ref('')
const labelIds = ref([])
const coverUrl = ref('')
const ready = ref(false)

const isEdit = computed(() => Boolean(route.params.id))

// 精简工具栏：去掉需要 CDN 的 mermaid / katex 以及保存、GitHub 相关按钮
const excludedToolbars = ['mermaid', 'katex', 'save', 'github', 'prettier', 'htmlPreview']
const toolbars = allToolbar.filter((name) => !excludedToolbars.includes(name))

function openHome() {
  if (!user.isLogin) {
    user.openLogin()
    return
  }
  window.open(router.resolve(`/user/${user.userId}`).href, '_blank')
}

/** 编辑器内上传图片 */
async function onUploadImg(files, callback) {
  const urls = []
  for (const file of files) {
    if (file.size > MAX_IMAGE_SIZE) {
      message.warning(t('common.avatarSizeTip'))
      continue
    }
    const data = new FormData()
    data.append('picture', file)
    try {
      const res = await articleApi.uploadPicture(data)
      urls.push(res.data)
    } catch (error) {
      toastError(error, '图片上传失败')
    }
  }
  callback(urls)
}

function onHtmlChanged(value) {
  html.value = value
}

async function bootstrap() {
  // 未登录不允许进入编辑器
  await user.ensureUser()
  if (!user.isLogin) {
    user.openLogin()
    router.replace('/')
    return
  }

  if (!isEdit.value) {
    ready.value = true
    return
  }

  try {
    const res = await articleApi.getById({ id: route.params.id })
    const article = res.data || {}
    if (article.createUser !== user.userId) {
      message.warning('你无权编辑他人撰写的文章')
      router.replace('/')
      return
    }
    title.value = article.title || ''
    markdown.value = article.markdown || ''
    html.value = article.html || ''
    coverUrl.value = article.titleMap || ''
    labelIds.value = (article.labelDTOS || []).map((item) => item.id)
    ready.value = true
  } catch (error) {
    if (error.code === 4) {
      router.replace({
        name: 'notFound',
        params: { pathMatch: route.path.substring(1).split('/') }
      })
      return
    }
    toastError(error, '文章加载失败')
  }
}

onMounted(bootstrap)
</script>

<!-- <style> omitted for graph clarity -->
```

## AuthorsView.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/views/AuthorsView.vue`
- **引用 API 模块**: `@/api/user`
- **引用子组件**: `@/components/common/CustomEmpty.vue`, `@/components/layout/AppLayout.vue`, `@/components/user/AuthorListCard.vue`
- **引用 Store**: `@/stores/app`

```vue
<template>
  <AppLayout :max-width="1100">
    <a-col :span="app.collapsed ? 24 : 16" :offset="app.collapsed ? 0 : 4">
      <CustomEmpty v-if="spinning" />
      <AuthorListCard v-else :data="list" :finish="!loading" :has-next="hasNext" @followed="onFollowed" />
    </a-col>
  </AppLayout>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import AppLayout from '@/components/layout/AppLayout.vue'
import AuthorListCard from '@/components/user/AuthorListCard.vue'
import CustomEmpty from '@/components/common/CustomEmpty.vue'
import userApi from '@/api/user'
import { toastError } from '@/utils/feedback'
import { useInfiniteScroll } from '@/composables/useInfiniteScroll'
import { useAppStore } from '@/stores/app'

const app = useAppStore()
const spinning = ref(true)
const loading = ref(false)
const list = ref([])
const hasNext = ref(true)
const page = ref(1)

async function fetchList(reset = true) {
  if (!reset && (loading.value || !hasNext.value)) return
  loading.value = true
  if (reset) {
    page.value = 1
    spinning.value = true
  }
  try {
    const res = await userApi.getHotAuthorsList({ currentPage: page.value, pageSize: 10 })
    const rows = res.data.list || []
    list.value = reset ? rows : list.value.concat(rows)
    hasNext.value = rows.length > 0
  } catch (error) {
    hasNext.value = false
    toastError(error, '作者榜加载失败')
  } finally {
    loading.value = false
    spinning.value = false
  }
}

function onFollowed(index) {
  const item = list.value[index]
  if (item) item.isFollow = !item.isFollow
}

function loadMore() {
  page.value += 1
  fetchList(false)
}

useInfiniteScroll({ hasNext, loading, onLoadMore: loadMore })

onMounted(() => fetchList(true))
</script>
```

## BookView.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/views/BookView.vue`
- **引用子组件**: `@/components/books/NanShengValue.vue`, `@/components/layout/AppLayout.vue`

```vue
<template>
  <AppLayout :max-width="800">
    <div class="book-view">
      <NanShengValue />
      <div class="block-gap"></div>
    </div>
  </AppLayout>
</template>

<script setup>
import AppLayout from '@/components/layout/AppLayout.vue'
import NanShengValue from '@/components/books/NanShengValue.vue'
</script>

<!-- <style> omitted for graph clarity -->
```

## CommentDonateView.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/views/CommentDonateView.vue`
- **引用子组件**: `@/components/aside/DonateCard.vue`, `@/components/aside/LatestComments.vue`, `@/components/layout/AppLayout.vue`

```vue
<template>
  <AppLayout :max-width="420">
    <div class="comment-donate-view">
      <LatestComments />
      <div class="block-gap"></div>
      <DonateCard />
    </div>
  </AppLayout>
</template>

<script setup>
import AppLayout from '@/components/layout/AppLayout.vue'
import LatestComments from '@/components/aside/LatestComments.vue'
import DonateCard from '@/components/aside/DonateCard.vue'
</script>

<!-- <style> omitted for graph clarity -->
```

## HomeView.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/views/HomeView.vue`
- **引用 API 模块**: `@/api/article`
- **引用子组件**: `@/components/article/ArticleList.vue`, `@/components/article/AuditSwitcher.vue`, `@/components/aside/DonateCard.vue`, `@/components/aside/HotAuthors.vue`, `@/components/aside/LatestComments.vue`, `@/components/aside/ProjectIntro.vue`, `@/components/aside/SiteFooterInfo.vue`, `@/components/common/CustomEmpty.vue`, `@/components/concern/CarouselBanner.vue`, `@/components/layout/AppLayout.vue`
- **引用 Store**: `@/stores/app`, `@/stores/user`

```vue
<template>
  <AppLayout :search-content="searchText" @search="onSearch">
    <a-col :span="app.collapsed ? 24 : 18" :class="{ 'main-column': !app.collapsed }">
      <AuditSwitcher v-if="user.isManage" ref="auditRef" @change="reload" />

      <CustomEmpty v-if="spinning" />
      <template v-else>
        <CarouselBanner v-if="!app.collapsed && app.isCarousel === 1" />
        <div v-if="!app.collapsed && app.isCarousel === 1" class="block-gap"></div>

        <ArticleList
          :data="listData"
          :finish="!loading"
          :has-next="hasNext"
          :is-admin-audit="user.isManage"
          @update-data="onDataUpdate"
          @article-top="reload"
          @refresh="reload"
        />
      </template>
    </a-col>

    <a-col v-if="!app.collapsed" :span="6">
      <ProjectIntro />
      <div class="block-gap"></div>
      <HotAuthors />
      <div class="block-gap"></div>
      <LatestComments />
      <div class="block-gap"></div>
      <DonateCard />
      <div class="block-gap"></div>
      <SiteFooterInfo />
    </a-col>
  </AppLayout>
</template>

<script setup>
import { onMounted, reactive, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import AppLayout from '@/components/layout/AppLayout.vue'
import ArticleList from '@/components/article/ArticleList.vue'
import AuditSwitcher from '@/components/article/AuditSwitcher.vue'
import CarouselBanner from '@/components/concern/CarouselBanner.vue'
import CustomEmpty from '@/components/common/CustomEmpty.vue'
import ProjectIntro from '@/components/aside/ProjectIntro.vue'
import HotAuthors from '@/components/aside/HotAuthors.vue'
import LatestComments from '@/components/aside/LatestComments.vue'
import DonateCard from '@/components/aside/DonateCard.vue'
import SiteFooterInfo from '@/components/aside/SiteFooterInfo.vue'
import articleApi from '@/api/article'
import { toastError } from '@/utils/feedback'
import { useInfiniteScroll } from '@/composables/useInfiniteScroll'
import { useAppStore } from '@/stores/app'
import { useUserStore } from '@/stores/user'

const app = useAppStore()
const user = useUserStore()
const route = useRoute()
const router = useRouter()

const spinning = ref(true)
const loading = ref(false)
const listData = ref([])
const hasNext = ref(true)
const searchText = ref(String(route.query.query || ''))
const auditRef = ref(null)
const params = reactive({ currentPage: 1, pageSize: 12 })

const auditApis = {
  enable: articleApi.getArticleList,
  pendingReview: articleApi.getPendingReviewArticles,
  disabled: articleApi.getDisabledArticles
}

async function fetchList(reset = true) {
  if (!reset && (loading.value || !hasNext.value)) return
  loading.value = true
  if (reset) {
    params.currentPage = 1
    spinning.value = true
  }
  const request = auditApis[user.isManage ? user.articleCheck : 'enable']
  try {
    const res = await request({ ...params, title: searchText.value || undefined })
    const list = res.data.list || []
    listData.value = reset ? list : listData.value.concat(list)
    hasNext.value = list.length > 0
  } catch (error) {
    hasNext.value = false
    toastError(error, '文章列表加载失败')
  } finally {
    loading.value = false
    spinning.value = false
  }
}

function reload() {
  fetchList(true)
  auditRef.value?.refresh(searchText.value || undefined)
}

function loadMore() {
  params.currentPage += 1
  fetchList(false)
}

function onDataUpdate(next) {
  listData.value = next
  auditRef.value?.refresh(searchText.value || undefined)
}

function onSearch(value) {
  searchText.value = value
}

watch(
  () => route.query.query,
  (value) => {
    searchText.value = String(value || '')
    reload()
  }
)

useInfiniteScroll({ hasNext, loading, onLoadMore: loadMore })

onMounted(() => {
  // 从详情页返回时恢复搜索词
  if (route.name === 'search' && !searchText.value) {
    router.replace('/')
    return
  }
  reload()
})
</script>
```

## LabelArticleView.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/views/LabelArticleView.vue`
- **引用 API 模块**: `@/api/article`, `@/api/label`
- **引用子组件**: `@/components/article/ArticleList.vue`, `@/components/common/CustomEmpty.vue`, `@/components/layout/AppLayout.vue`

```vue
<template>
  <AppLayout :max-width="900">
    <div class="label-article-view">
      <CustomEmpty v-if="spinning" />
      <template v-else>
        <div class="label-header">
          <a-avatar :size="100" shape="square" :src="labelInfo.logo" />
          <div class="label-title">{{ labelInfo.labelName }}</div>
          <div class="label-sub">{{ labelInfo.articleUseCount }} {{ $t('common.article') }}</div>
        </div>

        <ArticleList :data="list" :finish="!loading" :has-next="hasNext" />
      </template>
    </div>
  </AppLayout>
</template>

<script setup>
import { computed, onMounted, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import AppLayout from '@/components/layout/AppLayout.vue'
import ArticleList from '@/components/article/ArticleList.vue'
import CustomEmpty from '@/components/common/CustomEmpty.vue'
import articleApi from '@/api/article'
import labelApi from '@/api/label'
import { toastError } from '@/utils/feedback'
import { useInfiniteScroll } from '@/composables/useInfiniteScroll'

const route = useRoute()
const router = useRouter()

const labelId = computed(() => route.params.id)
const labelInfo = ref({})
const list = ref([])
const spinning = ref(true)
const loading = ref(false)
const hasNext = ref(true)
const page = ref(1)

async function fetchLabel() {
  try {
    const res = await labelApi.getLabelList({ id: labelId.value, currentPage: 1, pageSize: 10 })
    const item = (res.data.list || [])[0]
    if (!item) {
      router.replace({ name: 'notFound', params: { pathMatch: route.path.substring(1).split('/') } })
      return
    }
    labelInfo.value = item
  } catch (error) {
    toastError(error, '标签信息加载失败')
  }
}

async function fetchArticles(reset = true) {
  if (!reset && (loading.value || !hasNext.value)) return
  loading.value = true
  if (reset) {
    page.value = 1
    spinning.value = true
  }
  try {
    const res = await articleApi.getArticleList({
      currentPage: page.value,
      pageSize: 10,
      labelIds: labelId.value
    })
    const rows = res.data.list || []
    list.value = reset ? rows : list.value.concat(rows)
    hasNext.value = rows.length > 0
  } catch (error) {
    hasNext.value = false
    toastError(error, '文章加载失败')
  } finally {
    loading.value = false
    spinning.value = false
  }
}

function loadMore() {
  page.value += 1
  fetchArticles(false)
}

useInfiniteScroll({ hasNext, loading, onLoadMore: loadMore })

watch(
  () => route.params.id,
  () => {
    fetchLabel()
    fetchArticles(true)
  }
)

onMounted(() => {
  fetchLabel()
  fetchArticles(true)
})
</script>

<!-- <style> omitted for graph clarity -->
```

## LabelView.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/views/LabelView.vue`
- **引用 API 模块**: `@/api/label`
- **引用子组件**: `@/components/common/CustomEmpty.vue`, `@/components/label/LabelFormModal.vue`, `@/components/label/LabelGrid.vue`, `@/components/layout/AppLayout.vue`
- **引用 Store**: `@/stores/user`

```vue
<template>
  <AppLayout :max-width="900">
    <div class="label-view">
      <div class="label-toolbar">
        <a-input-search v-model:value="keyword" :placeholder="$t('common.searchLabel')" allow-clear @search="onSearch" />
        <a-button v-if="user.isManage" type="primary" @click="openCreate">{{ $t('common.add') }}</a-button>
      </div>

      <CustomEmpty v-if="spinning" />
      <LabelGrid v-else :data="list" @edit="openEdit" @delete="removeLabel" />

      <div v-if="!hasNext && list.length" class="label-end">{{ $t('common.noAgain') }}</div>
    </div>

    <LabelFormModal v-model:open="formOpen" :label="editing" @saved="reload" />
  </AppLayout>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import AppLayout from '@/components/layout/AppLayout.vue'
import LabelGrid from '@/components/label/LabelGrid.vue'
import LabelFormModal from '@/components/label/LabelFormModal.vue'
import CustomEmpty from '@/components/common/CustomEmpty.vue'
import labelApi from '@/api/label'
import { confirmAction, message, toastError } from '@/utils/feedback'
import { useInfiniteScroll } from '@/composables/useInfiniteScroll'
import { useUserStore } from '@/stores/user'
import { translate as t } from '@/i18n'

const user = useUserStore()
const list = ref([])
const spinning = ref(true)
const loading = ref(false)
const hasNext = ref(true)
const page = ref(1)
const keyword = ref('')
const formOpen = ref(false)
const editing = ref(null)

async function fetchList(reset = true) {
  if (!reset && (loading.value || !hasNext.value)) return
  loading.value = true
  if (reset) {
    page.value = 1
    spinning.value = true
  }
  try {
    const res = await labelApi.getLabelList({
      currentPage: page.value,
      pageSize: 25,
      labelName: keyword.value || undefined
    })
    const rows = res.data.list || []
    list.value = reset ? rows : list.value.concat(rows)
    hasNext.value = rows.length > 0
  } catch (error) {
    hasNext.value = false
    toastError(error, '标签加载失败')
  } finally {
    loading.value = false
    spinning.value = false
  }
}

function loadMore() {
  page.value += 1
  fetchList(false)
}

function onSearch(value) {
  keyword.value = (value || '').trim()
  fetchList(true)
}

function reload() {
  fetchList(true)
}

function openCreate() {
  editing.value = null
  formOpen.value = true
}

function openEdit(item) {
  editing.value = item
  formOpen.value = true
}

function removeLabel(item) {
  confirmAction({
    title: t('common.deleteLabelTitle'),
    content: t('common.deletePrompt'),
    onOk: async () => {
      try {
        await labelApi.remove(item.id)
        message.success('删除成功')
        reload()
      } catch (error) {
        toastError(error)
      }
    }
  })
}

useInfiniteScroll({ hasNext, loading, onLoadMore: loadMore })

onMounted(() => fetchList(true))
</script>

<!-- <style> omitted for graph clarity -->
```

## ResourceView.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/views/ResourceView.vue`
- **引用 API 模块**: `@/api/resource`
- **引用子组件**: `@/components/common/CustomEmpty.vue`, `@/components/layout/AppLayout.vue`, `@/components/resource/ResourceFormModal.vue`, `@/components/resource/ResourceGrid.vue`
- **引用 Store**: `@/stores/user`

```vue
<template>
  <AppLayout :max-width="1100">
    <div class="resource-view">
      <div class="resource-toolbar">
        <a-radio-group v-model:value="category" button-style="solid" @change="onCategoryChange">
          <a-radio-button value="">全部资源</a-radio-button>
          <a-radio-button v-for="item in categories" :key="item" :value="item">{{ item }}</a-radio-button>
        </a-radio-group>
        <a-button v-if="user.isManage" type="primary" @click="openCreate">{{ $t('common.add') }}</a-button>
      </div>

      <CustomEmpty v-if="spinning" />
      <ResourceGrid v-else :data="list" @edit="openEdit" @delete="removeResource" />

      <div v-if="!hasNext && list.length" class="resource-end">{{ $t('common.noAgain') }}</div>
    </div>

    <ResourceFormModal v-model:open="formOpen" :resource="editing" @saved="reload" />
  </AppLayout>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import AppLayout from '@/components/layout/AppLayout.vue'
import ResourceGrid from '@/components/resource/ResourceGrid.vue'
import ResourceFormModal from '@/components/resource/ResourceFormModal.vue'
import CustomEmpty from '@/components/common/CustomEmpty.vue'
import resourceApi from '@/api/resource'
import { confirmAction, message, toastError } from '@/utils/feedback'
import { useInfiniteScroll } from '@/composables/useInfiniteScroll'
import { useUserStore } from '@/stores/user'
import { translate as t } from '@/i18n'

const user = useUserStore()
const list = ref([])
const categories = ref([])
const category = ref('')
const spinning = ref(true)
const loading = ref(false)
const hasNext = ref(true)
const page = ref(1)
const formOpen = ref(false)
const editing = ref(null)

async function fetchCategories() {
  try {
    const res = await resourceApi.getCategorys()
    categories.value = (res.data || []).filter((item) => item !== 'all')
  } catch (error) {
    toastError(error, '分类加载失败')
  }
}

async function fetchList(reset = true) {
  if (!reset && (loading.value || !hasNext.value)) return
  loading.value = true
  if (reset) {
    page.value = 1
    spinning.value = true
  }
  try {
    const res = await resourceApi.getResourceList({
      currentPage: page.value,
      pageSize: 32,
      category: category.value || undefined
    })
    const rows = res.data.list || []
    list.value = reset ? rows : list.value.concat(rows)
    hasNext.value = rows.length > 0
  } catch (error) {
    hasNext.value = false
    toastError(error, '资源加载失败')
  } finally {
    loading.value = false
    spinning.value = false
  }
}

function loadMore() {
  page.value += 1
  fetchList(false)
}

function onCategoryChange() {
  fetchList(true)
}

function reload() {
  fetchCategories()
  fetchList(true)
}

function openCreate() {
  editing.value = null
  formOpen.value = true
}

function openEdit(item) {
  editing.value = item
  formOpen.value = true
}

function removeResource(item) {
  confirmAction({
    title: t('common.deleteResourceTitle'),
    content: t('common.deletePrompt'),
    onOk: async () => {
      try {
        await resourceApi.remove(item.id)
        message.success('删除成功')
        reload()
      } catch (error) {
        toastError(error)
      }
    }
  })
}

useInfiniteScroll({ hasNext, loading, onLoadMore: loadMore })

onMounted(() => {
  fetchCategories()
  fetchList(true)
})
</script>

<!-- <style> omitted for graph clarity -->
```

## SettingsView.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/views/SettingsView.vue`
- **引用子组件**: `@/components/layout/AppLayout.vue`, `@/components/user/SettingsMenu.vue`
- **引用 Store**: `@/stores/app`, `@/stores/user`

```vue
<template>
  <AppLayout :max-width="1100">
    <div class="settings-wrap">
      <div class="settings-back">
        <span @click="backToProfile">
          <LeftOutlined />
          返回个人主页
        </span>
      </div>

      <template v-if="app.collapsed">
        <SettingsMenu class="settings-menu" />
        <div class="settings-content">
          <router-view />
        </div>
      </template>

      <a-row v-else class="settings-row">
        <a-col :span="6" class="settings-menu">
          <SettingsMenu />
        </a-col>
        <a-col :span="18" class="settings-content">
          <router-view />
        </a-col>
      </a-row>
    </div>
  </AppLayout>
</template>

<script setup>
import { onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { LeftOutlined } from '@ant-design/icons-vue'
import AppLayout from '@/components/layout/AppLayout.vue'
import SettingsMenu from '@/components/user/SettingsMenu.vue'
import { useAppStore } from '@/stores/app'
import { useUserStore } from '@/stores/user'

const app = useAppStore()
const user = useUserStore()
const router = useRouter()

function backToProfile() {
  router.push(`/user/${user.userId}`)
}

onMounted(async () => {
  await user.ensureUser()
  if (!user.isLogin) {
    user.openLogin()
    router.replace('/')
  }
})
</script>

<!-- <style> omitted for graph clarity -->
```

## UserCenterView.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/views/UserCenterView.vue`
- **引用 API 模块**: `@/api/user`
- **引用子组件**: `@/components/aside/DonateCard.vue`, `@/components/aside/FollowStats.vue`, `@/components/aside/PersonalAchievement.vue`, `@/components/aside/SiteFooterInfo.vue`, `@/components/common/CustomEmpty.vue`, `@/components/layout/AppLayout.vue`, `@/components/user/PersonalInfoCard.vue`, `@/components/user/UserTabs.vue`
- **引用 Store**: `@/stores/app`

```vue
<template>
  <AppLayout :max-width="1100">
    <a-row>
      <a-col :span="app.collapsed ? 24 : 18" :class="{ 'main-column': !app.collapsed }">
        <CustomEmpty v-if="loading" />
        <template v-else>
          <PersonalInfoCard :data="userInfo" @refresh="load" />
          <div class="block-gap"></div>
          <UserTabs :user-id="userId" />
        </template>
      </a-col>

      <a-col v-if="!app.collapsed" :span="6">
        <PersonalAchievement :data="userInfo" />
        <div class="block-gap"></div>
        <FollowStats :user-id="userId" />
        <div class="block-gap"></div>
        <DonateCard />
        <div class="block-gap"></div>
        <SiteFooterInfo />
      </a-col>
    </a-row>
  </AppLayout>
</template>

<script setup>
import { computed, onMounted, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import AppLayout from '@/components/layout/AppLayout.vue'
import PersonalInfoCard from '@/components/user/PersonalInfoCard.vue'
import UserTabs from '@/components/user/UserTabs.vue'
import PersonalAchievement from '@/components/aside/PersonalAchievement.vue'
import FollowStats from '@/components/aside/FollowStats.vue'
import DonateCard from '@/components/aside/DonateCard.vue'
import SiteFooterInfo from '@/components/aside/SiteFooterInfo.vue'
import CustomEmpty from '@/components/common/CustomEmpty.vue'
import userApi from '@/api/user'
import { toastError } from '@/utils/feedback'
import { useAppStore } from '@/stores/app'

const app = useAppStore()
const route = useRoute()
const router = useRouter()

const userId = computed(() => Number(route.params.id))
const userInfo = ref({})
const loading = ref(true)

async function load() {
  loading.value = true
  try {
    const res = await userApi.getUserInfo({ userId: userId.value })
    userInfo.value = res.data || {}
  } catch (error) {
    if (error.code === 4) {
      router.replace({
        name: 'notFound',
        params: { pathMatch: route.path.substring(1).split('/') }
      })
      return
    }
    toastError(error, '用户信息加载失败')
  } finally {
    loading.value = false
  }
}

watch(userId, () => load())

onMounted(load)
</script>
```

## NotFoundView.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/views/error/NotFoundView.vue`
- **引用子组件**: `@/components/layout/AppLayout.vue`

```vue
<template>
  <AppLayout :max-width="1100">
    <div class="not-found">
      <img src="@/assets/img/404.svg" alt="404" />
      <a-button type="dashed" @click="router.push('/')">{{ $t('common.backHome') }}</a-button>
    </div>
  </AppLayout>
</template>

<script setup>
import { useRouter } from 'vue-router'
import AppLayout from '@/components/layout/AppLayout.vue'

const router = useRouter()
</script>

<!-- <style> omitted for graph clarity -->
```

## ServerErrorView.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/views/error/ServerErrorView.vue`
- **引用子组件**: `@/components/layout/AppLayout.vue`

```vue
<template>
  <AppLayout :max-width="1100">
    <a-result status="500" title="500" :sub-title="$t('common.serverError')">
      <template #extra>
        <a-button type="primary" @click="router.push('/')">{{ $t('common.backHome') }}</a-button>
      </template>
    </a-result>
  </AppLayout>
</template>

<script setup>
import { useRouter } from 'vue-router'
import AppLayout from '@/components/layout/AppLayout.vue'

const router = useRouter()
</script>
```

## AccountView.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/views/settings/AccountView.vue`
- **引用 API 模块**: `@/api/user`
- **引用子组件**: `@/components/user/BindEmailModal.vue`, `@/components/user/BindPhoneModal.vue`, `@/components/user/ChangePasswordModal.vue`
- **引用 Store**: `@/stores/user`

```vue
<template>
  <div class="account-view">
    <a-spin :spinning="loading">
      <p class="section-title">{{ $t('common.accountSettings') }}</p>
      <a-divider />

      <section class="account-section">
        <div class="section-label">{{ $t('common.phone') }}</div>
        <div class="section-value">{{ userInfo.phone || '未绑定' }}</div>
        <a-popconfirm
          v-if="userInfo.phone"
          :title="$t('common.unBindPhoneTitle')"
          :ok-text="$t('common.unBind')"
          :cancel-text="$t('common.cancel')"
          @confirm="unbindPhone"
        >
          <a-button danger size="small">{{ $t('common.unBind') }}</a-button>
        </a-popconfirm>
        <a v-else @click="bindPhoneOpen = true"><PlusOutlined /> {{ $t('common.bindPhone') }}</a>
      </section>

      <a-divider />

      <section class="account-section">
        <div class="section-label">{{ $t('common.email') }}</div>
        <div class="section-value">{{ userInfo.email || '未绑定' }}</div>
        <a-popconfirm
          v-if="userInfo.email"
          :title="$t('common.unBindEmailTitle')"
          :ok-text="$t('common.unBind')"
          :cancel-text="$t('common.cancel')"
          @confirm="unbindEmail"
        >
          <a-button danger size="small">{{ $t('common.unBind') }}</a-button>
        </a-popconfirm>
        <a v-else @click="bindEmailOpen = true"><PlusOutlined /> {{ $t('common.bindEmail') }}</a>
      </section>

      <a-divider />

      <section class="account-section">
        <div class="section-label">{{ $t('common.userPassword') }}</div>
        <div class="section-value">***************</div>
        <a-button type="primary" size="small" @click="passwordOpen = true">{{ $t('common.reset') }}</a-button>
      </section>

      <a-divider />
    </a-spin>

    <BindPhoneModal v-model:open="bindPhoneOpen" @refresh="load" />
    <BindEmailModal v-model:open="bindEmailOpen" @refresh="load" />
    <ChangePasswordModal v-model:open="passwordOpen" @refresh="load" />
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import { PlusOutlined } from '@ant-design/icons-vue'
import BindPhoneModal from '@/components/user/BindPhoneModal.vue'
import BindEmailModal from '@/components/user/BindEmailModal.vue'
import ChangePasswordModal from '@/components/user/ChangePasswordModal.vue'
import userApi from '@/api/user'
import { message, toastError } from '@/utils/feedback'
import { useUserStore } from '@/stores/user'
import { translate as t } from '@/i18n'

const user = useUserStore()
const loading = ref(true)
const userInfo = ref({})
const bindPhoneOpen = ref(false)
const bindEmailOpen = ref(false)
const passwordOpen = ref(false)

async function load() {
  await user.ensureUser()
  if (!user.userId) {
    loading.value = false
    return
  }
  loading.value = true
  try {
    const res = await userApi.getUserInfo({ userId: user.userId })
    userInfo.value = res.data || {}
  } catch (error) {
    toastError(error, '账号信息加载失败')
  } finally {
    loading.value = false
  }
}

async function unbindPhone() {
  try {
    await userApi.untiePhone()
    message.success(t('common.unBindPhoneSuccessed'))
    load()
  } catch (error) {
    toastError(error, '解绑失败')
  }
}

async function unbindEmail() {
  try {
    await userApi.untieEmail()
    message.success(t('common.unBindEmailSuccessed'))
    load()
  } catch (error) {
    toastError(error, '解绑失败')
  }
}

onMounted(load)
</script>

<!-- <style> omitted for graph clarity -->
```

## ProfileView.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/views/settings/ProfileView.vue`
- **引用 API 模块**: `@/api/user`
- **引用子组件**: `@/components/user/AvatarUploadModal.vue`
- **引用 Store**: `@/stores/app`, `@/stores/user`

```vue
<template>
  <div class="profile-view">
    <a-spin :spinning="loading">
      <a-row :gutter="0">
        <a-col :span="app.collapsed ? 24 : 18">
          <div class="profile-form">
            <p class="section-title">{{ $t('common.personalInformation') }}</p>
            <a-divider />

            <a-form ref="formRef" :model="form" :rules="rules" :label-col="labelCol" :wrapper-col="wrapperCol">
              <a-form-item name="username" :label="$t('common.username2')">
                <a-input
                  v-model:value="form.username"
                  :maxlength="app.userMaxLength"
                  :placeholder="$t('common.fillInYourUsername')"
                  autocomplete="off"
                >
                  <template #suffix>
                    <span class="field-counter">{{ form.username.length }}/{{ app.userMaxLength }}</span>
                  </template>
                </a-input>
              </a-form-item>

              <a-form-item name="position" :label="$t('common.position')">
                <a-input v-model:value="form.position" :maxlength="50" :placeholder="$t('common.fillInYourPosition')">
                  <template #suffix><span class="field-counter">{{ form.position.length }}/50</span></template>
                </a-input>
              </a-form-item>

              <a-form-item name="company" :label="$t('common.company')">
                <a-input v-model:value="form.company" :maxlength="50" :placeholder="$t('common.fillInYourCompany')">
                  <template #suffix><span class="field-counter">{{ form.company.length }}/50</span></template>
                </a-input>
              </a-form-item>

              <a-form-item name="homePage" :label="$t('common.homePage')">
                <a-input v-model:value="form.homePage" :maxlength="100" :placeholder="$t('common.fillInYourHomePage')">
                  <template #suffix><span class="field-counter">{{ form.homePage.length }}/100</span></template>
                </a-input>
              </a-form-item>

              <a-form-item name="intro" :label="$t('common.selfIntro')">
                <a-textarea
                  v-model:value="form.intro"
                  :maxlength="150"
                  :placeholder="$t('common.fillInYour7788')"
                  :auto-size="{ minRows: 5, maxRows: 8 }"
                />
                <div class="field-counter textarea-counter">{{ form.intro.length }}/150</div>
              </a-form-item>

              <a-divider style="margin: 10px 0" />
              <div class="form-actions">
                <a-button type="primary" :loading="saving" @click="submit">{{ $t('common.saveChanges') }}</a-button>
              </div>
            </a-form>
          </div>
        </a-col>

        <a-col :span="app.collapsed ? 24 : 6">
          <div class="avatar-panel">
            <div class="avatar-wrapper" @click="avatarOpen = true">
              <a-avatar :size="120" :src="user.picture || defaultAvatar" />
              <div class="avatar-mask">
                <PlusCircleOutlined />
                <span>{{ $t('common.clickToChangeAvatar') }}</span>
              </div>
            </div>
            <div class="avatar-tip">
              <div>{{ $t('common.avatarTip')[0] }}</div>
              <div>{{ $t('common.avatarTip')[1] }}</div>
            </div>
          </div>
        </a-col>
      </a-row>
    </a-spin>

    <AvatarUploadModal v-model:open="avatarOpen" @refresh="load" />
  </div>
</template>

<script setup>
import { computed, onMounted, reactive, ref } from 'vue'
import { PlusCircleOutlined } from '@ant-design/icons-vue'
import AvatarUploadModal from '@/components/user/AvatarUploadModal.vue'
import userApi from '@/api/user'
import { message, toastError } from '@/utils/feedback'
import { useAppStore } from '@/stores/app'
import { useUserStore } from '@/stores/user'
import { translate as t } from '@/i18n'
import defaultAvatar from '@/assets/img/default_avatar.png'

const URL_REG = /^(?=^.{3,255}$)(http(s)?:\/\/)?(www\.)?[a-zA-Z0-9][-a-zA-Z0-9]{0,62}(\.[a-zA-Z0-9][-a-zA-Z0-9]{0,62})+(:\d+)*(\/\w+\.\w+)*$/

const app = useAppStore()
const user = useUserStore()

const formRef = ref(null)
const loading = ref(true)
const saving = ref(false)
const avatarOpen = ref(false)
const orgId = ref(null)

const form = reactive({
  username: '',
  position: '',
  company: '',
  homePage: '',
  intro: ''
})

const labelCol = computed(() => ({ span: app.collapsed ? 24 : 4 }))
const wrapperCol = computed(() => ({ span: app.collapsed ? 24 : 19 }))

const rules = computed(() => ({
  username: [
    { required: true, message: t('common.pleaseInputYourUsername'), trigger: 'blur' },
    {
      validator: async (_rule, value) => {
        if (!value) throw new Error(t('common.pleaseInputYourUsername'))
        try {
          await userApi.isValidUser({ username: value })
        } catch (error) {
          throw new Error(error.desc || t('common.pleaseInputYourUsername'), { cause: error })
        }
      },
      trigger: 'blur'
    }
  ],
  homePage: [
    {
      validator: async (_rule, value) => {
        if (value && !URL_REG.test(value)) throw new Error(t('common.homePageUrl'))
      },
      trigger: 'blur'
    }
  ]
}))

async function load() {
  await user.ensureUser()
  if (!user.userId) {
    loading.value = false
    return
  }
  loading.value = true
  try {
    const res = await userApi.getUserInfo({ userId: user.userId })
    const data = res.data || {}
    form.username = data.name || ''
    form.position = data.position || ''
    form.company = data.company || ''
    form.homePage = data.homePage || ''
    form.intro = data.intro || ''
    orgId.value = data.orgId ?? null
    user.picture = data.picture || user.picture
  } catch (error) {
    toastError(error, '用户信息加载失败')
  } finally {
    loading.value = false
  }
}

async function submit() {
  try {
    await formRef.value.validate()
  } catch {
    return
  }
  saving.value = true
  try {
    await userApi.updateUserBasicInfo({
      name: form.username.trim(),
      position: form.position,
      company: form.company,
      homePage: form.homePage,
      intro: form.intro,
      orgId: orgId.value
    })
    message.success(t('common.saveSuccessed'))
    await load()
  } catch (error) {
    toastError(error, '保存失败')
  } finally {
    saving.value = false
  }
}

onMounted(load)
</script>

<!-- <style> omitted for graph clarity -->
```

