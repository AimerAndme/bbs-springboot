# bbs-rest 模块：REST Controllers 与 HTTP 接口清单

> 模块路径：`bbs-rest`，对外暴露论坛 HTTP REST API，通过 Dubbo `@Reference` 调用 `bbs-article-facade`、`bbs-user-facade` 以及外部权限/消息服务。

## ArticleController

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.controller.ArticleController`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/controller/ArticleController.java`

```java
package com.liang.bbs.rest.controller;

import com.github.pagehelper.PageInfo;
import com.liang.bbs.article.facade.dto.*;
import com.liang.bbs.article.facade.server.ArticleService;
import com.liang.bbs.common.enums.ArticleStateEnum;
import com.liang.bbs.rest.config.login.NoNeedLogin;
import com.liang.bbs.rest.config.swagger.ApiVersion;
import com.liang.bbs.rest.config.swagger.ApiVersionConstant;
import com.liang.bbs.rest.utils.FileLengthUtils;
import com.liang.bbs.user.facade.dto.LikeSearchDTO;
import com.liang.nansheng.common.auth.RoleSsoDTO;
import com.liang.nansheng.common.auth.UserContextUtils;
import com.liang.nansheng.common.auth.UserSsoDTO;
import com.liang.nansheng.common.enums.ResponseCode;
import com.liang.nansheng.common.enums.RoleGradeEnum;
import com.liang.nansheng.common.utils.CommonUtils;
import com.liang.nansheng.common.web.basic.ResponseResult;
import com.liang.nansheng.common.web.exception.BusinessException;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.collections4.CollectionUtils;
import org.apache.dubbo.config.annotation.DubboReference;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.multipart.MultipartFile;

import java.io.IOException;
import java.util.Collections;
import java.util.List;
import java.util.stream.Collectors;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:28
 */
@Slf4j
@RestController
@RequestMapping("/bbs/article/")
@Tag(name = "文章接口")
public class ArticleController {
    @DubboReference
    private ArticleService articleService;

    @Autowired
    private FileLengthUtils fileLengthUtils;

    @NoNeedLogin
    @GetMapping("getList")
    @Operation(summary = "获取文章")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<PageInfo<ArticleDTO>> getList(ArticleSearchDTO articleSearchDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(articleService.getList(articleSearchDTO, currentUser, ArticleStateEnum.enable));
    }

    @NoNeedLogin
    @GetMapping("getPersonalArticles")
    @Operation(summary = "获取个人发布的文章（null=所有）")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<PageInfo<ArticleDTO>> getPersonalArticles(ArticleSearchDTO articleSearchDTO, @RequestParam(required = false) ArticleStateEnum articleStateEnum) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        if (currentUser != null && currentUser.getUserId().equals(articleSearchDTO.getCreateUser())) {
            articleStateEnum= null;
        }
        return ResponseResult.success(articleService.getList(articleSearchDTO, currentUser, articleStateEnum));
    }

    @GetMapping("getPendingReviewArticles")
    @Operation(summary = "获取待审核的文章")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<PageInfo<ArticleDTO>> getPendingReviewArticles(ArticleSearchDTO articleSearchDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(articleService.getPendingReviewArticles(articleSearchDTO, currentUser));
    }

    @GetMapping("getDisabledArticles")
    @Operation(summary = "获取禁用的文章")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<PageInfo<ArticleDTO>> getDisabledArticles(ArticleSearchDTO articleSearchDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(articleService.getDisabledArticles(articleSearchDTO, currentUser));
    }

    @PostMapping("/updateState")
    @Operation(summary = "修改文章审批状态")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> updateState(@RequestBody ArticleDTO articleDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(articleService.updateState(articleDTO, currentUser));
    }

    @NoNeedLogin
    @GetMapping("getLikesArticle")
    @Operation(summary = "获取点赞过的文章")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<PageInfo<ArticleDTO>> getLikesArticle(LikeSearchDTO likeSearchDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(articleService.getLikesArticle(likeSearchDTO, currentUser));
    }

    @NoNeedLogin
    @GetMapping("getArticleCommentVisitTotal")
    @Operation(summary = "获取文章评论访问总数")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<TotalDTO> getArticleCommentVisitTotal() {
        return ResponseResult.success(articleService.getArticleCommentVisitTotal());
    }

    @NoNeedLogin
    @GetMapping("getById")
    @Operation(summary = "获取文章详情")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<ArticleDTO> getById(@RequestParam Integer id, @RequestParam(required = false) Boolean isPv) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        List<ArticleDTO> articleDTOS = articleService.getByIds(Collections.singletonList(id), isPv, currentUser);
        if (CollectionUtils.isNotEmpty(articleDTOS)) {
            ArticleDTO articleDTO = articleDTOS.get(0);
            // 登录-过滤非通过审核的文章（没通过审核的文章不允许别人查看-除了超管和本人）
            if (currentUser != null && !ArticleStateEnum.enable.getCode().equals(articleDTO.getState())) {
                // 当前用户所有的角色等级
                List<String> grades = currentUser.getRoles().stream().map(RoleSsoDTO::getGrade).distinct().collect(Collectors.toList());
                // 不是超级管理员角色and不是本人
                if (!grades.contains(RoleGradeEnum.NS_SUPER_ADMIN_ROLE.name()) && !articleDTO.getCreateUser().equals(currentUser.getUserId())) {
                    return ResponseResult.build(ResponseCode.NOT_EXISTS, null);
                }
            }
            // 未登录-过滤非通过审核的文章（all）
            if (currentUser == null && !ArticleStateEnum.enable.getCode().equals(articleDTO.getState())) {
                return ResponseResult.build(ResponseCode.NOT_EXISTS, null);
            }
        } else {
            return ResponseResult.build(ResponseCode.NOT_EXISTS, null);
        }
        return ResponseResult.success(articleDTOS.get(0));
    }

    @PostMapping("/create")
    @Operation(summary = "写文章")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> create(@RequestParam(value = "file", required = false) MultipartFile picture,
                                          ArticleDTO articleDTO, @RequestParam List<Integer> labelIds) throws IOException {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        // 无配图
        if (picture == null) {
            return ResponseResult.success(articleService.create(articleDTO, labelIds, currentUser));
        }

        if (fileLengthUtils.isFileNotTooBig(picture.getBytes())) {
            return ResponseResult.success(articleService.create(picture.getBytes(), picture.getOriginalFilename(), articleDTO, labelIds, currentUser));
        } else {
            throw BusinessException.build(ResponseCode.EXCEED_THE_MAX, "请上传不超过 " +
                    CommonUtils.byteConversion(fileLengthUtils.getFileMaxLength()) + " 的图片!");
        }
    }

    @PostMapping("/update")
    @Operation(summary = "更新文章")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> update(@RequestParam(value = "file", required = false) MultipartFile picture,
                                          ArticleDTO articleDTO, @RequestParam List<Integer> labelIds) throws IOException {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        // 无配图
        if (picture == null) {
            return ResponseResult.success(articleService.update(articleDTO, labelIds, currentUser));
        }

        if (fileLengthUtils.isFileNotTooBig(picture.getBytes())) {
            return ResponseResult.success(articleService.update(picture.getBytes(), picture.getOriginalFilename(), articleDTO, labelIds, currentUser));
        } else {
            throw BusinessException.build(ResponseCode.EXCEED_THE_MAX, "请上传不超过 " +
                    CommonUtils.byteConversion(fileLengthUtils.getFileMaxLength()) + " 的图片!");
        }
    }

    /**
     * 上传图片（一张）- mavonEditor
     *
     * @param picture
     * @return
     */
    @PostMapping("/uploadPicture")
    @Operation(summary = "上传图片（一张）")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<String> uploadPicture(@RequestParam(value = "picture") MultipartFile picture) throws IOException {
        if (fileLengthUtils.isFileNotTooBig(picture.getBytes())) {
            return ResponseResult.success(articleService.uploadPicture(picture.getBytes(), picture.getOriginalFilename()));
        } else {
            throw BusinessException.build(ResponseCode.EXCEED_THE_MAX, "请上传不超过 " +
                    CommonUtils.byteConversion(fileLengthUtils.getFileMaxLength()) + " 的图片!");
        }
    }

    @NoNeedLogin
    @GetMapping("getCountById")
    @Operation(summary = "获取文章一些统计数据")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<ArticleCountDTO> getCountById(@RequestParam Integer id) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(articleService.getCountById(id, currentUser));
    }

    @GetMapping("articleTop")
    @Operation(summary = "文章置顶/取消置顶")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> articleTop(@RequestParam Integer id, @RequestParam Boolean top) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(articleService.articleTop(id, top, currentUser));
    }

    @PostMapping("delete/{id}")
    @Operation(summary = "文章删除")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> delete(@PathVariable Integer id) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(articleService.delete(id, currentUser));
    }

    @GetMapping("getArticleCheckCount")
    @Operation(summary = "文章审核数据量")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<ArticleCheckCountDTO> getArticleCheckCount(@RequestParam(required = false) String title) {
        return ResponseResult.success(articleService.getArticleCheckCount(title));
    }

}
```

## CommentController

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.controller.CommentController`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/controller/CommentController.java`

```java
package com.liang.bbs.rest.controller;

import com.github.pagehelper.PageInfo;
import com.liang.bbs.article.facade.dto.CommentDTO;
import com.liang.bbs.article.facade.dto.CommentSearchDTO;
import com.liang.bbs.article.facade.server.CommentService;
import com.liang.bbs.rest.config.login.NoNeedLogin;
import com.liang.bbs.rest.config.swagger.ApiVersion;
import com.liang.bbs.rest.config.swagger.ApiVersionConstant;
import com.liang.nansheng.common.auth.UserContextUtils;
import com.liang.nansheng.common.auth.UserSsoDTO;
import com.liang.nansheng.common.web.basic.ResponseResult;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import lombok.extern.slf4j.Slf4j;
import org.apache.dubbo.config.annotation.DubboReference;
import org.springframework.web.bind.annotation.*;

import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:28
 */
@Slf4j
@RestController
@RequestMapping("/bbs/comment/")
@Tag(name = "评论接口")
public class CommentController {
    @DubboReference
    private CommentService commentService;

    @NoNeedLogin
    @GetMapping("getCommentByArticleId")
    @Operation(summary = "获取文章的评论信息")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<List<CommentDTO>> getCommentByArticleId(CommentSearchDTO commentSearchDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(commentService.getCommentByArticleId(commentSearchDTO, currentUser));
    }

    @NoNeedLogin
    @GetMapping("getLatestComment")
    @Operation(summary = "获取最新评论信息")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<PageInfo<CommentDTO>> getLatestComment(CommentSearchDTO commentSearchDTO) {
        return ResponseResult.success(commentService.getLatestComment(commentSearchDTO));
    }

    @PostMapping("create")
    @Operation(summary = "创建评论")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> create(@RequestBody CommentDTO commentDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(commentService.create(commentDTO, currentUser));
    }

    @PostMapping("delete/{commentId}")
    @Operation(summary = "删除评论")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> delete(@PathVariable Integer commentId) {
        return ResponseResult.success(commentService.delete(commentId));
    }

}
```

## DynamicController

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.controller.DynamicController`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/controller/DynamicController.java`

```java
package com.liang.bbs.rest.controller;

import com.github.pagehelper.PageInfo;
import com.liang.bbs.rest.config.login.NoNeedLogin;
import com.liang.bbs.rest.config.swagger.ApiVersion;
import com.liang.bbs.rest.config.swagger.ApiVersionConstant;
import com.liang.bbs.user.facade.dto.DynamicDTO;
import com.liang.bbs.user.facade.server.DynamicService;
import com.liang.nansheng.common.web.basic.ResponseResult;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import lombok.extern.slf4j.Slf4j;
import org.apache.dubbo.config.annotation.DubboReference;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:28
 */
@Slf4j
@RestController
@RequestMapping("/bbs/dynamic/")
@Tag(name = "动态接口")
public class DynamicController {
    @DubboReference
    private DynamicService dynamicService;

    @NoNeedLogin
    @GetMapping("getList")
    @Operation(summary = "获取动态")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<PageInfo<DynamicDTO>> getList(@RequestParam Long userId, @RequestParam Integer currentPage, @RequestParam Integer pageSize) {
        return ResponseResult.success(dynamicService.getByUserId(userId, currentPage, pageSize));
    }

}
```

## LabelController

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.controller.LabelController`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/controller/LabelController.java`

```java
package com.liang.bbs.rest.controller;

import com.github.pagehelper.PageInfo;
import com.liang.bbs.article.facade.dto.LabelDTO;
import com.liang.bbs.article.facade.dto.LabelSearchDTO;
import com.liang.bbs.article.facade.server.LabelService;
import com.liang.bbs.rest.config.login.NoNeedLogin;
import com.liang.bbs.rest.config.swagger.ApiVersion;
import com.liang.bbs.rest.config.swagger.ApiVersionConstant;
import com.liang.bbs.rest.utils.FileLengthUtils;
import com.liang.nansheng.common.auth.UserContextUtils;
import com.liang.nansheng.common.auth.UserSsoDTO;
import com.liang.nansheng.common.enums.ResponseCode;
import com.liang.nansheng.common.utils.CommonUtils;
import com.liang.nansheng.common.web.basic.ResponseResult;
import com.liang.nansheng.common.web.exception.BusinessException;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import lombok.extern.slf4j.Slf4j;
import org.apache.dubbo.config.annotation.DubboReference;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.multipart.MultipartFile;

import java.io.IOException;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:28
 */
@Slf4j
@RestController
@RequestMapping("/bbs/label/")
@Tag(name = "标签接口")
public class LabelController {
    @DubboReference
    private LabelService labelService;

    @Autowired
    private FileLengthUtils fileLengthUtils;

    @PostMapping("create")
    @Operation(summary = "新增标签")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> create(@RequestBody LabelDTO labelDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(labelService.create(labelDTO, currentUser));
    }

    @PostMapping("/uploadLabelLogo")
    @Operation(summary = "上传标签logo")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<String> uploadLabelLogo(@RequestParam(value = "logo", required = false) MultipartFile logo) throws IOException {
        if (fileLengthUtils.isFileNotTooBig(logo.getBytes())) {
            return ResponseResult.success(labelService.uploadLabelLogo(logo.getBytes(), logo.getOriginalFilename()));
        } else {
            throw BusinessException.build(ResponseCode.EXCEED_THE_MAX, "请上传不超过 " +
                    CommonUtils.byteConversion(fileLengthUtils.getFileMaxLength()) + " 的图片!");
        }
    }

    @PostMapping("update")
    @Operation(summary = "更新标签")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> update(@RequestBody LabelDTO labelDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(labelService.update(labelDTO, currentUser));
    }

    @NoNeedLogin
    @GetMapping("getList")
    @Operation(summary = "获取标签")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<PageInfo<LabelDTO>> getList(LabelSearchDTO labelSearchDTO) {
        return ResponseResult.success(labelService.getList(labelSearchDTO));
    }

    @PostMapping("delete/{id}")
    @Operation(summary = "删除标签")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> delete(@PathVariable Integer id) {
        return ResponseResult.success(labelService.delete(id));
    }

}
```

## LoginController

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.controller.LoginController`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/controller/LoginController.java`

```java
package com.liang.bbs.rest.controller;

import com.liang.bbs.rest.config.login.NoNeedLogin;
import com.liang.bbs.rest.config.swagger.ApiVersion;
import com.liang.bbs.rest.config.swagger.ApiVersionConstant;
import com.liang.bbs.rest.utils.HostUtils;
import com.liang.bbs.rest.utils.HttpRequestUtils;
import com.liang.bbs.user.facade.server.UserLevelService;
import com.liang.manage.auth.facade.dto.user.UserDTO;
import com.liang.manage.auth.facade.dto.user.UserLoginDTO;
import com.liang.manage.auth.facade.dto.user.UserTokenDTO;
import com.liang.manage.auth.facade.server.UserService;
import com.liang.nansheng.common.constant.AuthSystemConstants;
import com.liang.nansheng.common.constant.TimeoutConstants;
import com.liang.nansheng.common.enums.ResponseCode;
import com.liang.nansheng.common.web.basic.ResponseResult;
import com.liang.nansheng.common.web.exception.BusinessException;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.servlet.http.Cookie;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.apache.dubbo.config.annotation.DubboReference;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.ResponseCookie;
import org.springframework.web.bind.annotation.*;

/**
 * @author maliangnansheng
 * @date 2021/4/25 15:16
 */
@Slf4j
@RestController
@RequestMapping("/bbs/sso/")
@Tag(name = "用户统一登录接口")
@CrossOrigin(origins = "*")
public class LoginController {
    @DubboReference
    private UserService userService;

    @DubboReference
    private UserLevelService userLevelService;

    @NoNeedLogin
    @PostMapping("register")
    @Operation(summary = "用户注册")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<UserTokenDTO> register(@RequestBody UserDTO userDTO, HttpServletRequest request, HttpServletResponse response) {
        UserTokenDTO userTokenDTO = userService.register(userDTO);
        // 增加cookie
        addCookie(userTokenDTO.getToken(), request, response);
        // 创建用户等级信息
        userLevelService.create(userTokenDTO.getUserId());
        return ResponseResult.success(userTokenDTO);
    }

    @NoNeedLogin
    @PostMapping("login")
    @Operation(summary = "用户登录")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<UserTokenDTO> login(@RequestBody UserLoginDTO userLoginDTO, HttpServletRequest request, HttpServletResponse response) {
        UserTokenDTO userTokenDTO = userService.login(userLoginDTO);
        // 增加cookie
        addCookie(userTokenDTO.getToken(), request, response);
        return ResponseResult.success(userTokenDTO);
    }

    @NoNeedLogin
    @GetMapping("logout")
    @Operation(summary = "用户登出")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> logout(HttpServletRequest request, HttpServletResponse response) {
        try {
            // 获取cookie中的信息
            Cookie ssoAccount = HttpRequestUtils.findCookie(request, AuthSystemConstants.NS_ACCOUNT_SSO_COOKIE);
            if (ssoAccount != null) {
                userService.logout(ssoAccount.getValue());
            }
            // 删除cookie
            clearCookie(request, response);
        } catch (Exception e) {
            throw BusinessException.build(ResponseCode.OPERATE_FAIL, "退出登录失败!");
        }

        return ResponseResult.success(true);
    }

    /**
     * 增加cookie
     *
     * @param token
     * @param request
     * @param response
     */
    private void addCookie(String token, HttpServletRequest request, HttpServletResponse response) {
        // 设置Cookie, 业务方可自行设置Cookie的name值
        ResponseCookie cookie = ResponseCookie.from(AuthSystemConstants.NS_ACCOUNT_SSO_COOKIE, token)
                .maxAge(TimeoutConstants.NS_SSO_TIMEOUT)
                .domain(HostUtils.getPureHost(request))
                .path("/")
                .httpOnly(true)
                .build();
        response.addHeader("Set-Cookie", cookie.toString());
    }

    /**
     * 删除cookie
     *
     * @param response
     */
    private void clearCookie(HttpServletRequest request, HttpServletResponse response) {
        // 设置Cookie, 业务方可自行设置Cookie的name值
        ResponseCookie cookie = ResponseCookie.from(AuthSystemConstants.NS_ACCOUNT_SSO_COOKIE, "")
                .maxAge(0)
                .domain(HostUtils.getPureHost(request))
                .path("/")
                .httpOnly(true)
                .build();
        response.addHeader("Set-Cookie", cookie.toString());
    }

}
```

## NotifyController

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.controller.NotifyController`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/controller/NotifyController.java`

```java
package com.liang.bbs.rest.controller;

import com.github.pagehelper.PageInfo;
import com.liang.bbs.rest.config.swagger.ApiVersion;
import com.liang.bbs.rest.config.swagger.ApiVersionConstant;
import com.liang.manage.auth.facade.dto.notify.NotifyOutDTO;
import com.liang.manage.auth.facade.dto.notify.NotifySearchDTO;
import com.liang.manage.auth.facade.server.NotifyService;
import com.liang.nansheng.common.auth.UserContextUtils;
import com.liang.nansheng.common.auth.UserSsoDTO;
import com.liang.nansheng.common.web.basic.ResponseResult;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import lombok.extern.slf4j.Slf4j;
import org.apache.dubbo.config.annotation.DubboReference;
import org.springframework.web.bind.annotation.*;

import java.util.List;

/**
 * @author maliangnansheng
 * @date 2021-06-18 22:53
 */
@Slf4j
@RestController
@RequestMapping("/bbs/notify/")
@Tag(name = "通知消息接口")
public class NotifyController {
    @DubboReference
    private NotifyService notifyService;

    /**
     * 加上@RequestParam，type必须要传值
     *
     * @param type
     * @return
     */
    @PostMapping("haveRead")
    @Operation(summary = "全部已读")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> haveRead(Integer type) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(notifyService.haveRead(currentUser, type));
    }

    @PostMapping("markRead")
    @Operation(summary = "标记已读")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> markRead(@RequestBody List<Integer> notifyIds) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(notifyService.markRead(notifyIds, currentUser));
    }

    @GetMapping("getList")
    @Operation(summary = "分页获取通知信息")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<PageInfo<NotifyOutDTO>> getList(NotifySearchDTO notifySearchDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(notifyService.getList(notifySearchDTO, currentUser));
    }

}
```

## ResourceController

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.controller.ResourceController`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/controller/ResourceController.java`

```java
package com.liang.bbs.rest.controller;

import com.github.pagehelper.PageInfo;
import com.liang.bbs.article.facade.dto.ResourceNavigateDTO;
import com.liang.bbs.article.facade.dto.ResourceNavigateSearchDTO;
import com.liang.bbs.article.facade.server.ResourceNavigateService;
import com.liang.bbs.rest.config.login.NoNeedLogin;
import com.liang.bbs.rest.config.swagger.ApiVersion;
import com.liang.bbs.rest.config.swagger.ApiVersionConstant;
import com.liang.bbs.rest.utils.FileLengthUtils;
import com.liang.nansheng.common.auth.UserContextUtils;
import com.liang.nansheng.common.auth.UserSsoDTO;
import com.liang.nansheng.common.enums.ResponseCode;
import com.liang.nansheng.common.utils.CommonUtils;
import com.liang.nansheng.common.web.basic.ResponseResult;
import com.liang.nansheng.common.web.exception.BusinessException;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import lombok.extern.slf4j.Slf4j;
import org.apache.dubbo.config.annotation.DubboReference;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.multipart.MultipartFile;

import java.io.IOException;
import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:28
 */
@Slf4j
@RestController
@RequestMapping("/bbs/resource/")
@Tag(name = "资源导航接口")
public class ResourceController {
    @DubboReference
    private ResourceNavigateService resourceNavigateService;

    @Autowired
    private FileLengthUtils fileLengthUtils;

    @PostMapping("create")
    @Operation(summary = "新增资源导航")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> create(@RequestBody ResourceNavigateDTO resourceNavigateDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(resourceNavigateService.create(resourceNavigateDTO, currentUser));
    }

    @PostMapping("/uploadResourceLogo")
    @Operation(summary = "上传资源导航logo")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<String> uploadResourceLogo(@RequestParam(value = "logo", required = false) MultipartFile logo) throws IOException {
        if (fileLengthUtils.isFileNotTooBig(logo.getBytes())) {
            return ResponseResult.success(resourceNavigateService.uploadResourceNavigateLogo(logo.getBytes(), logo.getOriginalFilename()));
        } else {
            throw BusinessException.build(ResponseCode.EXCEED_THE_MAX, "请上传不超过 " +
                    CommonUtils.byteConversion(fileLengthUtils.getFileMaxLength()) + " 的图片!");
        }
    }

    @PostMapping("update")
    @Operation(summary = "更新资源导航")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> update(@RequestBody ResourceNavigateDTO resourceNavigateDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(resourceNavigateService.update(resourceNavigateDTO, currentUser));
    }

    @NoNeedLogin
    @GetMapping("getList")
    @Operation(summary = "获取资源导航")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<PageInfo<ResourceNavigateDTO>> getList(ResourceNavigateSearchDTO resourceNavigateSearchDTO) {
        return ResponseResult.success(resourceNavigateService.getList(resourceNavigateSearchDTO));
    }

    @NoNeedLogin
    @GetMapping("getCategorys")
    @Operation(summary = "获取资源导航所有类别")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<List<String>> getCategorys() {
        return ResponseResult.success(resourceNavigateService.getCategorys());
    }

    @PostMapping("delete/{id}")
    @Operation(summary = "删除资源导航")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> delete(@PathVariable Integer id) {
        return ResponseResult.success(resourceNavigateService.delete(id));
    }

}
```

## SlideshowController

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.controller.SlideshowController`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/controller/SlideshowController.java`

```java
package com.liang.bbs.rest.controller;

import com.liang.bbs.article.facade.dto.SlideshowDTO;
import com.liang.bbs.article.facade.server.SlideshowService;
import com.liang.bbs.rest.config.login.NoNeedLogin;
import com.liang.bbs.rest.config.swagger.ApiVersion;
import com.liang.bbs.rest.config.swagger.ApiVersionConstant;
import com.liang.nansheng.common.web.basic.ResponseResult;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import lombok.extern.slf4j.Slf4j;
import org.apache.dubbo.config.annotation.DubboReference;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:28
 */
@Slf4j
@RestController
@RequestMapping("/bbs/carousel/")
@Tag(name = "轮播图接口")
public class SlideshowController {
    @DubboReference
    private SlideshowService slideshowService;

    @NoNeedLogin
    @GetMapping("getList")
    @Operation(summary = "获取轮播图")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<List<SlideshowDTO>> getList() {
        return ResponseResult.success(slideshowService.getList());
    }

}
```

## UserController

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.controller.UserController`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/controller/UserController.java`

```java
package com.liang.bbs.rest.controller;

import com.github.pagehelper.PageInfo;
import com.liang.bbs.article.facade.server.ArticleService;
import com.liang.bbs.common.enums.ArticleStateEnum;
import com.liang.bbs.rest.config.login.NoNeedLogin;
import com.liang.bbs.rest.config.swagger.ApiVersion;
import com.liang.bbs.rest.config.swagger.ApiVersionConstant;
import com.liang.bbs.rest.utils.FileLengthUtils;
import com.liang.bbs.user.facade.dto.*;
import com.liang.bbs.user.facade.server.FollowService;
import com.liang.bbs.user.facade.server.LikeCommentService;
import com.liang.bbs.user.facade.server.LikeService;
import com.liang.bbs.user.facade.server.UserLevelService;
import com.liang.manage.auth.facade.dto.user.UserDTO;
import com.liang.manage.auth.facade.dto.user.UserEmailDTO;
import com.liang.manage.auth.facade.dto.user.UserPasswordDTO;
import com.liang.manage.auth.facade.server.UserService;
import com.liang.nansheng.common.auth.UserContextUtils;
import com.liang.nansheng.common.auth.UserRightsDTO;
import com.liang.nansheng.common.auth.UserSsoDTO;
import com.liang.nansheng.common.enums.ResponseCode;
import com.liang.nansheng.common.utils.CommonUtils;
import com.liang.nansheng.common.web.basic.ResponseResult;
import com.liang.nansheng.common.web.exception.BusinessException;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import lombok.extern.slf4j.Slf4j;
import org.apache.dubbo.config.annotation.DubboReference;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.multipart.MultipartFile;

import java.io.IOException;

/**
 * @author maliangnansheng
 * @date 2022/4/6 14:28
 */
@Slf4j
@RestController
@RequestMapping("/bbs/user/")
@Tag(name = "用户接口")
public class UserController {
    @DubboReference
    private UserLevelService userLevelService;

    @DubboReference
    private FollowService followService;

    @DubboReference
    private LikeService likeService;

    @DubboReference
    private LikeCommentService likeCommentService;

    @DubboReference
    private UserService userService;

    @DubboReference
    private ArticleService articleService;

    @Autowired
    private FileLengthUtils fileLengthUtils;

    @GetMapping("getCurrentUserRights")
    @Operation(summary = "获取当前用户权限")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<UserRightsDTO> getCurrentUserRights() {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(userSsoDTOtoUserRightsDTO(currentUser));
    }

    @NoNeedLogin
    @GetMapping("getFollowUsers")
    @Operation(summary = "获取关注的用户信息")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<PageInfo<FollowDTO>> getFollowUsers(FollowSearchDTO followSearchDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(followService.getFollowUsers(followSearchDTO, currentUser));
    }

    @GetMapping("updateFollowState")
    @Operation(summary = "更新关注状态")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> updateFollowState(@RequestParam Long toUser) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(followService.updateFollowState(currentUser.getUserId(), toUser));
    }

    @GetMapping("updateLikeState")
    @Operation(summary = "更新点赞状态")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> updateLikeState(@RequestParam Integer articleId) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(likeService.updateLikeState(articleId, currentUser));
    }

    @GetMapping("updateLikeCommentState")
    @Operation(summary = "更新评论点赞状态")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> updateLikeCommentState(@RequestParam Integer commentId) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(likeCommentService.updateLikeCommentState(commentId, currentUser));
    }

    @NoNeedLogin
    @GetMapping("getHotAuthorsList")
    @Operation(summary = "获取热门作者列表")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<PageInfo<UserForumDTO>> getHotAuthorsList(UserSearchDTO userSearchDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(userLevelService.getHotAuthorsList(userSearchDTO, currentUser));
    }

    @NoNeedLogin
    @GetMapping("getUserInfo")
    @Operation(summary = "获取用户信息")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<UserForumDTO> getUserInfo(@RequestParam Long userId) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(userLevelService.getUserInfo(userId, currentUser));
    }

    @NoNeedLogin
    @GetMapping("getFollowCount")
    @Operation(summary = "获取关注/粉丝数量")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<FollowCountDTO> getFollowCount(@RequestParam Long userId) {
        return ResponseResult.success(followService.getFollowCount(userId));
    }

    @PostMapping("uploadUserPicture")
    @Operation(summary = "上传用户头像（更新）")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> uploadUserPicture(@RequestParam("picture") MultipartFile picture) throws IOException {
        if (fileLengthUtils.isFileNotTooBig(picture.getBytes())) {
            UserSsoDTO currentUser = UserContextUtils.currentUser();
            return ResponseResult.success(userService.uploadUserPicture(picture.getBytes(), picture.getOriginalFilename(), currentUser));
        } else {
            throw BusinessException.build(ResponseCode.EXCEED_THE_MAX, "请上传不超过 " +
                    CommonUtils.byteConversion(fileLengthUtils.getFileMaxLength()) + " 的图片!");
        }
    }

    @PostMapping("updateUserBasicInfo")
    @Operation(summary = "更新用户基本信息")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> updateUserBasicInfo(@RequestBody UserDTO userDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(userService.updateUserBasicInfo(userDTO, currentUser));
    }

    @NoNeedLogin
    @GetMapping("sendEmailVerifyCode")
    @Operation(summary = "发送邮件验证码")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> sendEmailVerifyCode(@RequestParam String email) {
        UserSsoDTO currentUser = new UserSsoDTO();
        if (UserContextUtils.currentUser() == null) {
            // 兼容手机重置密码
            currentUser.setUserId(userService.getByEmail(email).getId());
        } else {
            currentUser = UserContextUtils.currentUser();
        }
        return ResponseResult.success(userService.sendEmailVerifyCode(email, currentUser));
    }

    @NoNeedLogin
    @GetMapping("sendSmsVerifyCode")
    @Operation(summary = "发送短信验证码")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> sendSmsVerifyCode(@RequestParam String phone) {
        UserSsoDTO currentUser = new UserSsoDTO();
        if (UserContextUtils.currentUser() == null) {
            // 兼容邮箱重置密码
            currentUser.setUserId(userService.getByPhone(phone).getId());
        } else {
            currentUser = UserContextUtils.currentUser();
        }
        return ResponseResult.success(userService.sendSmsVerifyCode(phone, currentUser));
    }

    @PostMapping("bindEmail")
    @Operation(summary = "绑定邮箱")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> bindEmail(@RequestBody UserEmailDTO userEmailDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(userService.bindEmail(userEmailDTO, currentUser));
    }

    @PostMapping("bindPhone")
    @Operation(summary = "绑定手机")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> bindPhone(@RequestBody UserEmailDTO userEmailDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(userService.bindPhone(userEmailDTO, currentUser));
    }

    @PostMapping("untieEmail")
    @Operation(summary = "解绑邮箱")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> untieEmail() {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(userService.untieEmail(currentUser));
    }

    @PostMapping("untiePhone")
    @Operation(summary = "解绑手机")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> untiePhone() {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(userService.untiePhone(currentUser));
    }

    @PostMapping("updatePassword")
    @Operation(summary = "更新密码")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> updatePassword(@RequestBody UserPasswordDTO passwordDTO) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(userService.updatePassword(passwordDTO, currentUser));
    }

    @GetMapping("isValidEmail")
    @Operation(summary = "邮箱判重")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> isValidEmail(@RequestParam String email) {
        return ResponseResult.success(userService.isValidEmail(email));
    }

    @GetMapping("isValidPhone")
    @Operation(summary = "手机判重")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> isValidPhone(@RequestParam String phone) {
        return ResponseResult.success(userService.isValidPhone(phone));
    }

    @NoNeedLogin
    @GetMapping("isValidUser")
    @Operation(summary = "用户判重")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> isValidUser(@RequestParam String username) {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        return ResponseResult.success(userService.isValidUser(username, currentUser));
    }

    @NoNeedLogin
    @PostMapping("isPhoneExist/{phone}")
    @Operation(summary = "判断手机是否已经绑定")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> isPhoneExist(@PathVariable String phone) {
        return ResponseResult.success(userService.isPhoneExist(phone));
    }

    @NoNeedLogin
    @PostMapping("isEmailExist/{email}")
    @Operation(summary = "判断email是否已经绑定")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> isEmailExist(@PathVariable String email) {
        return ResponseResult.success(userService.isEmailExist(email));
    }

    @NoNeedLogin
    @PostMapping("phoneResetPassword")
    @Operation(summary = "手机重置密码")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> phoneResetPassword(@RequestBody UserEmailDTO userEmailDTO) {
        return ResponseResult.success(userService.phoneResetPassword(userEmailDTO));
    }

    @NoNeedLogin
    @PostMapping("emailResetPassword")
    @Operation(summary = "邮箱重置密码")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<Boolean> emailResetPassword(@RequestBody UserEmailDTO userEmailDTO) {
        return ResponseResult.success(userService.emailResetPassword(userEmailDTO));
    }

    @NoNeedLogin
    @GetMapping("getUserOperateCount")
    @Operation(summary = "获取用户操作数量（文章、关注、点赞等）")
    @ApiVersion(group = ApiVersionConstant.V_300)
    public ResponseResult<UserOperateCountDTO> getUserOperateCount(@RequestParam Long userId,
                                                                   @RequestParam(required = false) ArticleStateEnum articleStateEnum) {
        UserOperateCountDTO userOperateCountDTO = new UserOperateCountDTO();

        // 获取用户文章数量
        userOperateCountDTO.setArticleCount(articleService.getUserArticleCount(userId, articleStateEnum));

        // 获取关注/粉丝数量
        FollowCountDTO followCount = followService.getFollowCount(userId);
        userOperateCountDTO.setFanCount(followCount.getFanCount());
        userOperateCountDTO.setFollowCount(followCount.getFollowCount());

        // 通过用户id获取点赞的文章数量
        userOperateCountDTO.setLikeCount(likeService.getUserTheLikeCount(userId));

        return ResponseResult.success(userOperateCountDTO);
    }

    /**
     * userSsoDTO转UserRightsDTO
     *
     * @param currentUser
     * @return
     */
    private UserRightsDTO userSsoDTOtoUserRightsDTO(UserSsoDTO currentUser) {
        UserRightsDTO userRightsDTO = new UserRightsDTO();
        userRightsDTO.setUserId(currentUser.getUserId());
        userRightsDTO.setUserName(currentUser.getUserName());
        userRightsDTO.setRoles(currentUser.getRoles());

        return userRightsDTO;
    }

}
```

