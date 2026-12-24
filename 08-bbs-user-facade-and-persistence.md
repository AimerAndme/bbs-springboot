# bbs-user-facade & bbs-user-persistence 模块：用户域接口、DTO、PO 与 Mapper

## 一、Facade Service 接口（`bbs-user-facade`）

## DynamicService

- **所属模块**: `bbs-user-facade`
- **完整类名**: `com.liang.bbs.user.facade.server.DynamicService`
- **文件路径**: `bbs-user/bbs-user-facade/src/main/java/com/liang/bbs/user/facade/server/DynamicService.java`

```java
package com.liang.bbs.user.facade.server;

import com.github.pagehelper.PageInfo;
import com.liang.bbs.user.facade.dto.DynamicDTO;

import java.time.LocalDateTime;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:33
 */
public interface DynamicService {

    /**
     * 获取用户的动态信息
     *
     * @param userId
     * @param currentPage
     * @param pageSize
     * @return
     */
    PageInfo<DynamicDTO> getByUserId(Long userId, Integer currentPage, Integer pageSize);

    /**
     * 创建用户动态信息
     *
     * @param dynamicDTO
     * @return
     */
    Boolean create(DynamicDTO dynamicDTO);

    /**
     * 验证是否已经存在
     *
     * @param dynamicDTO
     * @return
     */
    Boolean verifyExist(DynamicDTO dynamicDTO);

    /**
     * 删除用户动态信息
     *
     * @param startTime
     * @param endTime
     * @return
     */
    Boolean delete(LocalDateTime startTime, LocalDateTime endTime);

    /**
     * 更新所有用户的动态信息
     *
     * @return
     */
    void updateAll();

}
```

## FollowService

- **所属模块**: `bbs-user-facade`
- **完整类名**: `com.liang.bbs.user.facade.server.FollowService`
- **文件路径**: `bbs-user/bbs-user-facade/src/main/java/com/liang/bbs/user/facade/server/FollowService.java`

```java
package com.liang.bbs.user.facade.server;

import com.github.pagehelper.PageInfo;
import com.liang.bbs.user.facade.dto.FollowCountDTO;
import com.liang.bbs.user.facade.dto.FollowDTO;
import com.liang.bbs.user.facade.dto.FollowSearchDTO;
import com.liang.nansheng.common.auth.UserSsoDTO;

import java.time.LocalDateTime;
import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:33
 */
public interface FollowService {

    /**
     * 获取所有的关注
     *
     * @param startTime
     * @param endTime
     * @return
     */
    List<FollowDTO> getPaasAll(LocalDateTime startTime, LocalDateTime endTime);

    /**
     * 获取关注的用户信息
     *
     * @param followSearchDTO
     * @param currentUser
     * @return
     */
    PageInfo<FollowDTO> getFollowUsers(FollowSearchDTO followSearchDTO, UserSsoDTO currentUser);

    /**
     * 通过id获取关注信息
     *
     * @param id
     * @return
     */
    FollowDTO getById(Integer id);

    /**
     * 通过fromUser和toUser获取关注信息
     *
     * @param fromUser
     * @param toUser
     * @param isAll true:不区分关注与否，false:只查询关注了的
     * @return
     */
    FollowDTO getByFromToUser(Long fromUser, Long toUser, Boolean isAll);

    /**
     * 更新关注状态
     *
     * @param fromUser
     * @param toUser
     * @return
     */
    Boolean updateFollowState(Long fromUser, Long toUser);

    /**
     * 获取关注/粉丝数量
     *
     * @param userId
     * @return
     */
    FollowCountDTO getFollowCount(Long userId);

}
```

## LikeCommentService

- **所属模块**: `bbs-user-facade`
- **完整类名**: `com.liang.bbs.user.facade.server.LikeCommentService`
- **文件路径**: `bbs-user/bbs-user-facade/src/main/java/com/liang/bbs/user/facade/server/LikeCommentService.java`

```java
package com.liang.bbs.user.facade.server;

import com.liang.bbs.user.facade.dto.LikeCommentDTO;
import com.liang.nansheng.common.auth.UserSsoDTO;

import java.time.LocalDateTime;
import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:33
 */
public interface LikeCommentService {

    /**
     * 获取所有通过审核文章的评论的点赞信息
     *
     * @param startTime
     * @param endTime
     * @return
     */
    List<LikeCommentDTO> getPaasAll(LocalDateTime startTime, LocalDateTime endTime);

    /**
     * 获取评论的点赞数量
     *
     * @param commentId
     * @return
     */
    Long getLikeCountCommentId(Integer commentId);

    /**
     * 是否点赞
     *
     * @param commentId
     * @param userId
     * @return
     */
    Boolean isLike(Integer commentId, Long userId);

    /**
     * 更新点赞状态
     *
     * @param commentId
     * @param currentUser
     * @return
     */
    Boolean updateLikeCommentState(Integer commentId, UserSsoDTO currentUser);

    /**
     * 通过评论id和用户id获取点赞信息
     *
     * @param commentId
     * @param userId
     * @return
     */
    LikeCommentDTO getByCommentIdUserId(Integer commentId, Long userId);

}
```

## LikeService

- **所属模块**: `bbs-user-facade`
- **完整类名**: `com.liang.bbs.user.facade.server.LikeService`
- **文件路径**: `bbs-user/bbs-user-facade/src/main/java/com/liang/bbs/user/facade/server/LikeService.java`

```java
package com.liang.bbs.user.facade.server;

import com.github.pagehelper.PageInfo;
import com.liang.bbs.user.facade.dto.LikeDTO;
import com.liang.bbs.user.facade.dto.LikeSearchDTO;
import com.liang.nansheng.common.auth.UserSsoDTO;

import java.time.LocalDateTime;
import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:33
 */
public interface LikeService {

    /**
     * 获取所有点赞的通过审核的文章信息
     *
     * @param startTime
     * @param endTime
     * @return
     */
    List<LikeDTO> getPaasAll(LocalDateTime startTime, LocalDateTime endTime);

    /**
     * 通过用户id获取点赞的文章信息
     *
     * @param likeSearchDTO
     * @return
     */
    PageInfo<LikeDTO> getArticleByUserId(LikeSearchDTO likeSearchDTO);

    /**
     * 通过文章id获取点赞的用户信息
     *
     * @param likeSearchDTO
     * @return
     */
    PageInfo<LikeDTO> getUserByArticleId(LikeSearchDTO likeSearchDTO);

    /**
     * 通过id获取点赞信息
     *
     * @param id
     * @return
     */
    LikeDTO getById(Integer id);

    /**
     * 通过文章id和用户id获取点赞信息
     *
     * @param articleId
     * @param userId
     * @return
     */
    LikeDTO getByArticleIdUserId(Integer articleId, Long userId);

    /**
     * 获取文章的点赞数量
     *
     * @param articleIds
     * @return
     */
    Long getLikeCountArticle(List<Integer> articleIds);

    /**
     * 是否点赞
     *
     * @param articleId
     * @param userId
     * @return
     */
    Boolean isLike(Integer articleId, Long userId);

    /**
     * 更新点赞状态
     *
     * @param articleId
     * @param currentUser
     * @return
     */
    Boolean updateLikeState(Integer articleId, UserSsoDTO currentUser);

    /**
     * 用户获取的点赞数量
     *
     * @param userId
     * @return
     */
    Long getUserLikeCount(Long userId);

    /**
     * 用户获点赞的数量
     *
     * @param userId
     * @return
     */
    Long getUserTheLikeCount(Long userId);

}
```

## UserLevelService

- **所属模块**: `bbs-user-facade`
- **完整类名**: `com.liang.bbs.user.facade.server.UserLevelService`
- **文件路径**: `bbs-user/bbs-user-facade/src/main/java/com/liang/bbs/user/facade/server/UserLevelService.java`

```java
package com.liang.bbs.user.facade.server;

import com.github.pagehelper.PageInfo;
import com.liang.bbs.user.facade.dto.UserForumDTO;
import com.liang.bbs.user.facade.dto.UserLevelDTO;
import com.liang.bbs.user.facade.dto.UserSearchDTO;
import com.liang.nansheng.common.auth.UserSsoDTO;

import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:33
 */
public interface UserLevelService {
    /**
     * 创建用户等级信息
     *
     * @param userId
     * @return
     */
    Boolean create(Long userId);

    /**
     * 更新用户等级信息
     *
     * @param userId 用户id
     * @param points 积分
     * @return
     */
    Boolean update(Long userId,  Integer points);

    /**
     * 更新所有用户等级信息
     *
     * @return
     */
    Boolean updatePointsAll();

    /**
     * 同步所有用户等级信息
     *
     * @return
     */
    Boolean syncAll();

    /**
     * 获取热门作者列表
     *
     * @param userSearchDTO
     * @param currentUser
     * @return
     */
    PageInfo<UserForumDTO> getHotAuthorsList(UserSearchDTO userSearchDTO, UserSsoDTO currentUser);

    /**
     * 通过用户id获取用户等级信息
     *
     * @param userId
     * @return
     */
    List<UserLevelDTO> getByUserId(Long userId);

    /**
     * 通过用户id集合获取用户等级信息
     *
     * @param userIds
     * @return
     */
    List<UserLevelDTO> getByUserIds(List<Long> userIds);

    /**
     * 获取用户信息
     *
     * @param userId
     * @param currentUser
     * @return
     */
    UserForumDTO getUserInfo(Long userId, UserSsoDTO currentUser);
}
```

## 二、DTO 数据传输对象（`bbs-user-facade`）

## DynamicDTO

- **所属模块**: `bbs-user-facade`
- **完整类名**: `com.liang.bbs.user.facade.dto.DynamicDTO`
- **文件路径**: `bbs-user/bbs-user-facade/src/main/java/com/liang/bbs/user/facade/dto/DynamicDTO.java`

```java
package com.liang.bbs.user.facade.dto;

import lombok.Data;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:30
 */
@Data
public class DynamicDTO implements Serializable {
    /**
     * 用户动态编号
     */
    private Integer id;

    /**
     * 类型（写文章、评论、点赞、关注等）
     */
    private String type;

    /**
     * 发起人
     */
    private Long userId;

    /**
     * 发起人名称
     */
    private String userName;

    /**
     * 发起人（头像）
     */
    private String picture;

    /**
     * 操作的对象ID（文章id、用户id等非评论id）
     */
    private String objectId;

    /**
     * 评论id
     */
    private Integer commentId;

    /**
     * 操作的对象名称（用户名称、文章名、评论内容等）
     */
    private String title;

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

## FollowCountDTO

- **所属模块**: `bbs-user-facade`
- **完整类名**: `com.liang.bbs.user.facade.dto.FollowCountDTO`
- **文件路径**: `bbs-user/bbs-user-facade/src/main/java/com/liang/bbs/user/facade/dto/FollowCountDTO.java`

```java
package com.liang.bbs.user.facade.dto;

import lombok.Data;

import java.io.Serializable;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:30
 */
@Data
public class FollowCountDTO implements Serializable {

    /**
     * 关注数量
     */
    private Long followCount;

    /**
     * 粉丝数量
     */
    private Long fanCount;

    private static final long serialVersionUID = 1L;

}
```

## FollowDTO

- **所属模块**: `bbs-user-facade`
- **完整类名**: `com.liang.bbs.user.facade.dto.FollowDTO`
- **文件路径**: `bbs-user/bbs-user-facade/src/main/java/com/liang/bbs/user/facade/dto/FollowDTO.java`

```java
package com.liang.bbs.user.facade.dto;

import lombok.Data;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:30
 */
@Data
public class FollowDTO implements Serializable {
    /**
     * 关注编号
     */
    private Integer id;

    /**
     * 发起关注的人
     */
    private Long fromUser;

    /**
     * 状态(0取消,1关注)
     */
    private Boolean state;

    /**
     * 被关注的人
     */
    private Long toUser;

    /**
     * 用户名
     */
    private String name;

    /**
     * 头像
     */
    private String picture;

    /**
     * 等级（Lv6）
     */
    private String level;

    /**
     * 是否关注
     */
    private Boolean isFollow;

    /**
     * 简介
     */
    private String intro;

    /**
     * 获得的点赞数
     */
    private Long likeCount;

    /**
     * 获得的阅读量
     */
    private Long readCount;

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

## FollowSearchDTO

- **所属模块**: `bbs-user-facade`
- **完整类名**: `com.liang.bbs.user.facade.dto.FollowSearchDTO`
- **文件路径**: `bbs-user/bbs-user-facade/src/main/java/com/liang/bbs/user/facade/dto/FollowSearchDTO.java`

```java
package com.liang.bbs.user.facade.dto;

import lombok.Data;

import java.io.Serializable;

/**
 * @author maliangnansheng
 * @date 2022/4/6 15:06
 */
@Data
public class FollowSearchDTO implements Serializable {
    /**
     * 获取大牛
     */
    private Long getBigCow;

    /**
     * 获取粉丝
     */
    private Long getFan;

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

## LikeCommentDTO

- **所属模块**: `bbs-user-facade`
- **完整类名**: `com.liang.bbs.user.facade.dto.LikeCommentDTO`
- **文件路径**: `bbs-user/bbs-user-facade/src/main/java/com/liang/bbs/user/facade/dto/LikeCommentDTO.java`

```java
package com.liang.bbs.user.facade.dto;

import lombok.Data;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:30
 */
@Data
public class LikeCommentDTO implements Serializable {
    /**
     * 评论点赞编号
     */
    private Integer id;

    /**
     * 评论id
     */
    private Integer commentId;

    /**
     * 状态(0取消,1点赞)
     */
    private Boolean state;

    /**
     * 评论点赞用户id
     */
    private Long likeUser;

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

## LikeDTO

- **所属模块**: `bbs-user-facade`
- **完整类名**: `com.liang.bbs.user.facade.dto.LikeDTO`
- **文件路径**: `bbs-user/bbs-user-facade/src/main/java/com/liang/bbs/user/facade/dto/LikeDTO.java`

```java
package com.liang.bbs.user.facade.dto;

import lombok.Data;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:30
 */
@Data
public class LikeDTO implements Serializable {
    /**
     * 点赞编号
     */
    private Integer id;

    /**
     * 文章id
     */
    private Integer articleId;

    /**
     * 状态(0取消,1点赞)
     */
    private Boolean state;

    /**
     * 点赞用户id
     */
    private Long likeUser;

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

## LikeSearchDTO

- **所属模块**: `bbs-user-facade`
- **完整类名**: `com.liang.bbs.user.facade.dto.LikeSearchDTO`
- **文件路径**: `bbs-user/bbs-user-facade/src/main/java/com/liang/bbs/user/facade/dto/LikeSearchDTO.java`

```java
package com.liang.bbs.user.facade.dto;

import lombok.Data;

import java.io.Serializable;

/**
 * @author maliangnansheng
 * @date 2022/4/6 15:06
 */
@Data
public class LikeSearchDTO implements Serializable {

    /**
     * 文章id
     */
    private Integer articleId;

    /**
     * 点赞用户id
     */
    private Long likeUser;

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

## UserForumDTO

- **所属模块**: `bbs-user-facade`
- **完整类名**: `com.liang.bbs.user.facade.dto.UserForumDTO`
- **文件路径**: `bbs-user/bbs-user-facade/src/main/java/com/liang/bbs/user/facade/dto/UserForumDTO.java`

```java
package com.liang.bbs.user.facade.dto;

import com.liang.manage.auth.facade.dto.user.UserListDTO;
import lombok.Data;
import lombok.EqualsAndHashCode;

import java.io.Serializable;

/**
 * @author maliangnansheng
 * @date 2022/5/5 18:43
 */
@EqualsAndHashCode(callSuper = true)
@Data
public class UserForumDTO extends UserListDTO implements Serializable {
    /**
     * 获得的点赞数
     */
    private Long likeCount;

    /**
     * 获得的阅读量
     */
    private Long readCount;

    /**
     * 积分
     */
    private Integer points;

    /**
     * 等级（Lv6）
     */
    private String level;

    /**
     * 是否关注
     */
    private Boolean isFollow;

    private static final long serialVersionUID = 1L;
}
```

## UserLevelDTO

- **所属模块**: `bbs-user-facade`
- **完整类名**: `com.liang.bbs.user.facade.dto.UserLevelDTO`
- **文件路径**: `bbs-user/bbs-user-facade/src/main/java/com/liang/bbs/user/facade/dto/UserLevelDTO.java`

```java
package com.liang.bbs.user.facade.dto;

import lombok.Data;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * @author maliangnansheng
 * @date 2022/5/20 15:22
 */
@Data
public class UserLevelDTO implements Serializable {
    /**
     * 用户等级编号
     */
    private Integer id;

    /**
     * 用户id
     */
    private Long userId;

    /**
     * 等级（Lv6）
     */
    private String level;

    /**
     * 积分
     */
    private Integer points;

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

## UserOperateCountDTO

- **所属模块**: `bbs-user-facade`
- **完整类名**: `com.liang.bbs.user.facade.dto.UserOperateCountDTO`
- **文件路径**: `bbs-user/bbs-user-facade/src/main/java/com/liang/bbs/user/facade/dto/UserOperateCountDTO.java`

```java
package com.liang.bbs.user.facade.dto;

import lombok.Data;

import java.io.Serializable;

/**
 * @author maliangnansheng
 * @date 2023/3/7 14:30
 */
@Data
public class UserOperateCountDTO implements Serializable {

    /**
     * 文章数量
     */
    private Long articleCount;

    /**
     * 点赞数量
     */
    private Long likeCount;

    /**
     * 关注数量
     */
    private Long followCount;

    /**
     * 粉丝数量
     */
    private Long fanCount;

    private static final long serialVersionUID = 1L;

}
```

## UserSearchDTO

- **所属模块**: `bbs-user-facade`
- **完整类名**: `com.liang.bbs.user.facade.dto.UserSearchDTO`
- **文件路径**: `bbs-user/bbs-user-facade/src/main/java/com/liang/bbs/user/facade/dto/UserSearchDTO.java`

```java
package com.liang.bbs.user.facade.dto;

import lombok.Data;

import java.io.Serializable;

/**
 * @author maliangnansheng
 * @date 2022/4/6 15:06
 */
@Data
public class UserSearchDTO implements Serializable {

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

## 三、PO 实体类（`bbs-user-persistence`）

## DynamicPo

- **所属模块**: `bbs-user-persistence`
- **完整类名**: `com.liang.bbs.user.persistence.entity.DynamicPo`
- **文件路径**: `bbs-user/bbs-user-persistence/src/main/java/com/liang/bbs/user/persistence/entity/DynamicPo.java`

```java
package com.liang.bbs.user.persistence.entity;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * 对应数据表为：fs_dynamic
 * 
 * @author maliangnansheng
 * @date 2022/12/07 11:26
 */
@Data
@AllArgsConstructor
@NoArgsConstructor
public class DynamicPo implements Serializable {
    /**
     * 用户动态编号
     */
    private Integer id;

    /**
     * 类型（写文章、评论、点赞、关注等）
     */
    private String type;

    /**
     * 发起人
     */
    private Long userId;

    /**
     * 操作的对象ID（文章id、用户id等）
     */
    private String objectId;

    /**
     * 评论id
     */
    private Integer commentId;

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

## FollowPo

- **所属模块**: `bbs-user-persistence`
- **完整类名**: `com.liang.bbs.user.persistence.entity.FollowPo`
- **文件路径**: `bbs-user/bbs-user-persistence/src/main/java/com/liang/bbs/user/persistence/entity/FollowPo.java`

```java
package com.liang.bbs.user.persistence.entity;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * 对应数据表为：fs_follow
 *
 * @author maliangnansheng
 * @date 2022/04/18 18:14
 */
@Data
@AllArgsConstructor
@NoArgsConstructor
public class FollowPo implements Serializable {
    /**
     * 关注编号
     */
    private Integer id;

    /**
     * 发起关注的人
     */
    private Long fromUser;

    /**
     * 状态(0取消,1关注)
     */
    private Boolean state;

    /**
     * 被关注的人
     */
    private Long toUser;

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

## LikeCommentPo

- **所属模块**: `bbs-user-persistence`
- **完整类名**: `com.liang.bbs.user.persistence.entity.LikeCommentPo`
- **文件路径**: `bbs-user/bbs-user-persistence/src/main/java/com/liang/bbs/user/persistence/entity/LikeCommentPo.java`

```java
package com.liang.bbs.user.persistence.entity;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * 对应数据表为：fs_comment_like
 * 
 * @author maliangnansheng
 * @date 2022/05/23 10:27
 */
@Data
@AllArgsConstructor
@NoArgsConstructor
public class LikeCommentPo implements Serializable {
    /**
     * 评论点赞编号
     */
    private Integer id;

    /**
     * 评论id
     */
    private Integer commentId;

    /**
     * 状态(0取消,1点赞)
     */
    private Boolean state;

    /**
     * 评论点赞用户id
     */
    private Long likeUser;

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

## LikePo

- **所属模块**: `bbs-user-persistence`
- **完整类名**: `com.liang.bbs.user.persistence.entity.LikePo`
- **文件路径**: `bbs-user/bbs-user-persistence/src/main/java/com/liang/bbs/user/persistence/entity/LikePo.java`

```java
package com.liang.bbs.user.persistence.entity;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * 对应数据表为：fs_like
 *
 * @author maliangnansheng
 * @date 2022/04/18 21:29
 */
@Data
@AllArgsConstructor
@NoArgsConstructor
public class LikePo implements Serializable {
    /**
     * 点赞编号
     */
    private Integer id;

    /**
     * 文章id
     */
    private Integer articleId;

    /**
     * 状态(0取消,1点赞)
     */
    private Boolean state;

    /**
     * 点赞用户id
     */
    private Long likeUser;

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

## UserLevelPo

- **所属模块**: `bbs-user-persistence`
- **完整类名**: `com.liang.bbs.user.persistence.entity.UserLevelPo`
- **文件路径**: `bbs-user/bbs-user-persistence/src/main/java/com/liang/bbs/user/persistence/entity/UserLevelPo.java`

```java
package com.liang.bbs.user.persistence.entity;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.io.Serializable;
import java.time.LocalDateTime;

/**
 * 对应数据表为：fs_user_level
 * 
 * @author maliangnansheng
 * @date 2022/05/05 17:43
 */
@Data
@AllArgsConstructor
@NoArgsConstructor
public class UserLevelPo implements Serializable {
    /**
     * 用户等级编号
     */
    private Integer id;

    /**
     * 用户id
     */
    private Long userId;

    /**
     * 等级（Lv6）
     */
    private String level;

    /**
     * 积分
     */
    private Integer points;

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

## 四、Mapper Java 接口（`bbs-user-persistence`）

## DynamicPoMapper

- **所属模块**: `bbs-user-persistence`
- **完整类名**: `com.liang.bbs.user.persistence.mapper.DynamicPoMapper`
- **文件路径**: `bbs-user/bbs-user-persistence/src/main/java/com/liang/bbs/user/persistence/mapper/DynamicPoMapper.java`

```java
package com.liang.bbs.user.persistence.mapper;

import com.liang.bbs.user.persistence.entity.DynamicPo;
import com.liang.bbs.user.persistence.entity.DynamicPoExample;
import org.apache.ibatis.annotations.Param;

import java.util.List;

public interface DynamicPoMapper {
    /**
     * countByExample
     * 
     * @param example
     * @return 
     */
    long countByExample(DynamicPoExample example);

    /**
     * deleteByExample
     * 
     * @param example
     * @return 
     */
    int deleteByExample(DynamicPoExample example);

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
    int insert(DynamicPo record);

    /**
     * insertSelective
     * 
     * @param record
     * @return 
     */
    int insertSelective(DynamicPo record);

    /**
     * selectByExample
     * 
     * @param example
     * @return 
     */
    List<DynamicPo> selectByExample(DynamicPoExample example);

    /**
     * selectByPrimaryKey
     * 
     * @param id
     * @return 
     */
    DynamicPo selectByPrimaryKey(Integer id);

    /**
     * updateByExampleSelective
     * 
     * @param record
     * @param example
     * @return 
     */
    int updateByExampleSelective(@Param("record") DynamicPo record, @Param("example") DynamicPoExample example);

    /**
     * updateByExample
     * 
     * @param record
     * @param example
     * @return 
     */
    int updateByExample(@Param("record") DynamicPo record, @Param("example") DynamicPoExample example);

    /**
     * updateByPrimaryKeySelective
     * 
     * @param record
     * @return 
     */
    int updateByPrimaryKeySelective(DynamicPo record);

    /**
     * updateByPrimaryKey
     * 
     * @param record
     * @return 
     */
    int updateByPrimaryKey(DynamicPo record);
}
```

## FollowPoMapper

- **所属模块**: `bbs-user-persistence`
- **完整类名**: `com.liang.bbs.user.persistence.mapper.FollowPoMapper`
- **文件路径**: `bbs-user/bbs-user-persistence/src/main/java/com/liang/bbs/user/persistence/mapper/FollowPoMapper.java`

```java
package com.liang.bbs.user.persistence.mapper;

import com.liang.bbs.user.persistence.entity.FollowPo;
import com.liang.bbs.user.persistence.entity.FollowPoExample;
import org.apache.ibatis.annotations.Param;

import java.util.List;

public interface FollowPoMapper {
    /**
     * countByExample
     *
     * @param example
     * @return
     */
    long countByExample(FollowPoExample example);

    /**
     * deleteByExample
     *
     * @param example
     * @return
     */
    int deleteByExample(FollowPoExample example);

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
    int insert(FollowPo record);

    /**
     * insertSelective
     *
     * @param record
     * @return
     */
    int insertSelective(FollowPo record);

    /**
     * selectByExample
     *
     * @param example
     * @return
     */
    List<FollowPo> selectByExample(FollowPoExample example);

    /**
     * selectByPrimaryKey
     *
     * @param id
     * @return
     */
    FollowPo selectByPrimaryKey(Integer id);

    /**
     * updateByExampleSelective
     *
     * @param record
     * @param example
     * @return
     */
    int updateByExampleSelective(@Param("record") FollowPo record, @Param("example") FollowPoExample example);

    /**
     * updateByExample
     *
     * @param record
     * @param example
     * @return
     */
    int updateByExample(@Param("record") FollowPo record, @Param("example") FollowPoExample example);

    /**
     * updateByPrimaryKeySelective
     *
     * @param record
     * @return
     */
    int updateByPrimaryKeySelective(FollowPo record);

    /**
     * updateByPrimaryKey
     *
     * @param record
     * @return
     */
    int updateByPrimaryKey(FollowPo record);
}
```

## LikeCommentPoExMapper

- **所属模块**: `bbs-user-persistence`
- **完整类名**: `com.liang.bbs.user.persistence.mapper.LikeCommentPoExMapper`
- **文件路径**: `bbs-user/bbs-user-persistence/src/main/java/com/liang/bbs/user/persistence/mapper/LikeCommentPoExMapper.java`

```java
package com.liang.bbs.user.persistence.mapper;

import com.liang.bbs.user.persistence.entity.LikeCommentPo;
import org.apache.ibatis.annotations.Param;

import java.time.LocalDateTime;
import java.util.List;

/**
 * @author maliangnansheng
 */
public interface LikeCommentPoExMapper {

    /**
     * 获取所有通过审核文章的评论的点赞信息
     *
     * @param startTime
     * @param endTime
     * @return
     */
    List<LikeCommentPo> selectAllCommentLike(@Param("startTime") LocalDateTime startTime, @Param("endTime") LocalDateTime endTime);

}
```

## LikeCommentPoMapper

- **所属模块**: `bbs-user-persistence`
- **完整类名**: `com.liang.bbs.user.persistence.mapper.LikeCommentPoMapper`
- **文件路径**: `bbs-user/bbs-user-persistence/src/main/java/com/liang/bbs/user/persistence/mapper/LikeCommentPoMapper.java`

```java
package com.liang.bbs.user.persistence.mapper;

import com.liang.bbs.user.persistence.entity.LikeCommentPo;
import com.liang.bbs.user.persistence.entity.LikeCommentPoExample;
import org.apache.ibatis.annotations.Param;

import java.util.List;

public interface LikeCommentPoMapper {
    /**
     * countByExample
     * 
     * @param example
     * @return 
     */
    long countByExample(LikeCommentPoExample example);

    /**
     * deleteByExample
     * 
     * @param example
     * @return 
     */
    int deleteByExample(LikeCommentPoExample example);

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
    int insert(LikeCommentPo record);

    /**
     * insertSelective
     * 
     * @param record
     * @return 
     */
    int insertSelective(LikeCommentPo record);

    /**
     * selectByExample
     * 
     * @param example
     * @return 
     */
    List<LikeCommentPo> selectByExample(LikeCommentPoExample example);

    /**
     * selectByPrimaryKey
     * 
     * @param id
     * @return 
     */
    LikeCommentPo selectByPrimaryKey(Integer id);

    /**
     * updateByExampleSelective
     * 
     * @param record
     * @param example
     * @return 
     */
    int updateByExampleSelective(@Param("record") LikeCommentPo record, @Param("example") LikeCommentPoExample example);

    /**
     * updateByExample
     * 
     * @param record
     * @param example
     * @return 
     */
    int updateByExample(@Param("record") LikeCommentPo record, @Param("example") LikeCommentPoExample example);

    /**
     * updateByPrimaryKeySelective
     * 
     * @param record
     * @return 
     */
    int updateByPrimaryKeySelective(LikeCommentPo record);

    /**
     * updateByPrimaryKey
     * 
     * @param record
     * @return 
     */
    int updateByPrimaryKey(LikeCommentPo record);
}
```

## LikePoExMapper

- **所属模块**: `bbs-user-persistence`
- **完整类名**: `com.liang.bbs.user.persistence.mapper.LikePoExMapper`
- **文件路径**: `bbs-user/bbs-user-persistence/src/main/java/com/liang/bbs/user/persistence/mapper/LikePoExMapper.java`

```java
package com.liang.bbs.user.persistence.mapper;

import com.liang.bbs.user.persistence.entity.LikePo;
import org.apache.ibatis.annotations.Param;

import java.time.LocalDateTime;
import java.util.List;

/**
 * @author maliangnansheng
 */
public interface LikePoExMapper {

    /**
     * 通过用户id获取点赞的文章信息
     *
     * @param likeUser
     * @return
     */
    List<LikePo> selectArticleByUserId(Long likeUser);

    /**
     * 获取点赞的所有文章信息
     *
     * @param startTime
     * @param endTime
     * @return
     */
    List<LikePo> selectAllArticle(@Param("startTime") LocalDateTime startTime, @Param("endTime") LocalDateTime endTime);

}
```

## LikePoMapper

- **所属模块**: `bbs-user-persistence`
- **完整类名**: `com.liang.bbs.user.persistence.mapper.LikePoMapper`
- **文件路径**: `bbs-user/bbs-user-persistence/src/main/java/com/liang/bbs/user/persistence/mapper/LikePoMapper.java`

```java
package com.liang.bbs.user.persistence.mapper;

import com.liang.bbs.user.persistence.entity.LikePo;
import com.liang.bbs.user.persistence.entity.LikePoExample;
import org.apache.ibatis.annotations.Param;

import java.util.List;

public interface LikePoMapper {
    /**
     * countByExample
     *
     * @param example
     * @return
     */
    long countByExample(LikePoExample example);

    /**
     * deleteByExample
     *
     * @param example
     * @return
     */
    int deleteByExample(LikePoExample example);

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
    int insert(LikePo record);

    /**
     * insertSelective
     *
     * @param record
     * @return
     */
    int insertSelective(LikePo record);

    /**
     * selectByExample
     *
     * @param example
     * @return
     */
    List<LikePo> selectByExample(LikePoExample example);

    /**
     * selectByPrimaryKey
     *
     * @param id
     * @return
     */
    LikePo selectByPrimaryKey(Integer id);

    /**
     * updateByExampleSelective
     *
     * @param record
     * @param example
     * @return
     */
    int updateByExampleSelective(@Param("record") LikePo record, @Param("example") LikePoExample example);

    /**
     * updateByExample
     *
     * @param record
     * @param example
     * @return
     */
    int updateByExample(@Param("record") LikePo record, @Param("example") LikePoExample example);

    /**
     * updateByPrimaryKeySelective
     *
     * @param record
     * @return
     */
    int updateByPrimaryKeySelective(LikePo record);

    /**
     * updateByPrimaryKey
     *
     * @param record
     * @return
     */
    int updateByPrimaryKey(LikePo record);
}
```

## UserLevelPoMapper

- **所属模块**: `bbs-user-persistence`
- **完整类名**: `com.liang.bbs.user.persistence.mapper.UserLevelPoMapper`
- **文件路径**: `bbs-user/bbs-user-persistence/src/main/java/com/liang/bbs/user/persistence/mapper/UserLevelPoMapper.java`

```java
package com.liang.bbs.user.persistence.mapper;

import com.liang.bbs.user.persistence.entity.UserLevelPo;
import com.liang.bbs.user.persistence.entity.UserLevelPoExample;
import org.apache.ibatis.annotations.Param;

import java.util.List;

public interface UserLevelPoMapper {
    /**
     * countByExample
     * 
     * @param example
     * @return 
     */
    long countByExample(UserLevelPoExample example);

    /**
     * deleteByExample
     * 
     * @param example
     * @return 
     */
    int deleteByExample(UserLevelPoExample example);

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
    int insert(UserLevelPo record);

    /**
     * insertSelective
     * 
     * @param record
     * @return 
     */
    int insertSelective(UserLevelPo record);

    /**
     * selectByExample
     * 
     * @param example
     * @return 
     */
    List<UserLevelPo> selectByExample(UserLevelPoExample example);

    /**
     * selectByPrimaryKey
     * 
     * @param id
     * @return 
     */
    UserLevelPo selectByPrimaryKey(Integer id);

    /**
     * updateByExampleSelective
     * 
     * @param record
     * @param example
     * @return 
     */
    int updateByExampleSelective(@Param("record") UserLevelPo record, @Param("example") UserLevelPoExample example);

    /**
     * updateByExample
     * 
     * @param record
     * @param example
     * @return 
     */
    int updateByExample(@Param("record") UserLevelPo record, @Param("example") UserLevelPoExample example);

    /**
     * updateByPrimaryKeySelective
     * 
     * @param record
     * @return 
     */
    int updateByPrimaryKeySelective(UserLevelPo record);

    /**
     * updateByPrimaryKey
     * 
     * @param record
     * @return 
     */
    int updateByPrimaryKey(UserLevelPo record);
}
```

## 五、自定义扩展 SQL（*ExMapper.xml 全文）

## LikeCommentPoExMapper.xml

- **所属模块**: `bbs-user-persistence`
- **文件路径**: `bbs-user/bbs-user-persistence/src/main/resources/mybatis/mappers/LikeCommentPoExMapper.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.liang.bbs.user.persistence.mapper.LikeCommentPoExMapper">
  <resultMap id="BaseResultMap" type="com.liang.bbs.user.persistence.entity.LikeCommentPo">
    <id column="id" jdbcType="INTEGER" property="id" />
    <result column="comment_id" jdbcType="INTEGER" property="commentId" />
    <result column="state" jdbcType="BIT" property="state" />
    <result column="like_user" jdbcType="BIGINT" property="likeUser" />
    <result column="create_time" jdbcType="TIMESTAMP" property="createTime" />
    <result column="update_time" jdbcType="TIMESTAMP" property="updateTime" />
  </resultMap>

  <sql id="Base_Column_List">
    fs_comment_like.id, fs_comment_like.comment_id, fs_comment_like.`state`, fs_comment_like.like_user, fs_comment_like.create_time, fs_comment_like.update_time
  </sql>

  <select id="selectAllCommentLike" resultMap="BaseResultMap">
    select
    <include refid="Base_Column_List"/>
    from fs_comment_like left join fs_comment on fs_comment_like.comment_id = fs_comment.id
    where fs_comment_like.state = 1
    and fs_comment.is_deleted = 0
    and fs_comment.state = 1
    and fs_comment_like.create_time between #{startTime} and #{endTime}
  </select>

</mapper>
```

## LikePoExMapper.xml

- **所属模块**: `bbs-user-persistence`
- **文件路径**: `bbs-user/bbs-user-persistence/src/main/resources/mybatis/mappers/LikePoExMapper.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.liang.bbs.user.persistence.mapper.LikePoExMapper">
  <resultMap id="BaseResultMap" type="com.liang.bbs.user.persistence.entity.LikePo">
    <id column="id" jdbcType="INTEGER" property="id" />
    <result column="article_id" jdbcType="INTEGER" property="articleId" />
    <result column="state" jdbcType="BIT" property="state" />
    <result column="like_user" jdbcType="BIGINT" property="likeUser" />
    <result column="create_time" jdbcType="TIMESTAMP" property="createTime" />
    <result column="update_time" jdbcType="TIMESTAMP" property="updateTime" />
  </resultMap>

  <sql id="Base_Column_List">
    fs_like.id, fs_like.article_id, fs_like.`state`, fs_like.like_user, fs_like.create_time, fs_like.update_time
  </sql>

  <select id="selectArticleByUserId" parameterType="java.lang.Long" resultMap="BaseResultMap">
    select
    <include refid="Base_Column_List"/>
    from fs_like left join fs_article on fs_like.article_id = fs_article.id
    where fs_like.state = 1
    and fs_like.like_user = #{likeUser}
    and fs_article.state = 1
    order by fs_like.id desc
  </select>

  <select id="selectAllArticle" resultMap="BaseResultMap">
    select
    <include refid="Base_Column_List"/>
    from fs_like left join fs_article on fs_like.article_id = fs_article.id
    where fs_like.state = 1
    and fs_article.state = 1
    and fs_like.create_time between #{startTime} and #{endTime}
  </select>

</mapper>
```

## 六、基础 MyBatis 映射摘要（*PoMapper.xml）

### DynamicPoMapper.xml（MyBatis 生成基础映射摘要）

- **文件路径**: `bbs-user/bbs-user-persistence/src/main/resources/mybatis/mappers/DynamicPoMapper.xml`
- **Namespace**: `com.liang.bbs.user.persistence.mapper.DynamicPoMapper`
- **目标表**: `fs_dynamic`
- **字段映射 (column → property)**: `id`→`id`(INTEGER), `type`→`type`(VARCHAR), `user_id`→`userId`(BIGINT), `object_id`→`objectId`(VARCHAR), `comment_id`→`commentId`(INTEGER), `create_time`→`createTime`(TIMESTAMP), `update_time`→`updateTime`(TIMESTAMP)
- **标准 CRUD Statement IDs**: `selectByExample`, `selectByPrimaryKey`, `deleteByPrimaryKey`, `deleteByExample`, `insert`, `insertSelective`, `countByExample`, `updateByExampleSelective`, `updateByExample`, `updateByPrimaryKeySelective`, `updateByPrimaryKey`

### FollowPoMapper.xml（MyBatis 生成基础映射摘要）

- **文件路径**: `bbs-user/bbs-user-persistence/src/main/resources/mybatis/mappers/FollowPoMapper.xml`
- **Namespace**: `com.liang.bbs.user.persistence.mapper.FollowPoMapper`
- **目标表**: `fs_follow`
- **字段映射 (column → property)**: `id`→`id`(INTEGER), `from_user`→`fromUser`(BIGINT), `state`→`state`(BIT), `to_user`→`toUser`(BIGINT), `create_time`→`createTime`(TIMESTAMP), `update_time`→`updateTime`(TIMESTAMP)
- **标准 CRUD Statement IDs**: `selectByExample`, `selectByPrimaryKey`, `deleteByPrimaryKey`, `deleteByExample`, `insert`, `insertSelective`, `countByExample`, `updateByExampleSelective`, `updateByExample`, `updateByPrimaryKeySelective`, `updateByPrimaryKey`

### LikeCommentPoMapper.xml（MyBatis 生成基础映射摘要）

- **文件路径**: `bbs-user/bbs-user-persistence/src/main/resources/mybatis/mappers/LikeCommentPoMapper.xml`
- **Namespace**: `com.liang.bbs.user.persistence.mapper.LikeCommentPoMapper`
- **目标表**: `fs_comment_like`
- **字段映射 (column → property)**: `id`→`id`(INTEGER), `comment_id`→`commentId`(INTEGER), `state`→`state`(BIT), `like_user`→`likeUser`(BIGINT), `create_time`→`createTime`(TIMESTAMP), `update_time`→`updateTime`(TIMESTAMP)
- **标准 CRUD Statement IDs**: `selectByExample`, `selectByPrimaryKey`, `deleteByPrimaryKey`, `deleteByExample`, `insert`, `insertSelective`, `countByExample`, `updateByExampleSelective`, `updateByExample`, `updateByPrimaryKeySelective`, `updateByPrimaryKey`

### LikePoMapper.xml（MyBatis 生成基础映射摘要）

- **文件路径**: `bbs-user/bbs-user-persistence/src/main/resources/mybatis/mappers/LikePoMapper.xml`
- **Namespace**: `com.liang.bbs.user.persistence.mapper.LikePoMapper`
- **目标表**: `fs_like`
- **字段映射 (column → property)**: `id`→`id`(INTEGER), `article_id`→`articleId`(INTEGER), `state`→`state`(BIT), `like_user`→`likeUser`(BIGINT), `create_time`→`createTime`(TIMESTAMP), `update_time`→`updateTime`(TIMESTAMP)
- **标准 CRUD Statement IDs**: `selectByExample`, `selectByPrimaryKey`, `deleteByPrimaryKey`, `deleteByExample`, `insert`, `insertSelective`, `countByExample`, `updateByExampleSelective`, `updateByExample`, `updateByPrimaryKeySelective`, `updateByPrimaryKey`

### UserLevelPoMapper.xml（MyBatis 生成基础映射摘要）

- **文件路径**: `bbs-user/bbs-user-persistence/src/main/resources/mybatis/mappers/UserLevelPoMapper.xml`
- **Namespace**: `com.liang.bbs.user.persistence.mapper.UserLevelPoMapper`
- **目标表**: `fs_user_level`
- **字段映射 (column → property)**: `id`→`id`(INTEGER), `user_id`→`userId`(BIGINT), `level`→`level`(VARCHAR), `points`→`points`(INTEGER), `create_time`→`createTime`(TIMESTAMP), `update_time`→`updateTime`(TIMESTAMP)
- **标准 CRUD Statement IDs**: `selectByExample`, `selectByPrimaryKey`, `deleteByPrimaryKey`, `deleteByExample`, `insert`, `insertSelective`, `countByExample`, `updateByExampleSelective`, `updateByExample`, `updateByPrimaryKeySelective`, `updateByPrimaryKey`

