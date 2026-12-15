# 基于SpringBoot+Vue的个性化自习室座位预约系统

**项目编号** `A-055`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-055，基于SpringBoot+Vue的个性化自习室座位预约系统」。具体材料以回复为准。

## 项目简介

基于SpringBoot+Vue3前后端分离架构的个性化自习室座位预约系统。系统以"学习场景匹配"为核心，将自习室划分为沉浸区、安静区、阳光区等场景化分区，用户可根据学习目标和环境偏好进行个性化座位预约。

后端由 SysUserController、UserPreferenceController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员(admin)**　系统管理，拥有所有管理功能权限。
- **普通用户(user)**　注册用户，可进行座位预约和个人信息管理。
- 为角色分配菜单权限（菜单管理选项隐藏）。

#### 核心功能

**首页数据统计看板**

座位总数/空闲数统计（数字卡片）。各自习室座位使用率（柱状图）。近7天新增用户趋势（折线图）。

新增自习室（名称、位置、开放时间、图片上传、描述）。

**分区管理**

- 新增分区（名称、所属自习室、分区类型、描述、安静等级、是否有窗户、是否有插座）。
- **搜索条件**　分区名称、所属自习室、分区类型。

**座位管理**

- 新增座位（座位号、所属分区、是否有插座、是否靠窗、状态）。
- **搜索条件**　座位号、所属自习室、所属分区、状态。

**预约管理**

- 预约记录列表展示（分页、搜索）。
- **搜索条件**　用户、自习室、状态、日期范围。

**菜单管理**

新增菜单（名称、路径、图标、排序、父级菜单）。菜单管理选项本身在菜单列表中隐藏。

用户注册（用户名、密码、姓名、手机号、邮箱、学习目标、时段偏好、环境偏好）。

**首页 - 座位预约**

按属性筛选（靠窗、有插座、安静等级）。个性化推荐座位（基于用户画像）。

**个人中心**

上传头像（头像同步显示在右上角）。学习偏好设置（学习目标、时段偏好、环境偏好）。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　用户ID / 学习目标（考研/考公/外语/编程/阅读/其他） / 时间偏好（晨型/午后/晚间/深夜） / 安静等级偏好（1-5） / 是否偏好靠窗（0=否, 1=是） / 是否偏好有电源（0=否, 1=是） / 偏好分区类型 / 创建时间。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

菜单根据角色权限动态获取。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:28](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/01.jpg)
[![演示视频 00:47](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/02.jpg)

[![演示视频 01:06](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-055/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-055」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
