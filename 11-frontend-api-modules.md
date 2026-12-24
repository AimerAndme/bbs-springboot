# bbs-vue3-ui 前端 API 调用模块（前后端接口桥梁）

> 本文件收录 `bbs-vue3-ui/src/api/` 下全部 Axios 封装与业务 API 调用模块。每个调用路径均对应后端 `bbs-springboot` 的 `bbs-rest` HTTP 接口（`api_endpoint`）。

## article.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/api/article.js`

```js
import request from './request'

export default {
  // 文章列表
  getArticleList(params) {
    return request.get('/api/bbs/article/getList', { params })
  },
  // 个人发布的文章
  getPersonalArticles(params) {
    return request.get('/api/bbs/article/getPersonalArticles', { params })
  },
  // 待审核文章
  getPendingReviewArticles(params) {
    return request.get('/api/bbs/article/getPendingReviewArticles', { params })
  },
  // 已禁用文章
  getDisabledArticles(params) {
    return request.get('/api/bbs/article/getDisabledArticles', { params })
  },
  // 修改审批状态
  updateState(data) {
    return request.post('/api/bbs/article/updateState', data)
  },
  // 点赞过的文章
  getLikesArticle(params) {
    return request.get('/api/bbs/article/getLikesArticle', { params })
  },
  // 文章/评论/访问总数
  getArticleCommentVisitTotal() {
    return request.get('/api/bbs/article/getArticleCommentVisitTotal')
  },
  // 上传正文图片
  uploadPicture(data) {
    return request.post('/api/bbs/article/uploadPicture', data)
  },
  // 新建文章
  create(data) {
    return request.post('/api/bbs/article/create', data)
  },
  // 更新文章
  update(data) {
    return request.post('/api/bbs/article/update', data)
  },
  // 文章详情
  getById(params) {
    return request.get('/api/bbs/article/getById', { params })
  },
  // 文章统计（点赞数、评论数、是否点赞）
  getCountById(params) {
    return request.get('/api/bbs/article/getCountById', { params })
  },
  // 置顶 / 取消置顶
  articleTop(params) {
    return request.get('/api/bbs/article/articleTop', { params })
  },
  // 删除文章
  remove(id) {
    return request.post(`/api/bbs/article/delete/${id}`)
  },
  // 审核数据量
  getArticleCheckCount(params) {
    return request.get('/api/bbs/article/getArticleCheckCount', { params })
  }
}
```

## auth.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/api/auth.js`

```js
import request from './request'

export default {
  // 注册
  register(data) {
    return request.post('/api/bbs/sso/register', data)
  },
  // 登录
  login(data) {
    return request.post('/api/bbs/sso/login', data)
  },
  // 退出登录
  logout() {
    return request.get('/api/bbs/sso/logout')
  }
}
```

## carousel.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/api/carousel.js`

```js
import request from './request'

export default {
  // 首页轮播图
  getCarouselList() {
    return request.get('/api/bbs/carousel/getList')
  }
}
```

## comment.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/api/comment.js`

```js
import request from './request'

export default {
  // 文章评论列表
  getCommentByArticleId(params) {
    return request.get('/api/bbs/comment/getCommentByArticleId', { params })
  },
  // 最新评论
  getLatestComment(params) {
    return request.get('/api/bbs/comment/getLatestComment', { params })
  },
  // 发表评论
  create(data) {
    return request.post('/api/bbs/comment/create', data)
  },
  // 删除评论
  remove(id) {
    return request.post(`/api/bbs/comment/delete/${id}`)
  }
}
```

## dynamic.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/api/dynamic.js`

```js
import request from './request'

export default {
  // 用户动态
  getDynamicList(params) {
    return request.get('/api/bbs/dynamic/getList', { params })
  }
}
```

## label.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/api/label.js`

```js
import request from './request'

export default {
  // 标签列表
  getLabelList(params) {
    return request.get('/api/bbs/label/getList', { params })
  },
  // 上传标签 logo
  uploadLabelLogo(data) {
    return request.post('/api/bbs/label/uploadLabelLogo', data)
  },
  // 新增标签
  create(data) {
    return request.post('/api/bbs/label/create', data)
  },
  // 更新标签
  update(data) {
    return request.post('/api/bbs/label/update', data)
  },
  // 删除标签
  remove(id) {
    return request.post(`/api/bbs/label/delete/${id}`)
  }
}
```

## message.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/api/message.js`

```js
import request from './request'

export default {
  // 通知列表（type：1 系统通知，0 任务提醒）
  getMessageList(params) {
    return request.get('/api/bbs/notify/getList', { params })
  },
  // 全部已读
  makeAllRead(params) {
    return request.post('/api/bbs/notify/haveRead', null, { params })
  },
  // 标记单条已读
  markRead(data) {
    return request.post('/api/bbs/notify/markRead', data)
  }
}
```

## request.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/api/request.js`
- **引用 Store**: `@/stores/user`

```js
import axios from 'axios'
import { useUserStore } from '@/stores/user'

/**
 * 统一请求实例
 * 后端约定：HTTP 200 且响应体 code === 0 表示成功，其余情况 code 为业务错误码，
 * code === 302 表示未登录（需要弹出登录框）。
 */
const request = axios.create({
  baseURL: import.meta.env.VITE_API_BASE || '',
  timeout: 20000,
  withCredentials: true
})

function handleUnauthorized() {
  const user = useUserStore()
  user.isLogin = false
  user.loginVisible = true
}

request.interceptors.request.use(
  (config) => config,
  (error) => Promise.reject(error)
)

request.interceptors.response.use(
  (response) => {
    const user = useUserStore()
    const { headers, config, data: body } = response

    // 后端在响应头回传头像、未读消息数量，用于全局状态同步
    if (headers['x-user-picture']) user.picture = headers['x-user-picture']
    if (headers['x-system-notify-count'] !== undefined) {
      user.systemNotifyCount = Number(headers['x-system-notify-count'])
    }
    if (headers['x-task-notify-count'] !== undefined) {
      user.taskNotifyCount = Number(headers['x-task-notify-count'])
    }

    if (!body) {
      return Promise.reject({ code: -1, desc: '服务响应异常，请稍后重试' })
    }
    if (body.code === 0) {
      return body
    }
    // 权限接口的 302 属于「未登录」的正常返回，交给调用方处理
    if (body.code === 302 && !String(config.url).includes('/user/getCurrentUserRights')) {
      handleUnauthorized()
    }
    return Promise.reject(body)
  },
  (error) => {
    if (error.response) {
      const body = error.response.data
      if (body && body.code === 302) {
        handleUnauthorized()
      }
      return Promise.reject(body && body.desc ? body : { code: error.response.status, desc: `请求失败（${error.response.status}）` })
    }
    if (error.code === 'ECONNABORTED') {
      return Promise.reject({ code: -1, desc: '请求超时，请稍后重试' })
    }
    return Promise.reject({ code: -1, desc: '网络异常，请检查网络或后端服务是否正常' })
  }
)

/** 从异常对象中取出可展示给用户的文案 */
export function errorText(error, fallback = '操作失败') {
  return (error && error.desc) || fallback
}

export default request
```

## resource.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/api/resource.js`

```js
import request from './request'

export default {
  // 资源导航列表
  getResourceList(params) {
    return request.get('/api/bbs/resource/getList', { params })
  },
  // 资源分类
  getCategorys() {
    return request.get('/api/bbs/resource/getCategorys')
  },
  // 上传资源 logo
  uploadResourceLogo(data) {
    return request.post('/api/bbs/resource/uploadResourceLogo', data)
  },
  // 新增资源
  create(data) {
    return request.post('/api/bbs/resource/create', data)
  },
  // 更新资源
  update(data) {
    return request.post('/api/bbs/resource/update', data)
  },
  // 删除资源
  remove(id) {
    return request.post(`/api/bbs/resource/delete/${id}`)
  }
}
```

## user.js

- **所属仓库/模块**: `bbs-vue3-ui`
- **文件路径**: `bbs-vue3-ui/src/api/user.js`

```js
import request from './request'

export default {
  // 当前用户权限
  getCurrentUserAccess() {
    return request.get('/api/bbs/user/getCurrentUserRights')
  },
  // 评论点赞 / 取消点赞
  updateLikeCommentState(params) {
    return request.get('/api/bbs/user/updateLikeCommentState', { params })
  },
  // 文章点赞 / 取消点赞
  updateLikeState(params) {
    return request.get('/api/bbs/user/updateLikeState', { params })
  },
  // 热门作者列表
  getHotAuthorsList(params) {
    return request.get('/api/bbs/user/getHotAuthorsList', { params })
  },
  // 关注 / 粉丝列表
  getFollowUsers(params) {
    return request.get('/api/bbs/user/getFollowUsers', { params })
  },
  // 用户信息
  getUserInfo(params) {
    return request.get('/api/bbs/user/getUserInfo', { params })
  },
  // 关注 / 粉丝数量
  getFollowCount(params) {
    return request.get('/api/bbs/user/getFollowCount', { params })
  },
  // 关注 / 取关
  updateFollowState(params) {
    return request.get('/api/bbs/user/updateFollowState', { params })
  },
  // 上传头像
  uploadUserPicture(data, onUploadProgress) {
    return request.post('/api/bbs/user/uploadUserPicture', data, { onUploadProgress })
  },
  // 更新用户基本信息
  updateUserBasicInfo(data) {
    return request.post('/api/bbs/user/updateUserBasicInfo', data)
  },
  // 发送短信验证码
  sendSmsVerifyCode(params) {
    return request.get('/api/bbs/user/sendSmsVerifyCode', { params })
  },
  // 发送邮件验证码
  sendEmailVerifyCode(params) {
    return request.get('/api/bbs/user/sendEmailVerifyCode', { params })
  },
  // 绑定 / 解绑手机
  bindPhone(data) {
    return request.post('/api/bbs/user/bindPhone', data)
  },
  untiePhone() {
    return request.post('/api/bbs/user/untiePhone')
  },
  // 绑定 / 解绑邮箱
  bindEmail(data) {
    return request.post('/api/bbs/user/bindEmail', data)
  },
  untieEmail() {
    return request.post('/api/bbs/user/untieEmail')
  },
  // 修改密码
  updatePassword(data) {
    return request.post('/api/bbs/user/updatePassword', data)
  },
  // 邮箱 / 手机 / 用户名判重
  isValidEmail(params) {
    return request.get('/api/bbs/user/isValidEmail', { params })
  },
  isValidPhone(params) {
    return request.get('/api/bbs/user/isValidPhone', { params })
  },
  isValidUser(params) {
    return request.get('/api/bbs/user/isValidUser', { params })
  },
  // 手机 / 邮箱是否已绑定
  isPhoneExist(phone) {
    return request.post(`/api/bbs/user/isPhoneExist/${phone}`)
  },
  isEmailExist(email) {
    return request.post(`/api/bbs/user/isEmailExist/${email}`)
  },
  // 重置密码
  phoneResetPassword(data) {
    return request.post('/api/bbs/user/phoneResetPassword', data)
  },
  emailResetPassword(data) {
    return request.post('/api/bbs/user/emailResetPassword', data)
  },
  // 用户操作数量（文章、关注、点赞等）
  getUserOperateCount(params) {
    return request.get('/api/bbs/user/getUserOperateCount', { params })
  }
}
```

