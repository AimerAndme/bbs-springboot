# bbs-article-facade 模块：文章域服务接口与 DTO

## 一、Facade Service 接口

## ArticleLabelService

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.server.ArticleLabelService`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/server/ArticleLabelService.java`

```java
package com.liang.bbs.article.facade.server;

import com.liang.bbs.article.facade.dto.ArticleLabelDTO;
import com.liang.nansheng.common.auth.UserSsoDTO;

import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:33
 */
public interface ArticleLabelService {
    /**
     * 新增文件标签关系信息
     *
     * @param labelIds
     * @param articleId
     * @param currentUser
     * @return
     */
    Boolean create(List<Integer> labelIds, Integer articleId, UserSsoDTO currentUser);

    /**
     * 更新文件标签关系信息
     *
     * @param labelIds
     * @param articleId
     * @param currentUser
     * @return
     */
    Boolean update(List<Integer> labelIds, Integer articleId, UserSsoDTO currentUser);

    /**
     * 根据标签id集合获取文章标签信息
     *
     * @param labelIds
     * @return
     */
    List<ArticleLabelDTO> getByLabelIds(List<Integer> labelIds);

    /**
     * 根据文章id集合获取文章标签信息
     *
     * @param articleIds
     * @return
     */
    List<ArticleLabelDTO> getByArticleIds(List<Integer> articleIds);

    /**
     * 获取标签使用数量
     *
     * @param labelId
     * @return
     */
    Long getCountByLabelId(Integer labelId);

}
```

## ArticleService

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.server.ArticleService`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/server/ArticleService.java`

```java
package com.liang.bbs.article.facade.server;

import com.github.pagehelper.PageInfo;
import com.liang.bbs.article.facade.dto.*;
import com.liang.bbs.common.enums.ArticleStateEnum;
import com.liang.bbs.user.facade.dto.LikeSearchDTO;
import com.liang.nansheng.common.auth.UserSsoDTO;

import java.time.LocalDateTime;
import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:33
 */
public interface ArticleService {

    /**
     * 获取所有审核通过的文章
     *
     * @param startTime
     * @param endTime
     * @return
     */
    List<ArticleDTO> getPassAll(LocalDateTime startTime, LocalDateTime endTime);

    /**
     * 获取文章
     *
     * @param articleSearchDTO
     * @param currentUser
     * @param articleStateEnum
     * @return
     */
    PageInfo<ArticleDTO> getList(ArticleSearchDTO articleSearchDTO, UserSsoDTO currentUser, ArticleStateEnum articleStateEnum);

    /**
     * 获取用户文章数量
     *
     * @param createUser
     * @param articleStateEnum
     * @return
     */
    Long getUserArticleCount(Long createUser, ArticleStateEnum articleStateEnum);

    /**
     * 获取待审核的文章
     *
     * @param articleSearchDTO
     * @param currentUser
     * @return
     */
    PageInfo<ArticleDTO> getPendingReviewArticles(ArticleSearchDTO articleSearchDTO, UserSsoDTO currentUser);

    /**
     * 获取禁用的文章
     *
     * @param articleSearchDTO
     * @param currentUser
     * @return
     */
    PageInfo<ArticleDTO> getDisabledArticles(ArticleSearchDTO articleSearchDTO, UserSsoDTO currentUser);

    /**
     * 修改文章审批状态
     *
     * @param articleDTO
     * @param currentUser
     * @return
     */
    Boolean updateState(ArticleDTO articleDTO, UserSsoDTO currentUser);

    /**
     * 获取点赞过的文章
     *
     * @param likeSearchDTO
     * @param currentUser
     * @return
     */
    PageInfo<ArticleDTO> getLikesArticle(LikeSearchDTO likeSearchDTO, UserSsoDTO currentUser);

    /**
     * 通过文章id集合获取文章信息
     *
     * @param ids
     * @param isPv 是否增加文章浏览数量
     * @param currentUser
     * @return
     */
    List<ArticleDTO> getByIds(List<Integer> ids, Boolean isPv, UserSsoDTO currentUser);

    /**
     * 通过文章id集合获取文章信息(最基础的信息)
     *
     * @param ids
     * @return
     */
    List<ArticleDTO> getBaseByIds(List<Integer> ids, ArticleStateEnum articleStateEnum);

    /**
     * 撰写文章（无配图）
     *
     * @param articleDTO
     * @param currentUser
     */
    Boolean create(ArticleDTO articleDTO, List<Integer> labelIds, UserSsoDTO currentUser);

    /**
     * 更新文章（无配图）
     *
     * @param articleDTO
     * @param currentUser
     */
    Boolean update(ArticleDTO articleDTO, List<Integer> labelIds, UserSsoDTO currentUser);

    /**
     * 撰写文章
     *
     * @param bytes
     * @param sourceFileName
     * @param articleDTO
     * @param currentUser
     */
    Boolean create(byte[] bytes, String sourceFileName, ArticleDTO articleDTO, List<Integer> labelIds, UserSsoDTO currentUser);

    /**
     * 更新文章
     *
     * @param bytes
     * @param sourceFileName
     * @param articleDTO
     * @param currentUser
     */
    Boolean update(byte[] bytes, String sourceFileName, ArticleDTO articleDTO, List<Integer> labelIds, UserSsoDTO currentUser);

    /**
     * 上传图片（一张）- mavonEditor
     *
     * @param bytes
     * @param sourceFileName
     * @return
     */
    String uploadPicture(byte[] bytes, String sourceFileName);

    /**
     * 获取文章评论访问总数
     *
     * @return
     */
    TotalDTO getArticleCommentVisitTotal();

    /**
     * 获取文章数量
     *
     * @return
     */
    Long getTotal();

    /**
     * 获取用户阅读数量
     *
     * @param userIds
     * @return
     */
    List<ArticleReadDTO> getUserReadCount(List<Long> userIds);

    /**
     * 获取文章一些统计数据
     *
     * @param id
     * @param currentUser
     * @return
     */
    ArticleCountDTO getCountById(Integer id, UserSsoDTO currentUser);

    /**
     * 增加文章浏览数量
     *
     * @param articleDTO
     */
    Boolean updatePv(ArticleDTO articleDTO);

    /**
     * 通过用户获取文章信息
     *
     * @param userId
     * @return
     */
    List<ArticleDTO> getByUserId(Long userId);

    /**
     * 文章置顶/取消置顶
     *
     * @param id
     * @param top 是否置顶（true：置顶，false：取消置顶）
     * @param currentUser
     * @return
     */
    Boolean articleTop(Integer id, Boolean top, UserSsoDTO currentUser);

    /**
     * 获取文章置顶的最大数值
     *
     * @return
     */
    Integer getMaxTop();

    /**
     * delete
     *
     * @param id
     * @param currentUser
     * @return
     */
    Boolean delete(Integer id, UserSsoDTO currentUser);

    /**
     * 文章审核数据量
     *
     * @param title
     * @return
     */
    ArticleCheckCountDTO getArticleCheckCount(String title);
}
```

## CommentService

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.server.CommentService`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/server/CommentService.java`

```java
package com.liang.bbs.article.facade.server;

import com.github.pagehelper.PageInfo;
import com.liang.bbs.article.facade.dto.CommentDTO;
import com.liang.bbs.article.facade.dto.CommentSearchDTO;
import com.liang.nansheng.common.auth.UserSsoDTO;

import java.time.LocalDateTime;
import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:33
 */
public interface CommentService {
    /**
     * 获取文章的评论信息
     *
     * @param commentSearchDTO
     * @return
     */
    List<CommentDTO> getCommentByArticleId(CommentSearchDTO commentSearchDTO, UserSsoDTO currentUser);

    /**
     * 获取所有通过审核文章的评论信息
     *
     * @param startTime
     * @param endTime
     * @return
     */
    List<CommentDTO> getAllArticleComment(LocalDateTime startTime, LocalDateTime endTime);

    /**
     * 获取所有通过审核文章的评论回复信息
     *
     * @param startTime
     * @param endTime
     * @return
     */
    List<CommentDTO> getAllCommentReply(LocalDateTime startTime, LocalDateTime endTime);

    /**
     * 获取最新评论信息
     *
     * @param commentSearchDTO
     * @return
     */
    PageInfo<CommentDTO> getLatestComment(CommentSearchDTO commentSearchDTO);

    /**
     * 获取文章的评论数量
     *
     * @param articleId
     * @return
     */
    Long getCommentCountByArticle(Integer articleId);

    /**
     * 获取评论数量
     *
     * @return
     */
    Long getTotal();

    /**
     * 创建评论
     *
     * @param commentDTO
     * @param currentUser
     * @return
     */
    Boolean create(CommentDTO commentDTO, UserSsoDTO currentUser);

    /**
     * 删除评论
     *
     * @param commentId
     * @return
     */
    Boolean delete(Integer commentId);

    /**
     * 通过父级ID获取子级评论信息
     *
     * @param result 存放结果
     * @param preId
     * @return
     */
    void getAllChildrenByPreId(List<CommentDTO> result, Integer preId);

    /**
     * 获取评论id获取文章id
     *
     * @param commentId
     * @return
     */
    Integer getArticleIdByCommentId(Integer commentId);

    /**
     * 通过批量id获取评论信息
     *
     * @param commentId
     * @return
     */
    CommentDTO getById(Integer commentId);
}
```

## LabelService

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.server.LabelService`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/server/LabelService.java`

```java
package com.liang.bbs.article.facade.server;

import com.github.pagehelper.PageInfo;
import com.liang.bbs.article.facade.dto.LabelDTO;
import com.liang.bbs.article.facade.dto.LabelSearchDTO;
import com.liang.nansheng.common.auth.UserSsoDTO;

import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:33
 */
public interface LabelService {
    /**
     * 获取标签
     *
     * @param labelSearchDTO
     * @return
     */
    PageInfo<LabelDTO> getList(LabelSearchDTO labelSearchDTO);

    /**
     * 通过标签id集合获取标签信息
     *
     * @param ids
     * @return
     */
    List<LabelDTO> getByIds(List<Integer> ids);

    /**
     * 新增标签
     *
     * @param labelDTO
     * @param currentUser
     * @return
     */
    Boolean create(LabelDTO labelDTO, UserSsoDTO currentUser);

    /**
     * 上传标签logo
     *
     * @param bytes
     * @param sourceFileName
     * @return
     */
    String uploadLabelLogo(byte[] bytes, String sourceFileName);

    /**
     * 更新标签
     *
     * @param labelDTO
     * @param currentUser
     * @return
     */
    Boolean update(LabelDTO labelDTO, UserSsoDTO currentUser);

    /**
     * 删除标签
     *
     * @param id
     * @return
     */
    Boolean delete(Integer id);
}
```

## ResourceNavigateService

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.server.ResourceNavigateService`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/server/ResourceNavigateService.java`

```java
package com.liang.bbs.article.facade.server;

import com.github.pagehelper.PageInfo;
import com.liang.bbs.article.facade.dto.ResourceNavigateDTO;
import com.liang.bbs.article.facade.dto.ResourceNavigateSearchDTO;
import com.liang.nansheng.common.auth.UserSsoDTO;

import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:33
 */
public interface ResourceNavigateService {
    /**
     * 获取资源导航
     *
     * @param resourceNavigateSearchDTO
     * @return
     */
    PageInfo<ResourceNavigateDTO> getList(ResourceNavigateSearchDTO resourceNavigateSearchDTO);

    /**
     * 新增资源导航
     *
     * @param resourceNavigateDTO
     * @param currentUser
     * @return
     */
    Boolean create(ResourceNavigateDTO resourceNavigateDTO, UserSsoDTO currentUser);

    /**
     * 上传资源导航logo
     *
     * @param bytes
     * @param sourceFileName
     * @return
     */
    String uploadResourceNavigateLogo(byte[] bytes, String sourceFileName);

    /**
     * 更新资源导航
     *
     * @param resourceNavigateDTO
     * @param currentUser
     * @return
     */
    Boolean update(ResourceNavigateDTO resourceNavigateDTO, UserSsoDTO currentUser);

    /**
     * 删除资源导航
     *
     * @param id
     * @return
     */
    Boolean delete(Integer id);

    /**
     * 获取资源导航所有类别
     *
     * @return
     */
    List<String> getCategorys();
}
```

## SlideshowService

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.server.SlideshowService`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/server/SlideshowService.java`

```java
package com.liang.bbs.article.facade.server;

import com.liang.bbs.article.facade.dto.SlideshowDTO;

import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:33
 */
public interface SlideshowService {

    /**
     * 获取轮播图信息
     *
     * @return
     */
    List<SlideshowDTO> getList();

}
```

## 二、DTO 数据传输对象

## ArticleCheckCountDTO

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.dto.ArticleCheckCountDTO`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/dto/ArticleCheckCountDTO.java`

```java
package com.liang.bbs.article.facade.dto;

import lombok.Data;

import java.io.Serializable;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:30
 */
@Data
public class ArticleCheckCountDTO implements Serializable {

    /**
     * 启用文章数量
     */
    private Long enableCount;

    /**
     * 禁用文章数量
     */
    private Long disabledCount;

    /**
     * 待审核文章数量
     */
    private Long pendingReviewCount;


    private static final long serialVersionUID = 1L;

}
```

## ArticleCountDTO

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.dto.ArticleCountDTO`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/dto/ArticleCountDTO.java`

```java
package com.liang.bbs.article.facade.dto;

import lombok.Data;

import java.io.Serializable;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:30
 */
@Data
public class ArticleCountDTO implements Serializable {
    /**
     * 是否点赞
     */
    private Boolean isLike;

    /**
     * 点赞数量
     */
    private Long likeCount;

    /**
     * 评论数量
     */
    private Long commentCount;

    /**
     * 是否关注
     */
    private Boolean isFollow;

    /**
     * 等级（Lv6）
     */
    private String level;

    private static final long serialVersionUID = 1L;

}
```

## ArticleDTO

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.dto.ArticleDTO`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/dto/ArticleDTO.java`

```java
package com.liang.bbs.article.facade.dto;

import lombok.Data;

import java.io.Serializable;
import java.time.LocalDateTime;
import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:30
 */
@Data
public class ArticleDTO implements Serializable {
    /**
     * 文章编号
     */
    private Integer id;

    /**
     * 题图
     */
    private String titleMap;

    /**
     * 文章标题
     */
    private String title;

    /**
     * 文章内容
     */
    private String content;

    /**
     * 文章内容（markdown）
     */
    private String markdown;

    /**
     * 文章内容（html）
     */
    private String html;

    /**
     * 文章所拥有的标签
     */
    private List<LabelDTO> labelDTOS;

    /**
     * 状态(-1待审核,0禁用,1启用)
     */
    private Integer state;

    /**
     * 文章浏览量
     */
    private Integer pv;

    /**
     * 置顶（数字越大越置顶）
     */
    private Integer top;

    /**
     * 逻辑删除(0正常,1删除)
     */
    private Boolean isDeleted;

    /**
     * 创建用户id
     */
    private Long createUser;

    /**
     * 创建用户名称
     */
    private String createUserName;

    /**
     * 等级（Lv6）
     */
    private String level;

    /**
     * 更新用户id
     */
    private Long updateUser;

    /**
     * 更新用户名称
     */
    private String updateUserName;

    /**
     * 一些统计数据
     */
    private ArticleCountDTO articleCountDTO;

    /**
     * 用户头像
     */
    private String picture;

    /**
     * 创建时间
     */
    private LocalDateTime createTime;

    /**
     * 更新时间
     */
    private LocalDateTime updateTime;

    private static final long serialVersionUID = 1L;

}
```

## ArticleLabelDTO

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.dto.ArticleLabelDTO`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/dto/ArticleLabelDTO.java`

```java
package com.liang.bbs.article.facade.dto;

import lombok.Data;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * @author maliangnansheng
 * @date 2022/4/6 16:18
 */
@Data
public class ArticleLabelDTO implements Serializable {
    /**
     * 文章标签编号
     */
    private Integer id;

    /**
     * 文章id
     */
    private Integer articleId;

    /**
     * 标签id
     */
    private Integer labelId;

    /**
     * 逻辑删除(0正常,1删除)
     */
    private Boolean isDeleted;

    /**
     * 创建用户id
     */
    private Long createUser;

    /**
     * 更新用户id
     */
    private Long updateUser;

    /**
     * 创建时间
     */
    private LocalDateTime createTime;

    /**
     * 更新时间
     */
    private LocalDateTime updateTime;

    private static final long serialVersionUID = 1L;

}
```

## ArticleMarkdownInfo

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.dto.ArticleMarkdownInfo`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/dto/ArticleMarkdownInfo.java`

```java
package com.liang.bbs.article.facade.dto;

import lombok.Data;
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;

import java.time.LocalDateTime;

/**
 * @author maliangnansheng
 * @date 2022-05-16 20:54
 */
@Data
@Document("bbs_article_markdown_info")
public class ArticleMarkdownInfo {
    @Id
    private String id;

    /**
     * 文章id
     */
    private Integer articleId;

    /**
     * 文章内容markdown
     */
    private String articleMarkdown;

    /**
     * 文章内容html
     */
    private String articleHtml;

    /**
     * 用户id
     */
    private Long userId;

    /**
     * 时间（创建/更新）
     */
    private LocalDateTime time;
}
```

## ArticleReadDTO

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.dto.ArticleReadDTO`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/dto/ArticleReadDTO.java`

```java
package com.liang.bbs.article.facade.dto;

import lombok.Data;

import java.io.Serializable;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:30
 */
@Data
public class ArticleReadDTO implements Serializable {

    /**
     * 用户id
     */
    private Long userId;

    /**
     * 文章阅读量
     */
    private Long articleReadCount;

    private static final long serialVersionUID = 1L;

}
```

## ArticleSearchDTO

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.dto.ArticleSearchDTO`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/dto/ArticleSearchDTO.java`

```java
package com.liang.bbs.article.facade.dto;

import lombok.Data;

import java.io.Serializable;
import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 15:06
 */
@Data
public class ArticleSearchDTO implements Serializable {
    /**
     * 文章编号
     */
    private Integer id;

    /**
     * 文章标题
     */
    private String title;

    /**
     * 标签编号
     */
    private List<Integer> labelIds;

    /**
     * 创建用户id
     */
    private Long createUser;

    /**
     * 当前页
     */
    private Integer currentPage;

    /**
     * 每页条数
     */
    private Integer pageSize;

    private static final long serialVersionUID = 1L;

}
```

## CommentDTO

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.dto.CommentDTO`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/dto/CommentDTO.java`

```java
package com.liang.bbs.article.facade.dto;

import lombok.Data;

import java.io.Serializable;
import java.time.LocalDateTime;
import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:30
 */
@Data
public class CommentDTO implements Serializable {
    /**
     * 评论编号
     */
    private Integer id;

    /**
     * 父评论id
     */
    private Integer preId;

    /**
     * 评论内容
     */
    private String content;

    /**
     * 被评论帖子id
     */
    private Integer articleId;

    /**
     * 状态(0禁用,1启用)
     */
    private Boolean state;

    /**
     * 逻辑删除(0正常,1删除)
     */
    private Boolean isDeleted;

    /**
     * 评论用户id
     */
    private Long commentUser;

    /**
     * 评论用户名称
     */
    private String commentUserName;

    /**
     * 用户头像
     */
    private String picture;

    /**
     * 等级（Lv6）
     */
    private String level;

    /**
     * 是否点赞
     */
    private Boolean isLike;

    /**
     * 点赞数量
     */
    private Long likeCount;

    /**
     * 回复数量
     */
    private Integer repliesCount;

    /**
     * 评论深度
     */
    private Integer depth;

    /**
     * 创建时间
     */
    private LocalDateTime createTime;

    /**
     * 更新时间
     */
    private LocalDateTime updateTime;

    private List<CommentDTO> child;

    private static final long serialVersionUID = 1L;

}
```

## CommentSearchDTO

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.dto.CommentSearchDTO`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/dto/CommentSearchDTO.java`

```java
package com.liang.bbs.article.facade.dto;

import com.liang.bbs.common.enums.SortRuleEnum;
import lombok.Data;

import java.io.Serializable;

/**
 * @author maliangnansheng
 * @date 2022/4/6 15:06
 */
@Data
public class CommentSearchDTO implements Serializable {
    /**
     * 评论编号
     */
    private Integer id;

    /**
     * 评论内容
     */
    private String content;

    /**
     * 评论用户id
     */
    private Long commentUser;

    /**
     * 文章id
     */
    private Integer articleId;

    /**
     * 排序规则
     */
    private SortRuleEnum sortRule;

    /**
     * 当前页
     */
    private Integer currentPage;

    /**
     * 每页条数
     */
    private Integer pageSize;

    private static final long serialVersionUID = 1L;

}
```

## LabelDTO

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.dto.LabelDTO`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/dto/LabelDTO.java`

```java
package com.liang.bbs.article.facade.dto;

import lombok.Data;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:30
 */
@Data
public class LabelDTO implements Serializable {
    /**
     * 标签编号
     */
    private Integer id;

    /**
     * 标签名字
     */
    private String labelName;

    /**
     * logo(图片)
     */
    private String logo;

    /**
     * 文章使用数量
     */
    private Long articleUseCount;

    /**
     * 逻辑删除(0正常,1删除)
     */
    private Boolean isDeleted;

    /**
     * 创建用户id
     */
    private Long createUser;

    /**
     * 更新用户id
     */
    private Long updateUser;

    /**
     * 创建时间
     */
    private LocalDateTime createTime;

    /**
     * 更新时间
     */
    private LocalDateTime updateTime;

    private static final long serialVersionUID = 1L;

}
```

## LabelSearchDTO

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.dto.LabelSearchDTO`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/dto/LabelSearchDTO.java`

```java
package com.liang.bbs.article.facade.dto;

import lombok.Data;

import java.io.Serializable;

/**
 * @author maliangnansheng
 * @date 2022/4/6 15:06
 */
@Data
public class LabelSearchDTO implements Serializable {
    /**
     * 标签编号
     */
    private Integer id;

    /**
     * 标签名字
     */
    private String labelName;

    /**
     * 逻辑删除(0正常,1删除)
     */
    private Boolean isDeleted;

    /**
     * 当前页
     */
    private Integer currentPage;

    /**
     * 每页条数
     */
    private Integer pageSize;

    private static final long serialVersionUID = 1L;

}
```

## ResourceNavigateDTO

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.dto.ResourceNavigateDTO`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/dto/ResourceNavigateDTO.java`

```java
package com.liang.bbs.article.facade.dto;

import lombok.Data;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:30
 */
@Data
public class ResourceNavigateDTO implements Serializable {
    /**
     * 资源导航编号
     */
    private Integer id;

    /**
     * 资源名字
     */
    private String resourceName;

    /**
     * logo(图片)
     */
    private String logo;

    /**
     * 类别
     */
    private String category;

    /**
     * 描述
     */
    private String desc;

    /**
     * 链接
     */
    private String link;

    /**
     * 逻辑删除(0正常,1删除)
     */
    private Boolean isDeleted;

    /**
     * 创建用户id
     */
    private Long createUser;

    /**
     * 更新用户id
     */
    private Long updateUser;

    /**
     * 创建时间
     */
    private LocalDateTime createTime;

    /**
     * 更新时间
     */
    private LocalDateTime updateTime;

    private static final long serialVersionUID = 1L;

}
```

## ResourceNavigateSearchDTO

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.dto.ResourceNavigateSearchDTO`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/dto/ResourceNavigateSearchDTO.java`

```java
package com.liang.bbs.article.facade.dto;

import lombok.Data;

import java.io.Serializable;

/**
 * @author maliangnansheng
 * @date 2022/4/6 15:06
 */
@Data
public class ResourceNavigateSearchDTO implements Serializable {
    /**
     * 类别
     */
    private String category;

    /**
     * 当前页
     */
    private Integer currentPage;

    /**
     * 每页条数
     */
    private Integer pageSize;

    private static final long serialVersionUID = 1L;

}
```

## SlideshowDTO

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.dto.SlideshowDTO`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/dto/SlideshowDTO.java`

```java
package com.liang.bbs.article.facade.dto;

import lombok.Data;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:30
 */
@Data
public class SlideshowDTO implements Serializable {
    /**
     * 轮播图编号
     */
    private Integer id;

    /**
     * 名称
     */
    private String name;

    /**
     * 轮播图
     */
    private String image;

    /**
     * 跳转地址
     */
    private String jumpAddress;

    /**
     * 描述
     */
    private String desc;

    /**
     * 状态(0禁用,1启用)
     */
    private Boolean state;

    /**
     * 逻辑删除(0正常,1删除)
     */
    private Boolean isDeleted;

    /**
     * 创建用户id
     */
    private Long createUser;

    /**
     * 更新用户id
     */
    private Long updateUser;

    /**
     * 创建时间
     */
    private LocalDateTime createTime;

    /**
     * 更新时间
     */
    private LocalDateTime updateTime;

    private static final long serialVersionUID = 1L;

}
```

## TotalDTO

- **所属模块**: `bbs-article-facade`
- **完整类名**: `com.liang.bbs.article.facade.dto.TotalDTO`
- **文件路径**: `bbs-article/bbs-article-facade/src/main/java/com/liang/bbs/article/facade/dto/TotalDTO.java`

```java
package com.liang.bbs.article.facade.dto;

import lombok.Data;

import java.io.Serializable;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:30
 */
@Data
public class TotalDTO implements Serializable {

    /**
     * 文章数量
     */
    private Long articleCount;

    /**
     * 评论数量
     */
    private Long commentCount;

    /**
     * 访问数量
     */
    private Long visitCount;

    private static final long serialVersionUID = 1L;

}
```

