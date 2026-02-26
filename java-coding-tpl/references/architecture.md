# 公司项目架构规范

## 项目类型

### 1. 产品线项目 (Product-Line)
多模块聚合项目，包含前后端完整模块。

#### 目录结构
```
product-line-project/
├── pom.xml                          # 父POM文件
├── apiclient/                       # API客户端模块
│   ├── pom.xml
│   └── src/main/java/com/feiniu/{{PROJECT_NAME}}/apiclient/
│       ├── api/                     # Feign客户端接口
│       ├── param/                   # 请求参数类
│       └── result/                  # 响应结果类
│           └── body/                # 响应体类
├── api/                             # API服务模块
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/feiniu/{{PROJECT_NAME}}/api/
│       │   │   ├── Application.java  # 启动类
│       │   │   ├── config/           # 配置类
│       │   │   ├── constant/         # 常量定义
│       │   │   ├── controller/       # 控制器
│       │   │   ├── mapper/           # MyBatis Mapper
│       │   │   ├── service/          # 业务服务
│       │   │   ├── middleware/       # 中间件配置
│       │   │   │   ├── cache/        # 缓存配置
│       │   │   │   └── rabbitmq/     # MQ配置
│       │   │   └── filter/           # 过滤器
│       │   └── resources/
│       │       ├── application.yml   # 应用配置
│       │       └── mappers/          # MyBatis XML映射文件
│       └── test/java/
├── model/                           # 实体模型模块
│   ├── pom.xml
│   └── src/main/java/com/feiniu/{{PROJECT_NAME}}/model/
├── portal/                          # 前端门户模块
│   ├── pom.xml
│   ├── portal-backend/              # 后端模块（如需要）
│   └── portal-frontend/             # Vue前端项目
│       ├── package.json
│       ├── vue.config.js
│       └── src/
│           ├── main.js
│           ├── App.vue
│           ├── router/              # 路由配置
│           ├── views/               # 页面组件
│           ├── components/          # 公共组件
│           ├── service/             # API服务
│           ├── utils/               # 工具类
│           └── assets/              # 静态资源
└── task/                            # 定时任务模块（如需要）
```

### 2. 单体项目 (Single)
单一服务模块，不包含前端。

#### 目录结构
```
single-project/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/feiniu/{{PROJECT_NAME}}/{{MODULE_NAME}}/
    │   │   ├── Application.java
    │   │   ├── config/
    │   │   ├── constant/
    │   │   ├── controller/
    │   │   ├── mapper/
    │   │   ├── service/
    │   │   ├── middleware/
    │   │   └── filter/
    │   └── resources/
    │       ├── application.yml
    │       └── mappers/
    └── test/
```

### 3. Consumer项目 (Consumer)
MQ消息消费者服务，单模块Spring Boot应用。

#### 目录结构
```
consumer-project/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/feiniu/{{PROJECT_NAME}}/{{MODULE_NAME}}/
    │   │   ├── Application.java
    │   │   ├── config/
    │   │   ├── controller/                   # 健康检查等控制器
    │   │   ├── dao/
    │   │   │   ├── dataobject/               # 数据对象
    │   │   │   └── mapper/                   # MyBatis Mapper
    │   │   ├── filter/
    │   │   ├── middleware/
    │   │   │   ├── cache/
    │   │   │   ├── disconf/
    │   │   │   ├── rabbitmq/
    │   │   │   │   └── consumer/             # MQ消费者实现
    │   │   │   └── task/
    │   │   └── service/
    │   └── resources/
    │       ├── application.yml
    │       └── mappers/
    └── test/
```

### 4. 分层项目 (Layer)
三层分离架构，多模块聚合项目。

#### 目录结构
```
layer-project/
├── pom.xml                          # 父POM文件
├── {{PROJECT}}-dao/                 # DAO层模块
│   ├── pom.xml
│   └── src/main/java/com/feiniu/{{PROJECT_NAME}}/{{PROJECT}}/dao/
│       ├── dataobject/              # 数据对象
│       └── mapper/                  # MyBatis Mapper接口
├── {{PROJECT}}-service/             # Service层模块
│   ├── pom.xml
│   └── src/main/java/com/feiniu/{{PROJECT_NAME}}/{{PROJECT}}/
│       ├── middleware/              # 中间件配置
│       ├── service/                 # 业务服务
│       └── rabbitmq/                # MQ配置
└── {{PROJECT}}-web/                 # Web层模块
    ├── pom.xml
    └── src/main/java/com/feiniu/{{PROJECT_NAME}}/{{PROJECT}}/web/
        ├── Application.java         # 启动类
        ├── config/                  # 配置类
        ├── filter/                  # 过滤器
        └── controller/              # 控制器
```

### 5. 微服务项目 (Micro-Service)
微服务架构，包含api/apiclient/model/usagedemo模块。

#### 目录结构
```
micro-service-project/
├── pom.xml                          # 父POM文件
├── api/                             # API服务模块
│   ├── pom.xml
│   └── src/main/java/com/feiniu/{{PROJECT_NAME}}/api/
│       ├── Application.java
│       ├── config/
│       ├── constant/
│       ├── controller/
│       ├── mapper/
│       ├── service/
│       ├── middleware/
│       └── filter/
├── apiclient/                       # API客户端模块
│   ├── pom.xml
│   └── src/main/java/com/feiniu/{{PROJECT_NAME}}/apiclient/
│       ├── api/                     # Feign客户端接口
│       ├── param/                   # 请求参数类
│       └── result/                  # 响应结果类
│           └── body/
├── model/                           # 模型模块
│   ├── pom.xml
│   └── src/main/java/com/feiniu/{{PROJECT_NAME}}/model/
└── usagedemo/                       # 使用示例
    ├── pom.xml
    └── src/main/java/com/feiniu/{{PROJECT_NAME}}/usagedemo/
```

### 6. Portal项目 (Portal)
前后端分离的门户应用。

#### 目录结构
```
portal-project/
├── pom.xml                          # 父POM文件
├── portal-backend/                  # 后端模块
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/feiniu/{{PROJECT_NAME}}/portalbackend/
│       │   │   ├── Application.java
│       │   │   ├── config/
│       │   │   ├── constant/
│       │   │   ├── controller/
│       │   │   ├── dao/
│       │   │   │   ├── dataobject/
│       │   │   │   └── mapper/
│       │   │   ├── middleware/
│       │   │   ├── service/
│       │   │   └── filter/
│       │   └── resources/
│       │       ├── application.yml
│       │       └── mappers/
│       └── test/
└── portal-frontend/                 # 前端模块（Vue）
    ├── package.json
    ├── vue.config.js
    └── src/
        ├── main.js
        ├── App.vue
        ├── router/                  # 路由配置
        ├── views/                   # 页面组件
        ├── components/              # 公共组件
        ├── service/                 # API服务
        ├── utils/                   # 工具类
        └── assets/                  # 静态资源
```

### 7. Task项目 (Task)
专门用于定时任务的项目。

#### 目录结构
```
task-project/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/feiniu/{{PROJECT_NAME}}/{{MODULE_NAME}}/
    │   │   ├── Application.java
    │   │   ├── config/
    │   │   ├── controller/                   # 健康检查等控制器
    │   │   ├── dao/
    │   │   │   ├── dataobject/
    │   │   │   └── mapper/
    │   │   ├── filter/
    │   │   ├── middleware/
    │   │   │   ├── cache/
    │   │   │   ├── disconf/
    │   │   │   ├── rabbitmq/
    │   │   │   └── task/                     # FlyGear任务配置
    │   │   └── service/
    │   └── resources/
    │       ├── application.yml
    │       └── mappers/
    └── test/
```

## 项目类型对比

| 特性 | 产品线 | 单体 | Consumer | 分层 | 微服务 | Portal | Task |
|------|--------|------|----------|------|--------|--------|------|
| 模块数量 | 多模块 | 单模块 | 单模块 | 多模块(3层) | 多模块 | 多模块(前后端) | 单模块 |
| 包含前端 | 是 | 否 | 否 | 否 | 否 | 是 | 否 |
| API客户端 | 有 | 无 | 无 | 无 | 有 | 可选 | 无 |
| 支持MQ | 是 | 是 | 消费者 | 是 | 是 | 是 | 是 |
| 定时任务 | 独立模块 | 集成 | 集成 | 集成 | 集成 | 集成 | 专门 |
| 适用场景 | 完整业务系统 | 独立微服务 | MQ消费服务 | 分层架构 | 服务间调用 | 前后端分离 | 定时任务 |

## 命名规范

### Java包名规范
- 基础包名: `com.feiniu.{{PROJECT_NAME}}.{{module_name}}`
- controller: `com.feiniu.{{PROJECT_NAME}}.{{module_name}}.controller`
- service: `com.feiniu.{{PROJECT_NAME}}.{{module_name}}.service`
- mapper: `com.feiniu.{{PROJECT_NAME}}.{{module_name}}.mapper`
- model: `com.feiniu.{{PROJECT_NAME}}.model`

### 类名规范
- Entity: `{{EntityName}}` (如: `User`, `Order`)
- Mapper: `{{EntityName}}Mapper` (如: `UserMapper`)
- Service: `{{EntityName}}Service` (如: `UserService`)
- Controller: `{{EntityName}}Controller` (如: `UserController`)
- ApiClient Param: `{{ApiName}}Param` (如: `UserGetParam`)
- ApiClient Result: `{{ApiName}}ResultBody` (如: `UserGetResultBody`)
- Feign Client: `{{ApiName}}FeignClient` (如: `UserApiFeignClient`)

### API路径规范
- 基础路径: `/api/v1/{{module_name}}/{{entity_name}}`
- 示例: `/api/v1/user/userInfo`, `/api/v1/order/orderDetail`

### 数据库规范
- 表名: 小写下划线分隔 (如: `user_info`, `order_detail`)
- 字段名: 小写下划线分隔 (如: `user_id`, `user_name`)

## 文件头注释规范

所有Java文件必须包含以下文件头注释：

```java
/*
* Copyright (C) 1997-2020 康成投资（中国）有限公司
*
* http://www.rt-mart.com
*
* 版权归本公司所有，不得私自使用、拷贝、修改、删除，否则视为侵权
*/
```

## 技术栈

### 后端技术栈
- Spring Boot 2.x
- MyBatis
- Spring Cloud (Feign)
- Redis (fn-cache)
- RabbitMQ
- MySQL 5.x
- Zookeeper
- Disconf

### 前端技术栈
- Vue 2.6.x
- Vue Router 3.x
- Element UI 2.x
- @frontend/el-ui (内部组件库)
- Axios
- sass/less

## 编码规范

### 1. 日志规范
使用 `HLogger` 和 `HLoggerFactory`:

```java
private static HLogger logger = HLoggerFactory.getLogger(ClassName.class);
logger.info("Info message");
logger.error("Error message", exception);
```

### 2. 事务规范
Service层方法使用 `@Transactional`:

```java
@Transactional(rollbackFor = Exception.class)
public int insert(Entity record) throws SQLException {
    return mapper.insert(record);
}
```

### 3. 依赖注入
使用 `@Autowired` 注入依赖:

```java
@Autowired
private UserService userService;
```

### 4. Mapper注解
Mapper接口使用 `@Mapper` 注解:

```java
@Mapper
public interface UserMapper {
    // ...
}
```

## 配置规范

### application.yml 基础配置
```yaml
server:
  port: 8080

spring:
  application:
    name: service-name
  datasource:
    url: jdbc:mysql://localhost:3306/dbname
    username: root
    password: password

mybatis:
  mapper-locations: classpath:mappers/*.xml
```

### pom.xml 依赖管理
- 继承 `rt-boot-master` 父POM
- 使用 `<dependencyManagement>` 管理版本
- 内部模块使用 `${project.version}` 统一版本

## 前端规范

### 组件结构
```vue
<template>
  <div class="component-name">
    <!-- template -->
  </div>
</template>

<script>
export default {
  name: 'ComponentName',
  components: {},
  props: {},
  data() {
    return {}
  },
  computed: {},
  watch: {},
  created() {},
  mounted() {},
  methods: {}
}
</script>

<style lang="less" scoped>
.component-name {
  // styles
}
</style>
```

### 路由配置
- 使用懒加载: `component: () => import('@/views/xxx.vue')`
- 添加meta信息: `meta: { title: '页面标题', icon: 'icon-name' }`

### API调用
```javascript
import request from '@/utils/request'

export function apiFunction(params) {
  return request({
    url: '/api/path',
    method: 'get',
    params
  })
}
```
