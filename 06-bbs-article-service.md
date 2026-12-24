# bbs-article-service 模块：文章域业务服务实现

## 一、ServiceImpl 实现类

## ArticleLableServiceImpl

- **所属模块**: `bbs-article-service`
- **完整类名**: `com.liang.bbs.article.service.impl.ArticleLableServiceImpl`
- **文件路径**: `bbs-article/bbs-article-service/src/main/java/com/liang/bbs/article/service/impl/ArticleLableServiceImpl.java`

```java
package com.liang.bbs.article.service.impl;

import com.liang.bbs.article.facade.dto.ArticleLabelDTO;
import com.liang.bbs.article.facade.server.ArticleLabelService;
import com.liang.bbs.article.persistence.entity.ArticleLabelPo;
import com.liang.bbs.article.persistence.entity.ArticleLabelPoExample;
import com.liang.bbs.article.persistence.mapper.ArticleLabelPoExMapper;
import com.liang.bbs.article.persistence.mapper.ArticleLabelPoMapper;
import com.liang.bbs.article.service.mapstruct.ArticleLabelMS;
import com.liang.nansheng.common.auth.UserSsoDTO;
import lombok.extern.slf4j.Slf4j;
import org.apache.dubbo.config.annotation.Service;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.stream.Collectors;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:36
 */
@Slf4j
@Component
@Service
public class ArticleLableServiceImpl implements ArticleLabelService {
    @Autowired
    private ArticleLabelPoMapper articleLabelPoMapper;

    @Autowired
    private ArticleLabelPoExMapper articleLabelPoExMapper;

    /**
     * 新增文件标签关系信息
     *
     * @param labelIds
     * @param articleId
     * @param currentUser
     * @return
     */
    @Override
    public Boolean create(List<Integer> labelIds, Integer articleId, UserSsoDTO currentUser) {
        LocalDateTime now = LocalDateTime.now();
        labelIds.forEach(labelId -> {
            ArticleLabelPo articleLabelPo = new ArticleLabelPo();
            articleLabelPo.setArticleId(articleId);
            articleLabelPo.setLabelId(labelId);
            articleLabelPo.setCreateUser(currentUser.getUserId());
            articleLabelPo.setUpdateUser(currentUser.getUserId());
            articleLabelPo.setCreateTime(now);
            articleLabelPo.setUpdateTime(now);
            articleLabelPo.setIsDeleted(false);
            articleLabelPoMapper.insertSelective(articleLabelPo);
        });
        return true;
    }

    /**
     * 更新文件标签关系信息
     *
     * @param labelIds
     * @param articleId
     * @param currentUser
     * @return
     */
    @Override
    public Boolean update(List<Integer> labelIds, Integer articleId, UserSsoDTO currentUser) {
        // 根据文章id集合获取文章标签信息
        List<ArticleLabelDTO> articleLabelDTOS = getByArticleIds(Collections.singletonList(articleId));
        List<Integer> labelIdsOld = articleLabelDTOS.stream().distinct().map(ArticleLabelDTO::getLabelId).collect(Collectors.toList());

        // 需要新增的
        List<Integer> labelIdsCreate = new ArrayList<>();
        labelIds.forEach(labelId -> {
            if (!labelIdsOld.contains(labelId)) {
                labelIdsCreate.add(labelId);
            }
        });
        create(labelIdsCreate, articleId, currentUser);

        // 需要删除的
        labelIdsOld.forEach(labelId -> {
            if (!labelIds.contains(labelId)) {
                ArticleLabelPoExample example = new ArticleLabelPoExample();
                example.createCriteria().andArticleIdEqualTo(articleId)
                        .andLabelIdEqualTo(labelId)
                        .andIsDeletedEqualTo(false);

                ArticleLabelPo articleLabelPo = new ArticleLabelPo();
                articleLabelPo.setUpdateUser(currentUser.getUserId());
                articleLabelPo.setUpdateTime(LocalDateTime.now());
                articleLabelPo.setIsDeleted(true);
                articleLabelPoMapper.updateByExampleSelective(articleLabelPo, example);
            }
        });

        return true;
    }

    /**
     * 根据标签id获取文章标签信息
     *
     * @param labelIds
     * @return
     */
    @Override
    public List<ArticleLabelDTO> getByLabelIds(List<Integer> labelIds) {
        ArticleLabelPoExample example = new ArticleLabelPoExample();
        example.createCriteria().andIsDeletedEqualTo(false)
                .andLabelIdIn(labelIds);

        return ArticleLabelMS.INSTANCE.toDTO(articleLabelPoMapper.selectByExample(example));
    }

    /**
     * 根据文章id集合获取文章标签信息
     *
     * @param articleIds
     * @return
     */
    @Override
    public List<ArticleLabelDTO> getByArticleIds(List<Integer> articleIds) {
        ArticleLabelPoExample example = new ArticleLabelPoExample();
        example.createCriteria().andIsDeletedEqualTo(false)
                .andArticleIdIn(articleIds);

        return ArticleLabelMS.INSTANCE.toDTO(articleLabelPoMapper.selectByExample(example));
    }

    /**
     * 获取标签使用数量
     *
     * @param labelId
     * @return
     */
    @Override
    public Long getCountByLabelId(Integer labelId) {
        return articleLabelPoExMapper.countByLabelId(labelId);
    }

}
```

## ArticleServiceImpl

- **所属模块**: `bbs-article-service`
- **完整类名**: `com.liang.bbs.article.service.impl.ArticleServiceImpl`
- **文件路径**: `bbs-article/bbs-article-service/src/main/java/com/liang/bbs/article/service/impl/ArticleServiceImpl.java`

```java
package com.liang.bbs.article.service.impl;

import com.github.pagehelper.PageHelper;
import com.github.pagehelper.PageInfo;
import com.liang.bbs.article.facade.dto.*;
import com.liang.bbs.article.facade.server.ArticleLabelService;
import com.liang.bbs.article.facade.server.ArticleService;
import com.liang.bbs.article.facade.server.CommentService;
import com.liang.bbs.article.facade.server.LabelService;
import com.liang.bbs.article.persistence.entity.ArticlePo;
import com.liang.bbs.article.persistence.entity.ArticlePoExample;
import com.liang.bbs.article.persistence.mapper.ArticlePoExMapper;
import com.liang.bbs.article.persistence.mapper.ArticlePoMapper;
import com.liang.bbs.article.service.mapstruct.ArticleMS;
import com.liang.bbs.common.enums.ArticleStateEnum;
import com.liang.bbs.user.facade.dto.FollowDTO;
import com.liang.bbs.user.facade.dto.LikeDTO;
import com.liang.bbs.user.facade.dto.LikeSearchDTO;
import com.liang.bbs.user.facade.dto.UserLevelDTO;
import com.liang.bbs.user.facade.server.FollowService;
import com.liang.bbs.user.facade.server.LikeService;
import com.liang.bbs.user.facade.server.UserLevelService;
import com.liang.manage.auth.facade.dto.user.UserDTO;
import com.liang.manage.auth.facade.server.FileService;
import com.liang.manage.auth.facade.server.UserService;
import com.liang.manage.auth.facade.server.VisitService;
import com.liang.nansheng.common.auth.UserSsoDTO;
import com.liang.nansheng.common.enums.ImageTypeEnum;
import com.liang.nansheng.common.enums.ResponseCode;
import com.liang.nansheng.common.utils.CommonUtils;
import com.liang.nansheng.common.web.exception.BusinessException;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.collections4.CollectionUtils;
import org.apache.commons.lang3.StringUtils;
import org.apache.dubbo.config.annotation.DubboReference;
import org.apache.dubbo.config.annotation.Reference;
import org.apache.dubbo.config.annotation.Service;
import org.springframework.beans.BeanUtils;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.mongodb.core.MongoTemplate;
import org.springframework.data.mongodb.core.query.Criteria;
import org.springframework.data.mongodb.core.query.Query;
import org.springframework.data.mongodb.core.query.Update;
import org.springframework.stereotype.Component;

import java.time.LocalDateTime;
import java.util.*;
import java.util.stream.Collectors;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:36
 */
@Slf4j
@Component
@Service
public class ArticleServiceImpl implements ArticleService {
    @Autowired
    private ArticlePoMapper articlePoMapper;

    @Autowired
    private ArticlePoExMapper articlePoExMapper;

    @Autowired
    private ArticleLabelService articleLabelService;

    @Autowired
    private LabelService labelService;

    @Autowired
    private CommentService commentService;

    @DubboReference
    private UserService userService;

    @DubboReference
    private LikeService likeService;

    @DubboReference
    private VisitService visitService;

    @DubboReference
    private FollowService followService;

    @DubboReference
    private UserLevelService userLevelService;

    @DubboReference
    private FileService fileService;

    @Autowired
    private MongoTemplate mongoTemplate;

    private static final Integer contentMax = 200;

    /**
     * 获取所有审核通过的文章
     *
     * @param startTime
     * @param endTime
     * @return
     */
    @Override
    public List<ArticleDTO> getPassAll(LocalDateTime startTime, LocalDateTime endTime) {
        ArticlePoExample example = new ArticlePoExample();
        example.createCriteria().andIsDeletedEqualTo(false)
                .andCreateTimeBetween(startTime, endTime)
                .andStateEqualTo(ArticleStateEnum.enable.getCode());
        return ArticleMS.INSTANCE.toDTO(articlePoMapper.selectByExample(example));
    }

    /**
     * 获取文章
     *
     * @param articleSearchDTO
     * @param currentUser
     * @param articleStateEnum
     * @return
     */
    @Override
    public PageInfo<ArticleDTO> getList(ArticleSearchDTO articleSearchDTO, UserSsoDTO currentUser, ArticleStateEnum articleStateEnum) {
        List<Integer> articleIds = new ArrayList<>();
        if (CollectionUtils.isNotEmpty(articleSearchDTO.getLabelIds())) {
            // 根据标签id集合获取文章标签信息
            List<ArticleLabelDTO> articleLabelDTOS = articleLabelService.getByLabelIds(articleSearchDTO.getLabelIds());
            if (CollectionUtils.isNotEmpty(articleLabelDTOS)) {
                articleIds = articleLabelDTOS.stream().map(ArticleLabelDTO::getArticleId).collect(Collectors.toList());
            } else {
                // 该标签下没有文章
                return new PageInfo<>(new ArrayList<>());
            }
        }

        ArticlePoExample example = new ArticlePoExample();
        ArticlePoExample.Criteria criteria = example.createCriteria()
                .andIsDeletedEqualTo(false);
        if (articleStateEnum != null) {
            criteria.andStateEqualTo(articleStateEnum.getCode());
        }
        if (articleSearchDTO.getId() != null) {
            criteria.andIdEqualTo(articleSearchDTO.getId());
        }
        if (StringUtils.isNotBlank(articleSearchDTO.getTitle())) {
            criteria.andTitleLike("%" + articleSearchDTO.getTitle() + "%");
        }
        if (CollectionUtils.isNotEmpty(articleIds)) {
            criteria.andIdIn(articleIds);
        }
        if (articleSearchDTO.getCreateUser() != null) {
            criteria.andCreateUserEqualTo(articleSearchDTO.getCreateUser());
        }
        example.setOrderByClause("top desc, create_time desc, `id` desc");

        PageHelper.startPage(articleSearchDTO.getCurrentPage(), articleSearchDTO.getPageSize());
        List<ArticlePo> articlePos = articlePoMapper.selectByExample(example);
        PageInfo<ArticleDTO> pageInfo = ArticleMS.INSTANCE.toPage(new PageInfo<>(articlePos));
        if (CollectionUtils.isEmpty(pageInfo.getList())) {
            return pageInfo;
        }

        // 构建文章信息
        buildArticleInfo(pageInfo.getList(), currentUser);

        return pageInfo;
    }

    @Override
    public Long getUserArticleCount(Long createUser, ArticleStateEnum articleStateEnum) {
        ArticlePoExample example = new ArticlePoExample();
        ArticlePoExample.Criteria criteria = example.createCriteria()
                .andIsDeletedEqualTo(false)
                .andCreateUserEqualTo(createUser);
        if (articleStateEnum != null) {
            criteria.andStateEqualTo(articleStateEnum.getCode());
        }

        return articlePoMapper.countByExample(example);
    }

    /**
     * 获取待审核的文章
     *
     * @param articleSearchDTO
     * @param currentUser
     * @return
     */
    @Override
    public PageInfo<ArticleDTO> getPendingReviewArticles(ArticleSearchDTO articleSearchDTO, UserSsoDTO currentUser) {
        return this.getList(articleSearchDTO, currentUser, ArticleStateEnum.pendingReview);
    }

    /**
     * 获取禁用的文章
     *
     * @param articleSearchDTO
     * @param currentUser
     * @return
     */
    @Override
    public PageInfo<ArticleDTO> getDisabledArticles(ArticleSearchDTO articleSearchDTO, UserSsoDTO currentUser) {
        return this.getList(articleSearchDTO, currentUser, ArticleStateEnum.disabled);
    }

    /**
     * 修改文章审批状态
     *
     * @param articleDTO
     * @param currentUser
     * @return
     */
    @Override
    public Boolean updateState(ArticleDTO articleDTO, UserSsoDTO currentUser) {
        ArticlePo articlePo = new ArticlePo();
        articlePo.setId(articleDTO.getId());
        articlePo.setUpdateTime(LocalDateTime.now());
        if (ArticleStateEnum.pendingReview.getCode().equals(articleDTO.getState())) {
            articlePo.setState(ArticleStateEnum.pendingReview.getCode());
        }
        if (ArticleStateEnum.disabled.getCode().equals(articleDTO.getState())) {
            articlePo.setState(ArticleStateEnum.disabled.getCode());
        }
        if (ArticleStateEnum.enable.getCode().equals(articleDTO.getState())) {
            articlePo.setState(ArticleStateEnum.enable.getCode());
        }

        if (articlePoMapper.updateByPrimaryKeySelective(articlePo) <= 0) {
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "修改文章审批状态失败");
        }

        return true;
    }

    /**
     * 获取点赞过的文章
     *
     * @param likeSearchDTO
     * @param currentUser
     * @return
     */
    @Override
    public PageInfo<ArticleDTO> getLikesArticle(LikeSearchDTO likeSearchDTO, UserSsoDTO currentUser) {
        PageInfo<ArticleDTO> pageInfo = new PageInfo<>();
        PageInfo<LikeDTO> likeDTOPageInfo = likeService.getArticleByUserId(likeSearchDTO);
        BeanUtils.copyProperties(likeDTOPageInfo, pageInfo);
        if (CollectionUtils.isNotEmpty(likeDTOPageInfo.getList())) {
            List<Integer> articleIds = likeDTOPageInfo.getList().stream().distinct().map(LikeDTO::getArticleId).collect(Collectors.toList());
            List<ArticleDTO> articleDTOS = getBaseByIds(articleIds, ArticleStateEnum.enable);

            // 构建文章信息
            buildArticleInfo(articleDTOS, currentUser);
            pageInfo.setList(articleDTOS);
        }

        return pageInfo;
    }

    /**
     * 通过文章id集合获取文章信息
     *
     * @param ids
     * @param isPv        是否增加文章浏览数量
     * @param currentUser
     * @return
     */
    @Override
    public List<ArticleDTO> getByIds(List<Integer> ids, Boolean isPv, UserSsoDTO currentUser) {
        List<ArticleDTO> articleDTOS = getBaseByIds(ids, null);
        if (CollectionUtils.isEmpty(articleDTOS)) {
            return articleDTOS;
        }

        // 构建文章信息
        buildArticleInfo(articleDTOS, currentUser);

        // 获取文章内容
        List<ArticleMarkdownInfo> articleMarkdownInfos = getMarkdownByArticleIds(ids);
        Map<Integer, List<ArticleMarkdownInfo>> articleId2List = articleMarkdownInfos.stream().collect(Collectors.groupingBy(ArticleMarkdownInfo::getArticleId));
        articleDTOS.forEach(articleDTO -> {
            if (articleId2List.containsKey(articleDTO.getId())) {
                ArticleMarkdownInfo articleMarkdownInfo = articleId2List.get(articleDTO.getId()).get(0);
                articleDTO.setMarkdown(articleMarkdownInfo.getArticleMarkdown());
                articleDTO.setHtml(articleMarkdownInfo.getArticleHtml());
            }
        });

        // 增加文章浏览数量
        if (isPv != null && isPv) {
            this.updatePv(articleDTOS.get(0));
        }

        return articleDTOS;
    }

    /**
     * 通过文章id集合获取文章信息(最基础的信息)
     *
     * @param ids
     * @return
     */
    @Override
    public List<ArticleDTO> getBaseByIds(List<Integer> ids, ArticleStateEnum articleStateEnum) {
        ArticlePoExample example = new ArticlePoExample();
        ArticlePoExample.Criteria criteria = example.createCriteria();
        criteria.andIdIn(ids);
        if (articleStateEnum != null) {
            criteria.andStateEqualTo(articleStateEnum.getCode());
        }
        // 按in的参数顺序排序
        String stringIds = ids.stream().map(String::valueOf).collect(Collectors.joining(","));
        example.setOrderByClause("field(id, " + stringIds + ")");

        return ArticleMS.INSTANCE.toDTO(articlePoMapper.selectByExample(example));
    }

    /**
     * 撰写文章（无配图）
     *
     * @param articleDTO
     * @param currentUser
     * @return
     */
    @Override
    public Boolean create(ArticleDTO articleDTO, List<Integer> labelIds, UserSsoDTO currentUser) {
        if (StringUtils.isBlank(articleDTO.getTitle()) || StringUtils.isBlank(articleDTO.getHtml())) {
            throw BusinessException.build(ResponseCode.NOT_EXISTS, "参数不合规");
        }
        articleDTO.setIsDeleted(false);
        String content = CommonUtils.html2Text(articleDTO.getHtml());
        articleDTO.setContent(content.length() < contentMax ? content : content.substring(0, contentMax));
        articleDTO.setCreateUser(currentUser.getUserId());
        articleDTO.setUpdateUser(currentUser.getUserId());
        LocalDateTime now = LocalDateTime.now();
        articleDTO.setCreateTime(now);
        articleDTO.setUpdateTime(now);
        // 通过审核的文章才会启用（即：默认待审核）
        articleDTO.setState(ArticleStateEnum.pendingReview.getCode());
        ArticlePo articlePo = ArticleMS.INSTANCE.toPo(articleDTO);
        if (articlePoMapper.insertSelective(articlePo) <= 0) {
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "撰写文章失败");
        }
        // 新增文件标签关系信息
        articleLabelService.create(labelIds, articlePo.getId(), currentUser);

        // 插入文章内容（mongo）
        insertArticleContent(articlePo.getId(), articleDTO.getMarkdown(), articleDTO.getHtml(), currentUser.getUserId(), now);

        return true;
    }

    /**
     * 更新文章（无配图）
     *
     * @param articleDTO
     * @param currentUser
     * @return
     */
    @Override
    public Boolean update(ArticleDTO articleDTO, List<Integer> labelIds, UserSsoDTO currentUser) {
        if (StringUtils.isBlank(articleDTO.getTitle()) || StringUtils.isBlank(articleDTO.getHtml())) {
            throw BusinessException.build(ResponseCode.NOT_EXISTS, "参数不合规");
        }
        ArticlePo oldArticlePo = articlePoMapper.selectByPrimaryKey(articleDTO.getId());
        // 只能更新自己的文章
        if (!currentUser.getUserId().equals(oldArticlePo.getCreateUser())) {
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "无法更新，只能更新自己撰写的文章！");
        }

        String content = CommonUtils.html2Text(articleDTO.getHtml());
        articleDTO.setContent(content.length() < contentMax ? content : content.substring(0, contentMax));
        LocalDateTime now = LocalDateTime.now();
        articleDTO.setUpdateTime(now);
        articleDTO.setUpdateUser(currentUser.getUserId());
        articleDTO.setState(ArticleStateEnum.pendingReview.getCode());
        ArticlePo articlePo = ArticleMS.INSTANCE.toPo(articleDTO);
        if (articlePoMapper.updateByPrimaryKeySelective(articlePo) <= 0) {
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "更新文章失败");
        }
        // 更新文件标签关系信息
        articleLabelService.update(labelIds, articlePo.getId(), currentUser);

        // 更新文章内容（mongo）
        updateArticleContent(articlePo.getId(), articleDTO.getMarkdown(), articleDTO.getHtml(), currentUser.getUserId(), now);

        return true;
    }

    /**
     * 撰写文章
     *
     * @param bytes
     * @param sourceFileName
     * @param articleDTO
     * @param currentUser
     * @return
     */
    @Override
    public Boolean create(byte[] bytes, String sourceFileName, ArticleDTO articleDTO, List<Integer> labelIds, UserSsoDTO currentUser) {
        try {
            // 文件上传（按比例压缩）
            String picture = fileService.fileScaleUpload(bytes, sourceFileName, ImageTypeEnum.articleTitleMap.name());
            articleDTO.setTitleMap(picture);
            create(articleDTO, labelIds, currentUser);
        } catch (Exception e) {
            log.error("撰写文章异常！", e);
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "撰写文章异常!");
        }

        return null;
    }

    /**
     * 更新文章
     *
     * @param bytes
     * @param sourceFileName
     * @param articleDTO
     * @param currentUser
     * @return
     */
    @Override
    public Boolean update(byte[] bytes, String sourceFileName, ArticleDTO articleDTO, List<Integer> labelIds, UserSsoDTO currentUser) {
        try {
            // 文件上传（按比例压缩）
            String picture = fileService.fileScaleUpload(bytes, sourceFileName, ImageTypeEnum.articleTitleMap.name());
            articleDTO.setTitleMap(picture);
            update(articleDTO, labelIds, currentUser);
        } catch (Exception e) {
            log.error("撰写文章异常！", e);
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "更新文章异常!");
        }

        return null;
    }

    /**
     * 上传图片（一张）- mavonEditor
     *
     * @param bytes
     * @param sourceFileName
     * @return
     */
    @Override
    public String uploadPicture(byte[] bytes, String sourceFileName) {
        // 文件上传（按比例压缩）
        return fileService.fileScaleUpload(bytes, sourceFileName, ImageTypeEnum.articlePicture.name());
    }

    /**
     * 获取文章评论访问总数
     *
     * @return
     */
    @Override
    public TotalDTO getArticleCommentVisitTotal() {
        TotalDTO totalDTO = new TotalDTO();
        totalDTO.setArticleCount(getTotal());
        totalDTO.setCommentCount(commentService.getTotal());
        totalDTO.setVisitCount(visitService.getTotal());
        return totalDTO;
    }

    /**
     * 获取文章数量
     *
     * @return
     */
    @Override
    public Long getTotal() {
        ArticlePoExample example = new ArticlePoExample();
        example.createCriteria().andIsDeletedEqualTo(false)
                .andStateEqualTo(ArticleStateEnum.enable.getCode());
        return articlePoMapper.countByExample(example);
    }

    /**
     * 获取用户阅读数量
     *
     * @param userIds
     * @return
     */
    @Override
    public List<ArticleReadDTO> getUserReadCount(List<Long> userIds) {
        return articlePoExMapper.selectUserReadCount(userIds);
    }

    /**
     * 获取文章一些统计数据
     *
     * @param id
     * @param currentUser
     * @return
     */
    @Override
    public ArticleCountDTO getCountById(Integer id, UserSsoDTO currentUser) {
        // 获取文章信息
        ArticlePo articlePo = articlePoMapper.selectByPrimaryKey(id);
        ArticleCountDTO articleCountDTO = new ArticleCountDTO();
        // 获取文章点赞数量
        articleCountDTO.setLikeCount(likeService.getLikeCountArticle(Collections.singletonList(id)));
        // 是否已经点赞、通过fromUser和toUser获取关注信息
        if (currentUser != null) {
            articleCountDTO.setIsLike(likeService.isLike(id, currentUser.getUserId()));
            FollowDTO followDTO = followService.getByFromToUser(currentUser.getUserId(), articlePo.getCreateUser(), false);
            if (followDTO != null) {
                articleCountDTO.setIsFollow(true);
            }
        }
        // 获取文章评论数量
        articleCountDTO.setCommentCount(commentService.getCommentCountByArticle(id));
        // 获取用户等级
        List<UserLevelDTO> userLevelDTOS = userLevelService.getByUserId(articlePo.getCreateUser());
        if (CollectionUtils.isNotEmpty(userLevelDTOS)) {
            articleCountDTO.setLevel(userLevelDTOS.get(0).getLevel());
        }

        return articleCountDTO;
    }

    /**
     * 增加文章浏览数量
     *
     * @param articleDTO
     * @return
     */
    @Override
    public Boolean updatePv(ArticleDTO articleDTO) {
        ArticlePo articlePo = ArticleMS.INSTANCE.toPo(articleDTO);
        articlePo.setPv(articlePo.getPv() + 1);
        if (articlePoMapper.updateByPrimaryKeySelective(articlePo) <= 0) {
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "增加文章浏览量失败");
        }
        return true;
    }

    /**
     * 通过用户获取文章信息
     *
     * @param userId
     * @return
     */
    @Override
    public List<ArticleDTO> getByUserId(Long userId) {
        ArticlePoExample example = new ArticlePoExample();
        example.createCriteria().andIsDeletedEqualTo(false)
                .andStateEqualTo(ArticleStateEnum.enable.getCode())
                .andCreateUserEqualTo(userId);

        return ArticleMS.INSTANCE.toDTO(articlePoMapper.selectByExample(example));
    }

    @Override
    public Boolean articleTop(Integer id, Boolean top, UserSsoDTO currentUser) {
        ArticlePo articlePo = articlePoMapper.selectByPrimaryKey(id);
        articlePo.setUpdateTime(LocalDateTime.now());
        articlePo.setUpdateUser(currentUser.getUserId());
        // 置顶
        if (top) {
            int maxTop = Objects.isNull(this.getMaxTop()) ? 0 : this.getMaxTop();
            articlePo.setTop(maxTop + 1);
            if (articlePoMapper.updateByPrimaryKey(articlePo) <= 0) {
                throw BusinessException.build(ResponseCode.OPERATE_FAIL, "文章置顶失败");
            }
        } else {
            // 取消置顶
            articlePo.setTop(null);
            if (articlePoMapper.updateByPrimaryKey(articlePo) <= 0) {
                throw BusinessException.build(ResponseCode.OPERATE_FAIL, "文章取消置顶失败");
            }
        }

        return true;
    }

    @Override
    public Integer getMaxTop() {
        ArticlePoExample example = new ArticlePoExample();
        example.setOrderByClause("top desc limit 1");
        List<ArticlePo> articlePos = articlePoMapper.selectByExample(example);
        if (CollectionUtils.isNotEmpty(articlePos)) {
            return articlePos.get(0).getTop();
        }

        return null;
    }

    @Override
    public Boolean delete(Integer id, UserSsoDTO currentUser) {
        ArticlePo articlePo = articlePoMapper.selectByPrimaryKey(id);
        // 只能删除自己的文章
        if (!currentUser.getUserId().equals(articlePo.getCreateUser())) {
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "无法删除，只能删除自己撰写的文章！");
        }
        articlePo.setIsDeleted(true);
        articlePo.setUpdateTime(LocalDateTime.now());
        articlePo.setUpdateUser(currentUser.getUserId());
        if (articlePoMapper.updateByPrimaryKeySelective(articlePo) <= 0) {
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "文章删除失败");
        }

        return true;
    }

    @Override
    public ArticleCheckCountDTO getArticleCheckCount(String title) {
        ArticleCheckCountDTO articleCheckCountDTO = new ArticleCheckCountDTO();
        List<Map<String, Object>> list = articlePoExMapper.selectArticleCheckCount(title);
        if (CollectionUtils.isNotEmpty(list)) {
            list.forEach(stringLongMap -> {
                Integer state = Integer.valueOf(stringLongMap.get("state").toString());
                Long num = Long.valueOf(stringLongMap.get("num").toString());
                if (ArticleStateEnum.enable.getCode().equals(state)) {
                    articleCheckCountDTO.setEnableCount(num);
                }
                if (ArticleStateEnum.disabled.getCode().equals(state)) {
                    articleCheckCountDTO.setDisabledCount(num);
                }
                if (ArticleStateEnum.pendingReview.getCode().equals(state)) {
                    articleCheckCountDTO.setPendingReviewCount(num);
                }
            });
        }

        return articleCheckCountDTO;
    }

    /**
     * 获取文章id到标签信息的映射
     *
     * @param articleIds
     * @return
     */
    private Map<Integer, List<LabelDTO>> getArticleIdToLabels(List<Integer> articleIds) {
        // 文章id到标签信息的映射（key:文章id, value:标签信息）
        Map<Integer, List<LabelDTO>> articleToLabelMap = new HashMap<>();

        List<ArticleLabelDTO> articleLabelDTOS = articleLabelService.getByArticleIds(articleIds);
        if (CollectionUtils.isNotEmpty(articleLabelDTOS)) {
            // 获取所有的标签id集合
            List<Integer> labelIds = articleLabelDTOS.stream().distinct().map(ArticleLabelDTO::getLabelId).collect(Collectors.toList());
            Map<Integer, List<ArticleLabelDTO>> articleIdKeyMap = articleLabelDTOS.stream().collect(Collectors.groupingBy(ArticleLabelDTO::getArticleId));
            List<LabelDTO> labelDTOS = labelService.getByIds(labelIds);
            if (CollectionUtils.isNotEmpty(labelDTOS)) {
                Map<Integer, List<LabelDTO>> labelMap = labelDTOS.stream().collect(Collectors.groupingBy(LabelDTO::getId));
                articleIdKeyMap.forEach((k, v) -> {
                    List<LabelDTO> result = new ArrayList<>();
                    v.forEach(articleLabelDTO -> {
                        List<LabelDTO> labelDTOList = labelMap.get(articleLabelDTO.getLabelId());
                        result.addAll(CollectionUtils.isNotEmpty(labelDTOList) ? labelDTOList : new ArrayList<>());
                    });
                    articleToLabelMap.put(k, result);
                });
            }
        }

        return articleToLabelMap;
    }

    /**
     * 构建文章信息
     *
     * @param articleDTOS
     * @param currentUser
     */
    private void buildArticleInfo(List<ArticleDTO> articleDTOS, UserSsoDTO currentUser) {
        // 获取文章id到标签信息的映射
        List<Integer> articleIds = articleDTOS.stream().map(ArticleDTO::getId).collect(Collectors.toList());
        Map<Integer, List<LabelDTO>> articleToLabelMap = getArticleIdToLabels(articleIds);

        // 通过用户id集合获取用户信息
        List<Long> userIds = articleDTOS.stream().map(ArticleDTO::getCreateUser).collect(Collectors.toList());
        // 用户基础信息
        Map<Long, List<UserDTO>> idUsers = userService.getByIds(userIds).stream().collect(Collectors.groupingBy(UserDTO::getId));
        // 用户等级信息
        Map<Long, List<UserLevelDTO>> userIdToUserLevel = userLevelService.getByUserIds(userIds).stream().collect(Collectors.groupingBy(UserLevelDTO::getUserId));
        // 通过id获取name
        articleDTOS.forEach(articleDTO -> {
            if (idUsers.containsKey(articleDTO.getCreateUser())) {
                articleDTO.setCreateUserName(idUsers.get(articleDTO.getCreateUser()).get(0).getName());
                articleDTO.setPicture(idUsers.get(articleDTO.getCreateUser()).get(0).getPicture());
            }
            if (userIdToUserLevel.containsKey(articleDTO.getCreateUser())) {
                articleDTO.setLevel(userIdToUserLevel.get(articleDTO.getCreateUser()).get(0).getLevel());
            }
            // 数据库里面去拿
            if (!articleToLabelMap.isEmpty()) {
                articleDTO.setLabelDTOS(articleToLabelMap.get(articleDTO.getId()));
            }
            articleDTO.setArticleCountDTO(this.getCountById(articleDTO.getId(), currentUser));
        });
    }

    /**
     * 插入文章内容（mongo）
     *
     * @param articleId
     * @param markdown
     * @param html
     * @param userId
     * @param now
     */
    private void insertArticleContent(Integer articleId, String markdown, String html, Long userId, LocalDateTime now) {
        ArticleMarkdownInfo articleMarkdownInfo = new ArticleMarkdownInfo();
        articleMarkdownInfo.setArticleId(articleId);
        articleMarkdownInfo.setArticleMarkdown(markdown);
        articleMarkdownInfo.setArticleHtml(html);
        articleMarkdownInfo.setUserId(userId);
        articleMarkdownInfo.setTime(now);
        mongoTemplate.insert(Collections.singletonList(articleMarkdownInfo), ArticleMarkdownInfo.class);
    }

    /**
     * 更新文章内容（mongo）
     *
     * @param articleId
     * @param markdown
     * @param html
     * @param userId
     * @param now
     */
    private void updateArticleContent(Integer articleId, String markdown, String html, Long userId, LocalDateTime now) {
        Query query = new Query(Criteria.where("articleId").is(articleId));
        Update update = new Update();
        update.set("articleMarkdown", markdown);
        update.set("articleHtml", html);
        update.set("userId", userId);
        update.set("time", now);
        mongoTemplate.updateMulti(query, update, ArticleMarkdownInfo.class);
    }

    /**
     * 通过文章id集合获取文章内容
     *
     * @param articleIds
     * @return
     */
    private List<ArticleMarkdownInfo> getMarkdownByArticleIds(List<Integer> articleIds) {
        Query query = new Query(Criteria.where("articleId").in(articleIds));
        return mongoTemplate.find(query, ArticleMarkdownInfo.class);
    }

}
```

## CommentServiceImpl

- **所属模块**: `bbs-article-service`
- **完整类名**: `com.liang.bbs.article.service.impl.CommentServiceImpl`
- **文件路径**: `bbs-article/bbs-article-service/src/main/java/com/liang/bbs/article/service/impl/CommentServiceImpl.java`

```java
package com.liang.bbs.article.service.impl;

import com.github.pagehelper.PageHelper;
import com.github.pagehelper.PageInfo;
import com.liang.bbs.article.facade.dto.CommentDTO;
import com.liang.bbs.article.facade.dto.CommentSearchDTO;
import com.liang.bbs.article.facade.server.CommentService;
import com.liang.bbs.article.persistence.entity.CommentPo;
import com.liang.bbs.article.persistence.entity.CommentPoExample;
import com.liang.bbs.article.persistence.mapper.CommentPoExMapper;
import com.liang.bbs.article.persistence.mapper.CommentPoMapper;
import com.liang.bbs.article.service.mapstruct.CommentMS;
import com.liang.bbs.article.service.utils.CommentTreeUtils;
import com.liang.bbs.common.enums.SortRuleEnum;
import com.liang.bbs.user.facade.dto.UserLevelDTO;
import com.liang.bbs.user.facade.server.LikeCommentService;
import com.liang.bbs.user.facade.server.UserLevelService;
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
import java.util.ArrayList;
import java.util.Comparator;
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
public class CommentServiceImpl implements CommentService {
    @Autowired
    private CommentPoMapper commentPoMapper;

    @Autowired
    private CommentPoExMapper commentPoExMapper;

    @Autowired
    private CommentService commentService;

    @DubboReference
    private UserService userService;

    @DubboReference
    private UserLevelService userLevelService;

    @DubboReference
    private LikeCommentService likeCommentService;

    /**
     * 获取文章的评论信息
     *
     * @param commentSearchDTO
     * @param currentUser
     * @return
     */
    @Override
    public List<CommentDTO> getCommentByArticleId(CommentSearchDTO commentSearchDTO, UserSsoDTO currentUser) {
        CommentPoExample example = new CommentPoExample();
        example.createCriteria().andIsDeletedEqualTo(false)
                .andStateEqualTo(true)
                .andArticleIdEqualTo(commentSearchDTO.getArticleId());
        List<CommentDTO> commentDTOS = CommentMS.INSTANCE.toDTO(commentPoMapper.selectByExample(example));
        if (CollectionUtils.isNotEmpty(commentDTOS)) {
            // 构建评论信息
            buildCommentInfo(commentDTOS, currentUser);
        }

        commentDTOS = CommentTreeUtils.toTree(commentDTOS);
        // 最热评论（先按点赞数降序，再按回复数降序）
        if (SortRuleEnum.hottest.equals(commentSearchDTO.getSortRule())) {
            commentDTOS = commentDTOS.stream()
                    .sorted(Comparator.comparing(CommentDTO::getLikeCount, Comparator.nullsLast(Comparator.reverseOrder()))
                            .thenComparing(CommentDTO::getRepliesCount, Comparator.nullsLast(Comparator.reverseOrder())))
                    .collect(Collectors.toList());
        } else if (SortRuleEnum.newest.equals(commentSearchDTO.getSortRule())) {
            commentDTOS = commentDTOS.stream()
                    .sorted(Comparator.comparing(CommentDTO::getCreateTime, Comparator.nullsLast(Comparator.reverseOrder())))
                    .collect(Collectors.toList());
        }

        return commentDTOS;
    }

    /**
     * 获取所有通过审核文章的评论信息
     *
     * @param startTime
     * @param endTime
     * @return
     */
    @Override
    public List<CommentDTO> getAllArticleComment(LocalDateTime startTime, LocalDateTime endTime) {
        return CommentMS.INSTANCE.toDTO(commentPoExMapper.getAllArticleComment(startTime, endTime));
    }

    @Override
    public List<CommentDTO> getAllCommentReply(LocalDateTime startTime, LocalDateTime endTime) {
        return CommentMS.INSTANCE.toDTO(commentPoExMapper.getAllCommentReply(startTime, endTime));
    }

    /**
     * 获取最新评论信息
     *
     * @param commentSearchDTO
     * @return
     */
    @Override
    public PageInfo<CommentDTO> getLatestComment(CommentSearchDTO commentSearchDTO) {
        PageHelper.startPage(commentSearchDTO.getCurrentPage(), commentSearchDTO.getPageSize());
        List<CommentPo> commentPos = commentPoExMapper.selectLatestComments(commentSearchDTO.getContent(), commentSearchDTO.getCommentUser());
        PageInfo<CommentDTO> pageInfo = CommentMS.INSTANCE.toPage(new PageInfo<>(commentPos));
        if (CollectionUtils.isNotEmpty(pageInfo.getList())) {
            // 构建评论信息
            buildCommentInfo(pageInfo.getList(), null);
        }

        return pageInfo;
    }

    /**
     * 获取文章的评论数量
     *
     * @param articleId
     * @return
     */
    @Override
    public Long getCommentCountByArticle(Integer articleId) {
        CommentPoExample example = new CommentPoExample();
        example.createCriteria().andIsDeletedEqualTo(false)
                .andStateEqualTo(true)
                .andArticleIdEqualTo(articleId);

        return commentPoMapper.countByExample(example);
    }

    /**
     * 获取评论数量
     *
     * @return
     */
    @Override
    public Long getTotal() {
        CommentPoExample example = new CommentPoExample();
        example.createCriteria().andIsDeletedEqualTo(false)
                .andStateEqualTo(true);
        return commentPoMapper.countByExample(example);
    }

    /**
     * 创建评论
     *
     * @param commentDTO
     * @param currentUser
     * @return
     */
    @Override
    public Boolean create(CommentDTO commentDTO, UserSsoDTO currentUser) {
        LocalDateTime now = LocalDateTime.now();
        commentDTO.setIsDeleted(false);
        commentDTO.setState(true);
        commentDTO.setCommentUser(currentUser.getUserId());
        commentDTO.setCreateTime(now);
        commentDTO.setUpdateTime(now);
        if (commentPoMapper.insertSelective(CommentMS.INSTANCE.toPo(commentDTO)) <= 0) {
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "添加评论失败");
        }

        return true;
    }

    /**
     * 删除评论
     *
     * @param commentId
     * @return
     */
    @Override
    public Boolean delete(Integer commentId) {
        List<Integer> commentIds = new ArrayList<>();
        List<CommentDTO> children = new ArrayList<>();
        // 通过父级ID获取子级评论信息
        this.getAllChildrenByPreId(children, commentId);
        if (CollectionUtils.isNotEmpty(children)) {
            commentIds.addAll(children.stream().map(CommentDTO::getId).collect(Collectors.toList()));
        }
        commentIds.add(commentId);
        CommentPoExample example = new CommentPoExample();
        example.createCriteria().andIdIn(commentIds);

        CommentPo commentPo = new CommentPo();
        commentPo.setIsDeleted(true);
        commentPo.setUpdateTime(LocalDateTime.now());
        if (commentPoMapper.updateByExampleSelective(commentPo, example) <= 0) {
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "删除评论失败");
        }
        return true;
    }

    /**
     * 通过父级ID获取子级评论信息
     *
     * @param result 存放结果
     * @param preId
     * @return
     */
    @Override
    public void getAllChildrenByPreId(List<CommentDTO> result, Integer preId) {
        CommentPoExample example = new CommentPoExample();
        example.createCriteria().andIsDeletedEqualTo(false)
                .andStateEqualTo(true)
                .andPreIdEqualTo(preId);
        List<CommentDTO> commentDTOS = CommentMS.INSTANCE.toDTO(commentPoMapper.selectByExample(example));
        if (CollectionUtils.isNotEmpty(commentDTOS)) {
            result.addAll(commentDTOS);
            commentDTOS.forEach(commentDTO -> {
                this.getAllChildrenByPreId(result, commentDTO.getId());
            });
        }
    }

    @Override
    public Integer getArticleIdByCommentId(Integer commentId) {
        CommentPo commentPo = commentPoMapper.selectByPrimaryKey(commentId);
        return commentPo == null ? null : commentPo.getArticleId();
    }

    @Override
    public CommentDTO getById(Integer commentId) {
        return CommentMS.INSTANCE.toDTO(commentPoMapper.selectByPrimaryKey(commentId));
    }

    /**
     * 构建评论信息
     *
     * @param commentDTOS
     * @param currentUser
     */
    private void buildCommentInfo(List<CommentDTO> commentDTOS, UserSsoDTO currentUser) {
        // 通过用户id集合获取用户信息
        List<Long> userIds = commentDTOS.stream().map(CommentDTO::getCommentUser).collect(Collectors.toList());
        Map<Long, List<UserDTO>> idUsers = userService.getByIds(userIds).stream().collect(Collectors.groupingBy(UserDTO::getId));
        // 用于回复数量提取
        Map<Integer, List<CommentDTO>> preIdMap = commentDTOS.stream().collect(Collectors.groupingBy(CommentDTO::getPreId));
        commentDTOS.forEach(commentDTO -> {
            if (idUsers.containsKey(commentDTO.getCommentUser())) {
                commentDTO.setCommentUserName(idUsers.get(commentDTO.getCommentUser()).get(0).getName());
                commentDTO.setPicture(idUsers.get(commentDTO.getCommentUser()).get(0).getPicture());
            }
            // 获取用户等级
            List<UserLevelDTO> userLevelDTOS = userLevelService.getByUserId(commentDTO.getCommentUser());
            if (CollectionUtils.isNotEmpty(userLevelDTOS)) {
                commentDTO.setLevel(userLevelDTOS.get(0).getLevel());
            }
            // 获取文章点赞数量
            commentDTO.setLikeCount(likeCommentService.getLikeCountCommentId(commentDTO.getId()));
            // 是否已经点赞
            if (currentUser != null) {
                commentDTO.setIsLike(likeCommentService.isLike(commentDTO.getId(), currentUser.getUserId()));
            }
            // 回复数量
            if (preIdMap.containsKey(commentDTO.getId())) {
                commentDTO.setRepliesCount(preIdMap.get(commentDTO.getId()).size());
            }
        });
    }

}
```

## LabelServiceImpl

- **所属模块**: `bbs-article-service`
- **完整类名**: `com.liang.bbs.article.service.impl.LabelServiceImpl`
- **文件路径**: `bbs-article/bbs-article-service/src/main/java/com/liang/bbs/article/service/impl/LabelServiceImpl.java`

```java
package com.liang.bbs.article.service.impl;

import com.github.pagehelper.PageHelper;
import com.github.pagehelper.PageInfo;
import com.liang.bbs.article.facade.dto.LabelDTO;
import com.liang.bbs.article.facade.dto.LabelSearchDTO;
import com.liang.bbs.article.facade.server.ArticleLabelService;
import com.liang.bbs.article.facade.server.LabelService;
import com.liang.bbs.article.persistence.entity.LabelPo;
import com.liang.bbs.article.persistence.entity.LabelPoExample;
import com.liang.bbs.article.persistence.mapper.LabelPoMapper;
import com.liang.bbs.article.service.mapstruct.LabelMS;
import com.liang.manage.auth.facade.server.FileService;
import com.liang.nansheng.common.auth.UserSsoDTO;
import com.liang.nansheng.common.enums.ImageTypeEnum;
import com.liang.nansheng.common.enums.ResponseCode;
import com.liang.nansheng.common.web.exception.BusinessException;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.lang3.StringUtils;
import org.apache.dubbo.config.annotation.DubboReference;
import org.apache.dubbo.config.annotation.Reference;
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
public class LabelServiceImpl implements LabelService {
    @Autowired
    private LabelPoMapper labelPoMapper;

    @Autowired
    private ArticleLabelService articleLabelService;

    @DubboReference
    private FileService fileService;

    /**
     * 获取标签
     *
     * @param labelSearchDTO
     * @return
     */
    @Override
    public PageInfo<LabelDTO> getList(LabelSearchDTO labelSearchDTO) {
        LabelPoExample example = new LabelPoExample();
        LabelPoExample.Criteria criteria = example.createCriteria().andIsDeletedEqualTo(false);
        if (labelSearchDTO.getId() != null) {
            criteria.andIdEqualTo(labelSearchDTO.getId());
        }
        if (StringUtils.isNotBlank(labelSearchDTO.getLabelName())) {
            criteria.andLabelNameLike("%" + labelSearchDTO.getLabelName() + "%");
        }
        example.setOrderByClause("`id` desc");

        PageHelper.startPage(labelSearchDTO.getCurrentPage(), labelSearchDTO.getPageSize());
        PageInfo<LabelDTO> pageInfo = LabelMS.INSTANCE.toPage(new PageInfo<>(labelPoMapper.selectByExample(example)));
        pageInfo.getList().forEach(labelDTO -> {
            labelDTO.setArticleUseCount(articleLabelService.getCountByLabelId(labelDTO.getId()));
        });

        return pageInfo;
    }

    /**
     * 通过标签id集合获取标签信息
     *
     * @param ids
     * @return
     */
    @Override
    public List<LabelDTO> getByIds(List<Integer> ids) {
        LabelPoExample example = new LabelPoExample();
        example.createCriteria().andIsDeletedEqualTo(false).andIdIn(ids);
        return LabelMS.INSTANCE.toDTO(labelPoMapper.selectByExample(example));
    }

    /**
     * 新增标签
     *
     * @param labelDTO
     * @param currentUser
     * @return
     */
    @Override
    public Boolean create(LabelDTO labelDTO, UserSsoDTO currentUser) {
        if (StringUtils.isBlank(labelDTO.getLabelName())) {
            throw BusinessException.build(ResponseCode.NOT_EXISTS, "参数不合规");
        }
        if (isNameExist(null, labelDTO.getLabelName())) {
            throw BusinessException.build(ResponseCode.NAME_EXIST, "标签名重复");
        }

        labelDTO.setIsDeleted(false);
        labelDTO.setCreateUser(currentUser.getUserId());
        labelDTO.setUpdateUser(currentUser.getUserId());
        LocalDateTime now = LocalDateTime.now();
        labelDTO.setCreateTime(now);
        labelDTO.setUpdateTime(now);
        LabelPo labelPo = LabelMS.INSTANCE.toPo(labelDTO);
        if (labelPoMapper.insertSelective(labelPo) <= 0) {
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "新增标签失败");
        }

        return true;
    }

    /**
     * 上传标签logo
     *
     * @param bytes
     * @param sourceFileName
     * @return
     */
    @Override
    public String uploadLabelLogo(byte[] bytes, String sourceFileName) {
        try {
            // 文件上传（剪切）
            return fileService.fileCutUpload(bytes, sourceFileName, ImageTypeEnum.labelPicture.name());
        } catch (Exception e) {
            log.error("标签Logo上传异常！", e);
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "标签Logo上传异常!");
        }
    }

    /**
     * 更新标签
     *
     * @param labelDTO
     * @param currentUser
     * @return
     */
    @Override
    public Boolean update(LabelDTO labelDTO, UserSsoDTO currentUser) {
        if (StringUtils.isBlank(labelDTO.getLabelName())) {
            throw BusinessException.build(ResponseCode.NOT_EXISTS, "参数不合规");
        }
        if (isNameExist(labelDTO.getId(), labelDTO.getLabelName())) {
            throw BusinessException.build(ResponseCode.NAME_EXIST, "标签名重复");
        }
        labelDTO.setIsDeleted(null);
        labelDTO.setCreateUser(null);
        labelDTO.setUpdateUser(currentUser.getUserId());
        labelDTO.setCreateTime(null);
        labelDTO.setUpdateTime(LocalDateTime.now());
        LabelPo labelPo = LabelMS.INSTANCE.toPo(labelDTO);
        if (labelPoMapper.updateByPrimaryKeySelective(labelPo) <= 0) {
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "更新标签失败");
        }

        return true;
    }

    /**
     * 删除标签
     *
     * @param id
     * @return
     */
    @Override
    public Boolean delete(Integer id) {
        LabelPo labelPo = new LabelPo();
        labelPo.setId(id);
        labelPo.setIsDeleted(true);
        if (labelPoMapper.updateByPrimaryKeySelective(labelPo) <= 0) {
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "删除失败");
        }

        return true;
    }

    /**
     * 判断标签名称是否已经存在
     *
     * @param labelId   标签id
     * @param labelName 标签名称
     * @return
     */
    private boolean isNameExist(Integer labelId, String labelName) {
        LabelPoExample example = new LabelPoExample();
        example.createCriteria().andIsDeletedEqualTo(false)
                .andLabelNameEqualTo(labelName);
        List<LabelPo> labelPos = labelPoMapper.selectByExample(example);
        if (labelPos.size() > 1) {
            return true;
        } else if (labelPos.size() == 1) {
            // 更新时labelId是有值的
            return !labelPos.get(0).getId().equals(labelId);
        }
        return false;
    }

}
```

## ResourceNavigateServiceImpl

- **所属模块**: `bbs-article-service`
- **完整类名**: `com.liang.bbs.article.service.impl.ResourceNavigateServiceImpl`
- **文件路径**: `bbs-article/bbs-article-service/src/main/java/com/liang/bbs/article/service/impl/ResourceNavigateServiceImpl.java`

```java
package com.liang.bbs.article.service.impl;

import com.github.pagehelper.PageHelper;
import com.github.pagehelper.PageInfo;
import com.liang.bbs.article.facade.dto.ResourceNavigateDTO;
import com.liang.bbs.article.facade.dto.ResourceNavigateSearchDTO;
import com.liang.bbs.article.facade.server.ResourceNavigateService;
import com.liang.bbs.article.persistence.entity.ResourceNavigatePo;
import com.liang.bbs.article.persistence.entity.ResourceNavigatePoExample;
import com.liang.bbs.article.persistence.mapper.ResourceNavigatePoMapper;
import com.liang.bbs.article.service.mapstruct.ResourceNavigateMS;
import com.liang.manage.auth.facade.server.FileService;
import com.liang.nansheng.common.auth.UserSsoDTO;
import com.liang.nansheng.common.enums.ImageTypeEnum;
import com.liang.nansheng.common.enums.ResponseCode;
import com.liang.nansheng.common.web.exception.BusinessException;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.collections4.CollectionUtils;
import org.apache.commons.lang3.StringUtils;
import org.apache.dubbo.config.annotation.DubboReference;
import org.apache.dubbo.config.annotation.Reference;
import org.apache.dubbo.config.annotation.Service;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;
import java.util.stream.Collectors;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:36
 */
@Slf4j
@Component
@Service
public class ResourceNavigateServiceImpl implements ResourceNavigateService {
    @Autowired
    private ResourceNavigatePoMapper resourceNavigatePoMapper;

    @DubboReference
    private FileService fileService;

    /**
     * 获取资源导航
     *
     * @param resourceNavigateSearchDTO
     * @return
     */
    @Override
    public PageInfo<ResourceNavigateDTO> getList(ResourceNavigateSearchDTO resourceNavigateSearchDTO) {
        ResourceNavigatePoExample example = new ResourceNavigatePoExample();
        ResourceNavigatePoExample.Criteria criteria = example.createCriteria().andIsDeletedEqualTo(false);
        if (StringUtils.isNotBlank(resourceNavigateSearchDTO.getCategory())) {
            criteria.andCategoryEqualTo(resourceNavigateSearchDTO.getCategory());
        }
        example.setOrderByClause("`id` desc");
        PageHelper.startPage(resourceNavigateSearchDTO.getCurrentPage(), resourceNavigateSearchDTO.getPageSize());

        return ResourceNavigateMS.INSTANCE.toPage(new PageInfo<>(resourceNavigatePoMapper.selectByExample(example)));
    }

    /**
     * 新增资源导航
     *
     * @param resourceNavigateDTO
     * @param currentUser
     * @return
     */
    @Override
    public Boolean create(ResourceNavigateDTO resourceNavigateDTO, UserSsoDTO currentUser) {
        if (StringUtils.isBlank(resourceNavigateDTO.getResourceName()) ||
                StringUtils.isBlank(resourceNavigateDTO.getCategory()) ||
                StringUtils.isBlank(resourceNavigateDTO.getDesc()) ||
                StringUtils.isBlank(resourceNavigateDTO.getLink())) {
            throw BusinessException.build(ResponseCode.NOT_EXISTS, "参数不合规");
        }
        if (isNameExist(null, resourceNavigateDTO.getResourceName())) {
            throw BusinessException.build(ResponseCode.NAME_EXIST, "资源导航名重复");
        }

        resourceNavigateDTO.setIsDeleted(false);
        resourceNavigateDTO.setCreateUser(currentUser.getUserId());
        resourceNavigateDTO.setUpdateUser(currentUser.getUserId());
        LocalDateTime now = LocalDateTime.now();
        resourceNavigateDTO.setCreateTime(now);
        resourceNavigateDTO.setUpdateTime(now);
        ResourceNavigatePo resourceNavigatePo = ResourceNavigateMS.INSTANCE.toPo(resourceNavigateDTO);
        if (resourceNavigatePoMapper.insertSelective(resourceNavigatePo) <= 0) {
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "新增资源导航失败");
        }

        return true;
    }

    /**
     * 上传资源导航logo
     *
     * @param bytes
     * @param sourceFileName
     * @return
     */
    @Override
    public String uploadResourceNavigateLogo(byte[] bytes, String sourceFileName) {
        try {
            // 文件上传（剪切）
            return fileService.fileCutUpload(bytes, sourceFileName, ImageTypeEnum.resourceNavigatePicture.name());
        } catch (Exception e) {
            log.error("资源导航Logo上传异常！", e);
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "资源导航Logo上传异常!");
        }
    }

    /**
     * 更新资源导航
     *
     * @param resourceNavigateDTO
     * @param currentUser
     * @return
     */
    @Override
    public Boolean update(ResourceNavigateDTO resourceNavigateDTO, UserSsoDTO currentUser) {
        if (StringUtils.isBlank(resourceNavigateDTO.getResourceName()) ||
                StringUtils.isBlank(resourceNavigateDTO.getCategory()) ||
                StringUtils.isBlank(resourceNavigateDTO.getDesc()) ||
                StringUtils.isBlank(resourceNavigateDTO.getLink())) {
            throw BusinessException.build(ResponseCode.NOT_EXISTS, "参数不合规");
        }
        if (isNameExist(resourceNavigateDTO.getId(), resourceNavigateDTO.getResourceName())) {
            throw BusinessException.build(ResponseCode.NAME_EXIST, "资源导航名重复");
        }
        resourceNavigateDTO.setIsDeleted(null);
        resourceNavigateDTO.setCreateUser(null);
        resourceNavigateDTO.setUpdateUser(currentUser.getUserId());
        resourceNavigateDTO.setCreateTime(null);
        resourceNavigateDTO.setUpdateTime(LocalDateTime.now());
        ResourceNavigatePo resourceNavigatePo = ResourceNavigateMS.INSTANCE.toPo(resourceNavigateDTO);
        if (resourceNavigatePoMapper.updateByPrimaryKeySelective(resourceNavigatePo) <= 0) {
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "更新资源导航失败");
        }

        return true;
    }

    /**
     * 删除资源导航
     *
     * @param id
     * @return
     */
    @Override
    public Boolean delete(Integer id) {
        ResourceNavigatePo resourceNavigatePo = new ResourceNavigatePo();
        resourceNavigatePo.setId(id);
        resourceNavigatePo.setIsDeleted(true);
        if (resourceNavigatePoMapper.updateByPrimaryKeySelective(resourceNavigatePo) <= 0) {
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "删除失败");
        }

        return true;
    }

    /**
     * 获取资源导航所有类别
     *
     * @return
     */
    @Override
    public List<String> getCategorys() {
        List<String> categorys = new ArrayList<>();
        ResourceNavigatePoExample example = new ResourceNavigatePoExample();
        example.createCriteria().andIsDeletedEqualTo(false);
        List<ResourceNavigateDTO> resourceNavigateDTOS = ResourceNavigateMS.INSTANCE.toDTO(resourceNavigatePoMapper.selectByExample(example));
        if (CollectionUtils.isNotEmpty(resourceNavigateDTOS)) {
            categorys = resourceNavigateDTOS.stream().map(ResourceNavigateDTO::getCategory).distinct().collect(Collectors.toList());
        }
        return categorys;
    }

    /**
     * 判断资源导航名称是否已经存在
     *
     * @param resourceId   资源导航id
     * @param resourceName 资源导航名称
     * @return
     */
    private boolean isNameExist(Integer resourceId, String resourceName) {
        ResourceNavigatePoExample example = new ResourceNavigatePoExample();
        example.createCriteria().andIsDeletedEqualTo(false)
                .andResourceNameEqualTo(resourceName);
        List<ResourceNavigatePo> resourceNavigatePos = resourceNavigatePoMapper.selectByExample(example);
        if (resourceNavigatePos.size() > 1) {
            return true;
        } else if (resourceNavigatePos.size() == 1) {
            // 更新时labelId是有值的
            return !resourceNavigatePos.get(0).getId().equals(resourceId);
        }
        return false;
    }

}
```

## SlideshowServiceImpl

- **所属模块**: `bbs-article-service`
- **完整类名**: `com.liang.bbs.article.service.impl.SlideshowServiceImpl`
- **文件路径**: `bbs-article/bbs-article-service/src/main/java/com/liang/bbs/article/service/impl/SlideshowServiceImpl.java`

```java
package com.liang.bbs.article.service.impl;

import com.liang.bbs.article.facade.dto.SlideshowDTO;
import com.liang.bbs.article.facade.server.SlideshowService;
import com.liang.bbs.article.persistence.entity.SlideshowPoExample;
import com.liang.bbs.article.persistence.mapper.SlideshowPoMapper;
import com.liang.bbs.article.service.mapstruct.SlideshowMS;
import lombok.extern.slf4j.Slf4j;
import org.apache.dubbo.config.annotation.Service;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:36
 */
@Slf4j
@Component
@Service
public class SlideshowServiceImpl implements SlideshowService {

    @Autowired
    private SlideshowPoMapper slideshowPoMapper;

    @Override
    public List<SlideshowDTO> getList() {
        SlideshowPoExample example = new SlideshowPoExample();
        example.createCriteria().andStateEqualTo(true)
                .andIsDeletedEqualTo(false);

        return SlideshowMS.INSTANCE.toDTO(slideshowPoMapper.selectByExample(example));
    }

}
```

## 二、MapStruct 转换器与工具类

## ArticleLabelMS

- **所属模块**: `bbs-article-service`
- **完整类名**: `com.liang.bbs.article.service.mapstruct.ArticleLabelMS`
- **文件路径**: `bbs-article/bbs-article-service/src/main/java/com/liang/bbs/article/service/mapstruct/ArticleLabelMS.java`

```java
package com.liang.bbs.article.service.mapstruct;

import com.liang.bbs.article.facade.dto.ArticleLabelDTO;
import com.liang.bbs.article.persistence.entity.ArticleLabelPo;
import org.mapstruct.Mapper;
import org.mapstruct.factory.Mappers;

/**
 * @author maliangnansheng
 * @date 2021-04-20 22:25
 */
@Mapper(componentModel = "spring")
public interface ArticleLabelMS extends CommonMS<ArticleLabelPo, ArticleLabelDTO> {
    ArticleLabelMS INSTANCE = Mappers.getMapper(ArticleLabelMS.class);
}
```

## ArticleMS

- **所属模块**: `bbs-article-service`
- **完整类名**: `com.liang.bbs.article.service.mapstruct.ArticleMS`
- **文件路径**: `bbs-article/bbs-article-service/src/main/java/com/liang/bbs/article/service/mapstruct/ArticleMS.java`

```java
package com.liang.bbs.article.service.mapstruct;

import com.liang.bbs.article.facade.dto.ArticleDTO;
import com.liang.bbs.article.persistence.entity.ArticlePo;
import org.mapstruct.Mapper;
import org.mapstruct.factory.Mappers;

/**
 * @author maliangnansheng
 * @date 2021-04-20 22:25
 */
@Mapper(componentModel = "spring")
public interface ArticleMS extends CommonMS<ArticlePo, ArticleDTO> {
    ArticleMS INSTANCE = Mappers.getMapper(ArticleMS.class);
}
```

## CommentMS

- **所属模块**: `bbs-article-service`
- **完整类名**: `com.liang.bbs.article.service.mapstruct.CommentMS`
- **文件路径**: `bbs-article/bbs-article-service/src/main/java/com/liang/bbs/article/service/mapstruct/CommentMS.java`

```java
package com.liang.bbs.article.service.mapstruct;

import com.liang.bbs.article.facade.dto.CommentDTO;
import com.liang.bbs.article.persistence.entity.CommentPo;
import org.mapstruct.Mapper;
import org.mapstruct.factory.Mappers;

/**
 * @author maliangnansheng
 * @date 2021-04-20 22:25
 */
@Mapper(componentModel = "spring")
public interface CommentMS extends CommonMS<CommentPo, CommentDTO> {
    CommentMS INSTANCE = Mappers.getMapper(CommentMS.class);
}
```

## CommonMS

- **所属模块**: `bbs-article-service`
- **完整类名**: `com.liang.bbs.article.service.mapstruct.CommonMS`
- **文件路径**: `bbs-article/bbs-article-service/src/main/java/com/liang/bbs/article/service/mapstruct/CommonMS.java`

```java
package com.liang.bbs.article.service.mapstruct;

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

## LabelMS

- **所属模块**: `bbs-article-service`
- **完整类名**: `com.liang.bbs.article.service.mapstruct.LabelMS`
- **文件路径**: `bbs-article/bbs-article-service/src/main/java/com/liang/bbs/article/service/mapstruct/LabelMS.java`

```java
package com.liang.bbs.article.service.mapstruct;

import com.liang.bbs.article.facade.dto.LabelDTO;
import com.liang.bbs.article.persistence.entity.LabelPo;
import org.mapstruct.Mapper;
import org.mapstruct.factory.Mappers;

/**
 * @author maliangnansheng
 * @date 2021-04-20 22:25
 */
@Mapper(componentModel = "spring")
public interface LabelMS extends CommonMS<LabelPo, LabelDTO> {
    LabelMS INSTANCE = Mappers.getMapper(LabelMS.class);
}
```

## ResourceNavigateMS

- **所属模块**: `bbs-article-service`
- **完整类名**: `com.liang.bbs.article.service.mapstruct.ResourceNavigateMS`
- **文件路径**: `bbs-article/bbs-article-service/src/main/java/com/liang/bbs/article/service/mapstruct/ResourceNavigateMS.java`

```java
package com.liang.bbs.article.service.mapstruct;

import com.liang.bbs.article.facade.dto.ResourceNavigateDTO;
import com.liang.bbs.article.persistence.entity.ResourceNavigatePo;
import org.mapstruct.Mapper;
import org.mapstruct.factory.Mappers;

/**
 * @author maliangnansheng
 * @date 2021-04-20 22:25
 */
@Mapper(componentModel = "spring")
public interface ResourceNavigateMS extends CommonMS<ResourceNavigatePo, ResourceNavigateDTO> {
    ResourceNavigateMS INSTANCE = Mappers.getMapper(ResourceNavigateMS.class);
}
```

## SlideshowMS

- **所属模块**: `bbs-article-service`
- **完整类名**: `com.liang.bbs.article.service.mapstruct.SlideshowMS`
- **文件路径**: `bbs-article/bbs-article-service/src/main/java/com/liang/bbs/article/service/mapstruct/SlideshowMS.java`

```java
package com.liang.bbs.article.service.mapstruct;

import com.liang.bbs.article.facade.dto.SlideshowDTO;
import com.liang.bbs.article.persistence.entity.SlideshowPo;
import org.mapstruct.Mapper;
import org.mapstruct.factory.Mappers;

/**
 * @author maliangnansheng
 * @date 2021-04-20 22:25
 */
@Mapper(componentModel = "spring")
public interface SlideshowMS extends CommonMS<SlideshowPo, SlideshowDTO> {
    SlideshowMS INSTANCE = Mappers.getMapper(SlideshowMS.class);
}
```

## CommentTreeUtils

- **所属模块**: `bbs-article-service`
- **完整类名**: `com.liang.bbs.article.service.utils.CommentTreeUtils`
- **文件路径**: `bbs-article/bbs-article-service/src/main/java/com/liang/bbs/article/service/utils/CommentTreeUtils.java`

```java
package com.liang.bbs.article.service.utils;

import com.liang.bbs.article.facade.dto.CommentDTO;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.collections4.CollectionUtils;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

/**
 * 用于树转集合，集合转树场景
 *
 * @author maliangnansheng
 * @date 2022-05-22 12:34
 */
@Slf4j
public class CommentTreeUtils {
    /**
     * 集合转树
     *
     * @param commentDTOS
     * @return
     */
    public static List<CommentDTO> toTree(List<CommentDTO> commentDTOS) {
        Map<Integer, CommentDTO> commentDTOMap = commentDTOS.stream().collect(Collectors.toMap(CommentDTO::getId, e -> e));
        List<CommentDTO> root = new ArrayList<>();
        for (CommentDTO dto : commentDTOS) {
            Integer preId = dto.getPreId();
            // 是根评论
            if (preId == 0) {
                // 设置评论深度
                dto.setDepth(0);
                root.add(dto);
            } else {
                CommentDTO parent = commentDTOMap.get(preId);
                // 跳过子级无父级的评论
                if (parent == null) {
                    continue;
                }
                List<CommentDTO> children = CollectionUtils.isEmpty(parent.getChild()) ? new ArrayList<>() : parent.getChild();
                // 设置评论深度
                dto.setDepth(parent.getDepth() + 1);
                children.add(dto);
                parent.setChild(children);
            }
        }
        return root;
    }


}
```

