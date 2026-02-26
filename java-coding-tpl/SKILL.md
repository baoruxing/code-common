---
name: java-coding-tpl
description: 公司Java Coding专用代码生成技能，按照公司项目模板自动生成Java/Spring Boot后端代码和Vue前端代码。支持七种项目类型：产品线项目、单体项目、Consumer项目、分层项目、微服务项目、Portal项目、Task项目。**文档驱动自动生成：** 提供需求文档、架构设计文档、详细设计文档、UI设计文档，选择项目类型后自动生成所有代码。其他使用场景：(1) 生成CRUD功能的Entity/Mapper/Service/Controller，(2) 生成API客户端的Param/ResultBody/FeignClient（产品线/微服务项目），(3) 生成Vue页面组件和路由（产品线/Portal项目），(4) 生成MQ消费者（Consumer/产品线项目），(5) 生成项目配置文件(pom.xml/package.json/application.yml)，(6) 创建符合公司规范的新项目结构
---

# Java Coding Template

按照公司项目模板和代码规范自动生成代码。

## 快速开始

### 方式一：文档驱动自动生成（推荐）

用户提供设计文档，选择项目类型，自动生成所有代码：

```
输入: 需求文档 + 架构设计文档 + 详细设计文档 + UI设计文档
     ↓
选择: 项目类型（产品线/单体/Consumer/分层/微服务/Portal/Task）
     ↓
输出: 完整项目代码
```

**优势:** 一次性生成全部代码，无需逐步交互。

### 方式二：交互式生成

根据具体需求逐步生成代码片段。

生成代码时，会自动遵循以下规范：

### Java后端代码
- 包名: `com.feiniu.{{PROJECT_NAME}}.{{module}}`
- 文件头注释: 必须包含版权信息
- 日志: 使用 `HLogger` 和 `HLoggerFactory`
- Mapper: 使用 `@Mapper` 注解
- Service: 使用 `@Service` 和 `@Transactional(rollbackFor = Exception.class)`
- Controller: 使用 `@RestController`

### Vue前端代码
- 使用 Vue 2.6 + Element UI
- 组件使用 `name` 属性
- API调用统一使用 `@/service/api/` 目录
- 路由使用懒加载

## 文档驱动自动生成工作流

### 工作流程

当用户提供完整的设计文档时，只需选择项目类型，其余全部自动生成：

```
用户输入: [需求文档] + [架构设计文档] + [详细设计文档] + [UI设计文档]
     ↓
用户选择: 项目类型（产品线/单体/Consumer/分层/微服务/Portal/Task）
     ↓
自动分析: 从文档中提取实体定义、API定义、页面定义
     ↓
自动生成: ERD文档 + 所有代码文件
```

### 文档分析规范

**需求文档分析:**
- 提取业务模块列表
- 提取功能需求列表
- 确定项目名称和模块名

**架构设计文档分析:**
- 提取系统架构图中的模块划分
- 提取服务接口定义
- 确定技术栈选型
- 确定项目类型（多模块/单模块）

**详细设计文档分析:**
- 提取数据库表定义（表名、字段、类型、主键）
- 提取实体类定义（类名、属性、关系）
- 提取API接口定义（路径、参数、返回值）
- 提取业务逻辑流程

**UI设计文档分析:**
- 提取页面列表和层级结构
- 提取每个页面的表单字段
- 提取每个页面的表格列
- 提取搜索条件和操作按钮

### 自动生成映射关系

| 从文档提取 | 自动生成 | 适用项目类型 |
|------------|----------|--------------|
| 需求文档中的业务实体 | ERD文档（实体关系图） | 所有类型 |
| 详细设计文档中的数据库表定义 | Entity + Mapper.java + Mapper.xml | 所有类型 |
| 详细设计文档中的接口定义 | Service + Controller | 所有类型 |
| 架构设计文档中的服务间调用 | ApiClient (Param + ResultBody + FeignClient) | 产品线/微服务 |
| UI设计文档中的页面定义 | Vue View Component + API Service + Route | 产品线/Portal |
| 架构设计文档中的MQ消费者 | Consumer实现 | Consumer/产品线 |
| 需求文档中的项目名称 | pom.xml + package.json + application.yml | 所有类型 |

### 自动生成步骤

**步骤0: 生成ERD文档**
- 从需求文档提取业务实体和关系
- 生成符合《ERD规范文档1.4》的ERD设计文档
- 使用Mermaid语法绘制实体关系图

**步骤1: 分析项目结构**
- 从需求文档获取项目名称、模块名称
- 从架构文档确定项目类型（产品线/单体）

**步骤2: 生成项目骨架**
- 创建目录结构
- 生成pom.xml（父POM + 各模块POM）
- 生成package.json和vue.config.js（产品线项目）
- 生成application.yml

**步骤3: 生成数据实体层**
- 遍历详细设计文档中的表定义
- 为每个表生成: Entity + Mapper.java + Mapper.xml

**步骤4: 生成业务服务层**
- 遍历详细设计文档中的接口定义
- 为每个接口生成: Service + Controller

**步骤5: 生成API客户端层**（仅产品线项目）
- 遍历架构文档中的服务间调用
- 生成: Param + ResultBody + FeignClient

**步骤6: 生成前端页面层**（仅产品线项目）
- 遍历UI设计文档中的页面定义
- 为每个页面生成: View Component + API Service
- 更新路由配置

### 文档格式要求

**需求文档示例格式:**
```markdown
# 项目需求

## 项目名称
库存管理系统

## 功能模块
1. 商品管理
2. 库存管理
3. 入库管理
4. 出库管理
```

**详细设计文档示例格式:**
```markdown
# 数据库设计

## 商品表 (product_info)
| 字段名 | 类型 | 说明 | 主键 |
|--------|------|------|------|
| id | BIGINT | 商品ID | 是 |
| product_name | VARCHAR(100) | 商品名称 | 否 |
| price | DECIMAL(10,2) | 价格 | 否 |

## API接口
### 商品查询接口
- 路径: /api/v1/product/info
- 方法: GET
- 参数: productId (Long)
- 返回: ProductInfo
```

**UI设计文档示例格式:**
```markdown
# 页面设计

## 商品列表页面
- 路径: /product/list
- 搜索条件: 商品名称
- 表格列: ID、商品名称、价格、操作
- 操作按钮: 新增、编辑、删除
```

---

## 代码生成工作流

### 0. 确定项目类型

生成代码前，首先确定项目类型：

| 项目类型 | 说明 | 模板参考 |
|----------|------|----------|
| **产品线项目** | 多模块聚合项目，包含apiclient/api/model/portal/task等模块 | `product-line-rules/` |
| **单体项目** | 单一服务模块，不包含前端 | `single-rules/` |
| **Consumer项目** | MQ消费者服务，单模块应用 | `consumer-rules/` |
| **分层项目** | 三层分离架构(dao/service/web)，多模块聚合项目 | `layer-rules/` |
| **微服务项目** | 微服务架构，包含api/apiclient/model/usagedemo模块 | `micro-service-rules/` |
| **Portal项目** | 前后端分离项目，包含portal-backend和portal-frontend | `portal-rules/` |
| **Task项目** | 定时任务专门项目，支持FlyGear任务框架 | `task-rules/` |

**如果用户未指定项目类型，需要询问用户选择。**

### 1. 确定生成类型

根据用户需求确定生成类型：

| 用户请求示例 | 生成类型 | 适用项目类型 |
|--------------|----------|--------------|
| "生成用户管理的CRUD" | Entity + Mapper + Service + Controller | 所有类型 |
| "创建用户查询API" | ApiClient (Param + ResultBody + FeignClient) | 产品线/微服务 |
| "创建用户列表页面" | Vue View Component + API Service | 产品线/Portal |
| "创建MQ消费者" | Consumer实现 | Consumer/产品线 |
| "新建订单服务项目" | 完整项目结构 | 根据用户选择 |

**注意:**
- ApiClient仅支持产品线/微服务项目类型
- Vue前端仅支持产品线/Portal项目类型

### 2. 收集必要信息

生成代码前需要收集：

**Java实体相关:**
- 实体名称 (如: `User`, `OrderInfo`)
- 表名 (如: `user_info`, `order_detail`)
- 字段列表: 字段名、类型、注释
- 主键字段

**API相关:**
- API名称 (如: `UserGet`, `OrderQuery`)
- 请求参数
- 响应字段

**Vue页面相关:**
- 页面名称和路径
- 需要展示的字段
- 搜索条件
- 表单字段

### 3. 使用模板生成

#### 生成Entity

```java
// 使用 assets/java-templates/entity/Entity.java.template
// 替换: {{PACKAGE}}, {{CLASS_NAME}}, {{SERIAL_VERSION_UID}}, {{FIELDS}}, {{GETTERS_SETTERS}}
```

#### 生成Mapper

```java
// 接口: assets/java-templates/mapper/Mapper.java.template
// XML: assets/java-templates/mapper/Mapper.xml.template
```

#### 生成Service

```java
// 使用 assets/java-templates/service/Service.java.template
```

#### 生成Controller

```java
// 使用 assets/java-templates/controller/Controller.java.template
```

#### 生成ApiClient

```java
// Param: assets/java-templates/apiclient/Param.java.template
// ResultBody: assets/java-templates/apiclient/ResultBody.java.template
// FeignClient: assets/java-templates/apiclient/ApiFeignClient.java.template
```

#### 生成Vue组件

```vue
<!-- Component: assets/vue-templates/components/Component.vue.template -->
<!-- View: assets/vue-templates/views/View.vue.template -->
```

### 4. 生成项目配置

**Maven POM:**
- 父POM: `assets/project-templates/pom-parent.xml.template`
- API模块: `assets/project-templates/pom-api.xml.template`

**Vue配置:**
- package.json: `assets/project-templates/package.json.template`
- vue.config.js: `assets/project-templates/vue.config.js.template`

**Spring配置:**
- application.yml: `assets/project-templates/application.yml.template`

## 项目类型详解

### 产品线项目 (Product-Line)

**适用场景:** 需要前后端分离、多模块协作的完整业务系统

**模块结构:**
```
project-name/
├── apiclient/          # API客户端模块（对外接口定义）
├── api/                # API服务模块（后端实现）
├── model/              # 实体模型模块（数据模型）
├── portal/             # 前端门户模块
│   ├── portal-backend/     # 后端（如需要）
│   └── portal-frontend/    # Vue前端
└── task/               # 定时任务模块
```

**包名规范:**
- model: `com.feiniu.{{PROJECT_NAME}}.model`
- apiclient: `com.feiniu.{{PROJECT_NAME}}.apiclient`
- api: `com.feiniu.{{PROJECT_NAME}}.api`
- portal-backend: `com.feiniu.{{PROJECT_NAME}}.portalbackend`

**生成Entity时:** 放在 `model/src/main/java/com/feiniu/{{PROJECT_NAME}}/model/`

**生成Mapper/Service/Controller时:** 放在 `api/src/main/java/com/feiniu/{{PROJECT_NAME}}/api/`

**生成ApiClient时:** 放在 `apiclient/src/main/java/com/feiniu/{{PROJECT_NAME}}/apiclient/`

### 单体项目 (Single)

**适用场景:** 独立的微服务，不需要前后端分离

**目录结构:**
```
project-name/
├── pom.xml
└── src/main/java/com/feiniu/{{PROJECT_NAME}}/{{module}}/
    ├── Application.java
    ├── config/
    ├── controller/
    ├── mapper/
    ├── service/
    └── middleware/
```

**包名规范:**
- 基础包: `com.feiniu.{{PROJECT_NAME}}.{{module}}`
- 例如: `com.feiniu.ordersystem.user`, `com.feiniu.ordersystem.order`

**生成Entity时:** 放在 `com.feiniu.{{PROJECT_NAME}}.{{module}}.model` 或直接使用外部model模块

**生成Mapper/Service/Controller时:** 全部放在 `com.feiniu.{{PROJECT_NAME}}.{{module}}` 对应目录下

**不支持:** ApiClient（单体项目不需要）、Vue前端

### Consumer项目 (Consumer)

**适用场景:** MQ消息消费者服务，单模块Spring Boot应用

**目录结构:**
```
project-name/
├── pom.xml
└── src/main/java/com/feiniu/{{PROJECT_NAME}}/{{module}}/
    ├── Application.java
    ├── config/
    ├── controller/
    ├── dao/
    │   ├── dataobject/
    │   └── mapper/
    ├── filter/
    ├── middleware/
    │   ├── cache/
    │   ├── disconf/
    │   ├── rabbitmq/consumer/    # MQ消费者实现
    │   └── task/
    └── service/
```

**包名规范:**
- 基础包: `com.feiniu.{{PROJECT_NAME}}.{{module}}`

**生成Entity时:** 放在 `com.feiniu.{{PROJECT_NAME}}.{{module}}.dao.dataobject/`

**生成Mapper时:** 放在 `com.feiniu.{{PROJECT_NAME}}.{{module}}.dao.mapper/`

**生成Service时:** 放在 `com.feiniu.{{PROJECT_NAME}}.{{module}}.service/`

**特性:**
- 支持RabbitMQ消费者
- 支持缓存、配置中心
- 支持定时任务

### 分层项目 (Layer)

**适用场景:** 三层分离架构，多模块聚合项目

**模块结构:**
```
project-name/
├── pom.xml                      # 父POM
├── {{project}}-dao/             # DAO层模块
│   ├── pom.xml
│   └── src/main/java/com/feiniu/{{PROJECT_NAME}}/{{project}}/dao/
│       ├── dataobject/
│       └── mapper/
├── {{project}}-service/         # Service层模块
│   ├── pom.xml
│   └── src/main/java/com/feiniu/{{PROJECT_NAME}}/{{project}}/
│       ├── middleware/
│       ├── service/
│       └── rabbitmq/
└── {{project}}-web/             # Web层模块
    ├── pom.xml
    └── src/main/java/com/feiniu/{{PROJECT_NAME}}/{{project}}/web/
        ├── Application.java
        ├── config/
        ├── filter/
        └── controller/
```

**包名规范:**
- dao: `com.feiniu.{{PROJECT_NAME}}.{{project}}.dao`
- service: `com.feiniu.{{PROJECT_NAME}}.{{project}}`
- web: `com.feiniu.{{PROJECT_NAME}}.{{project}}.web`

**生成Entity/Mapper时:** 放在 `{{project}}-dao` 模块

**生成Service时:** 放在 `{{project}}-service` 模块

**生成Controller时:** 放在 `{{project}}-web` 模块

**特性:**
- 清晰的三层分离
- 模块边界明确

### 微服务项目 (Micro-Service)

**适用场景:** 微服务架构，需要服务间调用

**模块结构:**
```
project-name/
├── pom.xml                      # 父POM
├── api/                         # API服务模块
│   ├── pom.xml
│   └── src/main/java/com/feiniu/{{PROJECT_NAME}}/api/
│       ├── Application.java
│       ├── controller/
│       ├── mapper/
│       ├── service/
│       ├── middleware/
│       └── constant/
├── apiclient/                   # API客户端模块
│   ├── pom.xml
│   └── src/main/java/com/feiniu/{{PROJECT_NAME}}/apiclient/
│       ├── api/                 # Feign客户端接口
│       ├── param/               # 请求参数类
│       └── result/              # 响应结果类
├── model/                       # 模型模块
│   ├── pom.xml
│   └── src/main/java/com/feiniu/{{PROJECT_NAME}}/model/
└── usagedemo/                   # 使用示例
    ├── pom.xml
    └── src/main/java/com/feiniu/{{PROJECT_NAME}}/usagedemo/
```

**包名规范:**
- model: `com.feiniu.{{PROJECT_NAME}}.model`
- apiclient: `com.feiniu.{{PROJECT_NAME}}.apiclient`
- api: `com.feiniu.{{PROJECT_NAME}}.api`

**生成Entity时:** 放在 `model/src/main/java/com/feiniu/{{PROJECT_NAME}}/model/`

**生成Mapper/Service/Controller时:** 放在 `api/src/main/java/com/feiniu/{{PROJECT_NAME}}/api/`

**生成ApiClient时:** 放在 `apiclient/src/main/java/com/feiniu/{{PROJECT_NAME}}/apiclient/`

**特性:**
- Feign客户端用于服务间通信
- 统一的Param和ResultBody模式
- 独立的model模块供其他服务依赖

### Portal项目 (Portal)

**适用场景:** 前后端分离的门户应用

**模块结构:**
```
project-name/
├── pom.xml                      # 父POM
├── portal-backend/              # 后端模块
│   ├── pom.xml
│   └── src/main/java/com/feiniu/{{PROJECT_NAME}}/portalbackend/
│       ├── Application.java
│       ├── config/
│       ├── controller/
│       ├── dao/
│       ├── middleware/
│       ├── service/
│       └── filter/
└── portal-frontend/             # 前端模块（Vue）
    ├── package.json
    ├── vue.config.js
    ├── pom.xml
    ├── public/
    └── src/
        ├── main.js
        ├── App.vue
        ├── router/
        ├── views/
        ├── components/
        ├── service/
        ├── utils/
        ├── core/
        └── styles/
```

**包名规范:**
- 后端: `com.feiniu.{{PROJECT_NAME}}.portalbackend`

**生成Entity/Mapper/Service/Controller时:** 放在 `portal-backend` 模块

**生成Vue组件时:** 放在 `portal-frontend/src/views/` 或 `components/`

**特性:**
- 前后端分离
- Vue 2.6 + Element UI
- 完整的后端服务支持

### Task项目 (Task)

**适用场景:** 专门用于定时任务的项目

**目录结构:**
```
project-name/
├── pom.xml
└── src/main/java/com/feiniu/{{PROJECT_NAME}}/{{module}}/
    ├── Application.java
    ├── config/
    ├── controller/
    ├── dao/
    ├── filter/
    ├── middleware/
    │   └── task/              # FlyGear任务配置
    └── service/
```

**包名规范:**
- 基础包: `com.feiniu.{{PROJECT_NAME}}.{{module}}`

**生成Entity/Mapper/Service/Controller时:** 放在对应目录

**特性:**
- 支持FlyGear任务框架
- 完整的中间件支持
- 专门的任务管理

## 代码规范参考

详细的架构规范请查看 `references/architecture.md`，包含：

- 项目目录结构（产品线项目 vs 单体项目）
- 命名规范（包名、类名、API路径、数据库）
- 技术栈定义
- 编码规范（日志、事务、依赖注入）

## 示例

### 示例1: 产品线项目 - 生成用户管理CRUD

**用户输入:** "生成用户管理的CRUD功能，产品线项目，项目名user-system，表名user_info，包含id, username, email, phone字段"

**生成步骤:**
1. 创建 `model/src/main/java/com/feiniu/user/system/model/User.java`
2. 创建 `api/src/main/java/com/feiniu/user/system/api/mapper/UserMapper.java`
3. 创建 `api/src/main/resources/mappers/UserMapper.xml`
4. 创建 `api/src/main/java/com/feiniu/user/system/api/service/UserService.java`
5. 创建 `api/src/main/java/com/feiniu/user/system/api/controller/UserController.java`

### 示例2: 单体项目 - 生成订单管理CRUD

**用户输入:** "生成订单管理的CRUD功能，单体项目，项目名order-system，模块名order，表名order_info"

**生成步骤:**
1. 创建 `src/main/java/com/feiniu/order/system/order/model/OrderInfo.java`
2. 创建 `src/main/java/com/feiniu/order/system/order/mapper/OrderInfoMapper.java`
3. 创建 `src/main/resources/mappers/OrderInfoMapper.xml`
4. 创建 `src/main/java/com/feiniu/order/system/order/service/OrderInfoService.java`
5. 创建 `src/main/java/com/feiniu/order/system/order/controller/OrderInfoController.java`

### 示例3: 产品线项目 - 创建用户查询API

**用户输入:** "创建用户查询API，项目名user-system，根据用户ID查询用户信息"

**生成步骤:**
1. 创建 `apiclient/src/main/java/com/feiniu/user/system/apiclient/param/UserGetParam.java`
2. 创建 `apiclient/src/main/java/com/feiniu/user/system/apiclient/result/body/UserGetResultBody.java`
3. 创建/更新 `apiclient/src/main/java/com/feiniu/user/system/apiclient/api/UserApiFeignClient.java`

**注意:** 单体项目不支持ApiClient，跳过此类请求。

### 示例4: 产品线项目 - 创建用户列表页面

**用户输入:** "创建用户列表页面，支持按用户名搜索，显示用户名、邮箱、电话"

**生成步骤:**
1. 创建 `portal-frontend/src/views/user/UserList.vue`
2. 创建 `portal-frontend/src/service/api/userService.js`
3. 添加路由配置到 `portal-frontend/src/router/index.js`

**注意:** 单体项目不支持Vue前端，跳过此类请求。

### 示例5: 新建产品线项目

**用户输入:** "新建一个产品线项目，项目名inventory，包含库存管理功能"

**生成步骤:**
1. 创建父POM `pom.xml`（参考product-line-rules/pom.xml）
2. 创建模块目录: apiclient/, api/, model/, portal/
3. 生成各模块的pom.xml
4. 生成portal-frontend的package.json和vue.config.js
5. 创建Application启动类

### 示例6: 新建单体项目

**用户输入:** "新建一个单体项目，项目名payment-system，模块名payment"

**生成步骤:**
1. 创建pom.xml（参考single-rules/pom.xml）
2. 创建目录结构: src/main/java/com/feiniu/payment/system/payment/
3. 创建Application.java启动类
4. 创建application.yml配置文件
5. 生成基本的config/controller/service/middleware目录

## 模板变量说明

### 通用变量
- `{{PACKAGE}}`: Java包名
- `{{CLASS_NAME}}`: 类名
- `{{MODULE_NAME}}`: 模块名
- `{{PROJECT_NAME}}`: 项目名称
- `{{PROJECT_ARTIFACT_ID}}`: Maven artifactId

### Entity相关
- `{{SERIAL_VERSION_UID}}`: 序列化UID
- `{{FIELDS}}`: 字段定义
- `{{GETTERS_SETTERS}}`: getter/setter方法

### Mapper相关
- `{{MODEL_PACKAGE}}`: model包名
- `{{ENTITY_CLASS}}`: 实体类名
- `{{PRIMARY_KEY_TYPE}}`: 主键类型
- `{{PRIMARY_KEY_NAME}}`: 主键字段名
- `{{TABLE_NAME}}`: 表名
- `{{PRIMARY_KEY_COLUMN}}`: 主键列名

### Vue相关
- `{{COMPONENT_NAME}}`: 组件名
- `{{PAGE_NAME}}`: 页面名
- `{{API_FUNCTION_NAME}}`: API函数名
- `{{API_PATH}}`: API路径
