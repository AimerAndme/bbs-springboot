# bbs-rest 模块：拦截器、异常处理、启动初始化与配置

## RestApplication

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.RestApplication`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/RestApplication.java`

```java
package com.liang.bbs.rest;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class RestApplication {

    public static void main(String[] args) {
        SpringApplication.run(RestApplication.class, args);
    }

}
```

## ApiDataInit

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.init.ApiDataInit`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/init/ApiDataInit.java`

```java
package com.liang.bbs.rest.init;

import com.liang.bbs.common.constant.RedisConstants;
import com.liang.nansheng.common.constant.PathConstants;
import com.liang.nansheng.common.enums.ProjectEnum;
import io.swagger.v3.oas.annotations.Operation;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.BeansException;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.ApplicationContext;
import org.springframework.context.ApplicationContextAware;
import org.springframework.core.annotation.AnnotationUtils;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Controller;
import org.springframework.util.StringUtils;
import org.springframework.web.bind.annotation.*;

import java.lang.reflect.Method;
import java.util.Arrays;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

/**
 * 路径级别权限信息数据初始化
 *
 * @author maliangnansheng
 * @date 2021/3/8 15:13
 */
@Slf4j
@Component
public class ApiDataInit implements ApplicationContextAware {
    @Autowired
    private RedisTemplate redisTemplate;

    @Value("${server.servlet.context-path}")
    public String contextPath;
    /**
     * k:权限代码，v:权限说明
     */
    public static Map<String, String> apiDescMap = new HashMap<>();

    private final List<String> removeMethods = Arrays.asList("openapiJson", "openapiYaml", "redirectToUi");

    @Override
    public void setApplicationContext(ApplicationContext ctx) throws BeansException {
        Map<String, Object> beanMap = ctx.getBeansWithAnnotation(Controller.class);
        initData(beanMap);
    }

    /**
     * 初始化所有的接口和请求参数
     *
     * @param beanMap
     */
    private void initData(Map<String, Object> beanMap) {
        if (beanMap != null) {
            for (Object bean : beanMap.values()) {
                Class<?> clz = bean.getClass();
                Method[] methods = clz.getMethods();
                for (Method method : methods) {
                    // 初始化
                    Operation apiOperation = AnnotationUtils.findAnnotation(method, Operation.class);
                    if (apiOperation != null && !removeMethods.contains(method.getName())) {
                        // 权限说明
                        String desc = apiOperation.summary();
                        // 权限代码
                        String uri = getApiUri(clz, method);
                        apiDescMap.put(uri, desc);
                    }
                }
            }
        }
        String key = RedisConstants.API_KEY + ProjectEnum.NS_BBS.getCode();
        redisTemplate.opsForValue().set(key, apiDescMap);
        log.info("【apiDescMap】 {}", apiDescMap);
    }

    /**
     * 构造请求类型和请求地址并返回
     *
     * @param clz
     * @param method
     * @return
     */
    private String getApiUri(Class<?> clz, Method method) {
        String methodType = "";
        StringBuilder uri = new StringBuilder();

        // Controller类有@RequestMapping的情况
        RequestMapping reqMapping = AnnotationUtils.findAnnotation(clz, RequestMapping.class);
        if (reqMapping != null) {
            uri.append(formatUri(reqMapping.value()[0]));
        }

        // 方法上有@RequestMapping的情况
        GetMapping getMapping = AnnotationUtils.findAnnotation(method, GetMapping.class);
        if (getMapping != null) {
            methodType = RequestMethod.GET.name();
            if (uri.toString().endsWith(PathConstants.PATH_SEPARATOR)) {
                uri.delete(uri.length() - 1, uri.length());
            }
            uri.append(formatUri(getMapping.value()[0]));
        }
        PostMapping postMapping = AnnotationUtils.findAnnotation(method, PostMapping.class);
        if (postMapping != null) {
            methodType = RequestMethod.POST.name();
            if (uri.toString().endsWith(PathConstants.PATH_SEPARATOR)) {
                uri.delete(uri.length() - 1, uri.length());
            }
            uri.append(formatUri(postMapping.value()[0]));
        }
        PutMapping putMapping = AnnotationUtils.findAnnotation(method, PutMapping.class);
        if (putMapping != null) {
            methodType = RequestMethod.PUT.name();
            if (uri.toString().endsWith(PathConstants.PATH_SEPARATOR)) {
                uri.delete(uri.length() - 1, uri.length());
            }
            uri.append(formatUri(putMapping.value()[0]));
        }
        DeleteMapping deleteMapping = AnnotationUtils.findAnnotation(method, DeleteMapping.class);
        if (deleteMapping != null) {
            methodType = RequestMethod.DELETE.name();
            if (uri.toString().endsWith(PathConstants.PATH_SEPARATOR)) {
                uri.delete(uri.length() - 1, uri.length());
            }
            uri.append(formatUri(deleteMapping.value()[0]));
        }
        RequestMapping requestMapping = AnnotationUtils.findAnnotation(method, RequestMapping.class);
        if (requestMapping != null && !StringUtils.hasText(methodType)) {
            if (uri.toString().endsWith(PathConstants.PATH_SEPARATOR)) {
                uri.delete(uri.length() - 1, uri.length());
            }
            uri.append(formatUri(requestMapping.value()[0]));
        }

        return contextPath + uri;
    }

    /**
     * 构造uri
     *
     * @param uri
     * @return
     */
    private String formatUri(String uri) {
        if (uri.startsWith(PathConstants.PATH_SEPARATOR)) {
            return uri;
        }
        return PathConstants.PATH_SEPARATOR + uri;
    }

}
```

## GlobalExceptionHandler

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.interceptor.GlobalExceptionHandler`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/interceptor/GlobalExceptionHandler.java`

```java
package com.liang.bbs.rest.interceptor;


import com.liang.nansheng.common.enums.ResponseCode;
import com.liang.nansheng.common.web.basic.ResponseResult;
import com.liang.nansheng.common.web.exception.BusinessException;
import jakarta.servlet.http.HttpServletRequest;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.lang3.StringUtils;
import org.apache.dubbo.rpc.RpcException;
import org.springframework.validation.BindException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.MissingServletRequestParameterException;
import org.springframework.web.bind.annotation.ControllerAdvice;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.ResponseBody;

import java.util.concurrent.ExecutionException;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

/**
 * 全局异常处理程序
 *
 * @author maliangnansheng
 * @date 2021-04-20 22:25
 */
@Slf4j
@ControllerAdvice
public class GlobalExceptionHandler {
    private static final String BUSINESS_CODE_REG = "\\(code=(.*), desc=";
    private static final Pattern BUSINESS_CODE_PATTERN = Pattern.compile(BUSINESS_CODE_REG);

    /**
     * 业务异常
     *
     * @param req
     * @param e
     * @return
     */
    @ExceptionHandler(value = BusinessException.class)
    @ResponseBody
    public ResponseResult<String> businessExceptionHandler(HttpServletRequest req, BusinessException e) {
        log.error("业务异常:", e);
        return ResponseResult.<String>builder().code(e.getResponseCode().getCode()).desc(e.getMessage()).build();
    }

    /**
     * dubbo将所有执行异常包装到ExecutionException中
     *
     * @param req
     * @param e
     * @return
     */
    @ExceptionHandler(value = ExecutionException.class)
    @ResponseBody
    public ResponseResult<String> businessExceptionHandler(HttpServletRequest req, ExecutionException e) {
        String message = e.getMessage();
        log.error("远程调用出现异常:", e);
        if (StringUtils.isNotEmpty(message) && message.contains("BusinessException")) {
            Matcher mat = BUSINESS_CODE_PATTERN.matcher(message);
            if (mat.find()) {
                ResponseCode responseCode = ResponseCode.getByCode(Integer.valueOf(mat.group(1)));
                assert responseCode != null;
                return ResponseResult.build(responseCode, "");
            }
        }
        return ResponseResult.<String>builder().code(ResponseCode.RPC_EXCEPTION.getCode()).desc(ResponseCode.RPC_EXCEPTION.getDesc()).build();
    }

    /**
     * 参数校验异常
     *
     * @param req
     * @param e
     * @return
     */
    @ExceptionHandler(value = BindException.class)
    @ResponseBody
    public ResponseResult<String> defaultHandler(HttpServletRequest req, BindException e) {
        log.error("参数校验异常:", e);
        return ResponseResult.<String>builder().code(ResponseCode.BIND_EXCEPTION.getCode()).desc(ResponseCode.BIND_EXCEPTION.getDesc()).build();
    }

    /**
     * 方法参数无效异常
     *
     * @param req
     * @param e
     * @return
     */
    @ExceptionHandler(value = MethodArgumentNotValidException.class)
    @ResponseBody
    public ResponseResult<String> defaultHandler(HttpServletRequest req, MethodArgumentNotValidException e) {
        log.error("方法参数无效异常:", e);
        return ResponseResult.<String>builder().code(ResponseCode.RPC_EXCEPTION.getCode()).desc(ResponseCode.RPC_EXCEPTION.getDesc()).build();
    }

    /**
     * 缺少请求参数异常
     *
     * @param req
     * @param e
     * @return
     */
    @ExceptionHandler(value = MissingServletRequestParameterException.class)
    @ResponseBody
    public ResponseResult<String> defaultHandler(HttpServletRequest req, MissingServletRequestParameterException e) {
        log.error("缺少请求参数异常", e);
        return ResponseResult.<String>builder().code(ResponseCode.MISSING_PARAMETER_EXCEPTION.getCode()).desc(ResponseCode.MISSING_PARAMETER_EXCEPTION.getDesc()).build();
    }

    /**
     * RPC异常
     *
     * @param req
     * @param e
     * @return
     */
    @ExceptionHandler(value = RpcException.class)
    @ResponseBody
    public ResponseResult<String> defaultHandler(HttpServletRequest req, RpcException e) {
        log.error("RPC异常:", e);
        return ResponseResult.<String>builder().code(ResponseCode.RPC_EXCEPTION.getCode()).desc(ResponseCode.RPC_EXCEPTION.getDesc()).build();
    }

    /**
     * 其它异常
     *
     * @param req
     * @param e
     * @return
     */
    @ExceptionHandler(value = Exception.class)
    @ResponseBody
    public ResponseResult<String> defaultHandler(HttpServletRequest req, Exception e) {
        if (e instanceof ExecutionException || e instanceof InterruptedException) {
            return businessExceptionHandler(req, new ExecutionException(e));
        } else {
            log.error("其它异常:", e);
            return ResponseResult.<String>builder().code(ResponseCode.SYSTEM_EXCEPTION.getCode()).desc(ResponseCode.SYSTEM_EXCEPTION.getDesc()).build();

        }

    }

}
```

## LoginInterceptor

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.interceptor.LoginInterceptor`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/interceptor/LoginInterceptor.java`

```java
package com.liang.bbs.rest.interceptor;

import com.liang.bbs.rest.config.login.NoNeedLogin;
import com.liang.bbs.rest.utils.HttpRequestUtils;
import com.liang.manage.auth.facade.server.UserService;
import com.liang.nansheng.common.auth.UserContextUtils;
import com.liang.nansheng.common.auth.UserSsoDTO;
import com.liang.nansheng.common.constant.AuthSystemConstants;
import jakarta.servlet.http.Cookie;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.lang3.StringUtils;
import org.apache.dubbo.config.annotation.DubboReference;
import org.springframework.core.annotation.AnnotationUtils;
import org.springframework.stereotype.Component;
import org.springframework.web.method.HandlerMethod;
import org.springframework.web.servlet.HandlerInterceptor;

import java.io.IOException;
import java.util.Objects;


/**
 * 验证用户的有效性，无效则重定向到登录页面进行登录
 *
 * @author maliangnansheng
 * @date 2021-04-25 22:10
 */
@Slf4j
@Component
public class LoginInterceptor implements HandlerInterceptor {
    @DubboReference
    private UserService userService;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        UserSsoDTO currentUser = null;
        // 获取cookie中的信息
        Cookie ssoAccount = HttpRequestUtils.findCookie(request, AuthSystemConstants.NS_ACCOUNT_SSO_COOKIE);

        // 使用用户名密码从sso登录
        if (ssoAccount != null) {
            currentUser = sso(request, ssoAccount);
        }
        // 用户上下文设置添加用户信息（线程变量）
        UserContextUtils.setCurrentUser(currentUser);

        // 无需登录
        if (handler instanceof HandlerMethod) {
            // 方法上的注解
            HandlerMethod handlerMethod = (HandlerMethod) handler;
            NoNeedLogin methodAnnotation = handlerMethod.getMethodAnnotation(NoNeedLogin.class);
            if (Objects.nonNull(methodAnnotation)) {
                return true;
            }
            // 类上的注解
            Class<?> clazz = handlerMethod.getBeanType();
            if (Objects.nonNull(AnnotationUtils.findAnnotation(clazz, NoNeedLogin.class))) {
                return true;
            }
        }

        // 获取用户信息失败，跳转登录页面
        if (currentUser == null) {
            HttpRequestUtils.redirect(request, response, "登录跳转地址");
            log.info("还未登陆，请先登录!");
            return false;
        }
        return true;
    }

    /**
     * sso鉴权处理，获取登录用户信息
     *
     * @param request
     * @return
     * @throws IOException
     */
    private UserSsoDTO sso(HttpServletRequest request, Cookie cookie) throws Exception {
        String token = cookie.getValue();
        if (StringUtils.isEmpty(token)) {
            return null;
        }
        // 校验Token是否正确
        if (!userService.verifyToken(token)) {
            return null;
        }
        // token已过期
        if (userService.isExpired(token)) {
            return null;
        }

        // 通过token获取用户信息
        return userService.getUserSsoDTOByToken(token);
    }

}
```

## NotifyInterceptor

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.interceptor.NotifyInterceptor`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/interceptor/NotifyInterceptor.java`

```java
package com.liang.bbs.rest.interceptor;

import com.liang.manage.auth.facade.server.NotifyService;
import com.liang.nansheng.common.auth.UserContextUtils;
import com.liang.nansheng.common.auth.UserSsoDTO;
import com.liang.nansheng.common.constant.HeaderConstants;
import com.liang.nansheng.common.enums.NotifyTypeEnum;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.apache.dubbo.config.annotation.DubboReference;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;

/**
 * 用户头像拦截器
 *
 * @author maliangnansheng
 * @date 2021-04-20 22:04
 */
@Slf4j
@Component
public class NotifyInterceptor implements HandlerInterceptor {
    @DubboReference
    NotifyService notifyService;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        if (currentUser != null) {
            response.addHeader(HeaderConstants.SYSTEM_NOTIFY_HEADER,
                    String.valueOf(notifyService.getNotReadNotifyCount(currentUser.getUserId(), NotifyTypeEnum.NS_SYSTEM_NOTIFY.getCode())));
            response.addHeader(HeaderConstants.TASK_NOTIFY_HEADER,
                    String.valueOf(notifyService.getNotReadNotifyCount(currentUser.getUserId(), NotifyTypeEnum.NS_TASK_REMINDER.getCode())));
        }

        return true;
    }

}
```

## RequestMonitor

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.interceptor.RequestMonitor`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/interceptor/RequestMonitor.java`

```java
package com.liang.bbs.rest.interceptor;

import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;
import org.springframework.web.method.HandlerMethod;
import org.springframework.web.servlet.HandlerInterceptor;
import org.springframework.web.servlet.ModelAndView;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

/**
 * 请求拦截器
 *
 * @author maliangnansheng
 * @date 2021-04-20 22:04
 */
@Slf4j
@Component
public class RequestMonitor implements HandlerInterceptor {
    @Value("${interceptor.monitor.status}")
    private boolean monitorStatus;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        if (!monitorStatus) {
            return true;
        }
        try {
            log.info("class:" + ((HandlerMethod) handler).getBean().getClass().getName());
            log.info("method:" + ((HandlerMethod) handler).getMethod().getName());
        } catch (Exception e) {
            log.warn("耗时监控定位失败:{}", e.getMessage());
        }
        request.setAttribute("startTime", System.currentTimeMillis());
        return true;
    }

    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, ModelAndView modelAndView) {
        if (monitorStatus) {
            Long start = (Long) request.getAttribute("startTime");
            log.info("耗时:" + (System.currentTimeMillis() - start));
        }
    }
}
```

## UrlAccessCheckInterceptor

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.interceptor.UrlAccessCheckInterceptor`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/interceptor/UrlAccessCheckInterceptor.java`

```java
package com.liang.bbs.rest.interceptor;

import com.alibaba.fastjson.JSON;
import com.liang.manage.auth.facade.server.UrlAccessRightService;
import com.liang.nansheng.common.auth.UserContextUtils;
import com.liang.nansheng.common.auth.UserSsoDTO;
import com.liang.nansheng.common.enums.ResponseCode;
import com.liang.nansheng.common.web.exception.BusinessException;
import lombok.extern.slf4j.Slf4j;
import org.apache.dubbo.config.annotation.DubboReference;
import org.apache.dubbo.config.annotation.Reference;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;
import org.springframework.web.servlet.HandlerMapping;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

/**
 * 后端路径级别的权限控制
 *
 * @author maliangnansheng
 * @date 2021-04-20 22:04
 */
@Slf4j
@Component
public class UrlAccessCheckInterceptor implements HandlerInterceptor {
    @DubboReference
    UrlAccessRightService urlAccessRightService;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        if (currentUser != null) {
            String uri = request.getRequestURI();
            // 得到 @PathVariable 的参数和值
            Object attribute = request.getAttribute(HandlerMapping.URI_TEMPLATE_VARIABLES_ATTRIBUTE);
            Boolean b = urlAccessRightService.checkUrlAccess(currentUser, uri, JSON.toJSONString(attribute));
            if (!b) {
                log.info("访问无权限的接口，uri={}, user={}", uri, currentUser);
                throw BusinessException.build(ResponseCode.URL_ACCESS_REFUSED);
            }
        }
        return true;
    }

}
```

## UserPictureInterceptor

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.interceptor.UserPictureInterceptor`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/interceptor/UserPictureInterceptor.java`

```java
package com.liang.bbs.rest.interceptor;

import com.liang.manage.auth.facade.dto.user.UserDTO;
import com.liang.manage.auth.facade.server.UserService;
import com.liang.nansheng.common.auth.UserContextUtils;
import com.liang.nansheng.common.auth.UserSsoDTO;
import com.liang.nansheng.common.constant.HeaderConstants;
import lombok.extern.slf4j.Slf4j;
import org.apache.dubbo.config.annotation.DubboReference;
import org.apache.dubbo.config.annotation.Reference;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

/**
 * 用户头像拦截器
 *
 * @author maliangnansheng
 * @date 2021-04-20 22:04
 */
@Slf4j
@Component
public class UserPictureInterceptor implements HandlerInterceptor {
    @DubboReference
    UserService userService;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        UserSsoDTO currentUser = UserContextUtils.currentUser();
        if (currentUser != null) {
            UserDTO userDTO = userService.getById(currentUser.getUserId());
            response.addHeader(HeaderConstants.USER_PICTURE_HEADER, userDTO.getPicture());
        }
        return true;
    }

}
```

## VisitInterceptor

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.interceptor.VisitInterceptor`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/interceptor/VisitInterceptor.java`

```java
package com.liang.bbs.rest.interceptor;

import com.liang.bbs.rest.utils.IpUtil;
import com.liang.manage.auth.facade.dto.visit.VisitDTO;
import com.liang.manage.auth.facade.server.VisitService;
import com.liang.nansheng.common.enums.ProjectEnum;
import lombok.extern.slf4j.Slf4j;
import org.apache.dubbo.config.annotation.DubboReference;
import org.apache.dubbo.config.annotation.Reference;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

/**
 * 用户头像拦截器
 *
 * @author maliangnansheng
 * @date 2021-04-20 22:04
 */
@Slf4j
@Component
public class VisitInterceptor implements HandlerInterceptor {
    @DubboReference
    VisitService visitService;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        try {
            VisitDTO visitDTO = new VisitDTO();
            // 访问来自哪个系统
            visitDTO.setProjectId(ProjectEnum.NS_BBS.getCode());
            // ip
            visitDTO.setIp(IpUtil.getIP(request));
            // 操作系统
            visitDTO.setOs(IpUtil.getOS(request));
            visitService.create(visitDTO);
        } catch (Exception e) {
            log.error("VisitInterceptor异常：", e);
        }

        return true;
    }

}
```

## ObjectMapperConfig

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.config.ObjectMapperConfig`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/config/ObjectMapperConfig.java`

```java
package com.liang.bbs.rest.config;

import com.fasterxml.jackson.core.JsonGenerator;
import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.SerializationFeature;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;
import com.fasterxml.jackson.datatype.jsr310.deser.LocalDateTimeDeserializer;
import com.fasterxml.jackson.datatype.jsr310.ser.LocalDateTimeSerializer;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.annotation.Order;

import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

/**
 * @author maliangnansheng
 * @date 2021/4/21 14:29
 */
@Configuration
@Order(0)
public class ObjectMapperConfig {
    /**
     * 更改jackson默认配置
     */
    @Bean
    public ObjectMapper objectMapper() {
        ObjectMapper mapper = new ObjectMapper();
        // 对于空的对象转json的时候不抛出错误
        mapper.disable(SerializationFeature.FAIL_ON_EMPTY_BEANS);
        // 禁用遇到未知属性抛出异常
        mapper.disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);
        // 序列化BigDecimal时不使用科学计数法输出
        mapper.configure(JsonGenerator.Feature.WRITE_BIGDECIMAL_AS_PLAIN, true);
        // 日期和时间格式化
        JavaTimeModule javaTimeModule = new JavaTimeModule();
        javaTimeModule.addSerializer(LocalDateTime.class, new LocalDateTimeSerializer(DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss")));
        javaTimeModule.addDeserializer(LocalDateTime.class, new LocalDateTimeDeserializer(DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss")));
        mapper.registerModule(javaTimeModule);
        return mapper;
    }

}
```

## RedisConfig

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.config.RedisConfig`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/config/RedisConfig.java`

```java
package com.liang.bbs.rest.config;

import com.fasterxml.jackson.annotation.JsonAutoDetect;
import com.fasterxml.jackson.annotation.PropertyAccessor;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.Jackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

/**
 * 配置redis序列化 如果不配置，无法获取redis正常编码的值
 *
 * @author maliangnansheng
 * @date 2021-05-10 21:16
 */
@Configuration
public class RedisConfig {
    @Bean
    public RedisTemplate redisTemplate(RedisConnectionFactory redisConnectionFactory) {
        RedisTemplate redisTemplate = new RedisTemplate();
        redisTemplate.setConnectionFactory(redisConnectionFactory);
        Jackson2JsonRedisSerializer jackson2JsonRedisSerializer = new Jackson2JsonRedisSerializer(Object.class);
        ObjectMapper om = new ObjectMapper();
        om.setVisibility(PropertyAccessor.ALL, JsonAutoDetect.Visibility.ANY);
        om.enableDefaultTyping(ObjectMapper.DefaultTyping.NON_FINAL);
        jackson2JsonRedisSerializer.setObjectMapper(om);
        redisTemplate.setValueSerializer(jackson2JsonRedisSerializer);
        redisTemplate.setKeySerializer(new StringRedisSerializer());
        redisTemplate.setHashKeySerializer(new StringRedisSerializer());
        redisTemplate.setHashValueSerializer(jackson2JsonRedisSerializer);
        redisTemplate.afterPropertiesSet();
        return redisTemplate;
    }

}
```

## RedissonConfig

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.config.RedissonConfig`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/config/RedissonConfig.java`

```java
package com.liang.bbs.rest.config;

import org.redisson.Redisson;
import org.redisson.api.RedissonClient;
import org.redisson.config.Config;
import org.redisson.config.SingleServerConfig;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

/**
 * Springboot 整合Redisson 实现分布式锁
 *
 * @author maliangnansheng
 * @date 2022/4/20 10:09
 */
@Configuration
public class RedissonConfig {
    @Value("${spring.data.redis.host}")
    private String redisHost;

    @Value("${spring.data.redis.port}")
    private String redisPort;

    @Value("${spring.data.redis.password}")
    private String redisPassword;

    @Value("${spring.data.redis.timeout}")
    private Integer redisTimeout;

    /**
     * Redisson客户端注册（单机模式）
     *
     * @return RedissonClient
     */
    @Bean(destroyMethod = "shutdown")
    public RedissonClient createRedissonClient() {
        Config config = new Config();
        SingleServerConfig singleServerConfig = config.useSingleServer();
        singleServerConfig.setAddress("redis://" + redisHost + ":" + redisPort);
        singleServerConfig.setPassword(redisPassword);
        singleServerConfig.setTimeout(redisTimeout);

        return Redisson.create(config);
    }

}
```

## WebConfig

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.config.WebConfig`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/config/WebConfig.java`

```java
package com.liang.bbs.rest.config;

import com.liang.bbs.rest.interceptor.*;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.ResourceHandlerRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;


/**
 * 配置类
 *
 * @author maliangnansheng
 * @date 2021-04-20 21:49
 */
@Configuration
public class WebConfig implements WebMvcConfigurer {
    /**
     * 不需要登录的接口
     */
    private static final String[] NOT_LOGIN_URLS = {
            "/swagger-resources/**",
            "/webjars/**",
            "/v2/**",
            "/v3/**",
            "/doc.html/**",
            "/swagger-ui.html/**",
            "/springdoc/**",
            "/favicon.ico/**",
            "/error/**"
    };

    @Autowired
    private RequestMonitor requestMonitor;

    @Autowired
    private LoginInterceptor loginInterceptor;

    @Autowired
    private UrlAccessCheckInterceptor urlAccessCheckInterceptor;

    @Autowired
    private UserPictureInterceptor userPictureInterceptor;

    @Autowired
    private VisitInterceptor visitInterceptor;

    @Autowired
    private NotifyInterceptor notifyInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        // 监控请求耗时等信息拦截器
        registry.addInterceptor(requestMonitor)
                .addPathPatterns("/**")
                .excludePathPatterns(NOT_LOGIN_URLS);

        // 用户有效性验证拦截器
        registry.addInterceptor(loginInterceptor)
                .addPathPatterns("/**")
                .excludePathPatterns(NOT_LOGIN_URLS);

        // 后端路径级别的访问权限控制
        registry.addInterceptor(urlAccessCheckInterceptor)
                .addPathPatterns("/**")
                .excludePathPatterns(NOT_LOGIN_URLS);

        // 用户头像拦截器
        registry.addInterceptor(userPictureInterceptor)
                .addPathPatterns("/**")
                .excludePathPatterns(NOT_LOGIN_URLS);

        // 访问记录拦截器
        registry.addInterceptor(visitInterceptor)
                .addPathPatterns("/**")
                .excludePathPatterns(NOT_LOGIN_URLS);

        // 消息通知拦截器
        registry.addInterceptor(notifyInterceptor)
                .addPathPatterns("/**")
                .excludePathPatterns(NOT_LOGIN_URLS);

    }

    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        // doc.html文件，都会去后面配置的路径下查找资源
        registry.addResourceHandler("doc.html")
                // 要开放的资源
                .addResourceLocations("classpath:/META-INF/resources/");
        registry.addResourceHandler("/webjars/**")
                .addResourceLocations("classpath:/META-INF/resources/webjars/");
    }

}
```

## NoNeedLogin

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.config.login.NoNeedLogin`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/config/login/NoNeedLogin.java`

```java
package com.liang.bbs.rest.config.login;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

/**
 * 无需登录
 *
 * @author maliangnansheng
 * @date 2022/5/11 15:20
 */
@Target(value = {ElementType.TYPE, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
public @interface NoNeedLogin {
}
```

## ApiVersion

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.config.swagger.ApiVersion`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/config/swagger/ApiVersion.java`

```java
package com.liang.bbs.rest.config.swagger;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

/**
 * @author maliangnansheng
 * @date 2021-04-20 22:40
 */
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ApiVersion {
    /**
     * 接口版本号(对应swagger中的group)
     *
     * @return String[]
     */
    String[] group();
}
```

## ApiVersionConstant

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.config.swagger.ApiVersionConstant`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/config/swagger/ApiVersionConstant.java`

```java
package com.liang.bbs.rest.config.swagger;

/**
 * @author maliangnansheng
 * @date 2021-04-20 22:42
 */
public interface ApiVersionConstant {
    /**
     * 历史版本
     */
    String V_300 = "V3.0.0";

    /**
     * 当前版本
     */
    String V_LATEST = V_300;
}
```

## SwaggerConfig

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.config.swagger.SwaggerConfig`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/config/swagger/SwaggerConfig.java`

```java
package com.liang.bbs.rest.config.swagger;

import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Contact;
import io.swagger.v3.oas.models.info.Info;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

/**
 * @author maliangnansheng
 * @date 2021-04-20 22:39
 */
@Configuration
public class SwaggerConfig {

    /**
     * 文档首页概述
     *
     * @return
     */
    @Bean
    public OpenAPI openAPI() {
        return new OpenAPI()
                .info(new Info()
                        .title("南生论坛（开源版/个人版） Restful API 文档")
                        .version(ApiVersionConstant.V_LATEST)
                        .description("南生论坛，是南生系列元老级系统，也是梦开始的地方！")
                        .contact(new Contact().name("马亮南生")
                                .url("https://github.com/maliangnansheng")
                                .email("924818949@qq.com")));
    }

//    @Bean
//    public GroupedOpenApi publicApi() {
//        return GroupedOpenApi.builder()
//                .group("default")
//                .pathsToMatch("/api/**")
//                .build();
//    }


}
```

## FileLengthUtils

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.utils.FileLengthUtils`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/utils/FileLengthUtils.java`

```java
package com.liang.bbs.rest.utils;

import lombok.Data;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

/**
 * @author maliangnansheng
 * @date 2022-09-08 14:34
 */
@Component
@Data
@Slf4j
public class FileLengthUtils {
    /**
     * 上传源文件允许的最大值不得大于fileLength
     */
    @Value("${file.source.length}")
    private long fileMaxLength;

    /**
     * 文件是否过大
     *
     * @param bytes
     * @return
     */
    public Boolean isFileNotTooBig(byte[] bytes) {
        // 当前文件大小
        long currentFileSize = bytes.length;
        if (currentFileSize <= fileMaxLength) {
            return true;
        } else {
            return false;
        }
    }

}
```

## HostUtils

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.utils.HostUtils`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/utils/HostUtils.java`

```java
package com.liang.bbs.rest.utils;

import jakarta.servlet.http.HttpServletRequest;
import lombok.extern.slf4j.Slf4j;

import java.util.Optional;
import java.util.regex.Pattern;

/**
 * Http Host 头解析工具类
 * 用于从请求中提取纯净的根域名或IP地址
 *
 * <p>主要功能：
 * <ul>
 *     <li>去除端口号</li>
 *     <li>识别并保留IP地址（IPv4/IPv6）</li>
 *     <li>提取域名的根域名部分（最后两段）</li>
 * </ul>
 *
 * @author maliangnansheng
 * @date 2026-04-22 16:05
 */
@Slf4j
public class HostUtils {
    /**
     * 私有构造方法，禁止实例化
     */
    private HostUtils() {
        throw new UnsupportedOperationException("This is a utility class and cannot be instantiated");
    }

    // ==================== 常量定义 ====================

    /**
     * IPv4 地址正则表达式
     */
    private static final Pattern IPV4_PATTERN = Pattern.compile(
            "^((25[0-5]|2[0-4]\\d|[01]?\\d\\d?)\\.){3}(25[0-5]|2[0-4]\\d|[01]?\\d\\d?)$"
    );

    /**
     * 左方括号（IPv6 地址起始标记）
     */
    private static final char BRACKET_LEFT = '[';

    /**
     * 右方括号（IPv6 地址结束标记）
     */
    private static final char BRACKET_RIGHT = ']';

    /**
     * 冒号（端口分隔符）
     */
    private static final char COLON = ':';

    /**
     * 点号（域名分隔符）
     */
    private static final String DOT = "\\.";

    /**
     * 空字符串
     */
    private static final String EMPTY_STRING = "";

    /**
     * Host 请求头名称
     */
    private static final String HEADER_HOST = "Host";

    // ==================== 公共方法 ====================

    /**
     * 从 HttpServletRequest 中解析纯净的 Host
     *
     * @param request HttpServletRequest 对象
     * @return 解析后的纯净 Host，若解析失败返回空字符串
     */
    public static String getPureHost(HttpServletRequest request) {
        return Optional.ofNullable(request)
                // 修复：明确传入 Host 头名称
                .map(req -> req.getHeader(HEADER_HOST))
                .map(String::trim)
                .filter(host -> !host.isEmpty())
                .map(HostUtils::removePortSafely)
                .map(HostUtils::processHostByType)
                .orElse(EMPTY_STRING);
    }

    // ==================== 私有方法（按调用顺序排列） ====================

    /**
     * 根据 Host 类型进行处理
     *
     * @param host 已去除端口的 Host
     * @return 处理后的结果
     */
    private static String processHostByType(String host) {
        if (isIpv4Address(host) || host.startsWith(String.valueOf(BRACKET_LEFT))) {
            return host;
        }
        return extractRootDomain(host);
    }

    /**
     * 安全地移除端口号
     *
     * @param host 原始 Host 字符串
     * @return 移除端口后的 Host
     */
    private static String removePortSafely(String host) {
        // 处理 IPv6 带端口的情况，例如：[::1]:8080
        if (host.startsWith(String.valueOf(BRACKET_LEFT))) {
            return removePortFromIpv6(host);
        }

        // 处理 IPv4 或域名带端口的情况
        return removePortFromNormalHost(host);
    }

    /**
     * 从 IPv6 地址中移除端口
     *
     * @param host IPv6 Host 字符串
     * @return 移除端口后的 IPv6 地址
     */
    private static String removePortFromIpv6(String host) {
        int closeBracketIndex = host.indexOf(BRACKET_RIGHT);
        if (closeBracketIndex > 0 && isPortFollowed(host, closeBracketIndex)) {
            return host.substring(0, closeBracketIndex + 1);
        }
        return host;
    }

    /**
     * 从普通 Host（IPv4 或域名）中移除端口
     *
     * @param host 普通 Host 字符串
     * @return 移除端口后的 Host
     */
    private static String removePortFromNormalHost(String host) {
        int lastColonIndex = host.lastIndexOf(COLON);
        if (lastColonIndex > 0) {
            String maybePort = host.substring(lastColonIndex + 1);
            if (isNumeric(maybePort)) {
                return host.substring(0, lastColonIndex);
            }
        }
        return host;
    }

    /**
     * 判断右方括号后是否紧跟端口号
     *
     * @param host              Host 字符串
     * @param closeBracketIndex 右方括号位置
     * @return 是否紧跟端口号
     */
    private static boolean isPortFollowed(String host, int closeBracketIndex) {
        return host.length() > closeBracketIndex + 1
                && host.charAt(closeBracketIndex + 1) == COLON;
    }

    /**
     * 提取根域名（最后两段）
     *
     * @param host 完整域名
     * @return 根域名
     */
    private static String extractRootDomain(String host) {
        String[] parts = host.split(DOT);
        int length = parts.length;

        if (length <= 1) {
            return host;
        }

        // 注意：如需支持 .com.cn/.co.uk 等多级顶级域名，请在此处扩展逻辑
        return parts[length - 2] + "." + parts[length - 1];
    }

    /**
     * 判断字符串是否为合法的 IPv4 地址
     *
     * @param ip 待判断的字符串
     * @return 是否为 IPv4 地址
     */
    private static boolean isIpv4Address(String ip) {
        return Optional.ofNullable(ip)
                .filter(IPV4_PATTERN.asPredicate())
                .isPresent();
    }

    /**
     * 判断字符串是否为纯数字
     *
     * @param str 待判断的字符串
     * @return 是否为纯数字
     */
    private static boolean isNumeric(String str) {
        return Optional.ofNullable(str)
                .filter(s -> !s.isEmpty())
                .map(s -> s.chars().allMatch(Character::isDigit))
                .orElse(false);
    }
}
```

## HttpRequestUtils

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.utils.HttpRequestUtils`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/utils/HttpRequestUtils.java`

```java
package com.liang.bbs.rest.utils;

import com.alibaba.fastjson.JSONObject;
import jakarta.servlet.http.Cookie;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.lang3.StringUtils;
import org.springframework.http.MediaType;

import java.io.IOException;
import java.io.PrintWriter;
import java.nio.charset.StandardCharsets;

/**
 * HttpServletRequest相关的工具类
 *
 * @author 马亮南生
 * @date 2021-04-25 22:10
 */
@Slf4j
public class HttpRequestUtils {
    public static String parseCookie(HttpServletRequest request, String cookieName) {
        Cookie cookie = findCookie(request, cookieName);
        if (cookie != null) {
            return cookie.getValue();
        }
        return "default";
    }

    /**
     * 获取cookie中的信息
     *
     * @param request
     * @param cookieName
     * @return
     */
    public static Cookie findCookie(HttpServletRequest request, String cookieName) {
        // 所有的 cookie
        Cookie[] cookies = request.getCookies();
        // 遍历所有的 Cookie 寻找 用户帐号信息与登录次数信息
        for (int i = 0; cookies != null && i < cookies.length; i++) {
            Cookie cookie = cookies[i];
            if (cookieName.equals(cookie.getName())) {
                return cookie;
            }
        }
        return null;
    }

    /**
     * 重定向
     *
     * @param request
     * @param response
     * @param location
     * @throws IOException
     */
    public static void redirect(HttpServletRequest request, HttpServletResponse response, String location) throws IOException {
        String accept = request.getHeader("accept");
        if (StringUtils.isNotEmpty(accept) && accept.contains(MediaType.APPLICATION_JSON_VALUE)) {
            response.setCharacterEncoding(StandardCharsets.UTF_8.name());
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            PrintWriter writer = response.getWriter();
            JSONObject o = new JSONObject();
            o.put("code", 302);
            JSONObject target = new JSONObject();
            target.put("target", location);
            o.put("data", target);
            o.put("desc", "请先登录!");
            writer.print(o);
            writer.flush();
        } else {
            response.sendRedirect(location);
        }
    }

}
```

## IpUtil

- **所属模块**: `bbs-rest`
- **完整类名**: `com.liang.bbs.rest.utils.IpUtil`
- **文件路径**: `bbs-rest/src/main/java/com/liang/bbs/rest/utils/IpUtil.java`

```java
package com.liang.bbs.rest.utils;

import lombok.extern.slf4j.Slf4j;

import jakarta.servlet.http.HttpServletRequest;
import java.util.StringTokenizer;

/**
 * ip解析
 *
 * @author maliangnansheng
 * @date 2021-04-20 21:49
 */
@Slf4j
public class IpUtil {

    /**
     * 获取访问者ip
     *
     * @param request
     * @return
     */
    public static String getIP(HttpServletRequest request) {
        /**
         * X-Forwarded-For:简称XFF头，它代表客户端，也就是HTTP的请求端真实的IP 只有在通过了HTTP 代理或者负载均衡服务器时才会添加该项
         * 标准格式如下：X-Forwarded-For: client_ip, proxy1_ip, proxy2_ip
         * 此头是可构造的，因此某些应用中应该对获取到的ip进行验证
         */
        String ip = request.getHeader("X-Real-IP");
        if (ip == null || ip.length() == 0 || "unknown".equalsIgnoreCase(ip)) {
            ip = request.getHeader("X-Forwarded-For");
        }
        if (ip == null || ip.length() == 0 || "unknown".equalsIgnoreCase(ip)) {
            ip = request.getHeader("Proxy-Client-IP");
        }
        if (ip == null || ip.length() == 0 || "unknown".equalsIgnoreCase(ip)) {
            ip = request.getHeader("WL-Proxy-Client-IP");
        }
        if (ip == null || ip.length() == 0 || "unknown".equalsIgnoreCase(ip)) {
            ip = request.getRemoteAddr();
        }
        /**
         * 在多级代理网络中，直接用getHeader("x-forwarded-for")可能获取到的是unknown信息
         * 此时需要获取代理代理服务器重新包装的HTTP头信息，
         */
        if (ip == null || ip.length() == 0 || "unknown".equalsIgnoreCase(ip)) {
            ip = request.getRemoteAddr();
        }
        if (ip == null || ip.length() == 0 || "unknown".equalsIgnoreCase(ip)) {
            ip = request.getHeader("Proxy-Client-IP");
        }
        if (ip == null || ip.length() == 0 || "unknow".equalsIgnoreCase(ip)) {
            ip = request.getHeader("WL-Proxy-Client-IP");
        }
        if (ip == null || ip.length() == 0 || "unknown".equalsIgnoreCase(ip)) {
            ip = request.getHeader("HTTP_CLIENT_IP");
        }
        if (ip == null || ip.length() == 0 || "unknown".equalsIgnoreCase(ip)) {
            ip = request.getHeader("HTTP_X_FORWARDED_FOR");
        }

        return ip;
    }

    /**
     * 获取访问者操作系统
     *
     * @param request
     * @return
     */
    public static String getOS(HttpServletRequest request) {
        String agent = request.getHeader("User-Agent");
        log.info("User-Agent: {}", agent);
        StringTokenizer st = new StringTokenizer(agent, ";");
        st.nextToken();
        // 得到访问者的操作系统名
        String os = st.nextToken();

        // 优化操作系统名 win
        boolean isWin2K = agent.contains("Windows NT 5.0") || agent.contains("Windows 2000");
        if (isWin2K) {
            os = "Windows 2000";
        }
        boolean isWinXP = agent.contains("Windows NT 5.1") || agent.contains("Windows XP");
        if (isWinXP) {
            os = "Windows XP";
        }
        boolean isWin2003 = agent.contains("Windows NT 5.2") || agent.contains("Windows 2003");
        if (isWin2003) {
            os = "Windows 2003";
        }
        boolean isWinVista = agent.contains("Windows NT 6.0") || agent.contains("Windows Vista");
        if (isWinVista) {
            os = "Windows Vista";
        }
        boolean isWin7 = agent.contains("Windows NT 6.1") || agent.contains("Windows 7");
        if (isWin7) {
            os = "Windows 7";
        }
        boolean isWin8 = agent.contains("Windows NT 6.2") || agent.contains("Windows NT 6.3") || agent.contains("Windows 8");
        if (isWin8) {
            os = "Windows 8";
        }
        boolean isWin10 = agent.contains("Windows NT 10") || agent.contains("Windows 10");
        if (isWin10) {
            os = "Windows 10";
        }
        // mac
        boolean mac = agent.contains("Mac OS X");
        if (mac) {
            os = "Mac OS X";
        }
        // linux
        boolean linux = agent.contains("Linux x86_64");
        if (linux) {
            os = "Linux x86_64";
        }
        // Android 5.0) AppleWebKit
        boolean android = agent.contains("Android 5.0) AppleWebKit");
        if (android) {
            os = "Android 5.0";
        }

        // 特殊处理U的情况
        if ("U".equalsIgnoreCase(os.trim())) {
            os = st.nextToken();
        }

        return os;
    }

}
```

