# bbs-article-persistence 模块：文章域 PO 实体、Mapper 与自定义 SQL

> 注：自动生成的 `*PoExample.java`（11 个，约 250KB）为 MyBatis Generator 样板类，已省略以降低构图噪声。

## 一、PO 实体类

## ArticleLabelPo

- **所属模块**: `bbs-article-persistence`
- **完整类名**: `com.liang.bbs.article.persistence.entity.ArticleLabelPo`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/java/com/liang/bbs/article/persistence/entity/ArticleLabelPo.java`

```java
package com.liang.bbs.article.persistence.entity;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * 对应数据表为：fs_article_label
 *
 * @author maliangnansheng
 * @date 2022/04/20 23:16
 */
@Data
@AllArgsConstructor
@NoArgsConstructor
public class ArticleLabelPo implements Serializable {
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

## ArticlePo

- **所属模块**: `bbs-article-persistence`
- **完整类名**: `com.liang.bbs.article.persistence.entity.ArticlePo`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/java/com/liang/bbs/article/persistence/entity/ArticlePo.java`

```java
package com.liang.bbs.article.persistence.entity;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * 对应数据表为：fs_article
 * 
 * @author maliangnansheng
 * @date 2022/08/30 14:44
 */
@Data
@AllArgsConstructor
@NoArgsConstructor
public class ArticlePo implements Serializable {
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

## CommentPo

- **所属模块**: `bbs-article-persistence`
- **完整类名**: `com.liang.bbs.article.persistence.entity.CommentPo`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/java/com/liang/bbs/article/persistence/entity/CommentPo.java`

```java
package com.liang.bbs.article.persistence.entity;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * 对应数据表为：fs_comment
 *
 * @author maliangnansheng
 * @date 2022/05/01 11:57
 */
@Data
@AllArgsConstructor
@NoArgsConstructor
public class CommentPo implements Serializable {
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

## LabelPo

- **所属模块**: `bbs-article-persistence`
- **完整类名**: `com.liang.bbs.article.persistence.entity.LabelPo`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/java/com/liang/bbs/article/persistence/entity/LabelPo.java`

```java
package com.liang.bbs.article.persistence.entity;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * 对应数据表为：fs_label
 *
 * @author maliangnansheng
 * @date 2022/05/29 21:12
 */
@Data
@AllArgsConstructor
@NoArgsConstructor
public class LabelPo implements Serializable {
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

## ResourceNavigatePo

- **所属模块**: `bbs-article-persistence`
- **完整类名**: `com.liang.bbs.article.persistence.entity.ResourceNavigatePo`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/java/com/liang/bbs/article/persistence/entity/ResourceNavigatePo.java`

```java
package com.liang.bbs.article.persistence.entity;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * 对应数据表为：fs_resource_navigate
 * 
 * @author maliangnansheng
 * @date 2022/07/16 23:33
 */
@Data
@AllArgsConstructor
@NoArgsConstructor
public class ResourceNavigatePo implements Serializable {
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

## SlideshowPo

- **所属模块**: `bbs-article-persistence`
- **完整类名**: `com.liang.bbs.article.persistence.entity.SlideshowPo`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/java/com/liang/bbs/article/persistence/entity/SlideshowPo.java`

```java
package com.liang.bbs.article.persistence.entity;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * 对应数据表为：fs_slideshow
 * 
 * @author maliangnansheng
 * @date 2023/02/01 15:32
 */
@Data
@AllArgsConstructor
@NoArgsConstructor
public class SlideshowPo implements Serializable {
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

## 二、Mapper Java 接口

## ArticleLabelPoExMapper

- **所属模块**: `bbs-article-persistence`
- **完整类名**: `com.liang.bbs.article.persistence.mapper.ArticleLabelPoExMapper`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/java/com/liang/bbs/article/persistence/mapper/ArticleLabelPoExMapper.java`

```java
package com.liang.bbs.article.persistence.mapper;

public interface ArticleLabelPoExMapper {
    /**
     * 获取标签使用数量
     *
     * @param labelId
     * @return
     */
    long countByLabelId(Integer labelId);

}
```

## ArticleLabelPoMapper

- **所属模块**: `bbs-article-persistence`
- **完整类名**: `com.liang.bbs.article.persistence.mapper.ArticleLabelPoMapper`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/java/com/liang/bbs/article/persistence/mapper/ArticleLabelPoMapper.java`

```java
package com.liang.bbs.article.persistence.mapper;

import com.liang.bbs.article.persistence.entity.ArticleLabelPo;
import com.liang.bbs.article.persistence.entity.ArticleLabelPoExample;
import org.apache.ibatis.annotations.Param;

import java.util.List;

public interface ArticleLabelPoMapper {
    /**
     * countByExample
     *
     * @param example
     * @return
     */
    long countByExample(ArticleLabelPoExample example);

    /**
     * deleteByExample
     *
     * @param example
     * @return
     */
    int deleteByExample(ArticleLabelPoExample example);

    /**
     * deleteByPrimaryKey
     *
     * @param id
     * @return
     */
    int deleteByPrimaryKey(Integer id);

    /**
     * insert
     *
     * @param record
     * @return
     */
    int insert(ArticleLabelPo record);

    /**
     * insertSelective
     *
     * @param record
     * @return
     */
    int insertSelective(ArticleLabelPo record);

    /**
     * selectByExample
     *
     * @param example
     * @return
     */
    List<ArticleLabelPo> selectByExample(ArticleLabelPoExample example);

    /**
     * selectByPrimaryKey
     *
     * @param id
     * @return
     */
    ArticleLabelPo selectByPrimaryKey(Integer id);

    /**
     * updateByExampleSelective
     *
     * @param record
     * @param example
     * @return
     */
    int updateByExampleSelective(@Param("record") ArticleLabelPo record, @Param("example") ArticleLabelPoExample example);

    /**
     * updateByExample
     *
     * @param record
     * @param example
     * @return
     */
    int updateByExample(@Param("record") ArticleLabelPo record, @Param("example") ArticleLabelPoExample example);

    /**
     * updateByPrimaryKeySelective
     *
     * @param record
     * @return
     */
    int updateByPrimaryKeySelective(ArticleLabelPo record);

    /**
     * updateByPrimaryKey
     *
     * @param record
     * @return
     */
    int updateByPrimaryKey(ArticleLabelPo record);
}
```

## ArticlePoExMapper

- **所属模块**: `bbs-article-persistence`
- **完整类名**: `com.liang.bbs.article.persistence.mapper.ArticlePoExMapper`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/java/com/liang/bbs/article/persistence/mapper/ArticlePoExMapper.java`

```java
package com.liang.bbs.article.persistence.mapper;

import com.liang.bbs.article.facade.dto.ArticleReadDTO;
import org.apache.ibatis.annotations.MapKey;
import org.apache.ibatis.annotations.Param;

import java.util.List;
import java.util.Map;

public interface ArticlePoExMapper {
    /**
     * 获取用户点赞数量
     *
     * @param userIds
     * @return
     */
    List<ArticleReadDTO> selectUserReadCount(@Param("userIds") List<Long> userIds);

    /**
     * 文章审核数据量
     *
     * @param title
     * @return
     */
    @MapKey("id")
    List<Map<String, Object>> selectArticleCheckCount(@Param("title") String title);

}
```

## ArticlePoMapper

- **所属模块**: `bbs-article-persistence`
- **完整类名**: `com.liang.bbs.article.persistence.mapper.ArticlePoMapper`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/java/com/liang/bbs/article/persistence/mapper/ArticlePoMapper.java`

```java
package com.liang.bbs.article.persistence.mapper;

import com.liang.bbs.article.persistence.entity.ArticlePo;
import com.liang.bbs.article.persistence.entity.ArticlePoExample;
import org.apache.ibatis.annotations.Param;

import java.util.List;

public interface ArticlePoMapper {
    /**
     * countByExample
     * 
     * @param example
     * @return 
     */
    long countByExample(ArticlePoExample example);

    /**
     * deleteByExample
     * 
     * @param example
     * @return 
     */
    int deleteByExample(ArticlePoExample example);

    /**
     * deleteByPrimaryKey
     * 
     * @param id
     * @return 
     */
    int deleteByPrimaryKey(Integer id);

    /**
     * insert
     * 
     * @param record
     * @return 
     */
    int insert(ArticlePo record);

    /**
     * insertSelective
     * 
     * @param record
     * @return 
     */
    int insertSelective(ArticlePo record);

    /**
     * selectByExample
     * 
     * @param example
     * @return 
     */
    List<ArticlePo> selectByExample(ArticlePoExample example);

    /**
     * selectByPrimaryKey
     * 
     * @param id
     * @return 
     */
    ArticlePo selectByPrimaryKey(Integer id);

    /**
     * updateByExampleSelective
     * 
     * @param record
     * @param example
     * @return 
     */
    int updateByExampleSelective(@Param("record") ArticlePo record, @Param("example") ArticlePoExample example);

    /**
     * updateByExample
     * 
     * @param record
     * @param example
     * @return 
     */
    int updateByExample(@Param("record") ArticlePo record, @Param("example") ArticlePoExample example);

    /**
     * updateByPrimaryKeySelective
     * 
     * @param record
     * @return 
     */
    int updateByPrimaryKeySelective(ArticlePo record);

    /**
     * updateByPrimaryKey
     * 
     * @param record
     * @return 
     */
    int updateByPrimaryKey(ArticlePo record);
}
```

## CommentPoExMapper

- **所属模块**: `bbs-article-persistence`
- **完整类名**: `com.liang.bbs.article.persistence.mapper.CommentPoExMapper`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/java/com/liang/bbs/article/persistence/mapper/CommentPoExMapper.java`

```java
package com.liang.bbs.article.persistence.mapper;

import com.liang.bbs.article.persistence.entity.CommentPo;
import org.apache.ibatis.annotations.Param;

import java.time.LocalDateTime;
import java.util.List;

/**
 * @author maliangnansheng
 */
public interface CommentPoExMapper {

    /**
     * 获取最新评论信息
     *
     * @param content
     * @param commentUser
     * @return
     */
    List<CommentPo> selectLatestComments(String content, Long commentUser);

    /**
     * 获取所有通过审核文章的评论信息
     *
     * @param startTime
     * @param endTime
     * @return
     */
    List<CommentPo> getAllArticleComment(@Param("startTime") LocalDateTime startTime, @Param("endTime") LocalDateTime endTime);

    /**
     * 获取所有通过审核文章的评论回复信息
     *
     * @param startTime
     * @param endTime
     * @return
     */
    List<CommentPo> getAllCommentReply(@Param("startTime") LocalDateTime startTime, @Param("endTime") LocalDateTime endTime);

}
```

## CommentPoMapper

- **所属模块**: `bbs-article-persistence`
- **完整类名**: `com.liang.bbs.article.persistence.mapper.CommentPoMapper`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/java/com/liang/bbs/article/persistence/mapper/CommentPoMapper.java`

```java
package com.liang.bbs.article.persistence.mapper;

import com.liang.bbs.article.persistence.entity.CommentPo;
import com.liang.bbs.article.persistence.entity.CommentPoExample;
import org.apache.ibatis.annotations.Param;

import java.util.List;

public interface CommentPoMapper {
    /**
     * countByExample
     *
     * @param example
     * @return
     */
    long countByExample(CommentPoExample example);

    /**
     * deleteByExample
     *
     * @param example
     * @return
     */
    int deleteByExample(CommentPoExample example);

    /**
     * deleteByPrimaryKey
     *
     * @param id
     * @return
     */
    int deleteByPrimaryKey(Integer id);

    /**
     * insert
     *
     * @param record
     * @return
     */
    int insert(CommentPo record);

    /**
     * insertSelective
     *
     * @param record
     * @return
     */
    int insertSelective(CommentPo record);

    /**
     * selectByExample
     *
     * @param example
     * @return
     */
    List<CommentPo> selectByExample(CommentPoExample example);

    /**
     * selectByPrimaryKey
     *
     * @param id
     * @return
     */
    CommentPo selectByPrimaryKey(Integer id);

    /**
     * updateByExampleSelective
     *
     * @param record
     * @param example
     * @return
     */
    int updateByExampleSelective(@Param("record") CommentPo record, @Param("example") CommentPoExample example);

    /**
     * updateByExample
     *
     * @param record
     * @param example
     * @return
     */
    int updateByExample(@Param("record") CommentPo record, @Param("example") CommentPoExample example);

    /**
     * updateByPrimaryKeySelective
     *
     * @param record
     * @return
     */
    int updateByPrimaryKeySelective(CommentPo record);

    /**
     * updateByPrimaryKey
     *
     * @param record
     * @return
     */
    int updateByPrimaryKey(CommentPo record);
}
```

## LabelPoMapper

- **所属模块**: `bbs-article-persistence`
- **完整类名**: `com.liang.bbs.article.persistence.mapper.LabelPoMapper`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/java/com/liang/bbs/article/persistence/mapper/LabelPoMapper.java`

```java
package com.liang.bbs.article.persistence.mapper;

import com.liang.bbs.article.persistence.entity.LabelPo;
import com.liang.bbs.article.persistence.entity.LabelPoExample;
import org.apache.ibatis.annotations.Param;

import java.util.List;

public interface LabelPoMapper {
    /**
     * countByExample
     * 
     * @param example
     * @return 
     */
    long countByExample(LabelPoExample example);

    /**
     * deleteByExample
     * 
     * @param example
     * @return 
     */
    int deleteByExample(LabelPoExample example);

    /**
     * deleteByPrimaryKey
     * 
     * @param id
     * @return 
     */
    int deleteByPrimaryKey(Integer id);

    /**
     * insert
     * 
     * @param record
     * @return 
     */
    int insert(LabelPo record);

    /**
     * insertSelective
     * 
     * @param record
     * @return 
     */
    int insertSelective(LabelPo record);

    /**
     * selectByExample
     * 
     * @param example
     * @return 
     */
    List<LabelPo> selectByExample(LabelPoExample example);

    /**
     * selectByPrimaryKey
     * 
     * @param id
     * @return 
     */
    LabelPo selectByPrimaryKey(Integer id);

    /**
     * updateByExampleSelective
     * 
     * @param record
     * @param example
     * @return 
     */
    int updateByExampleSelective(@Param("record") LabelPo record, @Param("example") LabelPoExample example);

    /**
     * updateByExample
     * 
     * @param record
     * @param example
     * @return 
     */
    int updateByExample(@Param("record") LabelPo record, @Param("example") LabelPoExample example);

    /**
     * updateByPrimaryKeySelective
     * 
     * @param record
     * @return 
     */
    int updateByPrimaryKeySelective(LabelPo record);

    /**
     * updateByPrimaryKey
     * 
     * @param record
     * @return 
     */
    int updateByPrimaryKey(LabelPo record);
}
```

## ResourceNavigatePoMapper

- **所属模块**: `bbs-article-persistence`
- **完整类名**: `com.liang.bbs.article.persistence.mapper.ResourceNavigatePoMapper`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/java/com/liang/bbs/article/persistence/mapper/ResourceNavigatePoMapper.java`

```java
package com.liang.bbs.article.persistence.mapper;

import com.liang.bbs.article.persistence.entity.ResourceNavigatePo;
import com.liang.bbs.article.persistence.entity.ResourceNavigatePoExample;
import org.apache.ibatis.annotations.Param;

import java.util.List;

public interface ResourceNavigatePoMapper {
    /**
     * countByExample
     * 
     * @param example
     * @return 
     */
    long countByExample(ResourceNavigatePoExample example);

    /**
     * deleteByExample
     * 
     * @param example
     * @return 
     */
    int deleteByExample(ResourceNavigatePoExample example);

    /**
     * deleteByPrimaryKey
     * 
     * @param id
     * @return 
     */
    int deleteByPrimaryKey(Integer id);

    /**
     * insert
     * 
     * @param record
     * @return 
     */
    int insert(ResourceNavigatePo record);

    /**
     * insertSelective
     * 
     * @param record
     * @return 
     */
    int insertSelective(ResourceNavigatePo record);

    /**
     * selectByExample
     * 
     * @param example
     * @return 
     */
    List<ResourceNavigatePo> selectByExample(ResourceNavigatePoExample example);

    /**
     * selectByPrimaryKey
     * 
     * @param id
     * @return 
     */
    ResourceNavigatePo selectByPrimaryKey(Integer id);

    /**
     * updateByExampleSelective
     * 
     * @param record
     * @param example
     * @return 
     */
    int updateByExampleSelective(@Param("record") ResourceNavigatePo record, @Param("example") ResourceNavigatePoExample example);

    /**
     * updateByExample
     * 
     * @param record
     * @param example
     * @return 
     */
    int updateByExample(@Param("record") ResourceNavigatePo record, @Param("example") ResourceNavigatePoExample example);

    /**
     * updateByPrimaryKeySelective
     * 
     * @param record
     * @return 
     */
    int updateByPrimaryKeySelective(ResourceNavigatePo record);

    /**
     * updateByPrimaryKey
     * 
     * @param record
     * @return 
     */
    int updateByPrimaryKey(ResourceNavigatePo record);
}
```

## SlideshowPoMapper

- **所属模块**: `bbs-article-persistence`
- **完整类名**: `com.liang.bbs.article.persistence.mapper.SlideshowPoMapper`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/java/com/liang/bbs/article/persistence/mapper/SlideshowPoMapper.java`

```java
package com.liang.bbs.article.persistence.mapper;

import com.liang.bbs.article.persistence.entity.SlideshowPo;
import com.liang.bbs.article.persistence.entity.SlideshowPoExample;
import org.apache.ibatis.annotations.Param;

import java.util.List;

public interface SlideshowPoMapper {
    /**
     * countByExample
     * 
     * @param example
     * @return 
     */
    long countByExample(SlideshowPoExample example);

    /**
     * deleteByExample
     * 
     * @param example
     * @return 
     */
    int deleteByExample(SlideshowPoExample example);

    /**
     * deleteByPrimaryKey
     * 
     * @param id
     * @return 
     */
    int deleteByPrimaryKey(Integer id);

    /**
     * insert
     * 
     * @param record
     * @return 
     */
    int insert(SlideshowPo record);

    /**
     * insertSelective
     * 
     * @param record
     * @return 
     */
    int insertSelective(SlideshowPo record);

    /**
     * selectByExample
     * 
     * @param example
     * @return 
     */
    List<SlideshowPo> selectByExample(SlideshowPoExample example);

    /**
     * selectByPrimaryKey
     * 
     * @param id
     * @return 
     */
    SlideshowPo selectByPrimaryKey(Integer id);

    /**
     * updateByExampleSelective
     * 
     * @param record
     * @param example
     * @return 
     */
    int updateByExampleSelective(@Param("record") SlideshowPo record, @Param("example") SlideshowPoExample example);

    /**
     * updateByExample
     * 
     * @param record
     * @param example
     * @return 
     */
    int updateByExample(@Param("record") SlideshowPo record, @Param("example") SlideshowPoExample example);

    /**
     * updateByPrimaryKeySelective
     * 
     * @param record
     * @return 
     */
    int updateByPrimaryKeySelective(SlideshowPo record);

    /**
     * updateByPrimaryKey
     * 
     * @param record
     * @return 
     */
    int updateByPrimaryKey(SlideshowPo record);
}
```

## 三、自定义扩展 SQL（*ExMapper.xml 全文）

## ArticleLabelPoExMapper.xml

- **所属模块**: `bbs-article-persistence`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/resources/mybatis/mappers/ArticleLabelPoExMapper.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.liang.bbs.article.persistence.mapper.ArticleLabelPoExMapper">
  <resultMap id="BaseResultMap" type="com.liang.bbs.article.persistence.entity.ArticleLabelPo">
    <id column="id" jdbcType="INTEGER" property="id" />
    <result column="article_id" jdbcType="INTEGER" property="articleId" />
    <result column="label_id" jdbcType="INTEGER" property="labelId" />
    <result column="is_deleted" jdbcType="BIT" property="isDeleted" />
    <result column="create_user" jdbcType="BIGINT" property="createUser" />
    <result column="update_user" jdbcType="BIGINT" property="updateUser" />
    <result column="create_time" jdbcType="TIMESTAMP" property="createTime" />
    <result column="update_time" jdbcType="TIMESTAMP" property="updateTime" />
  </resultMap>

  <sql id="Base_Column_List">
    id, article_id, label_id, is_deleted, create_user, update_user, create_time, update_time
  </sql>

  <select id="countByLabelId" parameterType="java.lang.Integer" resultType="java.lang.Long">
    select count(1)
    from fs_article_label left join fs_article on fs_article_label.article_id = fs_article.id
    where fs_article_label.is_deleted = 0
      and fs_article.state = 1
      and fs_article.is_deleted = 0
    and fs_article_label.label_id = #{labelId}
  </select>

</mapper>
```

## ArticlePoExMapper.xml

- **所属模块**: `bbs-article-persistence`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/resources/mybatis/mappers/ArticlePoExMapper.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.liang.bbs.article.persistence.mapper.ArticlePoExMapper">
    <select id="selectUserReadCount" parameterType="java.util.List"
            resultType="com.liang.bbs.article.facade.dto.ArticleReadDTO">
        select ful.user_id as userId, coalesce(sum(fa.pv), 0) as articleReadCount
        from fs_user_level ful left join fs_article fa on ful.user_id = fa.create_user
        where fa.is_deleted = 0
        and fa.state = 1
        and ful.user_id in
        <foreach item="item" index="index" collection="userIds" open="(" separator="," close=" )">
            #{item}
        </foreach>
        group by userId
    </select>

    <select id="selectArticleCheckCount" parameterType="java.lang.String" resultType="java.util.Map">
        select count(1) num, ifnull(state, 0) state
        from fs_article
        where is_deleted = 0
        <if test="title != null">
          and title like concat(concat("%", #{title}), "%")
        </if>
        group by state
    </select>

</mapper>
```

## CommentPoExMapper.xml

- **所属模块**: `bbs-article-persistence`
- **文件路径**: `bbs-article/bbs-article-persistence/src/main/resources/mybatis/mappers/CommentPoExMapper.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.liang.bbs.article.persistence.mapper.CommentPoExMapper">
    <resultMap id="BaseResultMap" type="com.liang.bbs.article.persistence.entity.CommentPo">
        <id column="id" jdbcType="INTEGER" property="id"/>
        <result column="pre_id" jdbcType="INTEGER" property="preId"/>
        <result column="content" jdbcType="VARCHAR" property="content"/>
        <result column="article_id" jdbcType="INTEGER" property="articleId"/>
        <result column="state" jdbcType="BIT" property="state"/>
        <result column="is_deleted" jdbcType="BIT" property="isDeleted"/>
        <result column="comment_user" jdbcType="BIGINT" property="commentUser"/>
        <result column="create_time" jdbcType="TIMESTAMP" property="createTime"/>
        <result column="update_time" jdbcType="TIMESTAMP" property="updateTime"/>
    </resultMap>

    <sql id="Base_Column_List">
        fs_comment.id, fs_comment.pre_id, fs_comment.content, fs_comment.article_id, fs_comment.`state`, fs_comment.is_deleted,
        fs_comment.comment_user, fs_comment.create_time, fs_comment.update_time
    </sql>

    <select id="selectLatestComments" resultMap="BaseResultMap">
        select
        <include refid="Base_Column_List"/>
        from fs_comment left join fs_article on fs_comment.article_id = fs_article.id
        where fs_comment.is_deleted = 0
        and fs_comment.state = 1
        and fs_article.state = 1
        and fs_article.is_deleted = 0
        order by fs_comment.id desc
    </select>

    <select id="getAllArticleComment" resultMap="BaseResultMap">
        select
        <include refid="Base_Column_List"/>
        from fs_comment left join fs_article on fs_comment.article_id = fs_article.id
        where fs_comment.is_deleted = 0
        and fs_comment.state = 1
        and fs_article.state = 1
        and fs_comment.create_time between #{startTime} and #{endTime}
        and fs_comment.pre_id = 0
    </select>

    <select id="getAllCommentReply" resultMap="BaseResultMap">
        select
        <include refid="Base_Column_List"/>
        from fs_comment left join fs_article on fs_comment.article_id = fs_article.id
        where fs_comment.is_deleted = 0
        and fs_comment.state = 1
        and fs_article.state = 1
        and fs_comment.create_time between #{startTime} and #{endTime}
        and fs_comment.pre_id != 0
    </select>

</mapper>
```

## 四、基础 MyBatis 映射摘要（*PoMapper.xml）

### ArticleLabelPoMapper.xml（MyBatis 生成基础映射摘要）

- **文件路径**: `bbs-article/bbs-article-persistence/src/main/resources/mybatis/mappers/ArticleLabelPoMapper.xml`
- **Namespace**: `com.liang.bbs.article.persistence.mapper.ArticleLabelPoMapper`
- **目标表**: `fs_article_label`
- **字段映射 (column → property)**: `id`→`id`(INTEGER), `article_id`→`articleId`(INTEGER), `label_id`→`labelId`(INTEGER), `is_deleted`→`isDeleted`(BIT), `create_user`→`createUser`(BIGINT), `update_user`→`updateUser`(BIGINT), `create_time`→`createTime`(TIMESTAMP), `update_time`→`updateTime`(TIMESTAMP)
- **标准 CRUD Statement IDs**: `selectByExample`, `selectByPrimaryKey`, `deleteByPrimaryKey`, `deleteByExample`, `insert`, `insertSelective`, `countByExample`, `updateByExampleSelective`, `updateByExample`, `updateByPrimaryKeySelective`, `updateByPrimaryKey`

### ArticlePoMapper.xml（MyBatis 生成基础映射摘要）

- **文件路径**: `bbs-article/bbs-article-persistence/src/main/resources/mybatis/mappers/ArticlePoMapper.xml`
- **Namespace**: `com.liang.bbs.article.persistence.mapper.ArticlePoMapper`
- **目标表**: `fs_article`
- **字段映射 (column → property)**: `id`→`id`(INTEGER), `title_map`→`titleMap`(VARCHAR), `title`→`title`(VARCHAR), `content`→`content`(VARCHAR), `state`→`state`(BIT), `pv`→`pv`(INTEGER), `top`→`top`(INTEGER), `is_deleted`→`isDeleted`(BIT), `create_user`→`createUser`(BIGINT), `update_user`→`updateUser`(BIGINT), `create_time`→`createTime`(TIMESTAMP), `update_time`→`updateTime`(TIMESTAMP)
- **标准 CRUD Statement IDs**: `selectByExample`, `selectByPrimaryKey`, `deleteByPrimaryKey`, `deleteByExample`, `insert`, `insertSelective`, `countByExample`, `updateByExampleSelective`, `updateByExample`, `updateByPrimaryKeySelective`, `updateByPrimaryKey`

### CommentPoMapper.xml（MyBatis 生成基础映射摘要）

- **文件路径**: `bbs-article/bbs-article-persistence/src/main/resources/mybatis/mappers/CommentPoMapper.xml`
- **Namespace**: `com.liang.bbs.article.persistence.mapper.CommentPoMapper`
- **目标表**: `fs_comment`
- **字段映射 (column → property)**: `id`→`id`(INTEGER), `pre_id`→`preId`(INTEGER), `content`→`content`(VARCHAR), `article_id`→`articleId`(INTEGER), `state`→`state`(BIT), `is_deleted`→`isDeleted`(BIT), `comment_user`→`commentUser`(BIGINT), `create_time`→`createTime`(TIMESTAMP), `update_time`→`updateTime`(TIMESTAMP)
- **标准 CRUD Statement IDs**: `selectByExample`, `selectByPrimaryKey`, `deleteByPrimaryKey`, `deleteByExample`, `insert`, `insertSelective`, `countByExample`, `updateByExampleSelective`, `updateByExample`, `updateByPrimaryKeySelective`, `updateByPrimaryKey`

### LabelPoMapper.xml（MyBatis 生成基础映射摘要）

- **文件路径**: `bbs-article/bbs-article-persistence/src/main/resources/mybatis/mappers/LabelPoMapper.xml`
- **Namespace**: `com.liang.bbs.article.persistence.mapper.LabelPoMapper`
- **目标表**: `fs_label`
- **字段映射 (column → property)**: `id`→`id`(INTEGER), `label_name`→`labelName`(VARCHAR), `logo`→`logo`(VARCHAR), `is_deleted`→`isDeleted`(BIT), `create_user`→`createUser`(BIGINT), `update_user`→`updateUser`(BIGINT), `create_time`→`createTime`(TIMESTAMP), `update_time`→`updateTime`(TIMESTAMP)
- **标准 CRUD Statement IDs**: `selectByExample`, `selectByPrimaryKey`, `deleteByPrimaryKey`, `deleteByExample`, `insert`, `insertSelective`, `countByExample`, `updateByExampleSelective`, `updateByExample`, `updateByPrimaryKeySelective`, `updateByPrimaryKey`

### ResourceNavigatePoMapper.xml（MyBatis 生成基础映射摘要）

- **文件路径**: `bbs-article/bbs-article-persistence/src/main/resources/mybatis/mappers/ResourceNavigatePoMapper.xml`
- **Namespace**: `com.liang.bbs.article.persistence.mapper.ResourceNavigatePoMapper`
- **目标表**: `fs_resource_navigate`
- **字段映射 (column → property)**: `id`→`id`(INTEGER), `resource_name`→`resourceName`(VARCHAR), `logo`→`logo`(VARCHAR), `category`→`category`(VARCHAR), `desc`→`desc`(VARCHAR), `link`→`link`(VARCHAR), `is_deleted`→`isDeleted`(BIT), `create_user`→`createUser`(BIGINT), `update_user`→`updateUser`(BIGINT), `create_time`→`createTime`(TIMESTAMP), `update_time`→`updateTime`(TIMESTAMP)
- **标准 CRUD Statement IDs**: `selectByExample`, `selectByPrimaryKey`, `deleteByPrimaryKey`, `deleteByExample`, `insert`, `insertSelective`, `countByExample`, `updateByExampleSelective`, `updateByExample`, `updateByPrimaryKeySelective`, `updateByPrimaryKey`

### SlideshowPoMapper.xml（MyBatis 生成基础映射摘要）

- **文件路径**: `bbs-article/bbs-article-persistence/src/main/resources/mybatis/mappers/SlideshowPoMapper.xml`
- **Namespace**: `com.liang.bbs.article.persistence.mapper.SlideshowPoMapper`
- **目标表**: `fs_slideshow`
- **字段映射 (column → property)**: `id`→`id`(INTEGER), `name`→`name`(VARCHAR), `image`→`image`(VARCHAR), `jump_address`→`jumpAddress`(VARCHAR), `desc`→`desc`(VARCHAR), `state`→`state`(BIT), `is_deleted`→`isDeleted`(BIT), `create_user`→`createUser`(BIGINT), `update_user`→`updateUser`(BIGINT), `create_time`→`createTime`(TIMESTAMP), `update_time`→`updateTime`(TIMESTAMP)
- **标准 CRUD Statement IDs**: `selectByExample`, `selectByPrimaryKey`, `deleteByPrimaryKey`, `deleteByExample`, `insert`, `insertSelective`, `countByExample`, `updateByExampleSelective`, `updateByExample`, `updateByPrimaryKeySelective`, `updateByPrimaryKey`

