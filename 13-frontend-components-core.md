# bbs-vue3-ui 核心业务组件（文章 / 评论 / 用户 / 认证 / 标签 / 资源）

> 注：`<style>` 样式块已省略，保留完整 `<script>` 与 `<template>`。

# 分组：`src/components/article/`

## ArticleBody.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/article/ArticleBody.vue`
- **引用 API 模块**: `@/api/user`
- **引用子组件**: `@/components/common/CustomEmpty.vue`, `@/components/markdown/MarkdownPreview.vue`
- **引用 Store**: `@/stores/app`, `@/stores/user`

```vue
<template>
  <div class="article-body" :class="{ 'is-collapsed': app.collapsed }">
    <template v-if="article">
      <div class="article-head">
        <h1>{{ article.title }}</h1>
        <span v-if="article.state === -1" class="iconfont icon-pendingReview state-icon state-pending"></span>
        <span v-if="article.state === 0" class="iconfont icon-reviewRejected state-icon state-rejected"></span>
      </div>

      <div class="article-meta">
        <div class="article-author">
          <a-avatar :size="46" :src="article.picture || defaultAvatar" class="author-avatar" @click="openUser" />
          <div class="author-info">
            <div class="author-name">
              <a @click="openUser">{{ article.createUserName }}</a>
              <img :src="levelIcon(level)" alt="等级" class="level-icon" @click.stop="openBook" />
            </div>
            <div class="author-sub">
              <span>{{ datetime(article.createTime) }}</span>
              <span class="author-views">{{ $t('common.read') + ' ' + (article.pv || 0) }}</span>
            </div>
          </div>
        </div>

        <div class="article-actions">
          <a-button
            v-if="isOwner"
            class="follow-button"
            :style="{ color: app.themeColor, borderColor: app.themeColor }"
            @click="router.push(`/edit/${article.id}`)"
          >
            {{ $t('common.edit') }}
          </a-button>
          <template v-else-if="user.isLogin">
            <a-button v-if="!followed" class="follow-button" :style="{ color: app.themeColor, borderColor: app.themeColor }" @click="toggleFollow">
              {{ $t('common.follow') }}
            </a-button>
            <a-button v-else class="follow-button followed" @click="toggleFollow">
              {{ $t('common.haveFollowed') }}
            </a-button>
          </template>
        </div>
      </div>

      <div v-if="article.titleMap" class="article-cover">
        <img :src="article.titleMap" alt="题图" />
      </div>

      <div class="article-content">
        <MarkdownPreview :content="article.markdown || ''" :editor-id="previewId" />
      </div>
    </template>

    <CustomEmpty v-else />
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { useRouter } from 'vue-router'
import MarkdownPreview from '@/components/markdown/MarkdownPreview.vue'
import CustomEmpty from '@/components/common/CustomEmpty.vue'
import userApi from '@/api/user'
import { datetime, levelIcon } from '@/utils'
import { toastError } from '@/utils/feedback'
import { useAppStore } from '@/stores/app'
import { useUserStore } from '@/stores/user'
import defaultAvatar from '@/assets/img/default_avatar.png'

const props = defineProps({
  article: { type: Object, default: null },
  previewId: { type: String, default: 'article-preview' }
})
const emit = defineEmits(['refresh'])

const app = useAppStore()
const user = useUserStore()
const router = useRouter()

const level = computed(() => {
  const count = props.article?.articleCountDTO || {}
  return count.level || props.article?.level
})

const followed = computed(() => Boolean(props.article?.articleCountDTO?.isFollow))
const isOwner = computed(() => user.isLogin && props.article && user.userId === props.article.createUser)

function openUser() {
  if (!props.article) return
  window.open(router.resolve(`/user/${props.article.createUser}`).href, '_blank')
}

function openBook() {
  window.open(router.resolve('/book').href, '_blank')
}

async function toggleFollow() {
  try {
    await userApi.updateFollowState({ toUser: props.article.createUser })
    emit('refresh')
  } catch (error) {
    toastError(error, '关注操作失败')
  }
}
</script>

<!-- <style> omitted for graph clarity -->
```

## ArticleCoverUpload.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/article/ArticleCoverUpload.vue`

```vue
<template>
  <div class="cover-upload">
    <label :for="inputId" class="cover-upload-label">
      <img v-if="preview" :src="preview" alt="文章封面" class="cover-image" />
      <img v-else src="@/assets/img/avatar-bg.png" alt="上传封面" class="cover-placeholder" />
    </label>
    <input :id="inputId" type="file" accept=".jpg, .jpeg, .png" class="cover-input" @change="onChange" />
    <p class="cover-tip">{{ $t('common.avatarTip')[0] }}，{{ $t('common.avatarTip')[1] }}</p>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  modelValue: { type: String, default: '' }
})
const emit = defineEmits(['update:modelValue', 'change'])

const inputId = `cover-${Math.random().toString(36).slice(2, 9)}`
const preview = ref(props.modelValue)

watch(
  () => props.modelValue,
  (value) => {
    preview.value = value
  }
)

function onChange(event) {
  const file = event.target.files && event.target.files[0]
  if (!file) return
  preview.value = URL.createObjectURL(file)
  emit('update:modelValue', preview.value)
  emit('change', file)
}
</script>

<!-- <style> omitted for graph clarity -->
```

## ArticleList.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/article/ArticleList.vue`
- **引用 API 模块**: `@/api/article`, `@/api/user`
- **引用 Store**: `@/stores/app`, `@/stores/user`

```vue
<template>
  <div id="article-list" class="article-list">
    <a-list item-layout="vertical" :data-source="data" :split="false">
      <template #renderItem="{ item }">
        <a-list-item class="article-item" @click="openDetail(item.id)">
          <template #actions>
            <span class="action-item">
              <EyeOutlined class="action-icon" />
              <span>{{ item.pv }}</span>
            </span>
            <span class="action-item" @click.stop="toggleLike(item)">
              <LikeOutlined class="action-icon" :style="isLiked(item) ? { color: app.themeColor } : null" />
              <span :style="isLiked(item) ? { color: app.themeColor } : null">{{ item.articleCountDTO.likeCount }}</span>
            </span>
            <span class="action-item" @click.stop="openComment(item.id)">
              <MessageOutlined class="action-icon" />
              <span>{{ item.articleCountDTO.commentCount }}</span>
            </span>
            <span v-if="canOperate(item)" class="action-item" @click.stop>
              <a-dropdown :trigger="['click']" placement="bottom">
                <EllipsisOutlined class="action-icon" />
                <template #overlay>
                  <a-menu>
                    <a-menu-item
                      v-if="isAdminAudit && (item.state === -1 || item.state !== 1)"
                      key="pass"
                      @click="changeState(item, 1)"
                    >
                      <span style="color: #3eaf7c">{{ $t('common.pass') }}</span>
                    </a-menu-item>
                    <a-menu-item
                      v-if="isAdminAudit && (item.state === -1 || item.state !== 0)"
                      key="reject"
                      @click="changeState(item, 0)"
                    >
                      <span style="color: red">{{ $t('common.reject') }}</span>
                    </a-menu-item>
                    <a-menu-item v-if="isAdminAudit && !item.top" key="top" @click="setTop(item, true)">
                      <span style="color: #1869ff">{{ $t('common.isTop') }}</span>
                    </a-menu-item>
                    <a-menu-item v-if="isAdminAudit && item.top" key="untop" @click="setTop(item, false)">
                      <span style="color: #eb2f96">{{ $t('common.isNotTop') }}</span>
                    </a-menu-item>
                    <a-menu-item v-if="isOwner(item)" key="edit" @click="router.push(`/edit/${item.id}`)">
                      <span style="color: #722ed1">{{ $t('common.edit') }}</span>
                    </a-menu-item>
                    <a-menu-item v-if="isOwner(item)" key="delete" @click="removeArticle(item)">
                      <span style="color: red">{{ $t('common.delete') }}</span>
                    </a-menu-item>
                  </a-menu>
                </template>
              </a-dropdown>
            </span>
          </template>

          <template #extra>
            <div v-if="item.titleMap || (item.labelDTOS && item.labelDTOS.length)" class="article-extra">
              <div class="article-labels">
                <template v-for="(label, index) in item.labelDTOS" :key="label.id">
                  <a @click.stop="openLabel(label.id)">{{ label.labelName }}</a>
                  <span v-if="index !== 0" class="label-divider">|</span>
                </template>
              </div>
              <img v-if="item.titleMap" :src="item.titleMap" alt="题图" class="article-cover" />
            </div>
          </template>

          <a-list-item-meta>
            <template #title>
              <div class="article-title-row" @click.stop="openUser(item.createUser)">
                <div class="article-author">
                  <span class="author-name">{{ item.createUserName }}</span>
                  <img :src="levelIcon(item.level)" alt="等级" class="level-icon" @click.stop="openBook" />
                  <small class="article-time">{{ showtime(item.createTime) }}</small>
                  <template v-if="isUserCenter && (isOwner(item) || user.isManage)">
                    <small v-if="item.state === -1" class="state state-pending">{{ $t('common.pendingReview') }}</small>
                    <small v-if="item.state === 0" class="state state-rejected">{{ $t('common.auditReviewRejected') }}</small>
                    <small v-if="item.state === 1" class="state state-approved">{{ $t('common.auditApproved') }}</small>
                  </template>
                </div>
                <a-tooltip v-if="item.top" placement="left" :title="$t('common.top')">
                  <FireOutlined :style="{ color: app.themeColor }" />
                </a-tooltip>
              </div>
            </template>
            <template #avatar>
              <a-avatar
                :src="item.picture || defaultAvatar"
                class="article-avatar"
                @click.stop="openUser(item.createUser)"
              />
            </template>
            <template #description>
              <span class="article-title">{{ item.title }}</span>
            </template>
          </a-list-item-meta>

          <div class="article-excerpt">{{ item.content }}</div>
        </a-list-item>
      </template>
    </a-list>

    <div v-if="finish && !hasNext && data.length" class="list-end">
      <a-divider />
      {{ $t('common.noAgain') }}
    </div>
  </div>
</template>

<script setup>
import { useRouter } from 'vue-router'
import { EllipsisOutlined, EyeOutlined, FireOutlined, LikeOutlined, MessageOutlined } from '@ant-design/icons-vue'
import userApi from '@/api/user'
import articleApi from '@/api/article'
import { levelIcon, showtime } from '@/utils'
import { confirmAction, message, toastError } from '@/utils/feedback'
import { useAppStore } from '@/stores/app'
import { useUserStore } from '@/stores/user'
import { translate as t } from '@/i18n'
import defaultAvatar from '@/assets/img/default_avatar.png'

const props = defineProps({
  data: { type: Array, default: () => [] },
  finish: { type: Boolean, default: false },
  hasNext: { type: Boolean, default: false },
  // 用户中心场景：展示文章审核状态
  isUserCenter: { type: Boolean, default: false },
  // 管理员首页审核场景
  isAdminAudit: { type: Boolean, default: false }
})
const emit = defineEmits(['update-data', 'article-top', 'refresh'])

const app = useAppStore()
const user = useUserStore()
const router = useRouter()

function isOwner(item) {
  return user.isLogin && user.userId === item.createUser
}

function canOperate(item) {
  return (props.isAdminAudit && user.isManage) || isOwner(item)
}

function isLiked(item) {
  return Boolean(item.articleCountDTO && item.articleCountDTO.isLike)
}

function openDetail(id) {
  window.open(router.resolve(`/detail/${id}`).href, '_blank')
}

function openComment(id) {
  window.open(router.resolve(`/detail/${id}#article-comment-all`).href, '_blank')
}

function openUser(id) {
  window.open(router.resolve(`/user/${id}`).href, '_blank')
}

function openLabel(id) {
  window.open(router.resolve(`/label/${id}`).href, '_blank')
}

function openBook() {
  window.open(router.resolve('/book').href, '_blank')
}

async function toggleLike(item) {
  if (!user.isLogin) {
    user.openLogin()
    return
  }
  try {
    await userApi.updateLikeState({ articleId: item.id })
    const count = item.articleCountDTO
    count.isLike = !count.isLike
    count.likeCount += count.isLike ? 1 : -1
  } catch (error) {
    toastError(error, '操作失败')
  }
}

function changeState(item, state) {
  confirmAction({
    title: t('common.confirmReject'),
    onOk: async () => {
      try {
        await articleApi.updateState({ id: item.id, state })
        const next = props.data.filter((article) => article.id !== item.id)
        emit('update-data', next)
        message.success(t('common.approvalSuccessed'))
      } catch (error) {
        toastError(error)
      }
    }
  })
}

function setTop(item, top) {
  confirmAction({
    title: top ? t('common.confirmTop') : t('common.confirmNotTop'),
    onOk: async () => {
      try {
        await articleApi.articleTop({ id: item.id, top })
        message.success(top ? t('common.topSuccessed') : t('common.notTopSuccessed'))
        emit('article-top')
      } catch (error) {
        toastError(error)
      }
    }
  })
}

function removeArticle(item) {
  confirmAction({
    title: t('common.deleteArticleTitle'),
    content: t('common.deletePrompt'),
    onOk: async () => {
      try {
        await articleApi.remove(item.id)
        message.success(t('common.delete') + '成功')
        emit('update-data', props.data.filter((article) => article.id !== item.id))
        emit('refresh')
      } catch (error) {
        toastError(error)
      }
    }
  })
}
</script>

<!-- <style> omitted for graph clarity -->
```

## ArticlePublishPopover.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/article/ArticlePublishPopover.vue`
- **引用 API 模块**: `@/api/article`, `@/api/label`
- **引用子组件**: `./ArticleCoverUpload.vue`
- **引用 Store**: `@/stores/user`

```vue
<template>
  <a-popover v-model:open="open" trigger="click" placement="bottomRight">
    <template #title>{{ $t('common.releaseArticle') }}</template>
    <template #content>
      <div class="publish-panel">
        <a-form :model="form" layout="horizontal" :label-col="{ span: 5 }" :wrapper-col="{ span: 17 }">
          <a-form-item :label="$t('common.addLabel')" required>
            <a-select
              v-model:value="form.labelIds"
              mode="multiple"
              :placeholder="$t('common.selectLabel')"
              :options="labelOptions"
              :field-names="{ label: 'labelName', value: 'id' }"
              @change="onLabelChange"
            />
          </a-form-item>
          <a-form-item :label="$t('common.articleCover')">
            <ArticleCoverUpload v-model="form.coverPreview" @change="onCoverChange" />
          </a-form-item>
        </a-form>
        <a-divider style="margin: 10px 0" />
        <div class="publish-actions">
          <a-button type="primary" :loading="submitting" @click="submit">
            {{ isEdit ? $t('common.sureAndUpdate') : $t('common.sureAndRelease') }}
          </a-button>
        </div>
      </div>
    </template>

    <a-button class="publish-trigger" type="primary">{{ isEdit ? $t('common.update') : $t('common.release') }}</a-button>
  </a-popover>
</template>

<script setup>
import { computed, onMounted, reactive, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import ArticleCoverUpload from './ArticleCoverUpload.vue'
import labelApi from '@/api/label'
import articleApi from '@/api/article'
import { MAX_IMAGE_SIZE } from '@/utils'
import { message, toastError } from '@/utils/feedback'
import { useUserStore } from '@/stores/user'
import { translate as t } from '@/i18n'

const props = defineProps({
  title: { type: String, default: '' },
  markdown: { type: String, default: '' },
  html: { type: String, default: '' },
  // 编辑时可回填的标签
  defaultLabelIds: { type: Array, default: () => [] },
  defaultCover: { type: String, default: '' }
})

const route = useRoute()
const router = useRouter()
const user = useUserStore()

const open = ref(false)
const submitting = ref(false)
const labelList = ref([])
const form = reactive({
  labelIds: [...props.defaultLabelIds],
  coverFile: null,
  coverPreview: props.defaultCover
})

const isEdit = computed(() => Boolean(route.params.id))
const labelOptions = computed(() => labelList.value)

function onLabelChange(value) {
  if (value.length > 3) {
    message.warning('最多只能添加 3 个标签')
    form.labelIds = value.slice(0, 3)
  }
}

function onCoverChange(file) {
  if (file && file.size > MAX_IMAGE_SIZE) {
    message.warning(t('common.avatarSizeTip'))
    form.coverFile = null
    form.coverPreview = ''
    return
  }
  form.coverFile = file
}

async function submit() {
  if (!props.title.trim()) {
    message.warning('标题不能为空')
    return
  }
  if (!props.markdown.trim()) {
    message.warning('内容不能为空')
    return
  }
  if (!form.labelIds.length) {
    message.warning(t('common.selectLabel'))
    return
  }

  const data = new FormData()
  data.append('title', props.title.trim())
  data.append('markdown', props.markdown)
  data.append('html', props.html || '')
  data.append('labelIds', form.labelIds.join(','))
  if (form.coverFile) data.append('file', form.coverFile)
  if (isEdit.value) data.append('id', route.params.id)

  submitting.value = true
  try {
    if (isEdit.value) {
      await articleApi.update(data)
      message.success(t('common.update') + '成功')
      open.value = false
      router.back()
    } else {
      await articleApi.create(data)
      message.success(t('common.release') + '成功')
      open.value = false
      router.push(`/user/${user.userId}/article`)
    }
  } catch (error) {
    toastError(error, isEdit.value ? '更新失败' : '发布失败')
  } finally {
    submitting.value = false
  }
}

onMounted(async () => {
  try {
    const res = await labelApi.getLabelList({ currentPage: 1, pageSize: 100 })
    labelList.value = res.data.list || []
  } catch (error) {
    toastError(error, '标签加载失败')
  }
})
</script>

<!-- <style> omitted for graph clarity -->
```

## ArticleSideActions.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/article/ArticleSideActions.vue`
- **引用 API 模块**: `@/api/article`, `@/api/user`
- **引用 Store**: `@/stores/app`, `@/stores/user`

```vue
<template>
  <div class="side-actions">
    <a-tooltip placement="right" :title="$t('common.like')">
      <a-badge
        :count="counts.likeCount"
        :overflow-count="999"
        :number-style="
          counts.isLike
            ? { backgroundColor: app.themeColor, boxShadow: `0 0 0 1px ${app.themeColor} inset` }
            : { backgroundColor: '#c2c8d1', boxShadow: '0 0 0 1px #c2c8d1 inset' }
        "
      >
        <button type="button" class="side-action" @click="toggleLike">
          <i
            class="iconfont icon-like"
            :style="{ color: counts.isLike ? app.themeColor : '#8a919f' }"
          ></i>
        </button>
      </a-badge>
    </a-tooltip>

    <a-badge
      :count="counts.commentCount"
      :overflow-count="999"
      :number-style="{ backgroundColor: '#c2c8d1', boxShadow: '0 0 0 1px #c2c8d1 inset' }"
    >
      <a href="#article-comment-all" class="side-action">
        <i class="iconfont icon-comment" style="color: #8a919f"></i>
      </a>
    </a-badge>
  </div>
</template>

<script setup>
import { onMounted, reactive } from 'vue'
import articleApi from '@/api/article'
import userApi from '@/api/user'
import { toastError } from '@/utils/feedback'
import { useAppStore } from '@/stores/app'
import { useUserStore } from '@/stores/user'

const props = defineProps({
  articleId: { type: [String, Number], required: true }
})
const emit = defineEmits(['count'])

const app = useAppStore()
const user = useUserStore()
const counts = reactive({ likeCount: 0, commentCount: 0, isLike: false })

async function load() {
  try {
    const res = await articleApi.getCountById({ id: props.articleId })
    Object.assign(counts, res.data || {})
    emit('count', counts)
  } catch {
    // 统计接口失败不影响阅读
  }
}

async function toggleLike() {
  if (!user.isLogin) {
    user.openLogin()
    return
  }
  try {
    await userApi.updateLikeState({ articleId: props.articleId })
    await load()
  } catch (error) {
    toastError(error, '操作失败')
  }
}

defineExpose({ load })

onMounted(load)
</script>

<!-- <style> omitted for graph clarity -->
```

## AuditSwitcher.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/article/AuditSwitcher.vue`
- **引用 API 模块**: `@/api/article`
- **引用 Store**: `@/stores/app`, `@/stores/user`

```vue
<template>
  <div class="audit-switcher" :class="{ 'is-collapsed': app.collapsed }">
    <a-badge :count="counts.enableCount" :overflow-count="999" :number-style="{ backgroundColor: '#07c19a', boxShadow: 'none' }">
      <div
        class="audit-item"
        :class="{ active: user.articleCheck === 'enable' }"
        title="审核通过"
        @click="select('enable')"
      >
        <CheckCircleOutlined style="color: #07c19a; font-size: 20px" />
      </div>
    </a-badge>

    <a-badge :count="counts.disabledCount" :overflow-count="999" :number-style="{ backgroundColor: 'red', boxShadow: 'none' }">
      <div
        class="audit-item"
        :class="{ active: user.articleCheck === 'disabled' }"
        title="审核拒绝"
        @click="select('disabled')"
      >
        <CloseCircleOutlined style="color: red; font-size: 20px" />
      </div>
    </a-badge>

    <a-badge
      :count="counts.pendingReviewCount"
      :overflow-count="999"
      :number-style="{ backgroundColor: '#faad14', boxShadow: 'none' }"
    >
      <div
        class="audit-item"
        :class="{ active: user.articleCheck === 'pendingReview' }"
        title="待审核"
        @click="select('pendingReview')"
      >
        <PauseCircleOutlined style="color: #faad14; font-size: 20px" />
      </div>
    </a-badge>
  </div>
</template>

<script setup>
import { reactive } from 'vue'
import { CheckCircleOutlined, CloseCircleOutlined, PauseCircleOutlined } from '@ant-design/icons-vue'
import articleApi from '@/api/article'
import { toastError } from '@/utils/feedback'
import { useAppStore } from '@/stores/app'
import { useUserStore } from '@/stores/user'

const emit = defineEmits(['change'])
const app = useAppStore()
const user = useUserStore()

const counts = reactive({ enableCount: 0, disabledCount: 0, pendingReviewCount: 0 })

async function refresh(title) {
  try {
    const res = await articleApi.getArticleCheckCount({ title })
    Object.assign(counts, res.data || {})
  } catch (error) {
    toastError(error, '审核数据加载失败')
  }
}

function select(value) {
  user.articleCheck = value
  emit('change', value)
}

defineExpose({ refresh })
</script>

<!-- <style> omitted for graph clarity -->
```

# 分组：`src/components/comment/`

## CommentEditor.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/comment/CommentEditor.vue`
- **引用 API 模块**: `@/api/comment`
- **引用 Store**: `@/stores/user`

```vue
<template>
  <div class="comment-editor">
    <a-textarea
      v-model:value="content"
      :placeholder="$t('common.commentPlaceholder')"
      :auto-size="{ minRows: 3, maxRows: 10 }"
      allow-clear
      @keydown="onKeydown"
    />
    <div class="comment-editor-footer">
      <a-button v-if="preId" size="small" type="text" @click="emit('cancel')">
        {{ $t('common.cancelReply') }}
      </a-button>
      <a-button type="primary" :loading="loading" @click="submit">
        {{ $t('common.postComment') }}
      </a-button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import commentApi from '@/api/comment'
import { message, toastError } from '@/utils/feedback'
import { useUserStore } from '@/stores/user'
import { translate as t } from '@/i18n'

const props = defineProps({
  articleId: { type: [String, Number], required: true },
  // 回复的父评论 id，0 表示直接评论文章
  preId: { type: [String, Number], default: 0 }
})
const emit = defineEmits(['refresh', 'cancel'])

const user = useUserStore()
const content = ref('')
const loading = ref(false)

function onKeydown(event) {
  // Ctrl + Enter 发送
  if (event.ctrlKey && (event.key === 'Enter' || event.keyCode === 13)) {
    submit()
  }
}

async function submit() {
  if (!user.isLogin) {
    user.openLogin()
    return
  }
  const text = content.value.trim()
  if (!text) {
    message.warning(t('common.pleaseEnterComment'))
    return
  }
  loading.value = true
  try {
    await commentApi.create({
      articleId: props.articleId,
      preId: props.preId || 0,
      content: text
    })
    content.value = ''
    emit('refresh')
    emit('cancel')
  } catch (error) {
    toastError(error, '评论失败')
  } finally {
    loading.value = false
  }
}
</script>

<!-- <style> omitted for graph clarity -->
```

## CommentItem.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/comment/CommentItem.vue`
- **引用 API 模块**: `@/api/comment`, `@/api/user`
- **引用子组件**: `./CommentEditor.vue`
- **引用 Store**: `@/stores/app`, `@/stores/user`

```vue
<template>
  <a-comment :id="`reply-${comment.id}`" class="comment-item">
    <template #author>
      <a class="comment-author" @click="openUser(comment.commentUser)">
        {{ comment.commentUserName }}
        <img :src="levelIcon(comment.level)" alt="等级" class="level-icon" @click.stop="openBook" />
        <small class="comment-time">{{ showtime(comment.createTime) }}</small>
      </a>
    </template>

    <template #avatar>
      <a-avatar :src="comment.picture || defaultAvatar" @click="openUser(comment.commentUser)" />
    </template>

    <template #content>
      <div class="comment-content" v-html="renderPlainText(comment.content)"></div>
      <div class="comment-ops">
        <a class="comment-op" @click="toggleLike">
          <i
            class="iconfont icon-like"
            :style="{ color: comment.isLike ? app.themeColor : '#8a919f' }"
          ></i>
          <small v-if="comment.likeCount">{{ comment.likeCount }}</small>
        </a>

        <a v-if="comment.depth < 2" class="comment-op" @click="toggleReply">
          <i class="iconfont icon-comment" style="color: #8a919f"></i>
          <small>{{ replying ? $t('common.cancelReply') : $t('common.reply') }}</small>
          <small v-if="comment.repliesCount">{{ comment.repliesCount }}</small>
        </a>

        <a-dropdown v-if="canDelete" :trigger="['click']" placement="bottom">
          <EllipsisOutlined class="comment-op comment-more" />
          <template #overlay>
            <a-menu>
              <a-menu-item key="delete" @click="removeComment">
                <span style="color: red">{{ $t('common.delete') }}</span>
              </a-menu-item>
            </a-menu>
          </template>
        </a-dropdown>
      </div>
    </template>

    <CommentEditor
      v-if="replying"
      :article-id="articleId"
      :pre-id="comment.id"
      @refresh="emit('refresh')"
      @cancel="replying = false"
    />

    <CommentItem
      v-for="child in comment.depth < 2 ? comment.child || [] : []"
      :key="child.id"
      :comment="child"
      :article-id="articleId"
      :article-user-id="articleUserId"
      @refresh="emit('refresh')"
    />
  </a-comment>
</template>

<script setup>
import { computed, ref } from 'vue'
import { useRouter } from 'vue-router'
import { EllipsisOutlined } from '@ant-design/icons-vue'
import CommentEditor from './CommentEditor.vue'
import userApi from '@/api/user'
import commentApi from '@/api/comment'
import { levelIcon, renderPlainText, showtime } from '@/utils'
import { confirmAction, toastError } from '@/utils/feedback'
import { useAppStore } from '@/stores/app'
import { useUserStore } from '@/stores/user'
import { translate as t } from '@/i18n'
import defaultAvatar from '@/assets/img/default_avatar.png'

const props = defineProps({
  comment: { type: Object, required: true },
  articleId: { type: [String, Number], required: true },
  articleUserId: { type: [String, Number], default: 0 }
})
const emit = defineEmits(['refresh'])

const app = useAppStore()
const user = useUserStore()
const router = useRouter()
const replying = ref(false)

const canDelete = computed(
  () => user.isLogin && (user.userId === props.comment.commentUser || user.userId === props.articleUserId)
)

function openUser(id) {
  window.open(router.resolve(`/user/${id}`).href, '_blank')
}

function openBook() {
  window.open(router.resolve('/book').href, '_blank')
}

async function toggleLike() {
  if (!user.isLogin) {
    user.openLogin()
    return
  }
  try {
    await userApi.updateLikeCommentState({ commentId: props.comment.id })
    emit('refresh')
  } catch (error) {
    toastError(error, '操作失败')
  }
}

function toggleReply() {
  if (!user.isLogin) {
    user.openLogin()
    return
  }
  replying.value = !replying.value
}

function removeComment() {
  confirmAction({
    title: t('common.deleteCommentTitle'),
    content: t('common.deletePrompt'),
    onOk: async () => {
      try {
        await commentApi.remove(props.comment.id)
        emit('refresh')
      } catch (error) {
        toastError(error)
      }
    }
  })
}
</script>

<!-- <style> omitted for graph clarity -->
```

## CommentSection.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/comment/CommentSection.vue`
- **引用 API 模块**: `@/api/comment`
- **引用子组件**: `./CommentEditor.vue`, `./CommentItem.vue`
- **引用 Store**: `@/stores/app`

```vue
<template>
  <section id="article-comment" class="comment-section" :class="{ 'is-collapsed': app.collapsed }">
    <a-divider style="margin: 0 0 16px" />
    <p class="comment-title">{{ $t('common.comment') }}</p>

    <CommentEditor :article-id="articleId" @refresh="handleRefresh" />

    <div class="comment-header">
      <p class="comment-subtitle">
        <span id="article-comment-all"></span>
        {{ $t('common.hotComment') }}
      </p>
      <span class="comment-count">{{ commentCount }}</span>
      <a-radio-group v-model:value="sortRule" size="small" button-style="solid" @change="load">
        <a-radio-button value="hottest">{{ $t('common.hottest') }}</a-radio-button>
        <a-radio-button value="newest">{{ $t('common.newest') }}</a-radio-button>
      </a-radio-group>
    </div>

    <a-empty v-if="!loading && !comments.length" :description="$t('common.hotComment')" />
    <CommentItem
      v-for="item in comments"
      :key="item.id"
      :comment="item"
      :article-id="articleId"
      :article-user-id="articleUserId"
      @refresh="handleRefresh"
    />
  </section>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import CommentEditor from './CommentEditor.vue'
import CommentItem from './CommentItem.vue'
import commentApi from '@/api/comment'
import { toastError } from '@/utils/feedback'
import { useAppStore } from '@/stores/app'

const props = defineProps({
  articleId: { type: [String, Number], required: true },
  articleUserId: { type: [String, Number], default: 0 },
  commentCount: { type: Number, default: 0 }
})
const emit = defineEmits(['refresh-count'])

const app = useAppStore()
const comments = ref([])
const sortRule = ref('hottest')
const loading = ref(false)

async function load() {
  loading.value = true
  try {
    const res = await commentApi.getCommentByArticleId({
      articleId: props.articleId,
      sortRule: sortRule.value
    })
    comments.value = res.data || []
  } catch (error) {
    toastError(error, '评论加载失败')
  } finally {
    loading.value = false
  }
}

function handleRefresh() {
  load()
  emit('refresh-count')
}

onMounted(load)
</script>

<!-- <style> omitted for graph clarity -->
```

# 分组：`src/components/user/`

## ArticleTabList.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/user/ArticleTabList.vue`
- **引用 API 模块**: `@/api/article`
- **引用子组件**: `@/components/article/ArticleList.vue`, `@/components/common/CustomEmpty.vue`
- **引用 Store**: `@/stores/user`

```vue
<template>
  <div class="article-tab-list">
    <CustomEmpty v-if="spinning" />
    <ArticleList
      v-else
      :data="list"
      :finish="!loading"
      :has-next="hasNext"
      :is-user-center="mode === 'personal'"
      @update-data="onDataUpdate"
      @refresh="reload"
    />
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import CustomEmpty from '@/components/common/CustomEmpty.vue'
import ArticleList from '@/components/article/ArticleList.vue'
import articleApi from '@/api/article'
import { toastError } from '@/utils/feedback'
import { useUserStore } from '@/stores/user'

const props = defineProps({
  userId: { type: [String, Number], required: true },
  // personal：我的文章；likes：我点赞的文章
  mode: { type: String, default: 'personal' }
})
const emit = defineEmits(['total'])

const user = useUserStore()
const list = ref([])
const spinning = ref(true)
const loading = ref(false)
const hasNext = ref(true)
const page = ref(1)

async function fetchList(reset = true) {
  if (!reset && (loading.value || !hasNext.value)) return
  loading.value = true
  if (reset) {
    page.value = 1
    spinning.value = true
  }
  const params = { currentPage: page.value, pageSize: 10 }
  if (props.mode === 'likes') {
    params.likeUser = props.userId
  } else {
    params.createUser = props.userId
    if (!user.isManage) params.articleStateEnum = 'enable'
  }
  try {
    const request = props.mode === 'likes' ? articleApi.getLikesArticle : articleApi.getPersonalArticles
    const res = await request(params)
    const rows = res.data.list || []
    list.value = reset ? rows : list.value.concat(rows)
    hasNext.value = rows.length > 0
    emit('total', res.data.total || 0)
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
  fetchList(false)
}

function onDataUpdate(next) {
  list.value = next
}

function reload() {
  fetchList(true)
}

defineExpose({ loadMore })

onMounted(() => fetchList(true))
</script>
```

## AuthorListCard.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/user/AuthorListCard.vue`
- **引用 API 模块**: `@/api/user`
- **引用 Store**: `@/stores/app`, `@/stores/user`

```vue
<template>
  <div class="author-list">
    <a-empty v-if="!data.length" description="暂无数据" />
    <div v-for="(item, index) in data" :key="item.id" class="author-row">
      <img :src="item.picture || defaultAvatar" alt="头像" class="author-avatar" @click="openUser(item.id)" />
      <div class="author-info">
        <a class="author-name" @click="openUser(item.id)">
          {{ item.name }}
          <img :src="levelIcon(item.level)" alt="等级" class="level-icon" @click.stop="openBook" />
        </a>
        <div class="author-intro">{{ item.intro }}</div>
        <div class="author-meta">
          {{ $t('common.get') }} {{ item.likeCount }}{{ $t('common.praise') }} · {{ item.readCount }}{{ $t('common.read') }}
        </div>
      </div>
      <a-button
        v-if="!item.isFollow"
        class="follow-button"
        :style="{ color: app.themeColor, borderColor: app.themeColor }"
        @click="toggleFollow(item, index)"
      >
        {{ $t('common.follow') }}
      </a-button>
      <a-button v-else class="follow-button followed" @click="toggleFollow(item, index)">
        {{ $t('common.haveFollowed') }}
      </a-button>
    </div>
    <div v-if="finish && !hasNext && data.length" class="author-list-end">{{ $t('common.noAgain') }}</div>
  </div>
</template>

<script setup>
import { useRouter } from 'vue-router'
import userApi from '@/api/user'
import { levelIcon } from '@/utils'
import { toastError } from '@/utils/feedback'
import { useAppStore } from '@/stores/app'
import { useUserStore } from '@/stores/user'
import defaultAvatar from '@/assets/img/default_avatar.png'

const emit = defineEmits(['followed'])

const props = defineProps({
  data: { type: Array, default: () => [] },
  finish: { type: Boolean, default: false },
  hasNext: { type: Boolean, default: false },
  // 关注列表场景需要传入被关注用户 id
  followField: { type: String, default: '' }
})

const app = useAppStore()
const user = useUserStore()
const router = useRouter()

function openUser(id) {
  window.open(router.resolve(`/user/${id}`).href, '_blank')
}

function openBook() {
  window.open(router.resolve('/book').href, '_blank')
}

async function toggleFollow(item, index) {
  if (!user.isLogin) {
    user.openLogin()
    return
  }
  const targetId = props.followField ? item[props.followField] : item.id
  try {
    await userApi.updateFollowState({ toUser: targetId })
    emit('followed', index)
  } catch (error) {
    toastError(error, '操作失败')
  }
}
</script>

<!-- <style> omitted for graph clarity -->
```

## AvatarUploadModal.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/user/AvatarUploadModal.vue`
- **引用 API 模块**: `@/api/user`
- **引用 Store**: `@/stores/user`

```vue
<template>
  <a-modal :open="open" :title="null" :width="360" :footer="null" centered @cancel="close">
    <p class="avatar-modal-title">{{ $t('common.editAvatar') }}</p>
    <p class="avatar-modal-tip">{{ $t('common.avatarTip')[0] }}</p>
    <p class="avatar-modal-tip">{{ $t('common.avatarTip')[1] }}</p>

    <a-progress v-if="progress > 0" :percent="progress" size="small" />

    <label :for="inputId" class="avatar-picker">
      <img :src="preview || avatarBg" alt="头像" />
    </label>
    <input :id="inputId" type="file" accept=".jpg, .jpeg, .png" class="avatar-input" @change="onFileChange" />

    <div class="avatar-modal-footer">
      <a-button type="primary" :loading="loading" @click="submit">{{ $t('common.save') }}</a-button>
    </div>
  </a-modal>
</template>

<script setup>
import { ref, watch } from 'vue'
import userApi from '@/api/user'
import { MAX_IMAGE_SIZE } from '@/utils'
import { message, toastError } from '@/utils/feedback'
import { useUserStore } from '@/stores/user'
import { translate as t } from '@/i18n'
import avatarBg from '@/assets/img/avatar-bg.png'

const props = defineProps({
  open: { type: Boolean, default: false }
})
const emit = defineEmits(['update:open', 'refresh'])

const user = useUserStore()
const inputId = `avatar-${Math.random().toString(36).slice(2, 9)}`
const preview = ref(user.picture)
const file = ref(null)
const loading = ref(false)
const progress = ref(0)

watch(
  () => props.open,
  (value) => {
    if (value) {
      preview.value = user.picture
      file.value = null
      progress.value = 0
    }
  }
)

function onFileChange(event) {
  const selected = event.target.files && event.target.files[0]
  if (!selected) return
  file.value = selected
  preview.value = URL.createObjectURL(selected)
}

function close() {
  emit('update:open', false)
}

async function submit() {
  if (!file.value) {
    message.warning(t('common.noPictureTip'))
    return
  }
  if (file.value.size > MAX_IMAGE_SIZE) {
    message.warning(t('common.avatarSizeTip'))
    return
  }
  const data = new FormData()
  data.append('picture', file.value)
  loading.value = true
  try {
    await userApi.uploadUserPicture(data, (event) => {
      if (event.total) progress.value = Number(((event.loaded / event.total) * 100).toFixed(2))
    })
    message.success(t('common.uploadSuccessed'))
    emit('refresh')
    close()
  } catch (error) {
    progress.value = 0
    toastError(error, '头像上传失败')
  } finally {
    loading.value = false
  }
}
</script>

<!-- <style> omitted for graph clarity -->
```

## BindEmailModal.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/user/BindEmailModal.vue`
- **引用 API 模块**: `@/api/user`

```vue
<template>
  <a-modal :open="open" :title="$t('common.bindEmail')" :width="380" centered :confirm-loading="loading" @ok="submit" @cancel="close">
    <a-form ref="formRef" :model="form" :rules="rules" layout="vertical">
      <a-form-item name="email" :label="$t('common.email')">
        <a-input-search
          v-model:value="form.email"
          :placeholder="$t('common.pleaseInputYourEmail')"
          :enter-button="$t('common.getValidateCode')"
          :loading="sending"
          @search="sendCode"
        />
      </a-form-item>
      <a-form-item name="code" :label="$t('common.validateCode')">
        <a-input v-model:value="form.code" :placeholder="$t('common.needVerifyCode')" />
      </a-form-item>
    </a-form>
  </a-modal>
</template>

<script setup>
import { computed, reactive, ref, watch } from 'vue'
import userApi from '@/api/user'
import { message, toastError } from '@/utils/feedback'
import { translate as t } from '@/i18n'

const props = defineProps({
  open: { type: Boolean, default: false }
})
const emit = defineEmits(['update:open', 'refresh'])

const EMAIL_REG = /^([a-z0-9A-Z]+[-|.]?)+[a-z0-9A-Z]@([a-z0-9A-Z]+(-[a-z0-9A-Z]+)?\.)+[a-zA-Z]{2,}$/

const formRef = ref(null)
const loading = ref(false)
const sending = ref(false)
const sent = ref(false)
const form = reactive({ email: '', code: '' })

const rules = computed(() => ({
  email: [
    { required: true, message: t('common.pleaseInputYourEmail'), trigger: 'blur' },
    {
      validator: async (_rule, value) => {
        if (!EMAIL_REG.test(value)) throw new Error(t('common.emailInvalid'))
      },
      trigger: 'blur'
    }
  ],
  code: [{ required: true, message: t('common.needVerifyCode'), trigger: 'blur' }]
}))

watch(
  () => props.open,
  (value) => {
    if (value) {
      form.email = ''
      form.code = ''
      sent.value = false
    }
  }
)

function close() {
  emit('update:open', false)
}

async function sendCode() {
  try {
    await formRef.value.validateFields(['email'])
  } catch {
    return
  }
  sending.value = true
  try {
    const exist = await userApi.isEmailExist(form.email)
    if (!exist.data) {
      message.warning(t('common.emailNumberNotBound'))
      return
    }
    await userApi.sendEmailVerifyCode({ email: form.email })
    sent.value = true
    message.success(t('common.verifyCodeSendSuccessed'))
  } catch (error) {
    toastError(error, '验证码发送失败')
  } finally {
    sending.value = false
  }
}

async function submit() {
  try {
    await formRef.value.validate()
  } catch {
    return
  }
  if (!sent.value) {
    message.warning(t('common.sendVerifyCodeFirst'))
    return
  }
  loading.value = true
  try {
    await userApi.bindEmail({ email: form.email, code: form.code })
    message.success(t('common.bindEmailSuccessed'))
    emit('refresh')
    close()
  } catch (error) {
    toastError(error, '绑定失败')
  } finally {
    loading.value = false
  }
}
</script>
```

## BindPhoneModal.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/user/BindPhoneModal.vue`
- **引用 API 模块**: `@/api/user`

```vue
<template>
  <a-modal :open="open" :title="$t('common.bindPhone')" :width="380" centered :confirm-loading="loading" @ok="submit" @cancel="close">
    <a-form ref="formRef" :model="form" :rules="rules" layout="vertical">
      <a-form-item name="phone" :label="$t('common.phone')">
        <a-input-search
          v-model:value="form.phone"
          :placeholder="$t('common.pleaseInputYourPhone')"
          :enter-button="$t('common.getValidateCode')"
          :loading="sending"
          @search="sendCode"
        />
      </a-form-item>
      <a-form-item name="code" :label="$t('common.validateCode')">
        <a-input v-model:value="form.code" :placeholder="$t('common.needVerifyCode')" />
      </a-form-item>
    </a-form>
  </a-modal>
</template>

<script setup>
import { computed, reactive, ref, watch } from 'vue'
import userApi from '@/api/user'
import { message, toastError } from '@/utils/feedback'
import { translate as t } from '@/i18n'

const props = defineProps({
  open: { type: Boolean, default: false }
})
const emit = defineEmits(['update:open', 'refresh'])

const PHONE_REG = /^1[3-9]\d{9}$/

const formRef = ref(null)
const loading = ref(false)
const sending = ref(false)
const sent = ref(false)
const form = reactive({ phone: '', code: '' })

const rules = computed(() => ({
  phone: [
    { required: true, message: t('common.pleaseInputYourPhone'), trigger: 'blur' },
    {
      validator: async (_rule, value) => {
        if (!PHONE_REG.test(value)) throw new Error(t('common.phoneInvalid'))
      },
      trigger: 'blur'
    }
  ],
  code: [{ required: true, message: t('common.needVerifyCode'), trigger: 'blur' }]
}))

watch(
  () => props.open,
  (value) => {
    if (value) {
      form.phone = ''
      form.code = ''
      sent.value = false
    }
  }
)

function close() {
  emit('update:open', false)
}

async function sendCode() {
  try {
    await formRef.value.validateFields(['phone'])
  } catch {
    return
  }
  sending.value = true
  try {
    const exist = await userApi.isPhoneExist(form.phone)
    if (!exist.data) {
      message.warning(t('common.mobileNumberNotBound'))
      return
    }
    await userApi.sendSmsVerifyCode({ phone: form.phone })
    sent.value = true
    message.success(t('common.verifyCodeSendSuccessed'))
  } catch (error) {
    toastError(error, '验证码发送失败')
  } finally {
    sending.value = false
  }
}

async function submit() {
  try {
    await formRef.value.validate()
  } catch {
    return
  }
  if (!sent.value) {
    message.warning(t('common.sendVerifyCodeFirst'))
    return
  }
  loading.value = true
  try {
    await userApi.bindPhone({ phone: form.phone, code: form.code })
    message.success(t('common.bindPhoneSuccessed'))
    emit('refresh')
    close()
  } catch (error) {
    toastError(error, '绑定失败')
  } finally {
    loading.value = false
  }
}
</script>
```

## ChangePasswordModal.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/user/ChangePasswordModal.vue`
- **引用 API 模块**: `@/api/user`

```vue
<template>
  <a-modal
    :open="open"
    :title="$t('common.changePassword')"
    :width="380"
    centered
    :confirm-loading="loading"
    :ok-text="$t('common.reset')"
    @ok="submit"
    @cancel="close"
  >
    <a-form ref="formRef" :model="form" :rules="rules" layout="vertical">
      <a-form-item name="oldPassword" :label="$t('common.oldPassword')">
        <a-input-password v-model:value="form.oldPassword" :placeholder="$t('common.needOldPassword')" />
      </a-form-item>
      <a-form-item name="newPassword" :label="$t('common.newPassword')">
        <a-input-password v-model:value="form.newPassword" :placeholder="$t('common.needNewPassword')" />
      </a-form-item>
      <a-form-item name="confirmPassword" :label="$t('common.confirmPassword')">
        <a-input-password v-model:value="form.confirmPassword" :placeholder="$t('common.newPasswordAgain')" />
      </a-form-item>
    </a-form>
  </a-modal>
</template>

<script setup>
import { computed, reactive, ref, watch } from 'vue'
import userApi from '@/api/user'
import { message, toastError } from '@/utils/feedback'
import { translate as t } from '@/i18n'

const props = defineProps({
  open: { type: Boolean, default: false }
})
const emit = defineEmits(['update:open', 'refresh'])

const formRef = ref(null)
const loading = ref(false)
const form = reactive({ oldPassword: '', newPassword: '', confirmPassword: '' })

const rules = computed(() => ({
  oldPassword: [{ required: true, message: t('common.needOldPassword'), trigger: 'blur' }],
  newPassword: [{ required: true, message: t('common.needNewPassword'), trigger: 'blur' }],
  confirmPassword: [
    { required: true, message: t('common.newPasswordAgain'), trigger: 'blur' },
    {
      validator: async (_rule, value) => {
        if (value !== form.newPassword) throw new Error(t('common.passwordNotMatch'))
      },
      trigger: 'blur'
    }
  ]
}))

watch(
  () => props.open,
  (value) => {
    if (value) {
      form.oldPassword = ''
      form.newPassword = ''
      form.confirmPassword = ''
    }
  }
)

function close() {
  emit('update:open', false)
}

async function submit() {
  try {
    await formRef.value.validate()
  } catch {
    return
  }
  loading.value = true
  try {
    await userApi.updatePassword({ oldPassword: form.oldPassword, newPassword: form.newPassword })
    message.success(t('common.changePasswordSuccessed'))
    emit('refresh')
    close()
  } catch (error) {
    toastError(error, '修改失败')
  } finally {
    loading.value = false
  }
}
</script>
```

## DynamicList.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/user/DynamicList.vue`
- **引用 API 模块**: `@/api/dynamic`
- **引用子组件**: `@/components/common/CustomEmpty.vue`

```vue
<template>
  <div class="dynamic-list">
    <CustomEmpty v-if="spinning" />
    <template v-else>
      <a-empty v-if="!list.length" description="暂无动态" />
      <div v-for="(item, index) in list" :key="item.id || index">
        <div class="dynamic-item">
          <div class="dynamic-main">
            <a-avatar :size="46" :src="item.picture || defaultAvatar" />
            <span class="dynamic-user">{{ item.userName }}</span>
            <span class="dynamic-action">{{ actionText(item.type) }}</span>
            <a class="dynamic-title" @click="openTarget(item)">{{ item.title }}</a>
          </div>
          <small class="dynamic-time">{{ showtime(item.createTime) }}</small>
        </div>
        <div v-if="index !== list.length - 1" class="dynamic-gap"></div>
      </div>
      <div v-if="finish && !hasNext && list.length" class="dynamic-end">
        <a-divider style="margin-top: 0" />
        {{ $t('common.noAgain') }}
      </div>
    </template>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import { useRouter } from 'vue-router'
import CustomEmpty from '@/components/common/CustomEmpty.vue'
import dynamicApi from '@/api/dynamic'
import { showtime } from '@/utils'
import { toastError } from '@/utils/feedback'
import { translate as t } from '@/i18n'
import defaultAvatar from '@/assets/img/default_avatar.png'

const props = defineProps({
  userId: { type: [String, Number], required: true }
})
const emit = defineEmits(['total'])

const router = useRouter()
const list = ref([])
const spinning = ref(true)
const loading = ref(false)
const finish = ref(false)
const hasNext = ref(true)
const page = ref(1)

const actions = {
  writeArticle: 'dynamicWritten',
  likeArticle: 'dynamicLiked',
  likeComment: 'dynamicLiked',
  commentArticle: 'dynamicCommented',
  commentReply: 'dynamicReply',
  followUser: 'dynamicFollowed'
}

function actionText(type) {
  return actions[type] ? t(`common.${actions[type]}`) : ''
}

function openTarget(item) {
  if (item.type === 'followUser') {
    window.open(router.resolve(`/user/${item.objectId}`).href, '_blank')
    return
  }
  const hash = item.commentId ? `#reply-${item.commentId}` : ''
  window.open(router.resolve(`/detail/${item.objectId}${hash}`).href, '_blank')
}

async function fetchList(reset = true) {
  if (!reset && (loading.value || !hasNext.value)) return
  loading.value = true
  if (reset) {
    page.value = 1
    spinning.value = true
  }
  try {
    const res = await dynamicApi.getDynamicList({ currentPage: page.value, pageSize: 15, userId: props.userId })
    const rows = res.data.list || []
    list.value = reset ? rows : list.value.concat(rows)
    hasNext.value = rows.length > 0
    emit('total', res.data.total || 0)
  } catch (error) {
    hasNext.value = false
    toastError(error, '动态加载失败')
  } finally {
    loading.value = false
    spinning.value = false
    finish.value = true
  }
}

function loadMore() {
  page.value += 1
  fetchList(false)
}

defineExpose({ loadMore })

onMounted(() => fetchList(true))
</script>

<!-- <style> omitted for graph clarity -->
```

## FollowTabs.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/user/FollowTabs.vue`
- **引用 API 模块**: `@/api/user`
- **引用子组件**: `./AuthorListCard.vue`, `@/components/common/CustomEmpty.vue`

```vue
<template>
  <div class="follow-tabs">
    <a-tabs v-model:active-key="activeKey" @change="onChange">
      <a-tab-pane key="followed">
        <template #tab>{{ $t('common.followed') }} {{ followedTotal }}</template>
        <CustomEmpty v-if="followed.spinning" />
        <template v-else>
          <a-empty v-if="!followed.list.length" description="暂无关注" />
          <AuthorListCard
            v-else
            :data="followed.list"
            :finish="!followed.loading"
            :has-next="followed.hasNext"
            follow-field="toUser"
            @followed="(i) => toggleLocal('followed', i)"
          />
        </template>
      </a-tab-pane>

      <a-tab-pane key="fan">
        <template #tab>{{ $t('common.followMe') }} {{ fanTotal }}</template>
        <CustomEmpty v-if="fan.spinning" />
        <template v-else>
          <a-empty v-if="!fan.list.length" description="暂无粉丝" />
          <AuthorListCard
            v-else
            :data="fan.list"
            :finish="!fan.loading"
            :has-next="fan.hasNext"
            follow-field="fromUser"
            @followed="(i) => toggleLocal('fan', i)"
          />
        </template>
      </a-tab-pane>
    </a-tabs>
  </div>
</template>

<script setup>
import { onMounted, reactive, ref, watch } from 'vue'
import CustomEmpty from '@/components/common/CustomEmpty.vue'
import AuthorListCard from './AuthorListCard.vue'
import userApi from '@/api/user'
import { toastError } from '@/utils/feedback'

const props = defineProps({
  userId: { type: [String, Number], required: true },
  followedTotal: { type: Number, default: 0 },
  fanTotal: { type: Number, default: 0 }
})
const activeKey = ref('followed')

const followed = reactive({ list: [], page: 1, hasNext: true, loading: false, spinning: true })
const fan = reactive({ list: [], page: 1, hasNext: true, loading: false, spinning: true })

function stateOf(mode) {
  return mode === 'fan' ? fan : followed
}

async function fetchList(mode, reset = true) {
  const state = stateOf(mode)
  if (!reset && (state.loading || !state.hasNext)) return
  state.loading = true
  if (reset) {
    state.page = 1
    state.spinning = true
  }
  const params = { currentPage: state.page, pageSize: 10 }
  if (mode === 'fan') {
    params.getFan = props.userId
  } else {
    params.getBigCow = props.userId
  }
  try {
    const res = await userApi.getFollowUsers(params)
    const rows = res.data.list || []
    state.list = reset ? rows : state.list.concat(rows)
    state.hasNext = rows.length > 0
  } catch (error) {
    state.hasNext = false
    toastError(error, '列表加载失败')
  } finally {
    state.loading = false
    state.spinning = false
  }
}

function toggleLocal(mode, index) {
  const item = stateOf(mode).list[index]
  if (item) item.isFollow = !item.isFollow
}

function onChange(key) {
  if (!stateOf(key).list.length) fetchList(key, true)
}

function loadMore() {
  return fetchList(activeKey.value, false)
}

watch(
  () => props.userId,
  () => {
    fetchList('followed', true)
    fetchList('fan', true)
  }
)

defineExpose({ loadMore })

onMounted(() => {
  fetchList('followed', true)
  fetchList('fan', true)
})
</script>

<!-- <style> omitted for graph clarity -->
```

## PersonalInfoCard.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/user/PersonalInfoCard.vue`
- **引用 API 模块**: `@/api/user`
- **引用 Store**: `@/stores/app`, `@/stores/user`

```vue
<template>
  <div class="profile-card" :class="{ 'is-collapsed': app.collapsed }">
    <div class="profile-top">
      <div class="profile-left">
        <a-avatar :size="88" :src="data.picture || defaultAvatar" />
        <div class="profile-info">
          <div class="profile-name">
            <span>{{ data.name }}</span>
            <img :src="levelIcon(data.level)" alt="等级" class="level-icon" />
          </div>

          <div class="profile-line">
            <span v-if="data.position">
              <i class="iconfont icon-office"></i>
              {{ data.position }}
            </span>
            <a v-else-if="isSelf" @click="goSettings">
              <PlusOutlined />
              {{ $t('common.notJob') }}
            </a>
          </div>

          <div class="profile-line">
            <span v-if="data.intro">
              <i class="iconfont icon-intro"></i>
              {{ data.intro }}
            </span>
            <a v-else-if="isSelf" @click="goSettings">
              <PlusOutlined />
              {{ $t('common.notHobbies') }}
            </a>
          </div>
        </div>
      </div>

      <div class="profile-right">
        <div class="profile-links">
          <a-tooltip placement="left" title="GitHub（开发中...）">
            <i class="iconfont icon-GitHub disabled-icon"></i>
          </a-tooltip>
          <a-tooltip placement="right" :title="$t('common.homePage')">
            <i
              class="iconfont icon-personal-center"
              :class="{ 'disabled-icon': !data.homePage }"
              @click="openHomePage"
            ></i>
          </a-tooltip>
        </div>

        <a-button v-if="isSelf" class="edit-button" :style="{ color: app.themeColor, borderColor: app.themeColor }" @click="goSettings">
          {{ $t('common.personalEdit') }}
        </a-button>
        <template v-else-if="user.isLogin">
          <a-button v-if="!data.isFollow" class="edit-button" :style="{ color: app.themeColor, borderColor: app.themeColor }" @click="toggleFollow">
            {{ $t('common.follow') }}
          </a-button>
          <a-button v-else class="edit-button followed" @click="toggleFollow">
            {{ $t('common.haveFollowed') }}
          </a-button>
        </template>
      </div>
    </div>

    <a-divider class="profile-divider" />

    <div class="profile-bottom">
      <div class="badge-summary">
        <img src="@/assets/img/badge.svg" alt="徽章" />
        <span>{{ $t('common.getBadge') + ' ' + currentBadgeLevel }}</span>
      </div>
      <div class="badge-list">
        <a-tooltip v-for="(badge, index) in earnedBadges" :key="badge.title" placement="top" :title="badge.title">
          <img :src="badgeIcon(index + 1)" alt="徽章" class="badge-icon" @click="openBook" />
        </a-tooltip>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { useRouter } from 'vue-router'
import { PlusOutlined } from '@ant-design/icons-vue'
import userApi from '@/api/user'
import { BADGE_LEVELS, badgeIcon, badgeLevel, levelIcon } from '@/utils'
import { toastError } from '@/utils/feedback'
import { useAppStore } from '@/stores/app'
import { useUserStore } from '@/stores/user'
import defaultAvatar from '@/assets/img/default_avatar.png'

const props = defineProps({
  data: { type: Object, default: () => ({}) }
})
const emit = defineEmits(['refresh'])

const app = useAppStore()
const user = useUserStore()
const router = useRouter()

const isSelf = computed(() => user.isLogin && user.userId === props.data.id)
const currentBadgeLevel = computed(() => badgeLevel(props.data.points))
const earnedBadges = computed(() => BADGE_LEVELS.filter((item) => Number(props.data.points || 0) >= item.min))

function goSettings() {
  router.push('/settings/profile')
}

function openBook() {
  window.open(router.resolve('/book').href, '_blank')
}

function openHomePage() {
  if (props.data.homePage) {
    window.open(props.data.homePage, '_blank')
  } else if (isSelf.value) {
    goSettings()
  }
}

async function toggleFollow() {
  try {
    await userApi.updateFollowState({ toUser: props.data.id })
    emit('refresh')
  } catch (error) {
    toastError(error, '操作失败')
  }
}
</script>

<!-- <style> omitted for graph clarity -->
```

## SettingsMenu.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/user/SettingsMenu.vue`
- **引用 Store**: `@/stores/app`

```vue
<template>
  <div class="settings-menu">
    <a-menu :selected-keys="selectedKeys" :mode="app.collapsed ? 'horizontal' : 'inline'" @click="onClick">
      <a-menu-item key="profile">
        <UserOutlined />
        <span>{{ $t('common.personalInformation') }}</span>
      </a-menu-item>
      <a-menu-item key="account">
        <SettingOutlined />
        <span>{{ $t('common.accountSettings') }}</span>
      </a-menu-item>
    </a-menu>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { SettingOutlined, UserOutlined } from '@ant-design/icons-vue'
import { useAppStore } from '@/stores/app'

const app = useAppStore()
const route = useRoute()
const router = useRouter()

const selectedKeys = computed(() => [route.name === 'account' ? 'account' : 'profile'])

function onClick({ key }) {
  router.push(`/settings/${key}`)
}
</script>
```

## UserTabs.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/user/UserTabs.vue`
- **引用 API 模块**: `@/api/user`
- **引用子组件**: `./ArticleTabList.vue`, `./DynamicList.vue`, `./FollowTabs.vue`

```vue
<template>
  <div class="user-tabs">
    <a-tabs v-model:active-key="activeKey" @change="onTabChange">
      <a-tab-pane key="dynamic">
        <template #tab>
          <span class="tab-label"><i class="iconfont icon-dynamic"></i>{{ $t('common.dynamic') }}</span>
        </template>
        <DynamicList v-if="mounted.dynamic" ref="dynamicRef" :user-id="userId" @total="(n) => (dynamicTotal = n)" />
      </a-tab-pane>

      <a-tab-pane key="article">
        <template #tab>
          <span class="tab-label">
            <i class="iconfont icon-relat-article"></i>{{ $t('common.article') }} {{ articleTotal }}
          </span>
        </template>
        <ArticleTabList
          v-if="mounted.article"
          ref="articleRef"
          :user-id="userId"
          mode="personal"
          @total="(n) => (articleTotal = n)"
        />
      </a-tab-pane>

      <a-tab-pane key="follow">
        <template #tab>
          <span class="tab-label">
            <i class="iconfont icon-follow"></i>{{ $t('common.follow') }} {{ followedTotal + fanTotal }}
          </span>
        </template>
        <FollowTabs
          v-if="mounted.follow"
          ref="followRef"
          :user-id="userId"
          :followed-total="followedTotal"
          :fan-total="fanTotal"
        />
      </a-tab-pane>

      <a-tab-pane key="like">
        <template #tab>
          <span class="tab-label"><i class="iconfont icon-like"></i>{{ $t('common.like') }} {{ likeTotal }}</span>
        </template>
        <ArticleTabList
          v-if="mounted.like"
          ref="likeRef"
          :user-id="userId"
          mode="likes"
          @total="(n) => (likeTotal = n)"
        />
      </a-tab-pane>
    </a-tabs>
  </div>
</template>

<script setup>
import { onMounted, reactive, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import DynamicList from './DynamicList.vue'
import ArticleTabList from './ArticleTabList.vue'
import FollowTabs from './FollowTabs.vue'
import userApi from '@/api/user'
import { toastError } from '@/utils/feedback'
import { useInfiniteScroll } from '@/composables/useInfiniteScroll'

const props = defineProps({
  userId: { type: [String, Number], required: true }
})

const route = useRoute()
const router = useRouter()

const validTabs = ['dynamic', 'article', 'follow', 'like']
const activeKey = ref('dynamic')
const mounted = reactive({ dynamic: false, article: false, follow: false, like: false })

const dynamicRef = ref(null)
const articleRef = ref(null)
const followRef = ref(null)
const likeRef = ref(null)

const dynamicTotal = ref(0)
const articleTotal = ref(0)
const likeTotal = ref(0)
const followedTotal = ref(0)
const fanTotal = ref(0)

const loading = ref(false)

function activate(key) {
  const tab = validTabs.includes(key) ? key : 'dynamic'
  activeKey.value = tab
  mounted[tab] = true
}

async function fetchCounts() {
  try {
    const res = await userApi.getUserOperateCount({ userId: props.userId })
    articleTotal.value = res.data.articleCount || 0
    likeTotal.value = res.data.likeCount || 0
    followedTotal.value = res.data.followCount || 0
    fanTotal.value = res.data.fanCount || 0
  } catch (error) {
    toastError(error, '统计数据加载失败')
  }
}

function onTabChange(key) {
  activate(key)
  const suffix = key === 'dynamic' ? '' : `/${key}`
  router.replace(`/user/${props.userId}${suffix}`)
}

function activeRef() {
  if (activeKey.value === 'article') return articleRef.value
  if (activeKey.value === 'like') return likeRef.value
  if (activeKey.value === 'follow') return followRef.value
  return dynamicRef.value
}

// 单一滚动监听，分发给当前 tab 的列表，避免多个监听互相覆盖
useInfiniteScroll({
  hasNext: ref(true),
  loading,
  onLoadMore: () => {
    activeRef()?.loadMore?.()
  }
})

watch(
  () => route.params.userCenterTab,
  (value) => {
    const tab = validTabs.includes(value) ? value : 'dynamic'
    if (tab !== activeKey.value) activate(tab)
  }
)

onMounted(() => {
  activate(route.params.userCenterTab || 'dynamic')
  fetchCounts()
})
</script>

<!-- <style> omitted for graph clarity -->
```

# 分组：`src/components/auth/`

## AuthDialogs.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/auth/AuthDialogs.vue`
- **引用子组件**: `./EmailResetDialog.vue`, `./LoginDialog.vue`, `./MobileResetDialog.vue`, `./RegisterDialog.vue`

```vue
<template>
  <LoginDialog />
  <RegisterDialog />
  <MobileResetDialog />
  <EmailResetDialog />
</template>

<script setup>
import LoginDialog from './LoginDialog.vue'
import RegisterDialog from './RegisterDialog.vue'
import MobileResetDialog from './MobileResetDialog.vue'
import EmailResetDialog from './EmailResetDialog.vue'
</script>
```

## EmailResetDialog.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/auth/EmailResetDialog.vue`
- **引用 API 模块**: `@/api/user`
- **引用 Store**: `@/stores/user`

```vue
<template>
  <a-modal :open="user.emailResetPasswordVisible" :footer="null" :width="340" centered @cancel="close">
    <a-form ref="formRef" class="auth-form" :model="form" :rules="rules" @finish="submit">
      <h1 class="auth-title">{{ $t('common.emailResetPassword') }}</h1>

      <a-form-item name="email">
        <a-input v-model:value="form.email" size="large" :placeholder="$t('common.email')">
          <template #prefix><MailOutlined style="color: rgba(0, 0, 0, 0.25)" /></template>
        </a-input>
      </a-form-item>

      <a-form-item name="code">
        <a-input-search
          v-model:value="form.code"
          size="large"
          :placeholder="$t('common.validateCode')"
          :enter-button="$t('common.getValidateCode')"
          :loading="sending"
          @search="sendCode"
        >
          <template #prefix><SafetyCertificateOutlined style="color: rgba(0, 0, 0, 0.25)" /></template>
        </a-input-search>
      </a-form-item>

      <a-form-item name="newPassword">
        <a-input-password v-model:value="form.newPassword" size="large" :placeholder="$t('common.newPassword')">
          <template #prefix><LockOutlined style="color: rgba(0, 0, 0, 0.25)" /></template>
        </a-input-password>
      </a-form-item>

      <a-form-item class="auth-actions">
        <a-button type="primary" size="large" block html-type="submit" :loading="loading">
          {{ $t('common.saveChanges') }}
        </a-button>
        <div class="auth-switch">
          <a class="auth-link" @click="toMobile">{{ $t('common.mobileResetPassword') }}</a>
          <a class="auth-link" style="float: right" @click="toLogin">{{ $t('common.loginNow') }}</a>
        </div>
      </a-form-item>
    </a-form>
  </a-modal>
</template>

<script setup>
import { computed, reactive, ref } from 'vue'
import { LockOutlined, MailOutlined, SafetyCertificateOutlined } from '@ant-design/icons-vue'
import userApi from '@/api/user'
import { message, toastError } from '@/utils/feedback'
import { useUserStore } from '@/stores/user'
import { translate as t } from '@/i18n'

const EMAIL_REG = /^([a-z0-9A-Z]+[-|.]?)+[a-z0-9A-Z]@([a-z0-9A-Z]+(-[a-z0-9A-Z]+)?\.)+[a-zA-Z]{2,}$/

const user = useUserStore()
const formRef = ref(null)
const loading = ref(false)
const sending = ref(false)
const form = reactive({ email: '', code: '', newPassword: '' })

const rules = computed(() => ({
  email: [
    { required: true, message: t('common.pleaseInputYourEmail'), trigger: 'blur' },
    {
      validator: async (_rule, value) => {
        if (!EMAIL_REG.test(value)) throw new Error(t('common.emailInvalid'))
      },
      trigger: 'blur'
    }
  ],
  code: [{ required: true, message: t('common.needVerifyCode'), trigger: 'blur' }],
  newPassword: [{ required: true, message: t('common.pleaseInputYourNewPassword'), trigger: 'blur' }]
}))

function close() {
  user.emailResetPasswordVisible = false
}

function toMobile() {
  user.emailResetPasswordVisible = false
  user.mobileResetPasswordVisible = true
}

function toLogin() {
  user.emailResetPasswordVisible = false
  user.loginVisible = true
}

async function sendCode() {
  if (!EMAIL_REG.test(form.email)) {
    message.warning(t('common.emailInvalid'))
    return
  }
  sending.value = true
  try {
    const exist = await userApi.isEmailExist(form.email)
    if (!exist.data) {
      message.warning(t('common.emailNumberNotBound'))
      return
    }
    await userApi.sendEmailVerifyCode({ email: form.email })
    message.success(t('common.verifyCodeSendSuccessed'))
  } catch (error) {
    toastError(error, '验证码发送失败')
  } finally {
    sending.value = false
  }
}

async function submit() {
  loading.value = true
  try {
    await userApi.emailResetPassword({
      email: form.email,
      code: form.code,
      newPassword: form.newPassword
    })
    message.success(t('common.pleaseLoginAgain'))
    toLogin()
  } catch (error) {
    toastError(error, '重置失败')
  } finally {
    loading.value = false
  }
}
</script>
```

## LoginDialog.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/auth/LoginDialog.vue`
- **引用 API 模块**: `@/api/auth`
- **引用 Store**: `@/stores/user`

```vue
<template>
  <a-modal :open="user.loginVisible" :footer="null" :width="330" centered @cancel="close">
    <a-form ref="formRef" class="auth-form" :model="form" :rules="rules" @finish="submit">
      <h1 class="auth-title">{{ t('common.accountPasswordLogin') }}</h1>

      <a-form-item name="name">
        <a-input v-model:value="form.name" size="large" allow-clear :placeholder="t('common.username')">
          <template #prefix><UserOutlined style="color: rgba(0, 0, 0, 0.25)" /></template>
        </a-input>
      </a-form-item>

      <a-form-item name="password">
        <a-input-password v-model:value="form.password" size="large" :placeholder="t('common.password')">
          <template #prefix><LockOutlined style="color: rgba(0, 0, 0, 0.25)" /></template>
        </a-input-password>
      </a-form-item>

      <a-form-item class="auth-actions">
        <div class="auth-row">
          <a-checkbox v-model:checked="form.remember">{{ t('common.rememberMe') }}</a-checkbox>
          <a class="auth-link" @click="toMobileReset">{{ t('common.forgotPassword') }}</a>
        </div>
        <a-button type="primary" size="large" block html-type="submit" :loading="loading">
          {{ t('common.login') }}
        </a-button>
        <div class="auth-switch">
          Or
          <a class="auth-link" @click="toRegister">{{ t('common.registerNow') }}</a>
        </div>
      </a-form-item>
    </a-form>
  </a-modal>
</template>

<script setup>
import { computed, reactive, ref, watch } from 'vue'
import { LockOutlined, UserOutlined } from '@ant-design/icons-vue'
import authApi from '@/api/auth'
import { errorText, message } from '@/utils/feedback'
import { translate as t } from '@/i18n'
import { useUserStore } from '@/stores/user'

const REMEMBER_KEY = 'rememberUsername'
const user = useUserStore()
const formRef = ref(null)
const loading = ref(false)
const form = reactive({
  name: localStorage.getItem(REMEMBER_KEY) || '',
  password: '',
  remember: Boolean(localStorage.getItem(REMEMBER_KEY))
})

const rules = computed(() => ({
  name: [{ required: true, message: t('common.pleaseInputYourUsername'), trigger: 'blur' }],
  password: [{ required: true, message: t('common.pleaseInputYourPassword'), trigger: 'blur' }]
}))

watch(
  () => user.loginVisible,
  (visible) => {
    if (!visible && formRef.value) formRef.value.clearValidate()
  }
)

function close() {
  user.loginVisible = false
}

function toRegister() {
  user.loginVisible = false
  user.registerVisible = true
}

function toMobileReset() {
  user.loginVisible = false
  user.mobileResetPasswordVisible = true
}

async function submit() {
  loading.value = true
  try {
    await authApi.login({ name: form.name.trim(), password: form.password })
    if (form.remember) {
      localStorage.setItem(REMEMBER_KEY, form.name.trim())
    } else {
      localStorage.removeItem(REMEMBER_KEY)
    }
    message.success(t('common.loginSuccess'))
    // 登录成功后重新加载，确保各页面状态、消息数量与权限同步
    window.location.reload()
  } catch (error) {
    message.error(errorText(error, t('common.login') + '失败'))
  } finally {
    loading.value = false
  }
}
</script>
```

## MobileResetDialog.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/auth/MobileResetDialog.vue`
- **引用 API 模块**: `@/api/user`
- **引用 Store**: `@/stores/user`

```vue
<template>
  <a-modal :open="user.mobileResetPasswordVisible" :footer="null" :width="340" centered @cancel="close">
    <a-form ref="formRef" class="auth-form" :model="form" :rules="rules" @finish="submit">
      <h1 class="auth-title">{{ $t('common.mobileResetPassword') }}</h1>

      <a-form-item name="phone">
        <a-input v-model:value="form.phone" size="large" :placeholder="$t('common.phone')">
          <template #prefix><PhoneOutlined style="color: rgba(0, 0, 0, 0.25)" /></template>
        </a-input>
      </a-form-item>

      <a-form-item name="code">
        <a-input-search
          v-model:value="form.code"
          size="large"
          :placeholder="$t('common.validateCode')"
          :enter-button="$t('common.getValidateCode')"
          :loading="sending"
          @search="sendCode"
        >
          <template #prefix><SafetyCertificateOutlined style="color: rgba(0, 0, 0, 0.25)" /></template>
        </a-input-search>
      </a-form-item>

      <a-form-item name="newPassword">
        <a-input-password v-model:value="form.newPassword" size="large" :placeholder="$t('common.newPassword')">
          <template #prefix><LockOutlined style="color: rgba(0, 0, 0, 0.25)" /></template>
        </a-input-password>
      </a-form-item>

      <a-form-item class="auth-actions">
        <a-button type="primary" size="large" block html-type="submit" :loading="loading">
          {{ $t('common.saveChanges') }}
        </a-button>
        <div class="auth-switch">
          <a class="auth-link" @click="toEmail">{{ $t('common.emailResetPassword') }}</a>
          <a class="auth-link" style="float: right" @click="toLogin">{{ $t('common.loginNow') }}</a>
        </div>
      </a-form-item>
    </a-form>
  </a-modal>
</template>

<script setup>
import { computed, reactive, ref } from 'vue'
import { LockOutlined, PhoneOutlined, SafetyCertificateOutlined } from '@ant-design/icons-vue'
import userApi from '@/api/user'
import { message, toastError } from '@/utils/feedback'
import { useUserStore } from '@/stores/user'
import { translate as t } from '@/i18n'

const PHONE_REG = /^1[3-9]\d{9}$/

const user = useUserStore()
const formRef = ref(null)
const loading = ref(false)
const sending = ref(false)
const form = reactive({ phone: '', code: '', newPassword: '' })

const rules = computed(() => ({
  phone: [
    { required: true, message: t('common.pleaseInputYourPhone'), trigger: 'blur' },
    {
      validator: async (_rule, value) => {
        if (!PHONE_REG.test(value)) throw new Error(t('common.phoneInvalid'))
      },
      trigger: 'blur'
    }
  ],
  code: [{ required: true, message: t('common.needVerifyCode'), trigger: 'blur' }],
  newPassword: [{ required: true, message: t('common.pleaseInputYourNewPassword'), trigger: 'blur' }]
}))

function close() {
  user.mobileResetPasswordVisible = false
}

function toEmail() {
  user.mobileResetPasswordVisible = false
  user.emailResetPasswordVisible = true
}

function toLogin() {
  user.mobileResetPasswordVisible = false
  user.loginVisible = true
}

async function sendCode() {
  if (!PHONE_REG.test(form.phone)) {
    message.warning(t('common.phoneInvalid'))
    return
  }
  sending.value = true
  try {
    const exist = await userApi.isPhoneExist(form.phone)
    if (!exist.data) {
      message.warning(t('common.mobileNumberNotBound'))
      return
    }
    await userApi.sendSmsVerifyCode({ phone: form.phone })
    message.success(t('common.verifyCodeSendSuccessed'))
  } catch (error) {
    toastError(error, '验证码发送失败')
  } finally {
    sending.value = false
  }
}

async function submit() {
  loading.value = true
  try {
    await userApi.phoneResetPassword({
      phone: form.phone,
      code: form.code,
      newPassword: form.newPassword
    })
    message.success(t('common.pleaseLoginAgain'))
    toLogin()
  } catch (error) {
    toastError(error, '重置失败')
  } finally {
    loading.value = false
  }
}
</script>
```

## RegisterDialog.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/auth/RegisterDialog.vue`
- **引用 API 模块**: `@/api/auth`, `@/api/user`
- **引用 Store**: `@/stores/app`, `@/stores/user`

```vue
<template>
  <a-modal :open="user.registerVisible" :footer="null" :width="340" centered @cancel="close">
    <a-form ref="formRef" class="auth-form" :model="form" :rules="rules" @finish="submit">
      <h1 class="auth-title">{{ t('common.userRegister') }}</h1>

      <a-form-item name="username" has-feedback>
        <a-input
          v-model:value="form.username"
          size="large"
          autocomplete="off"
          :maxlength="app.userMaxLength"
          :placeholder="t('common.pleaseInputYourUsername')"
          @change="syncCounter"
        >
          <template #prefix><UserOutlined style="color: rgba(0, 0, 0, 0.25)" /></template>
          <template #suffix>
            <span class="auth-counter">{{ form.username.length }}/{{ app.userMaxLength }}</span>
          </template>
        </a-input>
      </a-form-item>

      <a-form-item name="password" has-feedback>
        <a-input-password v-model:value="form.password" size="large" autocomplete="off" :placeholder="t('common.password')">
          <template #prefix><LockOutlined style="color: rgba(0, 0, 0, 0.25)" /></template>
        </a-input-password>
      </a-form-item>

      <a-form-item name="confirmPassword" has-feedback>
        <a-input-password
          v-model:value="form.confirmPassword"
          size="large"
          autocomplete="off"
          :placeholder="t('common.confirmPassword')"
        >
          <template #prefix><LockOutlined style="color: rgba(0, 0, 0, 0.25)" /></template>
        </a-input-password>
      </a-form-item>

      <a-form-item class="auth-actions">
        <a-button type="primary" size="large" block html-type="submit" :loading="loading">
          {{ t('common.register') }}
        </a-button>
        <div class="auth-switch">
          Or
          <a class="auth-link" @click="toLogin">{{ t('common.loginNow') }}</a>
        </div>
      </a-form-item>
    </a-form>
  </a-modal>
</template>

<script setup>
import { computed, reactive, ref } from 'vue'
import { LockOutlined, UserOutlined } from '@ant-design/icons-vue'
import authApi from '@/api/auth'
import userApi from '@/api/user'
import { errorText, message } from '@/utils/feedback'
import { translate as t } from '@/i18n'
import { useAppStore } from '@/stores/app'
import { useUserStore } from '@/stores/user'

const app = useAppStore()
const user = useUserStore()
const formRef = ref(null)
const loading = ref(false)
const form = reactive({
  username: '',
  password: '',
  confirmPassword: ''
})

function syncCounter() {
  // 仅用于触发视图更新（长度由 form.username 派生）
}

const rules = computed(() => ({
  username: [
    {
      required: true,
      validator: async (_rule, value) => {
        if (!value) throw new Error(t('common.pleaseInputYourUsername'))
        try {
          await userApi.isValidUser({ username: value })
        } catch (error) {
          throw new Error(errorText(error, t('common.pleaseInputYourUsername')), { cause: error })
        }
      },
      trigger: 'blur'
    }
  ],
  password: [{ required: true, message: t('common.pleaseInputYourPassword'), trigger: 'blur' }],
  confirmPassword: [
    {
      required: true,
      validator: async (_rule, value) => {
        if (!value) throw new Error(t('common.pleaseInputYourPassword'))
        if (value !== form.password) throw new Error(t('common.passwordNotMatch'))
      },
      trigger: 'blur'
    }
  ]
}))

function close() {
  user.registerVisible = false
}

function toLogin() {
  user.registerVisible = false
  user.loginVisible = true
}

async function submit() {
  loading.value = true
  try {
    await authApi.register({ name: form.username.trim(), password: form.password })
    message.success(t('common.registerSuccess'))
    window.location.reload()
  } catch (error) {
    message.error(errorText(error, t('common.register') + '失败'))
  } finally {
    loading.value = false
  }
}
</script>
```

# 分组：`src/components/label/`

## LabelFormModal.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/label/LabelFormModal.vue`
- **引用 API 模块**: `@/api/label`
- **引用子组件**: `@/components/common/LogoUploader.vue`

```vue
<template>
  <a-modal
    :open="open"
    :title="isEdit ? $t('common.labelEdit') : $t('common.labelAdd')"
    :width="480"
    centered
    :confirm-loading="submitting"
    :ok-text="$t('common.sureAndAdd')"
    @ok="submit"
    @cancel="close"
  >
    <a-form ref="formRef" :model="form" :rules="rules" :label-col="{ span: 5 }" :wrapper-col="{ span: 17 }">
      <a-form-item name="labelName" :label="$t('common.labelName')">
        <a-input v-model:value="form.labelName" :placeholder="$t('common.pleaseLabel')" :maxlength="20" />
      </a-form-item>
      <a-form-item :label="$t('common.labelLogo')">
        <LogoUploader v-model:url="form.logo" :uploader="labelApi.uploadLabelLogo" />
      </a-form-item>
    </a-form>
  </a-modal>
</template>

<script setup>
import { computed, reactive, ref, watch } from 'vue'
import LogoUploader from '@/components/common/LogoUploader.vue'
import labelApi from '@/api/label'
import { message, toastError } from '@/utils/feedback'
import { translate as t } from '@/i18n'

const props = defineProps({
  open: { type: Boolean, default: false },
  // 传入待编辑的标签，为空表示新增
  label: { type: Object, default: null }
})
const emit = defineEmits(['update:open', 'saved'])

const formRef = ref(null)
const submitting = ref(false)
const form = reactive({ labelName: '', logo: '' })

const isEdit = computed(() => Boolean(props.label && props.label.id))
const rules = computed(() => ({
  labelName: [{ required: true, message: t('common.pleaseLabel'), trigger: 'blur' }]
}))

watch(
  () => props.open,
  (value) => {
    if (!value) return
    form.labelName = props.label?.labelName || ''
    form.logo = props.label?.logo || ''
  }
)

function close() {
  emit('update:open', false)
}

async function submit() {
  try {
    await formRef.value.validate()
  } catch {
    return
  }
  if (!form.logo) {
    message.warning('请上传标签 Logo')
    return
  }
  submitting.value = true
  try {
    const data = { labelName: form.labelName.trim(), logo: form.logo }
    if (isEdit.value) {
      data.id = props.label.id
      await labelApi.update(data)
    } else {
      await labelApi.create(data)
    }
    message.success(isEdit.value ? '标签更新成功' : '标签添加成功')
    emit('saved')
    close()
  } catch (error) {
    toastError(error, isEdit.value ? '更新失败' : '添加失败')
  } finally {
    submitting.value = false
  }
}
</script>
```

## LabelGrid.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/label/LabelGrid.vue`
- **引用 Store**: `@/stores/user`

```vue
<template>
  <div class="label-grid">
    <a-empty v-if="!data.length" description="暂无标签" />
    <div v-for="item in data" :key="item.id" class="label-card">
      <a-avatar :size="60" :src="item.logo" shape="square" class="label-logo" @click="openLabel(item.id)" />
      <div class="label-name" @click="openLabel(item.id)">{{ item.labelName }}</div>
      <div class="label-count">{{ item.articleUseCount }} {{ $t('common.article') }}</div>

      <a-dropdown v-if="user.isManage" :trigger="['click']" placement="bottom">
        <EllipsisOutlined class="label-more" />
        <template #overlay>
          <a-menu>
            <a-menu-item key="edit" @click="emit('edit', item)">{{ $t('common.edit') }}</a-menu-item>
            <a-menu-item key="delete" @click="emit('delete', item)">
              <span style="color: red">{{ $t('common.delete') }}</span>
            </a-menu-item>
          </a-menu>
        </template>
      </a-dropdown>
    </div>
  </div>
</template>

<script setup>
import { useRouter } from 'vue-router'
import { EllipsisOutlined } from '@ant-design/icons-vue'
import { useUserStore } from '@/stores/user'

defineProps({
  data: { type: Array, default: () => [] }
})
const emit = defineEmits(['edit', 'delete'])

const user = useUserStore()
const router = useRouter()

function openLabel(id) {
  window.open(router.resolve(`/label/${id}`).href, '_blank')
}
</script>

<!-- <style> omitted for graph clarity -->
```

# 分组：`src/components/resource/`

## ResourceFormModal.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/resource/ResourceFormModal.vue`
- **引用 API 模块**: `@/api/resource`
- **引用子组件**: `@/components/common/LogoUploader.vue`

```vue
<template>
  <a-modal
    :open="open"
    :title="isEdit ? $t('common.resourceEdit') : $t('common.resourceAdd')"
    :width="520"
    centered
    :confirm-loading="submitting"
    :ok-text="$t('common.sureAndAdd')"
    @ok="submit"
    @cancel="close"
  >
    <a-form ref="formRef" :model="form" :rules="rules" :label-col="{ span: 5 }" :wrapper-col="{ span: 17 }">
      <a-form-item name="resourceName" :label="$t('common.resourceName')">
        <a-input v-model:value="form.resourceName" :placeholder="$t('common.pleaseResource')" :maxlength="50" />
      </a-form-item>
      <a-form-item name="category" :label="$t('common.resourceCategory')">
        <a-input v-model:value="form.category" :placeholder="$t('common.pleaseCategory')" :maxlength="20" />
      </a-form-item>
      <a-form-item name="desc" :label="$t('common.resourceDesc')">
        <a-input v-model:value="form.desc" :placeholder="$t('common.pleaseDesc')" :maxlength="100" />
      </a-form-item>
      <a-form-item name="link" :label="$t('common.resourceLink')">
        <a-input v-model:value="form.link" :placeholder="$t('common.pleaseLink')" :maxlength="200" />
      </a-form-item>
      <a-form-item :label="$t('common.resourceLogo')">
        <LogoUploader v-model:url="form.logo" :uploader="resourceApi.uploadResourceLogo" />
      </a-form-item>
    </a-form>
  </a-modal>
</template>

<script setup>
import { computed, reactive, ref, watch } from 'vue'
import LogoUploader from '@/components/common/LogoUploader.vue'
import resourceApi from '@/api/resource'
import { message, toastError } from '@/utils/feedback'
import { translate as t } from '@/i18n'

const props = defineProps({
  open: { type: Boolean, default: false },
  resource: { type: Object, default: null }
})
const emit = defineEmits(['update:open', 'saved'])

const formRef = ref(null)
const submitting = ref(false)
const form = reactive({ resourceName: '', category: '', desc: '', link: '', logo: '' })

const isEdit = computed(() => Boolean(props.resource && props.resource.id))
const rules = computed(() => ({
  resourceName: [{ required: true, message: t('common.pleaseResource'), trigger: 'blur' }],
  category: [{ required: true, message: t('common.pleaseCategory'), trigger: 'blur' }],
  desc: [{ required: true, message: t('common.pleaseDesc'), trigger: 'blur' }],
  link: [{ required: true, message: t('common.pleaseLink'), trigger: 'blur' }]
}))

watch(
  () => props.open,
  (value) => {
    if (!value) return
    form.resourceName = props.resource?.resourceName || ''
    form.category = props.resource?.category || ''
    form.desc = props.resource?.desc || ''
    form.link = props.resource?.link || ''
    form.logo = props.resource?.logo || ''
  }
)

function close() {
  emit('update:open', false)
}

async function submit() {
  try {
    await formRef.value.validate()
  } catch {
    return
  }
  if (!form.logo) {
    message.warning('请上传资源 Logo')
    return
  }
  submitting.value = true
  try {
    const data = {
      resourceName: form.resourceName.trim(),
      category: form.category.trim(),
      desc: form.desc.trim(),
      link: form.link.trim(),
      logo: form.logo
    }
    if (isEdit.value) {
      data.id = props.resource.id
      await resourceApi.update(data)
    } else {
      await resourceApi.create(data)
    }
    message.success(isEdit.value ? '更新成功' : '添加成功')
    emit('saved')
    close()
  } catch (error) {
    toastError(error, isEdit.value ? '更新失败' : '添加失败')
  } finally {
    submitting.value = false
  }
}
</script>
```

## ResourceGrid.vue

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/components/resource/ResourceGrid.vue`
- **引用 Store**: `@/stores/user`

```vue
<template>
  <div class="resource-grid">
    <a-empty v-if="!data.length" description="暂无资源" />
    <div v-for="item in data" :key="item.id" class="resource-card" @click="openExternal(item.link)">
      <div class="resource-head">
        <a-avatar :size="36" :src="item.logo" shape="square" />
        <div class="resource-name">{{ item.resourceName }}</div>
      </div>
      <div class="resource-desc">{{ item.desc }}</div>

      <a-dropdown v-if="user.isManage" :trigger="['click']" placement="bottom">
        <EllipsisOutlined class="resource-more" @click.stop />
        <template #overlay>
          <a-menu>
            <a-menu-item key="edit" @click="emit('edit', item)">{{ $t('common.edit') }}</a-menu-item>
            <a-menu-item key="delete" @click="emit('delete', item)">
              <span style="color: red">{{ $t('common.delete') }}</span>
            </a-menu-item>
          </a-menu>
        </template>
      </a-dropdown>
    </div>
  </div>
</template>

<script setup>
import { EllipsisOutlined } from '@ant-design/icons-vue'
import { useUserStore } from '@/stores/user'

defineProps({
  data: { type: Array, default: () => [] }
})
const emit = defineEmits(['edit', 'delete'])
const user = useUserStore()

function openExternal(link) {
  if (link) window.open(link, '_blank')
}
</script>

<!-- <style> omitted for graph clarity -->
```

