# bbs-user-service 模块：用户域业务服务实现与定时任务

## 一、ServiceImpl 实现类

## DynamicServiceImpl

- **所属模块**: `bbs-user-service`
- **完整类名**: `com.liang.bbs.user.service.impl.DynamicServiceImpl`
- **文件路径**: `bbs-user/bbs-user-service/src/main/java/com/liang/bbs/user/service/impl/DynamicServiceImpl.java`

```java
package com.liang.bbs.user.service.impl;

import com.github.pagehelper.PageHelper;
import com.github.pagehelper.PageInfo;
import com.liang.bbs.article.facade.dto.ArticleDTO;
import com.liang.bbs.article.facade.dto.CommentDTO;
import com.liang.bbs.article.facade.server.ArticleService;
import com.liang.bbs.article.facade.server.CommentService;
import com.liang.bbs.common.enums.DynamicTypeEnum;
import com.liang.bbs.user.facade.dto.DynamicDTO;
import com.liang.bbs.user.facade.dto.FollowDTO;
import com.liang.bbs.user.facade.dto.LikeCommentDTO;
import com.liang.bbs.user.facade.dto.LikeDTO;
import com.liang.bbs.user.facade.server.DynamicService;
import com.liang.bbs.user.facade.server.FollowService;
import com.liang.bbs.user.facade.server.LikeCommentService;
import com.liang.bbs.user.facade.server.LikeService;
import com.liang.bbs.user.persistence.entity.DynamicPo;
import com.liang.bbs.user.persistence.entity.DynamicPoExample;
import com.liang.bbs.user.persistence.mapper.DynamicPoMapper;
import com.liang.bbs.user.service.mapstruct.DynamicMS;
import com.liang.manage.auth.facade.dto.user.UserDTO;
import com.liang.manage.auth.facade.server.UserService;
import com.liang.nansheng.common.enums.ResponseCode;
import com.liang.nansheng.common.utils.CommonUtils;
import com.liang.nansheng.common.web.exception.BusinessException;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.collections4.CollectionUtils;
import org.apache.dubbo.config.annotation.DubboReference;
import org.apache.dubbo.config.annotation.Reference;
import org.apache.dubbo.config.annotation.Service;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:36
 */
@Slf4j
@Component
@Service
public class DynamicServiceImpl implements DynamicService {
    @Autowired
    private DynamicPoMapper dynamicPoMapper;

    @DubboReference
    private ArticleService articleService;

    @DubboReference
    private CommentService commentService;

    @DubboReference
    private UserService userService;

    @Autowired
    private LikeService likeService;

    @Autowired
    private LikeCommentService likeCommentService;

    @Autowired
    private FollowService followService;

    /**
     * 获取用户的动态信息
     *
     * @param userId
     * @param currentPage
     * @param pageSize
     * @return
     */
    @Override
    public PageInfo<DynamicDTO> getByUserId(Long userId, Integer currentPage, Integer pageSize) {
        DynamicPoExample example = new DynamicPoExample();
        example.createCriteria().andUserIdEqualTo(userId);
        example.setOrderByClause("create_time desc");

        PageHelper.startPage(currentPage, pageSize);
        List<DynamicPo> dynamicPos = dynamicPoMapper.selectByExample(example);
        PageInfo<DynamicDTO> pageInfo = DynamicMS.INSTANCE.toPage(new PageInfo<>(dynamicPos));
        if (CollectionUtils.isNotEmpty(pageInfo.getList())) {
            pageInfo.getList().forEach(dynamicDTO -> {
                UserDTO userDTO = userService.getById(dynamicDTO.getUserId());
                dynamicDTO.setUserName(userDTO.getName());
                dynamicDTO.setPicture(userDTO.getPicture());
                // 文章相关
                if (DynamicTypeEnum.writeArticle.name().equals(dynamicDTO.getType()) ||
                        DynamicTypeEnum.likeArticle.name().equals(dynamicDTO.getType()) ||
                        DynamicTypeEnum.commentArticle.name().equals(dynamicDTO.getType())) {
                    List<ArticleDTO> articleDTOS = articleService.getByIds(Collections.singletonList(Integer.parseInt(dynamicDTO.getObjectId())), null, null);
                    dynamicDTO.setTitle(articleDTOS.get(0).getTitle());
                }
                // 评论相关
                if (DynamicTypeEnum.likeComment.name().equals(dynamicDTO.getType()) ||
                        DynamicTypeEnum.commentReply.name().equals(dynamicDTO.getType())) {
                    List<ArticleDTO> articleDTOS = articleService.getByIds(Collections.singletonList(Integer.parseInt(dynamicDTO.getObjectId())), null, null);
                    dynamicDTO.setTitle(articleDTOS.get(0).getTitle() + " > " + CommonUtils.html2Text(commentService.getById(dynamicDTO.getCommentId()).getContent()));
                }
                if (DynamicTypeEnum.followUser.name().equals(dynamicDTO.getType())) {
                    UserDTO userDTO1 = userService.getById(Long.parseLong(dynamicDTO.getObjectId()));
                    dynamicDTO.setTitle(userDTO1.getName());
                }
            });
        }

        return pageInfo;
    }

    /**
     * 创建用户动态信息
     *
     * @param dynamicDTO
     * @return
     */
    @Override
    public Boolean create(DynamicDTO dynamicDTO) {
        if (dynamicPoMapper.insertSelective(DynamicMS.INSTANCE.toPo(dynamicDTO)) <= 0) {
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "添加用户动态失败");
        }

        return true;
    }

    @Override
    public Boolean verifyExist(DynamicDTO dynamicDTO) {
        DynamicPoExample example = new DynamicPoExample();
        DynamicPoExample.Criteria criteria = example.createCriteria();
        criteria.andTypeEqualTo(dynamicDTO.getType())
                .andUserIdEqualTo(dynamicDTO.getUserId())
                .andObjectIdEqualTo(dynamicDTO.getObjectId());
        if (dynamicDTO.getCommentId() != null) {
            criteria.andCommentIdEqualTo(dynamicDTO.getCommentId());
        }
        List<DynamicPo> dynamicPos = dynamicPoMapper.selectByExample(example);

        return CollectionUtils.isNotEmpty(dynamicPos);
    }

    /**
     * 删除用户动态信息
     *
     * @param startTime
     * @param endTime
     * @return
     */
    @Override
    public Boolean delete(LocalDateTime startTime, LocalDateTime endTime) {
        DynamicPoExample example = new DynamicPoExample();
        if (startTime != null && endTime != null) {
            example.createCriteria().andCreateTimeBetween(startTime, endTime);
        }

        return dynamicPoMapper.deleteByExample(example) > 0;
    }

    /**
     * 更新所有用户的动态信息
     *
     * @return
     */
    @Override
    public void updateAll() {
//        DateTimeFormatter df = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
//        LocalDateTime startTime = LocalDateTime.parse("2000-01-01 00:00:00", df);
        LocalDateTime startTime = CommonUtils.getYesterdayStartTime();
        LocalDateTime endTime = CommonUtils.getCurrentEndTime();
        List<DynamicDTO> dynamicDTOS = new ArrayList<>();
        // 写文章
        List<ArticleDTO> articleDTOS = articleService.getPassAll(startTime, endTime);
        if (CollectionUtils.isNotEmpty(articleDTOS)) {
            articleDTOS.forEach(articleDTO -> {
                DynamicDTO dynamicDTO = new DynamicDTO();
                dynamicDTO.setType(DynamicTypeEnum.writeArticle.name());
                dynamicDTO.setUserId(articleDTO.getCreateUser());
                dynamicDTO.setObjectId(String.valueOf(articleDTO.getId()));
                dynamicDTO.setCreateTime(articleDTO.getCreateTime());
                dynamicDTO.setUpdateTime(dynamicDTO.getCreateTime());
                dynamicDTOS.add(dynamicDTO);
            });
        }

        // 点赞文章
        List<LikeDTO> likeDTOS = likeService.getPaasAll(startTime, endTime);
        if (CollectionUtils.isNotEmpty(likeDTOS)) {
            likeDTOS.forEach(likeDTO -> {
                DynamicDTO dynamicDTO = new DynamicDTO();
                dynamicDTO.setType(DynamicTypeEnum.likeArticle.name());
                dynamicDTO.setUserId(likeDTO.getLikeUser());
                dynamicDTO.setObjectId(String.valueOf(likeDTO.getArticleId()));
                dynamicDTO.setCreateTime(likeDTO.getCreateTime());
                dynamicDTO.setUpdateTime(dynamicDTO.getCreateTime());
                dynamicDTOS.add(dynamicDTO);
            });
        }

        // 点赞评论
        List<LikeCommentDTO> likeCommentDTOS = likeCommentService.getPaasAll(startTime, endTime);
        if (CollectionUtils.isNotEmpty(likeCommentDTOS)) {
            likeCommentDTOS.forEach(likeCommentDTO -> {
                DynamicDTO dynamicDTO = new DynamicDTO();
                dynamicDTO.setType(DynamicTypeEnum.likeComment.name());
                dynamicDTO.setUserId(likeCommentDTO.getLikeUser());
                dynamicDTO.setObjectId(String.valueOf(commentService.getArticleIdByCommentId(likeCommentDTO.getCommentId())));
                dynamicDTO.setCommentId(likeCommentDTO.getCommentId());
                dynamicDTO.setCreateTime(likeCommentDTO.getCreateTime());
                dynamicDTO.setUpdateTime(dynamicDTO.getCreateTime());
                dynamicDTOS.add(dynamicDTO);
            });
        }

        // 评论文章
        List<CommentDTO> commentDTOS = commentService.getAllArticleComment(startTime, endTime);
        if (CollectionUtils.isNotEmpty(commentDTOS)) {
            commentDTOS.forEach(commentDTO -> {
                DynamicDTO dynamicDTO = new DynamicDTO();
                dynamicDTO.setType(DynamicTypeEnum.commentArticle.name());
                dynamicDTO.setUserId(commentDTO.getCommentUser());
                dynamicDTO.setObjectId(String.valueOf(commentDTO.getArticleId()));
                dynamicDTO.setCommentId(commentDTO.getId());
                dynamicDTO.setCreateTime(commentDTO.getCreateTime());
                dynamicDTO.setUpdateTime(dynamicDTO.getCreateTime());
                dynamicDTOS.add(dynamicDTO);
            });
        }

        // 评论回复
        List<CommentDTO> allCommentReply = commentService.getAllCommentReply(startTime, endTime);
        if (CollectionUtils.isNotEmpty(allCommentReply)) {
            allCommentReply.forEach(commentDTO -> {
                DynamicDTO dynamicDTO = new DynamicDTO();
                dynamicDTO.setType(DynamicTypeEnum.commentReply.name());
                dynamicDTO.setUserId(commentDTO.getCommentUser());
                dynamicDTO.setObjectId(String.valueOf(commentDTO.getArticleId()));
                dynamicDTO.setCommentId(commentDTO.getPreId());
                dynamicDTO.setCreateTime(commentDTO.getCreateTime());
                dynamicDTO.setUpdateTime(dynamicDTO.getCreateTime());
                dynamicDTOS.add(dynamicDTO);
            });
        }

        // 关注
        List<FollowDTO> followDTOS = followService.getPaasAll(startTime, endTime);
        if (CollectionUtils.isNotEmpty(followDTOS)) {
            followDTOS.forEach(followDTO -> {
                DynamicDTO dynamicDTO = new DynamicDTO();
                dynamicDTO.setType(DynamicTypeEnum.followUser.name());
                dynamicDTO.setUserId(followDTO.getFromUser());
                dynamicDTO.setObjectId(String.valueOf(followDTO.getToUser()));
                dynamicDTO.setCreateTime(followDTO.getCreateTime());
                dynamicDTO.setUpdateTime(dynamicDTO.getCreateTime());
                dynamicDTOS.add(dynamicDTO);
            });
        }

        log.info("dynamicDTOS size: {}", dynamicDTOS.size());
        if (CollectionUtils.isNotEmpty(dynamicDTOS)) {
            dynamicDTOS.forEach(dynamicDTO -> {
                if (!this.verifyExist(dynamicDTO)) {
                    this.create(dynamicDTO);
                }
            });
        }
    }
}
```

## FollowServiceImpl

- **所属模块**: `bbs-user-service`
- **完整类名**: `com.liang.bbs.user.service.impl.FollowServiceImpl`
- **文件路径**: `bbs-user/bbs-user-service/src/main/java/com/liang/bbs/user/service/impl/FollowServiceImpl.java`

```java
package com.liang.bbs.user.service.impl;

import com.github.pagehelper.PageHelper;
import com.github.pagehelper.PageInfo;
import com.liang.bbs.article.facade.dto.ArticleReadDTO;
import com.liang.bbs.article.facade.server.ArticleService;
import com.liang.bbs.user.facade.dto.FollowCountDTO;
import com.liang.bbs.user.facade.dto.FollowDTO;
import com.liang.bbs.user.facade.dto.FollowSearchDTO;
import com.liang.bbs.user.facade.server.FollowService;
import com.liang.bbs.user.facade.server.LikeService;
import com.liang.bbs.user.facade.server.UserLevelService;
import com.liang.bbs.user.persistence.entity.FollowPo;
import com.liang.bbs.user.persistence.entity.FollowPoExample;
import com.liang.bbs.user.persistence.mapper.FollowPoMapper;
import com.liang.bbs.user.service.mapstruct.FollowMS;
import com.liang.manage.auth.facade.dto.user.UserDTO;
import com.liang.manage.auth.facade.server.UserService;
import com.liang.nansheng.common.auth.UserSsoDTO;
import com.liang.nansheng.common.enums.ResponseCode;
import com.liang.nansheng.common.web.exception.BusinessException;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.collections4.CollectionUtils;
import org.apache.dubbo.config.annotation.DubboReference;
import org.apache.dubbo.config.annotation.Reference;
import org.apache.dubbo.config.annotation.Service;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

import java.time.LocalDateTime;
import java.util.Collections;
import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:36
 */
@Slf4j
@Component
@Service
public class FollowServiceImpl implements FollowService {
    @Autowired
    private FollowPoMapper followPoMapper;

    @DubboReference
    private UserService userService;

    @DubboReference
    private ArticleService articleService;

    @Autowired
    private UserLevelService userlevelService;

    @Autowired
    private LikeService likeService;

    /**
     * 获取所有的关注
     *
     * @param startTime
     * @param endTime
     * @return
     */
    @Override
    public List<FollowDTO> getPaasAll(LocalDateTime startTime, LocalDateTime endTime) {
        FollowPoExample example = new FollowPoExample();
        example.createCriteria().andStateEqualTo(true)
                .andCreateTimeBetween(startTime, endTime);
        return FollowMS.INSTANCE.toDTO(followPoMapper.selectByExample(example));
    }

    /**
     * 获取关注的用户信息
     *
     * @param followSearchDTO
     * @param currentUser
     * @return
     */
    @Override
    public PageInfo<FollowDTO> getFollowUsers(FollowSearchDTO followSearchDTO, UserSsoDTO currentUser) {
        // 获取大牛（粉丝的id）
        Long getBigCow = followSearchDTO.getGetBigCow();
        // 获取粉丝（大牛的id）
        Long getFan = followSearchDTO.getGetFan();
        if (getBigCow == null && getFan == null) {
            throw BusinessException.build(ResponseCode.NOT_EXISTS, "参数不合规");
        }
        if (getBigCow != null && getFan != null) {
            throw BusinessException.build(ResponseCode.NOT_EXISTS, "参数不合规");
        }
        FollowPoExample example = new FollowPoExample();
        FollowPoExample.Criteria criteria = example.createCriteria().andStateEqualTo(true);
        if (getBigCow != null) {
            // 获取大牛信息
            criteria.andFromUserEqualTo(getBigCow);
        }
        if (getFan != null) {
            // 获取粉丝信息
            criteria.andToUserEqualTo(getFan);
        }
        example.setOrderByClause("`id` desc");

        PageHelper.startPage(followSearchDTO.getCurrentPage(), followSearchDTO.getPageSize());
        List<FollowPo> followPos = followPoMapper.selectByExample(example);
        PageInfo<FollowDTO> pageInfo = FollowMS.INSTANCE.toPage(new PageInfo<>(followPos));
        pageInfo.getList().forEach(followDTO -> {
            UserDTO userDTO = new UserDTO();
            if (getBigCow != null) {
                userDTO = userService.getById(followDTO.getToUser());
            }
            if (getFan != null) {
                userDTO = userService.getById(followDTO.getFromUser());
            }
            followDTO.setName(userDTO.getName());
            followDTO.setPicture(userDTO.getPicture());
            followDTO.setIntro(userDTO.getIntro());
            followDTO.setLevel(userlevelService.getByUserId(userDTO.getId()).get(0).getLevel());
            followDTO.setLikeCount(likeService.getUserLikeCount(userDTO.getId()));
            List<ArticleReadDTO> articleReadDTOS = articleService.getUserReadCount(Collections.singletonList(userDTO.getId()));
            followDTO.setReadCount(CollectionUtils.isEmpty(articleReadDTOS) ? 0L : articleReadDTOS.get(0).getArticleReadCount());
            // 通过fromUser和toUser获取关注信息
            if (currentUser != null) {
                FollowDTO followed = getByFromToUser(currentUser.getUserId(), userDTO.getId(), false);
                if (followed != null) {
                    followDTO.setIsFollow(true);
                }
            }
        });

        return pageInfo;
    }

    /**
     * 通过id或者关注信息
     *
     * @param id
     * @return
     */
    @Override
    public FollowDTO getById(Integer id) {
        return FollowMS.INSTANCE.toDTO(followPoMapper.selectByPrimaryKey(id));
    }

    /**
     * 通过fromUser和toUser获取关注信息
     *
     * @param fromUser
     * @param toUser
     * @param isAll true:不区分关注与否，false:只查询关注了的
     * @return
     */
    @Override
    public FollowDTO getByFromToUser(Long fromUser, Long toUser, Boolean isAll) {
        FollowPoExample example = new FollowPoExample();
        FollowPoExample.Criteria criteria = example.createCriteria().andFromUserEqualTo(fromUser)
                .andToUserEqualTo(toUser);
        if (!isAll) {
            criteria.andStateEqualTo(true);
        }

        List<FollowPo> followPos = followPoMapper.selectByExample(example);
        if (CollectionUtils.isEmpty(followPos)) {
            return null;
        }

        return FollowMS.INSTANCE.toDTO(followPos.get(0));
    }

    /**
     * 更新关注状态
     *
     * @param fromUser
     * @param toUser
     * @return
     */
    @Override
    public Boolean updateFollowState(Long fromUser, Long toUser) {
        if (fromUser.equals(toUser)) {
            throw BusinessException.build(ResponseCode.DATA_ILLEGAL, "不可以关注自己");
        }
        FollowDTO followDTO = getByFromToUser(fromUser, toUser, true);
        LocalDateTime now = LocalDateTime.now();
        // 没有，新增
        if (followDTO == null) {
            FollowPo followPo = new FollowPo();
            followPo.setFromUser(fromUser);
            followPo.setToUser(toUser);
            followPo.setState(true);
            followPo.setCreateTime(now);
            followPo.setUpdateTime(now);
            if (followPoMapper.insertSelective(followPo) <= 0) {
                throw BusinessException.build(ResponseCode.OPERATE_FAIL, "添加关注失败");
            }
        } else {
            FollowPo followPo = new FollowPo();
            followPo.setId(followDTO.getId());
            // 状态取反
            followPo.setState(!followDTO.getState());
            followPo.setUpdateTime(now);
            if (followPoMapper.updateByPrimaryKeySelective(followPo) <= 0) {
                throw BusinessException.build(ResponseCode.OPERATE_FAIL, "更新关注状态失败");
            }
        }

        return true;
    }

    /**
     * 获取关注/粉丝数量
     *
     * @param userId
     * @return
     */
    @Override
    public FollowCountDTO getFollowCount(Long userId) {
        // 关注数量
        FollowCountDTO followCountDTO = new FollowCountDTO();
        FollowPoExample example = new FollowPoExample();
        example.createCriteria().andStateEqualTo(true)
                .andFromUserEqualTo(userId);
        followCountDTO.setFollowCount(followPoMapper.countByExample(example));

        // 粉丝数量
        FollowPoExample example2 = new FollowPoExample();
        example2.createCriteria().andStateEqualTo(true)
                .andToUserEqualTo(userId);
        followCountDTO.setFanCount(followPoMapper.countByExample(example2));

        return followCountDTO;
    }
}
```

## LikeCommentServiceImpl

- **所属模块**: `bbs-user-service`
- **完整类名**: `com.liang.bbs.user.service.impl.LikeCommentServiceImpl`
- **文件路径**: `bbs-user/bbs-user-service/src/main/java/com/liang/bbs/user/service/impl/LikeCommentServiceImpl.java`

```java
package com.liang.bbs.user.service.impl;

import com.liang.bbs.user.facade.dto.LikeCommentDTO;
import com.liang.bbs.user.facade.server.LikeCommentService;
import com.liang.bbs.user.persistence.entity.LikeCommentPo;
import com.liang.bbs.user.persistence.entity.LikeCommentPoExample;
import com.liang.bbs.user.persistence.mapper.LikeCommentPoExMapper;
import com.liang.bbs.user.persistence.mapper.LikeCommentPoMapper;
import com.liang.bbs.user.service.mapstruct.LikeCommentMS;
import com.liang.nansheng.common.auth.UserSsoDTO;
import com.liang.nansheng.common.enums.ResponseCode;
import com.liang.nansheng.common.web.exception.BusinessException;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.collections4.CollectionUtils;
import org.apache.dubbo.config.annotation.Service;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

import java.time.LocalDateTime;
import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:36
 */
@Slf4j
@Component
@Service
public class LikeCommentServiceImpl implements LikeCommentService {
    @Autowired
    private LikeCommentPoMapper likeCommentPoMapper;

    @Autowired
    private LikeCommentPoExMapper likeCommentPoExMapper;

    @Override
    public List<LikeCommentDTO> getPaasAll(LocalDateTime startTime, LocalDateTime endTime) {
        return LikeCommentMS.INSTANCE.toDTO(likeCommentPoExMapper.selectAllCommentLike(startTime, endTime));
    }

    /**
     * 获取评论的点赞数量
     *
     * @param commentId
     * @return
     */
    @Override
    public Long getLikeCountCommentId(Integer commentId) {
        LikeCommentPoExample example = new LikeCommentPoExample();
        example.createCriteria().andStateEqualTo(true)
                .andCommentIdEqualTo(commentId);
        return likeCommentPoMapper.countByExample(example);
    }

    /**
     * 是否点赞
     *
     * @param commentId
     * @param userId
     * @return
     */
    @Override
    public Boolean isLike(Integer commentId, Long userId) {
        LikeCommentPoExample example = new LikeCommentPoExample();
        example.createCriteria().andStateEqualTo(true)
                .andCommentIdEqualTo(commentId)
                .andLikeUserEqualTo(userId);
        return likeCommentPoMapper.countByExample(example) > 0;
    }

    /**
     * 更新点赞状态
     *
     * @param commentId
     * @param currentUser
     * @return
     */
    @Override
    public Boolean updateLikeCommentState(Integer commentId, UserSsoDTO currentUser) {
        LikeCommentDTO commentDTO = getByCommentIdUserId(commentId, currentUser.getUserId());
        LocalDateTime now = LocalDateTime.now();
        // 没有，新增
        if (commentDTO == null) {
            LikeCommentPo likeCommentPo = new LikeCommentPo();
            likeCommentPo.setCommentId(commentId);
            likeCommentPo.setState(true);
            likeCommentPo.setLikeUser(currentUser.getUserId());
            likeCommentPo.setCreateTime(now);
            likeCommentPo.setUpdateTime(now);
            if (likeCommentPoMapper.insertSelective(likeCommentPo) <= 0) {
                throw BusinessException.build(ResponseCode.OPERATE_FAIL, "添加评论点赞失败");
            }
        } else {
            // 状态取反
            commentDTO.setState(!commentDTO.getState());
            commentDTO.setUpdateTime(now);
            if (likeCommentPoMapper.updateByPrimaryKeySelective(LikeCommentMS.INSTANCE.toPo(commentDTO)) <= 0) {
                throw BusinessException.build(ResponseCode.OPERATE_FAIL, "更新评论点赞状态失败");
            }
        }

        return true;
    }

    /**
     * 通过评论id和用户id获取点赞信息
     *
     * @param commentId
     * @param userId
     * @return
     */
    @Override
    public LikeCommentDTO getByCommentIdUserId(Integer commentId, Long userId) {
        LikeCommentPoExample example = new LikeCommentPoExample();
        example.createCriteria().andCommentIdEqualTo(commentId).andLikeUserEqualTo(userId);
        List<LikeCommentDTO> likeCommentDTOS = LikeCommentMS.INSTANCE.toDTO(likeCommentPoMapper.selectByExample(example));
        if (CollectionUtils.isEmpty(likeCommentDTOS)) {
            return null;
        }
        return likeCommentDTOS.get(0);
    }

}
```

## LikeServiceImpl

- **所属模块**: `bbs-user-service`
- **完整类名**: `com.liang.bbs.user.service.impl.LikeServiceImpl`
- **文件路径**: `bbs-user/bbs-user-service/src/main/java/com/liang/bbs/user/service/impl/LikeServiceImpl.java`

```java
package com.liang.bbs.user.service.impl;

import com.github.pagehelper.PageHelper;
import com.github.pagehelper.PageInfo;
import com.liang.bbs.article.facade.dto.ArticleDTO;
import com.liang.bbs.article.facade.server.ArticleService;
import com.liang.bbs.common.enums.ArticleStateEnum;
import com.liang.bbs.user.facade.dto.LikeDTO;
import com.liang.bbs.user.facade.dto.LikeSearchDTO;
import com.liang.bbs.user.facade.server.LikeService;
import com.liang.bbs.user.persistence.entity.LikePo;
import com.liang.bbs.user.persistence.entity.LikePoExample;
import com.liang.bbs.user.persistence.mapper.LikePoExMapper;
import com.liang.bbs.user.persistence.mapper.LikePoMapper;
import com.liang.bbs.user.service.mapstruct.LikeMS;
import com.liang.nansheng.common.auth.UserSsoDTO;
import com.liang.nansheng.common.enums.ResponseCode;
import com.liang.nansheng.common.web.exception.BusinessException;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.collections4.CollectionUtils;
import org.apache.dubbo.config.annotation.DubboReference;
import org.apache.dubbo.config.annotation.Reference;
import org.apache.dubbo.config.annotation.Service;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

import java.time.LocalDateTime;
import java.util.List;
import java.util.stream.Collectors;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:36
 */
@Slf4j
@Component
@Service
public class LikeServiceImpl implements LikeService {
    @Autowired
    private LikePoMapper likePoMapper;

    @Autowired
    private LikePoExMapper likePoExMapper;

    @DubboReference
    private ArticleService articleService;

    /**
     * 获取所有点赞的通过审核的文章信息
     *
     * @param startTime
     * @param endTime
     * @return
     */
    @Override
    public List<LikeDTO> getPaasAll(LocalDateTime startTime, LocalDateTime endTime) {
        return LikeMS.INSTANCE.toDTO(likePoExMapper.selectAllArticle(startTime, endTime));
    }

    /**
     * 通过用户id获取点赞的文章信息
     *
     * @param likeSearchDTO
     * @return
     */
    @Override
    public PageInfo<LikeDTO> getArticleByUserId(LikeSearchDTO likeSearchDTO) {
        if (likeSearchDTO.getLikeUser() == null) {
            throw BusinessException.build(ResponseCode.NOT_EXISTS, "参数不合规");
        }

        PageHelper.startPage(likeSearchDTO.getCurrentPage(), likeSearchDTO.getPageSize());
        List<LikePo> likePos = likePoExMapper.selectArticleByUserId(likeSearchDTO.getLikeUser());

        return LikeMS.INSTANCE.toPage(new PageInfo<>(likePos));
    }

    /**
     * 通过文章id获取点赞的用户信息
     *
     * @param likeSearchDTO
     * @return
     */
    @Override
    public PageInfo<LikeDTO> getUserByArticleId(LikeSearchDTO likeSearchDTO) {
        if (likeSearchDTO.getArticleId() == null) {
            throw BusinessException.build(ResponseCode.NOT_EXISTS, "参数不合规");
        }
        LikePoExample example = new LikePoExample();
        LikePoExample.Criteria criteria = example.createCriteria().andStateEqualTo(true);
        criteria.andArticleIdEqualTo(likeSearchDTO.getArticleId());
        example.setOrderByClause("`id` desc");

        PageHelper.startPage(likeSearchDTO.getCurrentPage(), likeSearchDTO.getPageSize());
        List<LikePo> likePos = likePoMapper.selectByExample(example);

        return LikeMS.INSTANCE.toPage(new PageInfo<>(likePos));
    }

    /**
     * 通过id获取点赞信息
     *
     * @param id
     * @return
     */
    @Override
    public LikeDTO getById(Integer id) {
        return LikeMS.INSTANCE.toDTO(likePoMapper.selectByPrimaryKey(id));
    }

    /**
     * 通过文章id和用户id获取点赞信息
     *
     * @param articleId
     * @param userId
     * @return
     */
    @Override
    public LikeDTO getByArticleIdUserId(Integer articleId, Long userId) {
        LikePoExample example = new LikePoExample();
        example.createCriteria().andArticleIdEqualTo(articleId).andLikeUserEqualTo(userId);
        List<LikeDTO> likeDTOS = LikeMS.INSTANCE.toDTO(likePoMapper.selectByExample(example));
        if (CollectionUtils.isEmpty(likeDTOS)) {
            return null;
        }
        return likeDTOS.get(0);
    }

    /**
     * 获取文章的点赞数量
     *
     * @param articleIds
     * @return
     */
    @Override
    public Long getLikeCountArticle(List<Integer> articleIds) {
        LikePoExample example = new LikePoExample();
        example.createCriteria().andStateEqualTo(true)
                .andArticleIdIn(articleIds);
        return likePoMapper.countByExample(example);
    }

    /**
     * 是否点赞
     *
     * @param articleId
     * @param userId
     * @return
     */
    @Override
    public Boolean isLike(Integer articleId, Long userId) {
        LikePoExample example = new LikePoExample();
        example.createCriteria().andStateEqualTo(true)
                .andArticleIdEqualTo(articleId)
                .andLikeUserEqualTo(userId);
        return likePoMapper.countByExample(example) > 0;
    }

    /**
     * 更新点赞状态
     *
     * @param articleId
     * @param currentUser
     * @return
     */
    @Override
    public Boolean updateLikeState(Integer articleId, UserSsoDTO currentUser) {
        LikeDTO likeDTO = getByArticleIdUserId(articleId, currentUser.getUserId());
        LocalDateTime now = LocalDateTime.now();
        // 没有，新增
        if (likeDTO == null) {
            LikePo likePo = new LikePo();
            likePo.setArticleId(articleId);
            likePo.setState(true);
            likePo.setLikeUser(currentUser.getUserId());
            likePo.setCreateTime(now);
            likePo.setUpdateTime(now);
            if (likePoMapper.insertSelective(likePo) <= 0) {
                throw BusinessException.build(ResponseCode.OPERATE_FAIL, "添加点赞失败");
            }
        } else {
            // 状态取反
            likeDTO.setState(!likeDTO.getState());
            likeDTO.setUpdateTime(now);
            if (likePoMapper.updateByPrimaryKeySelective(LikeMS.INSTANCE.toPo(likeDTO)) <= 0) {
                throw BusinessException.build(ResponseCode.OPERATE_FAIL, "更新点赞状态失败");
            }
        }

        return true;
    }

    /**
     * 用户获取的点赞数量
     *
     * @param userId
     * @return
     */
    @Override
    public Long getUserLikeCount(Long userId) {
        List<ArticleDTO> articleDTOS = articleService.getByUserId(userId);
        if (CollectionUtils.isNotEmpty(articleDTOS)) {
            List<Integer> articleIds = articleDTOS.stream().map(ArticleDTO::getId).collect(Collectors.toList());
            return this.getLikeCountArticle(articleIds);
        }

        return 0L;
    }

    @Override
    public Long getUserTheLikeCount(Long userId) {
        LikePoExample example = new LikePoExample();
        example.createCriteria().andStateEqualTo(true)
                .andLikeUserEqualTo(userId);
        List<LikePo> likePos = likePoMapper.selectByExample(example);

        if (CollectionUtils.isNotEmpty(likePos)) {
            List<Integer> articleIds = likePos.stream().map(LikePo::getArticleId).collect(Collectors.toList());
            List<ArticleDTO> articleDTOS = articleService.getBaseByIds(articleIds, ArticleStateEnum.enable);
            return CollectionUtils.isNotEmpty(articleDTOS) ? articleDTOS.size() : 0L;
        }

        return 0L;
    }
}
```

## UserLevelServiceImpl

- **所属模块**: `bbs-user-service`
- **完整类名**: `com.liang.bbs.user.service.impl.UserLevelServiceImpl`
- **文件路径**: `bbs-user/bbs-user-service/src/main/java/com/liang/bbs/user/service/impl/UserLevelServiceImpl.java`

```java
package com.liang.bbs.user.service.impl;

import com.github.pagehelper.PageHelper;
import com.github.pagehelper.PageInfo;
import com.liang.bbs.article.facade.dto.ArticleReadDTO;
import com.liang.bbs.article.facade.server.ArticleService;
import com.liang.bbs.common.enums.UserLevelEnum;
import com.liang.bbs.user.facade.dto.FollowDTO;
import com.liang.bbs.user.facade.dto.UserForumDTO;
import com.liang.bbs.user.facade.dto.UserLevelDTO;
import com.liang.bbs.user.facade.dto.UserSearchDTO;
import com.liang.bbs.user.facade.server.FollowService;
import com.liang.bbs.user.facade.server.LikeService;
import com.liang.bbs.user.facade.server.UserLevelService;
import com.liang.bbs.user.persistence.entity.UserLevelPo;
import com.liang.bbs.user.persistence.entity.UserLevelPoExample;
import com.liang.bbs.user.persistence.mapper.UserLevelPoMapper;
import com.liang.bbs.user.service.mapstruct.UserLevelMS;
import com.liang.manage.auth.facade.dto.user.UserDTO;
import com.liang.manage.auth.facade.dto.user.UserListDTO;
import com.liang.manage.auth.facade.server.UserService;
import com.liang.nansheng.common.auth.UserSsoDTO;
import com.liang.nansheng.common.enums.ResponseCode;
import com.liang.nansheng.common.web.exception.BusinessException;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.collections4.CollectionUtils;
import org.apache.dubbo.config.annotation.DubboReference;
import org.apache.dubbo.config.annotation.Reference;
import org.apache.dubbo.config.annotation.Service;
import org.springframework.beans.BeanUtils;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:36
 */
@Slf4j
@Component
@Service
public class UserLevelServiceImpl implements UserLevelService {
    @Autowired
    private UserLevelPoMapper userLevelPoMapper;

    @Autowired
    private LikeService likeService;

    @Autowired
    private FollowService followService;

    @DubboReference
    private ArticleService articleService;

    @DubboReference
    private UserService userService;

    /**
     * 创建用户等级信息
     *
     * @param userId
     * @return
     */
    @Override
    public Boolean create(Long userId) {
        List<UserLevelDTO> userLevelDTOS = this.getByUserId(userId);
        if (CollectionUtils.isEmpty(userLevelDTOS)) {
            UserLevelPo userLevelPo = new UserLevelPo();
            userLevelPo.setUserId(userId);
            LocalDateTime now = LocalDateTime.now();
            userLevelPo.setCreateTime(now);
            userLevelPo.setUpdateTime(now);
            if (userLevelPoMapper.insertSelective(userLevelPo) <= 0) {
                throw BusinessException.build(ResponseCode.OPERATE_FAIL, "创建用户等级信息失败");
            }
        }

        return true;
    }

    /**
     * 更新用户等级信息
     *
     * @param userId 用户id
     * @param points 积分
     * @return
     */
    @Override
    public Boolean update(Long userId, Integer points) {
        UserLevelPoExample example = new UserLevelPoExample();
        example.createCriteria().andUserIdEqualTo(userId);
        List<UserLevelPo> userLevelPos = userLevelPoMapper.selectByExample(example);
        if (CollectionUtils.isNotEmpty(userLevelPos)) {
            UserLevelPo userLevelPo = userLevelPos.get(0);
            userLevelPo.setUpdateTime(LocalDateTime.now());
            userLevelPo.setPoints(points);
            userLevelPo.setLevel(UserLevelEnum.get(points).name());
            if (userLevelPoMapper.updateByExampleSelective(userLevelPo, example) <= 0) {
                throw BusinessException.build(ResponseCode.OPERATE_FAIL, "更新用户等级信息失败");
            }
        }

        return true;
    }

    /**
     * 更新所有用户等级信息
     *
     * @return
     */
    @Override
    public Boolean updatePointsAll() {
        // 所有的用户id
        List<Long> userIds = userService.getAllList().stream().map(UserListDTO::getId).collect(Collectors.toList());
        // 用户的文章阅读数量
        Map<Long, Long> userIdToArticleReadCount = articleService.getUserReadCount(userIds).stream()
                .collect(Collectors.toMap(ArticleReadDTO::getUserId, ArticleReadDTO::getArticleReadCount, (v1, v2) -> v1));
        userIds.forEach(userId -> {
            // 南生值 = 文章的阅读数 / 10 + 获得的点赞数
            long points = (userIdToArticleReadCount.getOrDefault(userId, 0L)) / 10 + likeService.getUserLikeCount(userId);
            this.update(userId, (int) points);
        });

        return true;
    }

    @Override
    public Boolean syncAll() {
        // 所有的用户id
        List<Long> userIds = userService.getAllList().stream().map(UserListDTO::getId).collect(Collectors.toList());
        // 创建用户等级信息
        userIds.forEach(this::create);
        return true;
    }

    /**
     * 获取热门作者列表
     *
     * @param userSearchDTO
     * @param currentUser
     * @return
     */
    @Override
    public PageInfo<UserForumDTO> getHotAuthorsList(UserSearchDTO userSearchDTO, UserSsoDTO currentUser) {
        PageHelper.startPage(userSearchDTO.getCurrentPage(), userSearchDTO.getPageSize()).setOrderBy("points desc, user_id desc");
        // 通过用户id获取用户等级信息
        List<UserLevelDTO> userLevelDTOS = getByUserId(null);
        if (CollectionUtils.isEmpty(userLevelDTOS)) {
            return new PageInfo<>(new ArrayList<>());
        }
        // 通过用户id集合去获取用户信息（这样可以大大减少数据库的操作次数）
        List<Long> userIds = userLevelDTOS.stream().map(UserLevelDTO::getUserId).collect(Collectors.toList());
        // 用户基础信息
        Map<Long, List<UserDTO>> userIdToUsersMap = userService.getByIds(userIds).stream().collect(Collectors.groupingBy(UserDTO::getId));
        // 用户的文章阅读数量
        Map<Long, Long> userIdToArticleReadCount = articleService.getUserReadCount(userIds).stream()
                .collect(Collectors.toMap(ArticleReadDTO::getUserId, ArticleReadDTO::getArticleReadCount, (v1, v2) -> v1));
        List<UserForumDTO> userForumDTOS = new ArrayList<>();
        userLevelDTOS.forEach(userLevelDTO -> {
            UserForumDTO userForumDTO = new UserForumDTO();
            BeanUtils.copyProperties(userIdToUsersMap.get(userLevelDTO.getUserId()).get(0), userForumDTO);
            userForumDTO.setLikeCount(likeService.getUserLikeCount(userForumDTO.getId()));
            userForumDTO.setReadCount(userIdToArticleReadCount.getOrDefault(userForumDTO.getId(), 0L));
            userForumDTO.setLevel(userLevelDTO.getLevel());
            // 通过fromUser和toUser获取关注信息
            if (currentUser != null) {
                FollowDTO followDTO = followService.getByFromToUser(currentUser.getUserId(), userForumDTO.getId(), false);
                if (followDTO != null) {
                    userForumDTO.setIsFollow(true);
                }
            }

            userForumDTOS.add(userForumDTO);
        });

        return new PageInfo<>(userForumDTOS);
    }

    /**
     * 通过用户id获取用户等级信息
     *
     * @param userId
     * @return
     */
    @Override
    public List<UserLevelDTO> getByUserId(Long userId) {
        UserLevelPoExample example = new UserLevelPoExample();
        UserLevelPoExample.Criteria criteria = example.createCriteria();
        if (userId != null) {
            criteria.andUserIdEqualTo(userId);
        }
        return UserLevelMS.INSTANCE.toDTO(userLevelPoMapper.selectByExample(example));
    }

    /**
     * 通过用户id集合获取用户等级信息
     *
     * @param userIds
     * @return
     */
    @Override
    public List<UserLevelDTO> getByUserIds(List<Long> userIds) {
        UserLevelPoExample example = new UserLevelPoExample();
        example.createCriteria().andUserIdIn(userIds);
        return UserLevelMS.INSTANCE.toDTO(userLevelPoMapper.selectByExample(example));
    }

    /**
     * 获取用户信息
     *
     * @param userId
     * @param currentUser
     * @return
     */
    @Override
    public UserForumDTO getUserInfo(Long userId, UserSsoDTO currentUser) {
        UserForumDTO userForumDTO = new UserForumDTO();
        // 通过用户id获取用户等级信息
        List<UserLevelDTO> userLevelDTOS = getByUserId(userId);
        if (CollectionUtils.isEmpty(userLevelDTOS)) {
            throw BusinessException.build(ResponseCode.NOT_EXISTS, "用户不存在");
        }

        UserDTO userDTO = userService.getByIds(Collections.singletonList(userId)).get(0);
        BeanUtils.copyProperties(userDTO, userForumDTO);
        userForumDTO.setLikeCount(likeService.getUserLikeCount(userDTO.getId()));
        List<ArticleReadDTO> articleReadDTOS = articleService.getUserReadCount(Collections.singletonList(userDTO.getId()));
        userForumDTO.setReadCount(CollectionUtils.isEmpty(articleReadDTOS) ? 0L : articleReadDTOS.get(0).getArticleReadCount());
        userForumDTO.setLevel(userLevelDTOS.get(0).getLevel());
        userForumDTO.setPoints(userLevelDTOS.get(0).getPoints());
        // 通过fromUser和toUser获取关注信息
        if (currentUser != null) {
            FollowDTO followDTO = followService.getByFromToUser(currentUser.getUserId(), userDTO.getId(), false);
            if (followDTO != null) {
                userForumDTO.setIsFollow(true);
            }
        }

        return userForumDTO;
    }

}
```

## 二、定时任务（Scheduler）

## UserDynamicWorker

- **所属模块**: `bbs-user-service`
- **完整类名**: `com.liang.bbs.user.service.scheduler.UserDynamicWorker`
- **文件路径**: `bbs-user/bbs-user-service/src/main/java/com/liang/bbs/user/service/scheduler/UserDynamicWorker.java`

```java
package com.liang.bbs.user.service.scheduler;

import com.liang.bbs.user.facade.server.DynamicService;
import lombok.extern.slf4j.Slf4j;
import org.redisson.api.RLock;
import org.redisson.api.RedissonClient;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.scheduling.annotation.Async;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

import java.util.UUID;

/**
 * @author maliangnansheng
 * @date 2022/5/24 10:57
 */
@Component
@Slf4j
public class UserDynamicWorker {
    @Autowired
    private DynamicService dynamicService;

    @Autowired
    private RedissonClient redissonClient;

    @Async("asyncTaskExecutor")
    @Scheduled(cron = "0 0/1 * * * ?")
    public void threadTask() {
        execute();
    }

    private void execute() {
        RLock lock = redissonClient.getFairLock("user_dynamic_worker" + UUID.randomUUID());

        try {
            boolean b = lock.tryLock();
            if (b) {
                // 更新所有用户的动态信息
                dynamicService.updateAll();
            }
        } catch (Exception e) {
            log.error("UserLevelWorker failed!", e);
        } finally {
            // 由当前线程持有 and 锁住状态
            if (lock.isHeldByCurrentThread() && lock.isLocked()) {
                lock.unlock();
            }
        }
    }

}
```

## UserLevelWorker

- **所属模块**: `bbs-user-service`
- **完整类名**: `com.liang.bbs.user.service.scheduler.UserLevelWorker`
- **文件路径**: `bbs-user/bbs-user-service/src/main/java/com/liang/bbs/user/service/scheduler/UserLevelWorker.java`

```java
package com.liang.bbs.user.service.scheduler;

import com.liang.bbs.user.facade.server.UserLevelService;
import lombok.extern.slf4j.Slf4j;
import org.redisson.api.RLock;
import org.redisson.api.RedissonClient;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.scheduling.annotation.Async;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

import java.util.UUID;

/**
 * @author maliangnansheng
 * @date 2022/5/24 10:57
 */
@Component
@Slf4j
public class UserLevelWorker {
    @Autowired
    private UserLevelService userLevelService;

    @Autowired
    private RedissonClient redissonClient;

    @Async("asyncTaskExecutor")
    @Scheduled(cron = "0 * * * * ?")
    public void threadTask() {
        execute();
    }

    private void execute() {
        RLock lock = redissonClient.getFairLock("user_level_points_worker" + UUID.randomUUID());

        try {
            boolean b = lock.tryLock();
            if (b) {
                // 更新所有用户的等级信息
                userLevelService.updatePointsAll();
            }
        } catch (Exception e) {
            log.error("UserLevelWorker failed!", e);
        } finally {
            // 由当前线程持有 and 锁住状态
            if (lock.isHeldByCurrentThread() && lock.isLocked()) {
                lock.unlock();
            }
        }
    }

    /**
     * 每1分钟执行
     */
    @Async("asyncTaskExecutor")
    @Scheduled(cron = "0 * * * * ?")
    public void threadTask2() {
        executeNull();
    }

    private void executeNull() {
        RLock lock = redissonClient.getFairLock("user_level_null_worker" + UUID.randomUUID());

        try {
            boolean b = lock.tryLock();
            if (b) {
                // 同步所有用户的等级信息
                userLevelService.syncAll();
            }
        } catch (Exception e) {
            log.error("UserLevelWorker > executeNull failed!", e);
        } finally {
            // 由当前线程持有 and 锁住状态
            if (lock.isHeldByCurrentThread() && lock.isLocked()) {
                lock.unlock();
            }
        }
    }

}
```

## 三、MapStruct 转换器

## CommonMS

- **所属模块**: `bbs-user-service`
- **完整类名**: `com.liang.bbs.user.service.mapstruct.CommonMS`
- **文件路径**: `bbs-user/bbs-user-service/src/main/java/com/liang/bbs/user/service/mapstruct/CommonMS.java`

```java
package com.liang.bbs.user.service.mapstruct;

import com.github.pagehelper.PageInfo;

import java.util.List;

/**
 * @author maliangnansheng
 * @date 2021-04-20 22:25
 */
public interface CommonMS<P, D> {
    /**
     * po转dto
     *
     * @param p po
     * @return dto
     */
    D toDTO(P p);

    /**
     * dto转po
     *
     * @param d dto
     * @return po
     */
    P toPo(D d);

    /**
     * po转dto
     *
     * @param pList po
     * @return dto
     */
    List<D> toDTO(List<P> pList);

    /**
     * dto转po
     *
     * @param pList dto
     * @return po
     */
    List<P> toPo(List<D> pList);

    /**
     * po转dto
     *
     * @param pageInfo po
     * @return dto
     */
    PageInfo<D> toPage(PageInfo<P> pageInfo);

}
```

## DynamicMS

- **所属模块**: `bbs-user-service`
- **完整类名**: `com.liang.bbs.user.service.mapstruct.DynamicMS`
- **文件路径**: `bbs-user/bbs-user-service/src/main/java/com/liang/bbs/user/service/mapstruct/DynamicMS.java`

```java
package com.liang.bbs.user.service.mapstruct;

import com.liang.bbs.user.facade.dto.DynamicDTO;
import com.liang.bbs.user.persistence.entity.DynamicPo;
import org.mapstruct.Mapper;
import org.mapstruct.factory.Mappers;

/**
 * @author maliangnansheng
 * @date 2021-04-20 22:25
 */
@Mapper(componentModel = "spring")
public interface DynamicMS extends CommonMS<DynamicPo, DynamicDTO> {
    DynamicMS INSTANCE = Mappers.getMapper(DynamicMS.class);
}
```

## FollowMS

- **所属模块**: `bbs-user-service`
- **完整类名**: `com.liang.bbs.user.service.mapstruct.FollowMS`
- **文件路径**: `bbs-user/bbs-user-service/src/main/java/com/liang/bbs/user/service/mapstruct/FollowMS.java`

```java
package com.liang.bbs.user.service.mapstruct;

import com.liang.bbs.user.facade.dto.FollowDTO;
import com.liang.bbs.user.persistence.entity.FollowPo;
import org.mapstruct.Mapper;
import org.mapstruct.factory.Mappers;

/**
 * @author maliangnansheng
 * @date 2021-04-20 22:25
 */
@Mapper(componentModel = "spring")
public interface FollowMS extends CommonMS<FollowPo, FollowDTO> {
    FollowMS INSTANCE = Mappers.getMapper(FollowMS.class);
}
```

## LikeCommentMS

- **所属模块**: `bbs-user-service`
- **完整类名**: `com.liang.bbs.user.service.mapstruct.LikeCommentMS`
- **文件路径**: `bbs-user/bbs-user-service/src/main/java/com/liang/bbs/user/service/mapstruct/LikeCommentMS.java`

```java
package com.liang.bbs.user.service.mapstruct;

import com.liang.bbs.user.facade.dto.LikeCommentDTO;
import com.liang.bbs.user.persistence.entity.LikeCommentPo;
import org.mapstruct.Mapper;
import org.mapstruct.factory.Mappers;

/**
 * @author maliangnansheng
 * @date 2021-04-20 22:25
 */
@Mapper(componentModel = "spring")
public interface LikeCommentMS extends CommonMS<LikeCommentPo, LikeCommentDTO> {
    LikeCommentMS INSTANCE = Mappers.getMapper(LikeCommentMS.class);
}
```

## LikeMS

- **所属模块**: `bbs-user-service`
- **完整类名**: `com.liang.bbs.user.service.mapstruct.LikeMS`
- **文件路径**: `bbs-user/bbs-user-service/src/main/java/com/liang/bbs/user/service/mapstruct/LikeMS.java`

```java
package com.liang.bbs.user.service.mapstruct;

import com.liang.bbs.user.facade.dto.LikeDTO;
import com.liang.bbs.user.persistence.entity.LikePo;
import org.mapstruct.Mapper;
import org.mapstruct.factory.Mappers;

/**
 * @author maliangnansheng
 * @date 2021-04-20 22:25
 */
@Mapper(componentModel = "spring")
public interface LikeMS extends CommonMS<LikePo, LikeDTO> {
    LikeMS INSTANCE = Mappers.getMapper(LikeMS.class);
}
```

## UserLevelMS

- **所属模块**: `bbs-user-service`
- **完整类名**: `com.liang.bbs.user.service.mapstruct.UserLevelMS`
- **文件路径**: `bbs-user/bbs-user-service/src/main/java/com/liang/bbs/user/service/mapstruct/UserLevelMS.java`

```java
package com.liang.bbs.user.service.mapstruct;

import com.liang.bbs.user.facade.dto.UserLevelDTO;
import com.liang.bbs.user.persistence.entity.UserLevelPo;
import org.mapstruct.Mapper;
import org.mapstruct.factory.Mappers;

/**
 * @author maliangnansheng
 * @date 2021-04-20 22:25
 */
@Mapper(componentModel = "spring")
public interface UserLevelMS extends CommonMS<UserLevelPo, UserLevelDTO> {
    UserLevelMS INSTANCE = Mappers.getMapper(UserLevelMS.class);
}
```

