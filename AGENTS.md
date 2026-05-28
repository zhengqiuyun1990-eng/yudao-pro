# Yudao (芋道) Project - AGENTS.md

## 项目概述

本项目是基于 **RuoYi-Vue-Pro** 框架的企业级快速开发平台，包含两个主要部分:

- **`ruoyi-vue-pro/`** — Java 后端(Spring Boot 3.5 + JDK 17)
- **`yudao-ui-admin-vue3/`** — 前端管理后台(Vue 3 + Vite 4 + Element Plus + TypeScript)

---

## 后端结构 (`ruoyi-vue-pro/`)

### 技术栈
- Spring Boot 3.5.9 / JDK 17 / Maven
- MySQL + MyBatis Plus / Redis + Redisson
- Spring Security + Token + Redis(多租户 SaaS 支持)
- Flowable(工作流)
- Spring WebSocket(实时通信)

### 模块说明

| 模块 | 说明 | 状态 |
|------|------|------|
| `yudao-server` | 主启动应用 / Controller 聚合 | 启用 |
| `yudao-framework/` | 基础框架组件(web/security/mybatis/redis/tenant 等 15 个 starter) | 启用 |
| `yudao-module-system` | 系统核心模块:用户、角色、菜单、部门、字典、日志、OAuth2 等 | 启用 |
| `yudao-module-infra` | 基础设施:代码生成器、文件管理、配置管理、定时任务等 | 启用 |
| `yudao-module-wms` | **WMS 仓储管理**(当前主要业务模块) | 启用 |
| 其他模块(member/bpm/report/mp/pay/mall/crm/erp/iot/mes/ai) | 扩展业务 | 注释关闭 |

### 后端包结构规范(以 system 为例)
```
cn.iocoder.yudao.module.{module}/
├── api/           # RPC 接口
├── controller/
│   ├── admin/     # 管理后台 API
│   └── app/       # 移动端 API
├── convert/       # MapStruct 对象转换
├── dal/
│   ├── dataobject/  # DO 数据对象
│   ├── mysql/      # Mapper(MyBatis Plus)
│   └── redis/      # Redis DAO
├── enums/          # 枚举定义
├── framework/      # 框架配置
├── job/            # 定时任务
├── mq/             # 消息队列
├── service/        # 业务逻辑
└── util/           # 工具类
```

### Controller 规范
- 统一返回 `CommonResult<T>`(success(data) 静态方法)
- 分页使用 PageParam / 返回 PageResult<T>
- 权限注解: @PreAuthorize
- VO 放在独立 vo/ 子目录
- 请求路径格式: /{module}/{entity}/{action}

### 数据库 Mapper 规范
- 继承 BaseMapperX<T>
- 接口: dal.mysql.{entity}.{Entity}Mapper
- XML: resources/mapper/{entity}.xml

---

## 前端结构 (`yudao-ui-admin-vue3/`)

### 技术栈
- Vue 3.3.8 + TypeScript 5.2.2 / Vite 4.5.0 + Element Plus 2.4.2
- Pinia + Vue Router / UnoCSS + Iconify / vue-i18n + Axios

### 目录结构
```
src/
├── api/            # API 接口层(按模块分类)
├── assets/         # 静态资源
├── components/     # 全局组件(50+, 含 ContentWrap/Dialog/Table/Form/DictTag/Icon 等)
├── config/         # 配置(axios 封装)
├── hooks/          # 组合式函数
├── layout/         # 布局组件
├── locales/        # i18n(zh-CN.ts / en.ts)
├── router/         # 路由(modules/ 按模块拆分)
├── store/          # Pinia 状态(app/dict/user/permission/tagsView 等)
├── utils/          # 工具函数
└── views/          # 页面视图(与 api/ 模块一一对应)
```

### 页面规范
- `views/{module}/{entity}/index.vue` 为主页面
- 表单组件: `{entity}Form.vue` 放在对应 entity 目录下
- 子组件放在 `components/` 下
- 搜索栏 + 表格 + 弹窗表单 的 CRUD 标准布局

### 通用组件
| 组件 | 用途 |
|---|---|
| ContentWrap | 内容包裹容器 |
| Dialog | 弹窗(全局统一使用) |
| DictTag | 字典标签 |
| Icon | 图标(Iconify) |
| DocAlert | 文档提示 |
| Table / Form | 表格/表单组件 |
| Pagination | 分页组件 |

### API 规范
- `src/api/{module}/{entity}/index.ts`
- 导入 request from @/config/axios
- 使用 request.get/post/put/delete
- URL 格式: /{module}/{entity}/{action}
- 定义 TS interface 作为 VO 类型

### 权限控制
- 按钮: `v-hasPermi="['module:entity:action']"` 指令
- 路由: 后端 @PreAuthorize + 前端动态路由
- 字典: getIntDictOptions(DICT_TYPE.XXX)

---

## WMS 模块(主要业务模块)

**后端 yudao-module-wms 结构:**
```
controller/admin/
├── home/          # 首页
├── md/            # 主数据(item/merchant/warehouse)
├── inventory/     # 库存管理
└── order/         # 订单管理(check/movement/receipt/shipment)
```
前端 `src/views/wms/` 与后端 controllers 一一对应。后端 service/dal 层结构与 controller 层级一致。

---

## 开发指南

### 启动方式
- **后端:** 启动 YudaoServerApplication(dev=48080 / local=38080 端口, 需 MySQL+Redis)
- **前端:** cd yudao-ui-admin-vue3 && pnpm install && pnpm run dev

### 编码约定
- 后端: Lombok + MapStruct + 统一异常处理
- 前端: `<script setup lang="ts">` + Composition API
- i18n: 字符串写在 locales/zh-CN.ts 和 locales/en.ts
- CSS: 优先 UnoCSS 原子类(如 -mb-15px / !w-240px)
- 时间: 使用 dateFormatter 函数或 dayjs
- 配置: 前端使用 .env.local / .env.dev 等环境文件