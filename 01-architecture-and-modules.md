# bbs-springboot（南生论坛后端）项目架构与模块总览

> 源仓库：`https://github.com/AimerAndme/bbs-springboot`（分支：`master`）
> 说明：本文档由源码仓库自动整理，保留模块依赖、配置、公共枚举与精确文件路径，供语义图谱构建与 AI Coding 结构定位使用。

## 一、Maven 模块结构与模块间依赖

| 模块 (artifactId) | 路径 | 打包方式 | 子模块 / 内部依赖 | 主要外部依赖 |
|---|---|---|---|---|
| `ns-bbs` | `.` (`pom.xml`) | `pom` | `bbs-rest`, `bbs-common`, `bbs-user`, `bbs-article` | — |
| `bbs-common` | `bbs-common` (`bbs-common/pom.xml`) | `jar` | — | `org.springframework.boot:spring-boot-starter-web`, `org.apache.httpcomponents.client5:httpclient5`, `org.projectlombok:lombok` |
| `bbs-rest` | `bbs-rest` (`bbs-rest/pom.xml`) | `jar` | `com.liang:bbs-article-facade`, `com.liang:bbs-user-facade` | `org.springframework.boot:spring-boot-starter-web`, `org.springframework.boot:spring-boot-starter-test`, `junit:junit`, `com.github.xiaoymin:knife4j-openapi3-jakarta-spring-boot-starter`, `org.springdoc:springdoc-openapi-starter-webmvc-ui`, `org.apache.dubbo:dubbo-spring-boot-starter`, `org.apache.dubbo:dubbo-dependencies-zookeeper-curator5`, `org.projectlombok:lombok` |
| `bbs-article` | `bbs-article` (`bbs-article/pom.xml`) | `pom` | `bbs-article-facade`, `bbs-article-persistence`, `bbs-article-service` | — |
| `bbs-article-facade` | `bbs-article/bbs-article-facade` (`bbs-article/bbs-article-facade/pom.xml`) | `jar` | `com.liang:bbs-common`, `com.liang:bbs-user-facade` | `io.github.maliangnansheng:nansheng-common`, `org.projectlombok:lombok`, `org.springframework.boot:spring-boot-starter-data-mongodb`, `com.github.pagehelper:pagehelper-spring-boot-starter`, `cn.hutool:hutool-all`, `com.aliyun:aliyun-java-sdk-dysmsapi` |
| `bbs-article-persistence` | `bbs-article/bbs-article-persistence` (`bbs-article/bbs-article-persistence/pom.xml`) | `jar` | `com.liang:bbs-article-facade` | `org.mybatis:mybatis`, `org.springframework.boot:spring-boot-starter`, `org.apache.commons:commons-lang3`, `org.projectlombok:lombok`, `cn.hutool:hutool-all` |
| `bbs-article-service` | `bbs-article/bbs-article-service` (`bbs-article/bbs-article-service/pom.xml`) | `jar` | `com.liang:bbs-article-facade`, `com.liang:bbs-article-persistence`, `com.liang:bbs-user-facade` | `org.springframework.boot:spring-boot-starter-web`, `org.springframework.boot:spring-boot-starter-test`, `com.mysql:mysql-connector-j`, `com.alibaba:druid-spring-boot-starter`, `org.mybatis.spring.boot:mybatis-spring-boot-starter`, `org.apache.dubbo:dubbo-spring-boot-starter`, `org.apache.dubbo:dubbo-dependencies-zookeeper-curator5`, `org.mapstruct:mapstruct` |
| `bbs-user` | `bbs-user` (`bbs-user/pom.xml`) | `pom` | `bbs-user-facade`, `bbs-user-persistence`, `bbs-user-service` | — |
| `bbs-user-facade` | `bbs-user/bbs-user-facade` (`bbs-user/bbs-user-facade/pom.xml`) | `jar` | `com.liang:bbs-common` | `io.github.maliangnansheng:nansheng-common`, `org.projectlombok:lombok`, `com.github.pagehelper:pagehelper-spring-boot-starter`, `cn.hutool:hutool-all`, `com.aliyun:aliyun-java-sdk-dysmsapi` |
| `bbs-user-persistence` | `bbs-user/bbs-user-persistence` (`bbs-user/bbs-user-persistence/pom.xml`) | `jar` | — | `org.mybatis:mybatis`, `org.springframework.boot:spring-boot-starter`, `org.apache.commons:commons-lang3`, `org.projectlombok:lombok`, `cn.hutool:hutool-all` |
| `bbs-user-service` | `bbs-user/bbs-user-service` (`bbs-user/bbs-user-service/pom.xml`) | `jar` | `com.liang:bbs-user-facade`, `com.liang:bbs-user-persistence`, `com.liang:bbs-article-facade` | `org.springframework.boot:spring-boot-starter-web`, `org.springframework.boot:spring-boot-starter-test`, `com.mysql:mysql-connector-j`, `com.alibaba:druid-spring-boot-starter`, `org.mybatis.spring.boot:mybatis-spring-boot-starter`, `org.apache.dubbo:dubbo-spring-boot-starter`, `org.apache.dubbo:dubbo-dependencies-zookeeper-curator5`, `org.mapstruct:mapstruct` |

## 二、应用配置（application.yml）

## application.yml

- **所属模块**: `bbs-rest`
- **文件路径**: `bbs-rest/src/main/resources/application.yml`

```yaml
server:
  port: 7010
  servlet:
    context-path: /api

spring:
  application:
    name: ns-bbs-rest
  servlet:
    multipart:
      max-file-size: 100MB
      max-request-size: 1000MB
  mvc:
    pathmatch:
      # 解决Spring Boot 2.6.x高版本 和 Swagger 3.0.0 整合异常的问题
      matching-strategy: ant_path_matcher
  data:
    redis:
      host: 8.137.106.178
      port: 6222
      password: 5LiA5Liq5Y2B5YiG5aSN5p2C55qE5a+G56CB
      # 单位 毫秒
      timeout: 60000
      lettuce:
        pool:
          max-active: 10
          max-idle: 10
          min-idle: 1

dubbo:
  application:
    name: ns-bbs-rest
    # 关闭序列化安全检查（可选值：STRICT / WARN / DISABLE）
    serialize-check-status: DISABLE
    # 强制使用接口级注册，禁用应用级服务发现
    register-mode: interface
    parameters:
      # 强制接口级，跳过服务发现
      migration.step: FORCE_INTERFACE
  registry:
    address: zookeeper://47.109.0.224:2181
    timeout: 60000
  protocol:
    name: dubbo
    port: 22001
  consumer:
    check: false
    timeout: 60000
  config-center:
    timeout: 60000
  provider:
    # 配了这个就可以抛出自定义异常（否则一直是RuntimeException）
    filter: -exception

# 自定义
interceptor:
  monitor:
    #是否启用监控
    status: true

# swagger打开
swagger:
  show: true

file:
  source:
    # 设定上传源文件允许的最大值（1024*1024*5=5M）
    length: 5242880
```

## application.yml

- **所属模块**: `bbs-article-service`
- **文件路径**: `bbs-article/bbs-article-service/src/main/resources/application.yml`

```yaml
server:
  port: 7011

spring:
  application:
    name: ns-bbs-article
  main:
    # 允许类之间的循环引用（springboot2.6版本默认不支持循环依赖了）
    allow-circular-references: true
  datasource:
    # 数据库访问配置
    url: jdbc:mysql://127.0.0.1:3306/open_bbs?characterEncoding=UTF-8&useSSL=false&serverTimezone=Asia/Shanghai
    type: com.alibaba.druid.pool.DruidDataSource
    driver-class-name: com.mysql.cj.jdbc.Driver
    # mysql用户名（需要改成你自己的）
    username: root
    # mysql密码（需要改成你自己的）
    password: 777888
    # 下面为连接池的补充设置，应用到上面所有数据源中
    druid:
      # 初始化大小
      initial-size: 5
      # 最小
      min-idle: 5
      # 最大
      max-active: 20
      # 配置获取连接等待超时的时间，单位是毫秒
      max-wait: 60000
      # 配置间隔多久才进行一次检测，检测需要关闭的空闲连接，单位是毫秒
      time-between-eviction-runs-millis: 60000
      # 配置一个连接在池中最小生存的时间，单位是毫秒
      min-evictable-idle-time-millis: 300000
      validation-query: SELECT 1 FROM DUAL
      test-while-idle: true
      test-on-borrow: false
      test-on-return: false
      # 打开PSCache，并且指定每个连接上PSCache的大小
      pool-prepared-statements: true
      max-pool-prepared-statement-per-connection-size: 20
      # 配置监控统计拦截的filters，去掉后监控界面sql无法统计，wall用于防火墙
      filters: wall,state
      # 通过connectProperties属性来打开mergeSql功能；慢SQL记录
      connection-properties: druid.stat.mergeSql=true;druid.stat.slowSqlMillis=5000
      # 自己配置监控统计拦截的filter
      filter:
        # 开启druiddatasource的状态监控
        stat:
          enabled: true
          db-type: mysql
          # 开启慢sql监控，超过2s 就认为是慢sql，记录到日志中
          log-slow-sql: true
          slow-sql-millis: 2000
  data:
    redis:
      host: 8.137.106.178
      port: 6222
      password: 5LiA5Liq5Y2B5YiG5aSN5p2C55qE5a+G56CB
      # 单位 毫秒
      timeout: 60000
      lettuce:
        pool:
          max-active: 10
          max-idle: 10
          min-idle: 1
    mongodb:
      uri: mongodb://127.0.0.1:27017/open_bbs

dubbo:
  application:
    name: ns-bbs-article
    # 关闭序列化安全检查（可选值：STRICT / WARN / DISABLE）
    serialize-check-status: DISABLE
    # 强制使用接口级注册，禁用应用级服务发现
    register-mode: interface
    parameters:
      # 强制接口级，跳过服务发现
      migration.step: FORCE_INTERFACE
  registry:
    address: zookeeper://47.109.0.224:2181
    timeout: 60000
  protocol:
    name: dubbo
    port: 22002
  consumer:
    check: false
    timeout: 60000
  config-center:
    timeout: 60000
  provider:
    # 配了这个就可以抛出自定义异常（否则一直是RuntimeException）
    filter: -exception

mybatis:
  mapper-locations: classpath*:mybatis/mappers/*.xml
```

## application.yml

- **所属模块**: `bbs-user-service`
- **文件路径**: `bbs-user/bbs-user-service/src/main/resources/application.yml`

```yaml
server:
  port: 7013

spring:
  application:
    name: ns-bbs-user
  main:
    # 允许类之间的循环引用（springboot2.6版本默认不支持循环依赖了）
    allow-circular-references: true
  datasource:
    # 数据库访问配置
    url: jdbc:mysql://127.0.0.1:3306/open_bbs?characterEncoding=UTF-8&useSSL=false&serverTimezone=Asia/Shanghai
    type: com.alibaba.druid.pool.DruidDataSource
    driver-class-name: com.mysql.cj.jdbc.Driver
    # mysql用户名（需要改成你自己的）
    username: root
    # mysql密码（需要改成你自己的）
    password: 777888
    # 下面为连接池的补充设置，应用到上面所有数据源中
    druid:
      # 初始化大小
      initial-size: 5
      # 最小
      min-idle: 5
      # 最大
      max-active: 20
      # 配置获取连接等待超时的时间，单位是毫秒
      max-wait: 60000
      # 配置间隔多久才进行一次检测，检测需要关闭的空闲连接，单位是毫秒
      time-between-eviction-runs-millis: 60000
      # 配置一个连接在池中最小生存的时间，单位是毫秒
      min-evictable-idle-time-millis: 300000
      validation-query: SELECT 1 FROM DUAL
      test-while-idle: true
      test-on-borrow: false
      test-on-return: false
      # 打开PSCache，并且指定每个连接上PSCache的大小
      pool-prepared-statements: true
      max-pool-prepared-statement-per-connection-size: 20
      # 配置监控统计拦截的filters，去掉后监控界面sql无法统计，wall用于防火墙
      filters: wall,state
      # 通过connectProperties属性来打开mergeSql功能；慢SQL记录
      connection-properties: druid.stat.mergeSql=true;druid.stat.slowSqlMillis=5000
      # 自己配置监控统计拦截的filter
      filter:
        # 开启druiddatasource的状态监控
        stat:
          enabled: true
          db-type: mysql
          # 开启慢sql监控，超过2s 就认为是慢sql，记录到日志中
          log-slow-sql: true
          slow-sql-millis: 2000
  data:
    redis:
      host: 8.137.106.178
      port: 6222
      password: 5LiA5Liq5Y2B5YiG5aSN5p2C55qE5a+G56CB
      # 单位 毫秒
      timeout: 60000
      lettuce:
        pool:
          max-active: 10
          max-idle: 10
          min-idle: 1

dubbo:
  application:
    name: ns-bbs-user
    # 关闭序列化安全检查（可选值：STRICT / WARN / DISABLE）
    serialize-check-status: DISABLE
    # 强制使用接口级注册，禁用应用级服务发现
    register-mode: interface
    parameters:
      # 强制接口级，跳过服务发现
      migration.step: FORCE_INTERFACE
  registry:
    address: zookeeper://47.109.0.224:2181
    timeout: 60000
  protocol:
    name: dubbo
    port: 22003
  consumer:
    check: false
    timeout: 60000
  config-center:
    timeout: 60000
  provider:
    # 配了这个就可以抛出自定义异常（否则一直是RuntimeException）
    filter: -exception

mybatis:
  mapper-locations: classpath*:mybatis/mappers/*.xml
```

## 三、公共模块 `bbs-common`（枚举、常量与公共配置）

## RestTemplateConfig

- **所属模块**: `bbs-common`
- **完整类名**: `com.liang.bbs.common.config.RestTemplateConfig`
- **文件路径**: `bbs-common/src/main/java/com/liang/bbs/common/config/RestTemplateConfig.java`

```java
package com.liang.bbs.common.config;


import org.apache.hc.client5.http.classic.HttpClient;
import org.apache.hc.client5.http.config.RequestConfig;
import org.apache.hc.client5.http.impl.classic.HttpClientBuilder;
import org.apache.hc.client5.http.impl.classic.HttpClients;
import org.apache.hc.client5.http.impl.io.PoolingHttpClientConnectionManager;
import org.apache.hc.core5.http.io.SocketConfig;
import org.apache.hc.core5.util.Timeout;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.client.ClientHttpRequestFactory;
import org.springframework.http.client.HttpComponentsClientHttpRequestFactory;
import org.springframework.web.client.RestTemplate;

/**
 * spring用RestTemplate，代替之前的HttpClient
 *
 * @author maliangnansheng
 * @date 2021-04-21 20:32
 */
@Configuration
public class RestTemplateConfig {

    @Bean
    public RestTemplate restTemplate() {
        RestTemplate restTemplate = new RestTemplate();
        restTemplate.setRequestFactory(httpRequestFactory());
        return restTemplate;
    }

    @Bean
    public ClientHttpRequestFactory httpRequestFactory() {
        return new HttpComponentsClientHttpRequestFactory(httpClient());
    }

    @Bean
    public HttpClient httpClient() {
        return httpClientBuilder().build();
    }

    @Bean
    public HttpClientBuilder httpClientBuilder() {
        return HttpClients.custom()
                .setConnectionManager(poolingHttpClientConnectionManager())
                .setDefaultRequestConfig(requestConfig());
    }

    @Bean
    public RequestConfig requestConfig() {
        return RequestConfig.custom()
                .setResponseTimeout(Timeout.ofMilliseconds(10000)) // 设置响应超时时间
                .setConnectionRequestTimeout(Timeout.ofMilliseconds(1000)) // 设置从连接池获取连接的超时时间
                .build();
    }

    @Bean
    public PoolingHttpClientConnectionManager poolingHttpClientConnectionManager() {
        PoolingHttpClientConnectionManager connectionManager = new PoolingHttpClientConnectionManager();
        SocketConfig socketConfig = SocketConfig.custom()
                .setSoTimeout(Timeout.ofMilliseconds(10000)) // 设置读取超时时间
                .build();
        connectionManager.setDefaultSocketConfig(socketConfig);
        connectionManager.setMaxTotal(200); // 设置最大连接数
        connectionManager.setDefaultMaxPerRoute(200); // 设置每个路由的最大连接数
        return connectionManager;
    }

}
```

## RedisConstants

- **所属模块**: `bbs-common`
- **完整类名**: `com.liang.bbs.common.constant.RedisConstants`
- **文件路径**: `bbs-common/src/main/java/com/liang/bbs/common/constant/RedisConstants.java`

```java
package com.liang.bbs.common.constant;

/**
 * @author maliangnansheng
 * @date 2021/4/21 18:55
 */
public interface RedisConstants {
    /**
     * 公共的
     */
    String BASE_KEY = "ns:";

    /**
     * 权限
     */
    String RIGHTS_KEY = "rights:";
    String API_KEY = BASE_KEY + RIGHTS_KEY + "api:";

}
```

## ArticleStateEnum

- **所属模块**: `bbs-common`
- **完整类名**: `com.liang.bbs.common.enums.ArticleStateEnum`
- **文件路径**: `bbs-common/src/main/java/com/liang/bbs/common/enums/ArticleStateEnum.java`

```java
package com.liang.bbs.common.enums;

import lombok.Getter;

/**
 * @author maliangnansheng
 * @date 2022/6/13 18:04
 */
@Getter
public enum ArticleStateEnum {
    /**
     * 待审核
     */
    pendingReview(-1, "待审核"),
    disabled(0, "禁用"),
    enable(1, "启用");

    /**
     * 积分
     */
    private Integer code;

    /**
     * 说明
     */
    private String desc;

    ArticleStateEnum(Integer code, String name) {
        this.code = code;
        this.desc = name;
    }

}
```

## DynamicTypeEnum

- **所属模块**: `bbs-common`
- **完整类名**: `com.liang.bbs.common.enums.DynamicTypeEnum`
- **文件路径**: `bbs-common/src/main/java/com/liang/bbs/common/enums/DynamicTypeEnum.java`

```java
package com.liang.bbs.common.enums;

import lombok.Getter;

/**
 * @author maliangnansheng
 * @date 2022/6/13 18:04
 */
@Getter
public enum DynamicTypeEnum {
    /**
     * 写文章
     */
    writeArticle("写文章"),
    likeArticle("点赞文章"),
    likeComment("点赞评论"),
    commentArticle("评论文章"),
    commentReply("评论回复"),
    followUser("关注用户");

    /**
     * 说明
     */
    private String desc;

    DynamicTypeEnum(String name) {
        this.desc = name;
    }

}
```

## EnumIntegerTransform

- **所属模块**: `bbs-common`
- **完整类名**: `com.liang.bbs.common.enums.EnumIntegerTransform`
- **文件路径**: `bbs-common/src/main/java/com/liang/bbs/common/enums/EnumIntegerTransform.java`

```java
package com.liang.bbs.common.enums;

/**
 * 枚举整数转换
 *
 * @author maliangnansheng
 * @date 2021/4/21 17:40
 */
public class EnumIntegerTransform {
//    public GenderEnum toGenderEnum(Integer type) {
//        return GenderEnum.from(type);
//    }
//    public Integer toInteger(GenderEnum genderEnum) {
//        return GenderEnum.to(genderEnum);
//    }

}
```

## SortRuleEnum

- **所属模块**: `bbs-common`
- **完整类名**: `com.liang.bbs.common.enums.SortRuleEnum`
- **文件路径**: `bbs-common/src/main/java/com/liang/bbs/common/enums/SortRuleEnum.java`

```java
package com.liang.bbs.common.enums;

import lombok.Getter;

/**
 * @author maliangnansheng
 * @date 2022/6/13 18:04
 */
@Getter
public enum SortRuleEnum {
    /**
     * 最热
     */
    hottest("最热"),
    newest("最新");

    /**
     * 说明
     */
    private String desc;

    SortRuleEnum(String name) {
        this.desc = name;
    }

}
```

## UserLevelEnum

- **所属模块**: `bbs-common`
- **完整类名**: `com.liang.bbs.common.enums.UserLevelEnum`
- **文件路径**: `bbs-common/src/main/java/com/liang/bbs/common/enums/UserLevelEnum.java`

```java
package com.liang.bbs.common.enums;

/**
 * @author maliangnansheng
 * @date 2022/6/13 18:04
 */
public enum UserLevelEnum {
    /**
     * 等级
     */
    Lv1(0, "0 <= x < 100"),
    Lv2(100, "100 <= x < 300"),
    Lv3(300, "300 <= x < 600"),
    Lv4(600, "600 <= x < 1000"),
    Lv5(1000, "1000 <= x < 1500"),
    Lv6(1500, "1500 <= x < 2100");

    /**
     * 积分
     */
    private final Integer code;
    /**
     * 说明
     */
    private final String desc;

    public static UserLevelEnum get(Integer code) {
        if (code >= Lv2.getCode() && code < Lv3.getCode()) {
            return Lv2;
        }
        if (code >= Lv3.getCode() && code < Lv4.getCode()) {
            return Lv3;
        }
        if (code >= Lv4.getCode() && code < Lv5.getCode()) {
            return Lv4;
        }
        if (code >= Lv5.getCode() && code < Lv6.getCode()) {
            return Lv5;
        }
        if (code >= Lv6.getCode()) {
            return Lv6;
        }

        return Lv1;
    }

    public Integer getCode() {
        return this.code;
    }

    public String getName() {
        return this.desc;
    }

    UserLevelEnum(final Integer code, final String name) {
        this.code = code;
        this.desc = name;
    }
}
```

## 四、原项目 README 摘要

> 其它技术方案：[有哪些技术方案可供选择？](https://bbs.nansin.top/detail/641)

# Nan's BBS 南生论坛（SpringBoot+Vue）

[![](https://img.shields.io/badge/Author-马亮南生-orange.svg)](https://bbs.nansin.top/user/1640)
[![](https://img.shields.io/badge/version-3.0.0-brightgreen.svg)](https://github.com/maliangnansheng/bbs-springboot)
[![GitHub stars](https://img.shields.io/github/stars/maliangnansheng/bbs-springboot.svg?style=social&label=Stars)](https://github.com/maliangnansheng/bbs-springboot)
[![GitHub forks](https://img.shields.io/github/forks/maliangnansheng/bbs-springboot.svg?style=social&label=Fork)](https://github.com/maliangnansheng/bbs-springboot)

> [!TIP]
> 本项目基于 AGPL 3.0 协议完全开源，使用此项目时请遵守开源协议，如果觉得不错麻烦帮忙点一次`Star⭐️`
>
> 个人学习使用不限制（公司使用或者商用需要 [**获取授权**](https://bbs.nansin.top/detail/600)）
>
> 加载太慢or图片加载不出来 [**点我**](https://bbs.nansin.top/detail/172)

## 仓库说明

> [!NOTE]
> 本仓库`bbs-springboot`是【南生论坛3.0.0】前后端分离项目的**后端项目**
> 1. master 分支：维护基于 Spring Boot 3.x 系列的最新代码（目前和 LTS-SpringBoot3 分支一致）
> 2. LTS-SpringBoot3 分支：维护基于 Spring Boot 3.x 系列（LTS长期支持版）的最新代码
> 3. LTS-SpringBoot2 分支：维护基于 Spring Boot 2.x 系列（LTS长期支持版）的最新代码
>
> 对应的前端项目仓库移步至：[bbs-vue-ui](https://github.com/maliangnansheng/bbs-vue-ui)、[bbs-vue3-ui](https://github.com/maliangnansheng/bbs-vue3-ui)

## 部署效果

开源版演示地址：[https://open.nansin.top](https://open.nansin.top)（普通用户：`自己注册就行`；管理员：`椿/123456`）

商业版演示地址：[https://bbs-corp.nansin.top](https://bbs-corp.nansin.top)（超管：`马亮南生/123456`，体验完整的权限控制）

开源版部署教程：[【后端】安装部署教程](https://bbs.nansin.top/detail/44)、[【前端】安装部署教程](https://bbs.nansin.top/detail/45)

视频教程：[https://www.bilibili.com/video/BV1ThYQzfEvR](https://www.bilibili.com/video/BV1ThYQzfEvR)

文档教程：[01 南生运营（南生系列基础系统）的设计理念](https://bbs.nansin.top/detail/171)、 [02 10分钟搞懂南生论坛](https://bbs.nansin.top/detail/369)、 [03 如何进行南生论坛管理维护？](https://bbs.nansin.top/detail/679)、 [04 南生运营功能介绍](https://bbs.nansin.top/detail/521)、 [05 如何获取南生论坛设计文档？](https://bbs.nansin.top/detail/76)、 [06 南生论坛更新日志（开源计划）](https://bbs.nansin.top/detail/122)

## 项目架构

![](https://76.nansin.top/github/ns-jiagou2.png)

## 关于项目

- 多种技术方案可供选择：[「SpringBoot2 / SpringBoot3 / Spring Cloud Alibaba」与「Vue2 + Antd / Vue3 + Element Plus」](https://bbs.nansin.top/detail/641)
- 分为 [南生论坛](https://bbs.nansin.top) 和 [南生运营（权限管理）](https://manage.nansin.top) 两部分
- 大厂微服务架构，仿掘金风格，前后端分离，多端适配，界面优雅，功能全面，性能高效

## 技术栈

[前后端技术栈选择](https://bbs.nansin.top/detail/641)

## 为什么做这个项目？

- 企业一般都需要一个内部社区供开发者学习、分享、交流（本项目参考了稀土掘金、哔哩哔哩等部分功能）。
- 市面上已有的开源社区大部分都是PHP语言的，Java开源的很少，SpringBoot/SpringCloud框架开发的几乎没有。大多数互联网公司内部开发语言都是Java，很多都是SpringBoot/SpringCloud开发框架，对于PHP开源的社区，无法很好的接入公司内部系统。
- 现有的开源社区功能过于简单，无法满足企业的大部分需求。
- 现有的开源社区界面风格老式，没有跟上时代发展的审美，且定制能力差。
- 现有的开源社区缺乏用户/角色/权限统一管理的功能，用户系统各成一套，二开成本过高。

## 视频教程

[https://www.bilibili.com/video/BV1ThYQzfEvR](https://www.bilibili.com/video/BV1ThYQzfEvR)

![](https://76.nansin.top/github/bilibili002.png)

## 联系作者

> **商用** 需要联系作者[**授权**](https://bbs.nansin.top/detail/600)(学习使用不需要授权)

1. 加作者微信：maliangnansheng（[扫码添加](https://bbs.nansin.top/about)）
2. 加作者QQ：924818949（[扫码添加](https://bbs.nansin.top/about)）

## 功能结构

- 南生论坛-功能结构图

  ![](https://76.nansin.top/github/ns-bbs260203.png)

- 南生运营（权限管理）-功能结构图

  ![](https://76.nansin.top/github/ns-manage260106.png)

## 项目结构

### 后端项目结构（SpringBoot）

![](https://76.nansin.top/github/idea003.png)

### 前端项目结构（Vue）

![](https://76.nansin.top/github/idea013.png)

## 静态展示

> 这里只浅展示部分效果，完整体验去 **商业版演示系统**：[https://bbs-corp.nansin.top/](https://bbs-corp.nansin.top/)

### 微信小程序 | Windows版 | macOS版 | Android版

[去下载Windows版 | macOS版 | Android版](https://www.nansin.top)

![image](https://76.nansin.top/github/apps/nansing-www-wechat.png)

### 用户系统

- **论坛管理**

  ![](https://76.nansin.top/github/bbs/bbs-manage.png)

- **文章**

  ![](https://76.nansin.top/github/bbs/bbs-article.png)

- **问答**

  ![](https://76.nansin.top/github/bbs/bbs-issue.png)

- **话题**

  ![](https://76.nansin.top/github/bbs/bbs-topic.png)

- **积分系统**

  ![](https://76.nansin.top/github/bbs/points_system.png)

- **消息通知**

  ![](https://76.nansin.top/github/bbs/message_notification.png)

- **创作中心**

  ![](https://76.nansin.top/github/bbs/creative_center.png)

- **个人主页**

  ![](https://76.nansin.top/github/bbs/ns-bbs-homepage.png)

- **切换主题**

  ![](https://76.nansin.top/github/bbs/ns-bbs-theme.png)

  完整体验去 **商业版演示系统**：[https://bbs-corp.nansin.top/](https://bbs-corp.nansin.top/)

### 管理系统

- **仪表盘**

  ![](https://76.nansin.top/github/manage/dashboard.png)

- **组织架构**

  ![](https://76.nansin.top/github/manage/organizational_structure.png)

- **系统管理**

  ![](https://76.nansin.top/github/manage/system_management.png)

- **角色管理**

  ![](https://76.nansin.top/github/manage/role_management.png)

- **菜单配置**

  ![](https://76.nansin.top/github/manage/menu_configuration.png)

- **用户管理**

  ![](https://76.nansin.top/github/manage/user_management.png)

- **访问记录**

  ![](https://76.nansin.top/github/manage/access_log.png)

  完整体验去 **商业版演示系统**：[https://bbs-corp.nansin.top/](https://bbs-corp.nansin.top/)
