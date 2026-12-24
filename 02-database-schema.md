# 数据库表结构（MySQL & MongoDB）

- **MySQL DDL 源文件**: `db/open_bbs.sql`
- **MongoDB 初始化脚本**: `db/bbs_navicat_mongodb.js`

## 一、MySQL 表清单与模块/Mapper 对应关系

| 表名 | 所属模块 | 对应 PO 类 | 对应 Mapper | 备注 |
|---|---|---|---|---|
| `fs_article` | `bbs-article` | `ArticlePo` | `ArticlePoMapper / ArticlePoExMapper` | 文章主表 |
| `fs_article_label` | `bbs-article` | `ArticleLabelPo` | `ArticleLabelPoMapper / ArticleLabelPoExMapper` | 文章-标签关联表 |
| `fs_comment` | `bbs-article` | `CommentPo` | `CommentPoMapper / CommentPoExMapper` | 评论表 |
| `fs_label` | `bbs-article` | `LabelPo` | `LabelPoMapper` | 标签表 |
| `fs_resource_navigate` | `bbs-article` | `ResourceNavigatePo` | `ResourceNavigatePoMapper` | 资源导航表 |
| `fs_slideshow` | `bbs-article` | `SlideshowPo` | `SlideshowPoMapper` | 轮播图表 |
| `fs_dynamic` | `bbs-user` | `DynamicPo` | `DynamicPoMapper` | 用户动态表 |
| `fs_follow` | `bbs-user` | `FollowPo` | `FollowPoMapper` | 用户关注表 |
| `fs_like` | `bbs-user` | `LikePo` | `LikePoMapper / LikePoExMapper` | 文章点赞表 |
| `fs_comment_like` | `bbs-user` | `LikeCommentPo` | `LikeCommentPoMapper / LikeCommentPoExMapper` | 评论点赞表 |
| `fs_user_level` | `bbs-user` | `UserLevelPo` | `UserLevelPoMapper` | 用户等级积分表 |
| `fs_album` | `db` | `—` | `—` | 相册表（DDL 存在） |
| `fs_course` | `db` | `—` | `—` | 课程表（DDL 存在） |

## 二、MySQL 完整建表 DDL（来自 `db/open_bbs.sql`）

### 表 `fs_album`

```sql
CREATE TABLE `fs_album`  (
  `id` int NOT NULL AUTO_INCREMENT COMMENT '相册编号',
  `pre_id` int NULL DEFAULT NULL COMMENT '前置相册id',
  `name` varchar(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '相册名称',
  `desc` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL COMMENT '说明',
  `photo` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '照片',
  `state` tinyint(1) NULL DEFAULT 1 COMMENT '状态(0禁用,1启用)',
  `is_deleted` tinyint(1) NULL DEFAULT NULL COMMENT '逻辑删除(0正常,1删除)',
  `create_user` bigint NULL DEFAULT NULL COMMENT '创建用户id',
  `update_user` bigint NULL DEFAULT NULL COMMENT '更新用户id',
  `create_time` datetime NULL DEFAULT NULL COMMENT '创建时间',
  `update_time` datetime NULL DEFAULT NULL COMMENT '更新时间',
  PRIMARY KEY (`id`) USING BTREE
) ENGINE = InnoDB CHARACTER SET = utf8mb4 COLLATE = utf8mb4_general_ci COMMENT = '相册' ROW_FORMAT = DYNAMIC;
```

### 表 `fs_article`

```sql
CREATE TABLE `fs_article`  (
  `id` int NOT NULL AUTO_INCREMENT COMMENT '文章编号',
  `title_map` varchar(120) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '题图',
  `title` varchar(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '文章标题',
  `content` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL COMMENT '文章内容',
  `state` tinyint(1) NULL DEFAULT 1 COMMENT '状态(0禁用,1启用)',
  `pv` int NULL DEFAULT 0 COMMENT '文章浏览量',
  `top` int NULL DEFAULT NULL COMMENT '置顶（数字越大越置顶）',
  `is_deleted` tinyint(1) NULL DEFAULT NULL COMMENT '逻辑删除(0正常,1删除)',
  `create_user` bigint NULL DEFAULT NULL COMMENT '创建用户id',
  `update_user` bigint NULL DEFAULT NULL COMMENT '更新用户id',
  `create_time` datetime NULL DEFAULT NULL COMMENT '创建时间',
  `update_time` datetime NULL DEFAULT NULL COMMENT '更新时间',
  PRIMARY KEY (`id`) USING BTREE
) ENGINE = InnoDB AUTO_INCREMENT = 42 CHARACTER SET = utf8mb4 COLLATE = utf8mb4_general_ci COMMENT = '文章' ROW_FORMAT = DYNAMIC;
```

### 表 `fs_article_label`

```sql
CREATE TABLE `fs_article_label`  (
  `id` int NOT NULL AUTO_INCREMENT COMMENT '文章标签编号',
  `article_id` int NULL DEFAULT NULL COMMENT '文章id',
  `label_id` int NULL DEFAULT NULL COMMENT '标签id',
  `is_deleted` tinyint(1) NULL DEFAULT NULL COMMENT '逻辑删除(0正常,1删除)',
  `create_user` bigint NULL DEFAULT NULL COMMENT '创建用户id',
  `update_user` bigint NULL DEFAULT NULL COMMENT '更新用户id',
  `create_time` datetime NULL DEFAULT NULL COMMENT '创建时间',
  `update_time` datetime NULL DEFAULT NULL COMMENT '更新时间',
  PRIMARY KEY (`id`) USING BTREE
) ENGINE = InnoDB AUTO_INCREMENT = 38 CHARACTER SET = utf8mb4 COLLATE = utf8mb4_general_ci COMMENT = '文章标签' ROW_FORMAT = DYNAMIC;
```

### 表 `fs_comment`

```sql
CREATE TABLE `fs_comment`  (
  `id` int NOT NULL AUTO_INCREMENT COMMENT '评论编号',
  `pre_id` int NULL DEFAULT NULL COMMENT '父评论id',
  `content` text CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL COMMENT '评论内容',
  `article_id` int(11) UNSIGNED ZEROFILL NULL DEFAULT NULL COMMENT '被评论帖子id',
  `state` tinyint(1) NULL DEFAULT 1 COMMENT '状态(0禁用,1启用)',
  `is_deleted` tinyint(1) NULL DEFAULT NULL COMMENT '逻辑删除(0正常,1删除)',
  `comment_user` bigint NULL DEFAULT NULL COMMENT '评论用户id',
  `create_time` datetime NULL DEFAULT NULL COMMENT '创建时间',
  `update_time` datetime NULL DEFAULT NULL COMMENT '更新时间',
  PRIMARY KEY (`id`) USING BTREE
) ENGINE = InnoDB AUTO_INCREMENT = 25 CHARACTER SET = utf8mb4 COLLATE = utf8mb4_general_ci COMMENT = '评论' ROW_FORMAT = DYNAMIC;
```

### 表 `fs_comment_like`

```sql
CREATE TABLE `fs_comment_like`  (
  `id` int NOT NULL AUTO_INCREMENT COMMENT '评论点赞编号',
  `comment_id` int NULL DEFAULT NULL COMMENT '评论id',
  `state` tinyint(1) NULL DEFAULT 1 COMMENT '状态(0取消,1点赞)',
  `like_user` bigint NULL DEFAULT NULL COMMENT '评论点赞用户id',
  `create_time` datetime NULL DEFAULT NULL COMMENT '创建时间',
  `update_time` datetime NULL DEFAULT NULL COMMENT '更新时间',
  PRIMARY KEY (`id`) USING BTREE
) ENGINE = InnoDB AUTO_INCREMENT = 11 CHARACTER SET = utf8mb4 COLLATE = utf8mb4_general_ci COMMENT = '评论点赞' ROW_FORMAT = DYNAMIC;
```

### 表 `fs_course`

```sql
CREATE TABLE `fs_course`  (
  `id` int NOT NULL AUTO_INCREMENT COMMENT '课程编号',
  `title` varchar(64) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL COMMENT '课程标题',
  `content` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '课程内容（视频）',
  `desc` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '课程描述',
  `cover` varchar(120) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '封面',
  `level` varchar(64) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '级别（初级/中级/困难）',
  `classify` varchar(64) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '专栏分类（动画/游戏...）',
  `is_deleted` tinyint(1) NULL DEFAULT NULL COMMENT '逻辑删除(0正常,1删除)',
  `create_user` bigint NULL DEFAULT NULL COMMENT '创建用户id',
  `update_user` bigint NULL DEFAULT NULL COMMENT '更新用户id',
  `create_time` datetime NULL DEFAULT NULL COMMENT '创建时间',
  `update_time` datetime NULL DEFAULT NULL COMMENT '更新时间',
  PRIMARY KEY (`id`) USING BTREE
) ENGINE = InnoDB AUTO_INCREMENT = 1 CHARACTER SET = utf8mb4 COLLATE = utf8mb4_general_ci COMMENT = '课程' ROW_FORMAT = DYNAMIC;
```

### 表 `fs_dynamic`

```sql
CREATE TABLE `fs_dynamic`  (
  `id` int NOT NULL AUTO_INCREMENT COMMENT '用户动态编号',
  `type` varchar(32) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL COMMENT '类型（写文章、评论、点赞、关注等）',
  `user_id` bigint NULL DEFAULT NULL COMMENT '发起人',
  `object_id` varchar(32) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '操作的对象ID（文章id、用户id等）',
  `comment_id` int NULL DEFAULT NULL COMMENT '评论id',
  `create_time` datetime NULL DEFAULT NULL COMMENT '创建时间',
  `update_time` datetime NULL DEFAULT NULL COMMENT '更新时间',
  PRIMARY KEY (`id`) USING BTREE
) ENGINE = InnoDB AUTO_INCREMENT = 15137 CHARACTER SET = utf8mb4 COLLATE = utf8mb4_general_ci COMMENT = '动态' ROW_FORMAT = DYNAMIC;
```

### 表 `fs_follow`

```sql
CREATE TABLE `fs_follow`  (
  `id` int NOT NULL AUTO_INCREMENT COMMENT '关注编号',
  `from_user` bigint NULL DEFAULT NULL COMMENT '发起关注的人',
  `state` tinyint(1) NULL DEFAULT 1 COMMENT '状态(0取消,1关注)',
  `to_user` bigint NULL DEFAULT NULL COMMENT '被关注的人',
  `create_time` datetime NULL DEFAULT NULL COMMENT '创建时间',
  `update_time` datetime NULL DEFAULT NULL COMMENT '更新时间',
  PRIMARY KEY (`id`) USING BTREE
) ENGINE = InnoDB AUTO_INCREMENT = 33 CHARACTER SET = utf8mb4 COLLATE = utf8mb4_general_ci COMMENT = '关注' ROW_FORMAT = DYNAMIC;
```

### 表 `fs_label`

```sql
CREATE TABLE `fs_label`  (
  `id` int NOT NULL AUTO_INCREMENT COMMENT '标签编号',
  `label_name` varchar(64) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL COMMENT '标签名字',
  `logo` varchar(120) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT 'logo(图片)',
  `is_deleted` tinyint(1) NULL DEFAULT NULL COMMENT '逻辑删除(0正常,1删除)',
  `create_user` bigint NULL DEFAULT NULL COMMENT '创建用户id',
  `update_user` bigint NULL DEFAULT NULL COMMENT '更新用户id',
  `create_time` datetime NULL DEFAULT NULL COMMENT '创建时间',
  `update_time` datetime NULL DEFAULT NULL COMMENT '更新时间',
  PRIMARY KEY (`id`) USING BTREE
) ENGINE = InnoDB AUTO_INCREMENT = 21 CHARACTER SET = utf8mb4 COLLATE = utf8mb4_general_ci COMMENT = '标签' ROW_FORMAT = DYNAMIC;
```

### 表 `fs_like`

```sql
CREATE TABLE `fs_like`  (
  `id` int NOT NULL AUTO_INCREMENT COMMENT '点赞编号',
  `article_id` int NULL DEFAULT NULL COMMENT '文章id',
  `state` tinyint(1) NULL DEFAULT 1 COMMENT '状态(0取消,1点赞)',
  `like_user` bigint NULL DEFAULT NULL COMMENT '点赞用户id',
  `create_time` datetime NULL DEFAULT NULL COMMENT '创建时间',
  `update_time` datetime NULL DEFAULT NULL COMMENT '更新时间',
  PRIMARY KEY (`id`) USING BTREE
) ENGINE = InnoDB AUTO_INCREMENT = 40 CHARACTER SET = utf8mb4 COLLATE = utf8mb4_general_ci COMMENT = '点赞' ROW_FORMAT = DYNAMIC;
```

### 表 `fs_resource_navigate`

```sql
CREATE TABLE `fs_resource_navigate`  (
  `id` int NOT NULL AUTO_INCREMENT COMMENT '资源导航编号',
  `resource_name` varchar(64) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL COMMENT '资源名字',
  `logo` varchar(120) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT 'logo(图片)',
  `category` varchar(64) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '类别',
  `desc` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '描述',
  `link` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '链接',
  `is_deleted` tinyint(1) NULL DEFAULT NULL COMMENT '逻辑删除(0正常,1删除)',
  `create_user` bigint NULL DEFAULT NULL COMMENT '创建用户id',
  `update_user` bigint NULL DEFAULT NULL COMMENT '更新用户id',
  `create_time` datetime NULL DEFAULT NULL COMMENT '创建时间',
  `update_time` datetime NULL DEFAULT NULL COMMENT '更新时间',
  PRIMARY KEY (`id`) USING BTREE
) ENGINE = InnoDB AUTO_INCREMENT = 95 CHARACTER SET = utf8mb4 COLLATE = utf8mb4_general_ci COMMENT = '资源导航' ROW_FORMAT = DYNAMIC;
```

### 表 `fs_slideshow`

```sql
CREATE TABLE `fs_slideshow`  (
  `id` int NOT NULL AUTO_INCREMENT COMMENT '轮播图编号',
  `name` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '名称',
  `image` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '轮播图',
  `jump_address` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '跳转地址',
  `desc` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT NULL COMMENT '描述',
  `state` tinyint(1) NULL DEFAULT 1 COMMENT '状态(0禁用,1启用)',
  `is_deleted` tinyint(1) NULL DEFAULT NULL COMMENT '逻辑删除(0正常,1删除)',
  `create_user` bigint NULL DEFAULT NULL COMMENT '创建用户id',
  `update_user` bigint NULL DEFAULT NULL COMMENT '更新用户id',
  `create_time` datetime NULL DEFAULT NULL COMMENT '创建时间',
  `update_time` datetime NULL DEFAULT NULL COMMENT '更新时间',
  PRIMARY KEY (`id`) USING BTREE
) ENGINE = InnoDB AUTO_INCREMENT = 6 CHARACTER SET = utf8mb4 COLLATE = utf8mb4_general_ci COMMENT = '轮播图' ROW_FORMAT = DYNAMIC;
```

### 表 `fs_user_level`

```sql
CREATE TABLE `fs_user_level`  (
  `id` int NOT NULL AUTO_INCREMENT COMMENT '用户等级编号',
  `user_id` bigint NULL DEFAULT NULL COMMENT '用户id',
  `level` varchar(32) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NULL DEFAULT 'Lv1' COMMENT '等级（Lv6）',
  `points` int NULL DEFAULT 0 COMMENT '积分',
  `create_time` datetime NULL DEFAULT NULL COMMENT '创建时间',
  `update_time` datetime NULL DEFAULT NULL COMMENT '更新时间',
  PRIMARY KEY (`id`) USING BTREE
) ENGINE = InnoDB AUTO_INCREMENT = 1014 CHARACTER SET = utf8mb4 COLLATE = utf8mb4_general_ci COMMENT = '用户等级' ROW_FORMAT = DYNAMIC;
```

## 三、MongoDB 集合与索引（来自 `db/bbs_navicat_mongodb.js`）

- **集合列表**: `bbs_article_markdown_info`
