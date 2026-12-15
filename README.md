# 基于SpringBoot+Vue的校园综合学习服务平台设计与实现

**项目编号** `A-159`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-159，基于SpringBoot+Vue的校园综合学习服务平台设计与实现」。具体材料以回复为准。

## 项目简介

本平台为校园综合学习服务平台，专为本校学生打造，集 学习交流互动、校园二手交易、专升本模拟考试 三大核心功能于一体，并配套完整的 后台管理（用户、菜单、角色、权限、统计图表） 体系。

为管理员提供帖子、商品、用户、考试、角色、题目等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　课表查询、空教室查找、自习座位预约、学习资料共享、学习小组、资料下载。

#### 适用角色

- 权限通过"用户-角色-菜单"三表实现，菜单根据登录用户角色动态加载。

#### 核心功能

**后端接口规范**

- **分页**　所有列表均分页，参数 pageNum、pageSize、过滤参数。
- **时间格式**　统一 yyyy-MM-dd HH:mm:ss，由全局 Jackson 处理。前端有全局过滤器 formatDate。
- **统计**　/stat/overview（用户数、帖子数、商品数、考试数）+ 5-7 张图表数据。

**前端页面（前台）**

首页（轮播图、最新公告、推荐帖子、最新商品）。学习社区列表 / 详情（评论、点赞、收藏）。二手市场列表 / 详情（收藏、联系）。模拟考试 — 科目选择、考试中（计时、防切屏提示）、提交评分、错题解析。

**前端页面（后台）**

- 用户管理 / 角色管理 / 菜单管理(隐藏) / 角色分配菜单(隐藏)。
- 帖子分类、帖子管理、评论管理。
- 考试科目、题库管理、考试记录。
- **个人中心**　信息、密码、（学生：我的帖子、我的收藏、我的商品、我的考试）。

**通用细节要求**

图片字段一律使用图片上传组件，不使用 URL 输入。搜索条件下拉框宽度合适（180px 左右）。时间格式由前端全局过滤器 / 后端 Jackson 统一为 yyyy-MM-dd HH:mm:ss。商业化主色 #2c5cff/#1f4cd1，禁用紫色与橙色。

- **状态驱动**　1 个字段使用枚举值表达业务状态（如 menu.type），状态流转在服务层集中处理，前端只做展示。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。

#### 系统设计

**数据库表设计**

- 所有表都包含 create_time，必要时包含 update_time。所有金额、价格使用 decimal(10,2)。
- **goods 二手商品**　id、name、price、content、pics、category_id、user_id、status(0在售1已售)、contact、views、create_time。
- **question 题库**　id、subject_id、type(0单选1多选2判断)、title、option_a、option_b、option_c、option_d、answer、analysis、create_time。
- 每张表至少 15 条 测试数据，create_time 真实分布在过去 60 天，避免集中。

#### 可演示的业务场景

**验收标准**

所有列表分页正常、CRUD 正常。菜单按角色动态加载，菜单管理与角色分配菜单菜单项隐藏。登录/注册页面美观，配主题背景图。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/01.jpg)
[![演示视频 00:17](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/02.jpg)

[![演示视频 01:50](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-159/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-159」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
