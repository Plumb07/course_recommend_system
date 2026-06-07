# 课程推荐系统 (Course Recommendation System)

一个基于 **FastAPI + Vue 3** 的全栈课程推荐平台，实现 Item-based 协同过滤、用户画像匹配、热门兜底的三级混合推荐策略，包含完整的用户体系和管理后台。

---

## 技术栈

| 层级 | 技术 | 说明 |
|------|------|------|
| 后端框架 | FastAPI 0.136 | 异步 Python Web 框架，自动生成 OpenAPI 文档 |
| ASGI 服务器 | Uvicorn 0.46 | 高性能异步服务器 |
| ORM | SQLAlchemy 2.0 | 声明式模型、Session 管理、关联查询 |
| 数据库 | MySQL 8.0 | 关系型数据库，通过 pymysql 驱动连接 |
| 认证 | JWT (python-jose) + Passlib | 无状态 Bearer Token，PBKDF2 密码哈希 |
| 前端框架 | Vue 3 (Composition API) | `<script setup>` 语法，响应式数据 |
| 构建工具 | Vite | 极速 HMR 开发服务器 |
| 前端路由 | vue-router 4 | 嵌套路由 + 导航守卫 |
| HTTP 客户端 | Axios | 请求/响应拦截、Token 自动注入 |

---

## 功能清单

### 用户端
- **注册/登录**：用户名密码注册，JWT Token 认证，24 小时有效期
- **课程浏览**：课程列表（分页、分类筛选、关键词搜索、多字段排序）
- **课程详情**：课程信息、教师、难度、时长、评分、标签
- **评分系统**：1-5 星评分，支持修改，自动更新课程均分
- **收藏功能**：收藏/取消收藏课程，查看收藏列表
- **浏览历史**：自动记录课程浏览，分页查看历史
- **个性化推荐**：基于协同过滤 + 用户画像 + 热门的三级混合推荐
- **用户画像**：可视化呈现用户的类别偏好、标签偏好、难度分布
- **个人中心**：编辑资料（昵称、性别、年龄、头像）、修改密码
- **热门推荐**：无需登录即可浏览的热门课程榜

### 管理端
- **仪表盘**：用户总数、课程总数、评分总数、收藏总数、今日浏览量
- **课程管理**：课程 CRUD，支持多标签关联，封面图片管理
- **分类管理**：课程分类的增删改查
- **标签管理**：课程标签的增删改查
- **用户管理**：用户列表、启用/禁用用户、角色切换（学生/管理员）
- **操作日志**：所有管理员操作全量审计，支持按操作人/动作/目标筛选

---

## 架构设计

### 整体分层

```
┌─────────────────────────────────────────────┐
│                  前端 (Vue 3)                │
│   views/ → components/ → api/ → stores/     │
└──────────────────┬──────────────────────────┘
                   │ HTTP (JSON) + JWT Bearer
┌──────────────────▼──────────────────────────┐
│              后端 (FastAPI)                  │
│                                              │
│  api/        路由层 — 接收请求、参数校验      │
│    ├── auth.py        注册/登录/JWT          │
│    ├── courses.py     课程浏览/搜索/详情      │
│    ├── ratings.py     评分提交/查询          │
│    ├── favorites.py   收藏管理              │
│    ├── history.py     浏览历史              │
│    ├── recommend.py   推荐接口              │
│    ├── admin.py       管理后台              │
│    └── users.py       用户管理              │
│                                              │
│  services/   业务层 — 核心逻辑               │
│    ├── recommend_service.py  推荐引擎        │
│    ├── profile_service.py    用户画像        │
│    ├── user_service.py       用户服务        │
│    ├── course_service.py     课程服务        │
│    ├── rating_service.py     评分服务        │
│    ├── favorite_service.py   收藏服务        │
│    ├── browse_service.py     浏览服务        │
│    └── admin_log_service.py  审计日志        │
│                                              │
│  models/     数据层 — ORM 模型               │
│  schemas/    校验层 — Pydantic 请求/响应      │
│  core/       基础设施 — 配置/数据库/安全/依赖  │
│  utils/      工具 — 响应格式/分页/图片URL     │
└──────────────────┬──────────────────────────┘
                   │ SQLAlchemy + pymysql
┌──────────────────▼──────────────────────────┐
│              MySQL 8.0 数据库                 │
│   11 张业务表 + 触发器 + 索引                 │
└─────────────────────────────────────────────┘
```

### 推荐引擎设计

系统采用**三级混合策略**，逐级兜底，确保任何用户都能获得推荐结果：

```
用户请求推荐
    │
    ▼
┌─────────────────────────────┐
│ 第一级：Item-based 协同过滤   │
│                              │
│ 1. 获取用户高分课程(≥4分)     │
│    + 已收藏课程 作为种子       │
│ 2. 查询预计算的课程相似度矩阵  │
│ 3. 加权聚合相似课程得分        │
│    score = Σ(similarity × weight)│
│ 4. 过滤已交互课程             │
│                              │
│ 需要：≥1 个评分/收藏          │
│ 来源标记：cf                  │
└──────────┬──────────────────┘
           │ 不足 limit 条
           ▼
┌─────────────────────────────┐
│ 第二级：用户画像匹配          │
│                              │
│ 1. 分析用户的类别/标签偏好    │
│ 2. 计算候选课程的匹配度       │
│    score = 类别权重×0.6       │
│          + 标签均权×0.4       │
│ 3. 过滤已交互课程             │
│                              │
│ 需要：有浏览/评分/收藏记录    │
│ 来源标记：profile             │
└──────────┬──────────────────┘
           │ 仍不足 limit 条
           ▼
┌─────────────────────────────┐
│ 第三级：热门推荐（兜底）      │
│                              │
│ 热度公式：                   │
│ score = avg×0.5              │
│       + log(评分人数+1)×0.3  │
│       + log(浏览数+1)×0.2    │
│                              │
│ 无需任何用户数据              │
│ 来源标记：hot                 │
└─────────────────────────────┘
```

#### 相似度预计算 (`scripts/train_similarity.py`)

- **协同过滤相似度**：基于用户评分向量的余弦相似度，要求 ≥3 个共同评分用户
- **内容相似度**：同分类 +0.3，每个共同标签 +0.15
- **最终相似度**：取 max(CF 相似度, 内容相似度)
- 每门课程保留 Top 20 相似课程，写入 `course_similarity` 表
- 离线批量运行，推荐接口实时查询

#### 用户画像 (`ProfileService`)

分析用户行为数据，输出三维画像：

| 维度 | 计算方式 | 用途 |
|------|---------|------|
| 类别偏好 | 高分评分(×0.2) + 收藏(×0.8) + 浏览(×0.2)，归一化 | 第二级推荐匹配 |
| 标签偏好 | 同上逻辑，通过课程-标签关联聚合 | 第二级推荐匹配 |
| 难度分布 | 统计交互课程中各难度出现频次和比例 | 用户特征展示 |

---

## 数据库设计

### ER 关系

```
users ──┬── ratings ──── courses ──── categories
        │                                      │
        ├── favorites ── courses               │
        │                                      │
        ├── browse_history ── courses          │
        │                                      │
        ├── recommendation_logs ── courses     │
        │                                      │
        └── admin_logs                         │
                                               │
        courses ─── course_tags ─── tags       │
        courses ─── course_similarity(course_id, similar_course_id)
```

### 核心表

| 表名 | 说明 | 关键字段 |
|------|------|---------|
| `users` | 用户 | username, password_hash, role(student/admin), is_active, avatar |
| `courses` | 课程 | title, teacher, category_id(FK), difficulty, avg_rating, rating_count, favorite_count, browse_count, is_published |
| `categories` | 分类 | name(unique), description |
| `tags` | 标签 | name(unique) |
| `course_tags` | 课程-标签关联 | course_id(FK), tag_id(FK), UNIQUE(course_id, tag_id) |
| `ratings` | 评分 | user_id(FK), course_id(FK), score(1-5), UNIQUE(user_id, course_id) |
| `favorites` | 收藏 | user_id(FK), course_id(FK), UNIQUE(user_id, course_id) |
| `browse_history` | 浏览历史 | user_id(FK), course_id(FK), duration_seconds, browse_time |
| `course_similarity` | 课程相似度 | course_id(FK), similar_course_id(FK), similarity(DECIMAL), UNIQUE |
| `recommendation_logs` | 推荐日志 | user_id(FK), course_id(FK), source(cf/hot/hybrid/profile), score |
| `admin_logs` | 操作日志 | admin_id(FK), admin_username, action, target, target_id, detail(JSON) |

### 设计要点
- 评分/收藏使用 UNIQUE 约束防重，业务层通过 upsert 模式保证幂等
- 课程表冗余聚合字段（avg_rating、rating_count、favorite_count、browse_count），避免高频 JOIN
- 聚合字段通过 MySQL 触发器（评分）和 Python 代码（收藏/浏览）协作维护
- admin_logs 外键使用 ON DELETE SET NULL，管理员删除后日志保留
- 所有 user/course 引用使用 ON DELETE CASCADE，保证数据一致性

---

## API 总览

### 认证 & 用户 (`/`)

| 方法 | 路径 | 认证 | 说明 |
|------|------|------|------|
| POST | `/register` | 无 | 注册新用户 |
| POST | `/login` | 无 | 登录，返回 JWT Token |
| GET | `/me` | 需要 | 获取当前用户信息 |
| PUT | `/me` | 需要 | 更新个人资料 |
| PUT | `/me/password` | 需要 | 修改密码（需验证旧密码） |
| GET | `/me/profile` | 需要 | 获取用户兴趣画像 |

### 课程 (`/courses`)

| 方法 | 路径 | 认证 | 说明 |
|------|------|------|------|
| GET | `/courses` | 可选 | 课程列表（分页、搜索、分类筛选、排序） |
| GET | `/courses/categories` | 无 | 全部分类 |
| GET | `/courses/{id}` | 可选 | 课程详情（已登录自动记录浏览） |
| GET | `/courses/{id}/similar` | 无 | 相似课程（基于 CF） |

### 评分 & 收藏 & 历史

| 方法 | 路径 | 认证 | 说明 |
|------|------|------|------|
| POST | `/ratings` | 需要 | 创建/更新评分 |
| GET | `/my-ratings` | 需要 | 我的评分列表 |
| POST | `/favorites` | 需要 | 收藏课程 |
| DELETE | `/favorites/{course_id}` | 需要 | 取消收藏 |
| GET | `/favorites` | 需要 | 我的收藏列表 |
| GET | `/my-browse-history` | 需要 | 分页浏览历史 |

### 推荐 (`/recommendations`)

| 方法 | 路径 | 认证 | 说明 |
|------|------|------|------|
| GET | `/recommendations` | 需要 | 个性化推荐（混合策略） |
| GET | `/recommendations/hot` | 无 | 热门推荐 |

### 管理后台 (`/admin`)

| 方法 | 路径 | 认证 | 说明 |
|------|------|------|------|
| GET | `/admin/dashboard` | admin | 仪表盘统计 |
| GET/POST | `/admin/courses` | admin | 课程管理 CRUD |
| PUT/DELETE | `/admin/courses/{id}` | admin | 单课程管理 |
| GET/POST | `/admin/categories` | admin | 分类管理 CRUD |
| PUT/DELETE | `/admin/categories/{id}` | admin | 单分类管理 |
| GET/POST | `/admin/tags` | admin | 标签管理 CRUD |
| PUT/DELETE | `/admin/tags/{id}` | admin | 单标签管理 |
| GET | `/admin/users` | admin | 用户列表 |
| PUT | `/admin/users/{id}/status` | admin | 启用/禁用用户 |
| PUT | `/admin/users/{id}/role` | admin | 切换用户角色 |
| GET | `/admin/logs` | admin | 操作日志（支持筛选） |

---

## 项目结构

```
course_recommend_system/
├── main.py                    # 应用入口：FastAPI 初始化、CORS、路由注册、静态文件
├── requirements.txt           # Python 依赖（已固定版本）
├── .env                       # 环境变量（数据库连接、JWT 密钥）
├── .env.example               # 环境变量模板
├── .gitignore
│
├── app/                       # 后端应用
│   ├── api/                   # 路由层 — RESTful 接口
│   │   ├── auth.py            #   注册、登录、个人信息、密码修改、用户画像
│   │   ├── courses.py         #   课程列表、详情、分类、相似课程
│   │   ├── ratings.py         #   评分提交与查询
│   │   ├── favorites.py       #   收藏管理
│   │   ├── history.py         #   浏览历史
│   │   ├── recommend.py       #   个性化推荐、热门推荐
│   │   ├── admin.py           #   仪表盘、课程/分类/标签/日志管理
│   │   ├── users.py           #   管理员用户管理
│   │   └── pages.py           #   根路径健康检查
│   │
│   ├── services/              # 业务逻辑层
│   │   ├── recommend_service.py   # 推荐引擎：CF → 画像 → 热门三级混合
│   │   ├── profile_service.py     # 用户画像：类别/标签偏好、难度分布
│   │   ├── user_service.py        # 用户注册/登录/查询
│   │   ├── course_service.py      # 课程 CRUD、列表查询
│   │   ├── rating_service.py      # 评分 upsert、聚合刷新
│   │   ├── favorite_service.py    # 收藏添加/移除、计数维护
│   │   ├── browse_service.py      # 浏览记录、计数维护
│   │   └── admin_log_service.py   # 操作日志写入与查询
│   │
│   ├── models/                # ORM 模型层 (SQLAlchemy)
│   │   ├── user.py            #   User
│   │   ├── course.py          #   Course
│   │   ├── category.py        #   Category
│   │   ├── tag.py             #   Tag
│   │   ├── course_tag.py      #   CourseTag (多对多)
│   │   ├── rating.py          #   Rating
│   │   ├── favorite.py        #   Favorite
│   │   ├── browse_history.py  #   BrowseHistory
│   │   ├── course_similarity.py   # CourseSimilarity
│   │   ├── recommendation_log.py  # RecommendationLog
│   │   └── admin_log.py       #   AdminLog
│   │
│   ├── schemas/               # 数据校验层 (Pydantic v2)
│   │   ├── user.py            #   注册/登录/资料/画像请求与响应
│   │   ├── course.py          #   课程列表/详情/分类/标签响应
│   │   ├── rating.py          #   评分请求与响应
│   │   ├── favorite.py        #   收藏请求与响应
│   │   ├── browse_history.py  #   浏览历史响应
│   │   ├── recommend.py       #   推荐结果响应
│   │   └── admin.py           #   管理后台所有请求与响应
│   │
│   ├── core/                  # 基础设施
│   │   ├── config.py          #   Settings 类，环境变量读取
│   │   ├── database.py        #   SQLAlchemy Engine、SessionLocal、Base
│   │   ├── security.py        #   JWT 生成/解码、PBKDF2 密码哈希
│   │   └── deps.py            #   FastAPI 依赖：get_db、get_current_user 等
│   │
│   ├── utils/                 # 工具模块
│   │   ├── response.py        #   统一响应格式：success/created/updated/deleted/paginated
│   │   ├── paginator.py       #   通用 SQLAlchemy 分页查询器
│   │   └── image_url.py       #   封面图片 URL 规范化
│   │
│   └── static/                # 静态文件
│       └── users/             #   用户头像目录
│
├── frontend/                  # Vue 3 前端
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── main.js            # Vue 应用入口
│       ├── App.vue            # 根组件
│       ├── style.css           # 全局样式
│       ├── router/index.js    # 路由配置 + 导航守卫
│       ├── stores/auth.js     # 全局认证状态
│       ├── utils/image.js     # 图片 URL 工具
│       ├── api/               # API 请求模块
│       │   ├── http.js        #   封装的 fetch 请求（Auth 头注入）
│       │   ├── auth.js        #   登录/注册/用户 API
│       │   ├── courses.js     #   课程 API
│       │   ├── ratings.js     #   评分 API
│       │   ├── favorites.js   #   收藏 API
│       │   ├── history.js     #   浏览历史 API
│       │   ├── recommend.js   #   推荐 API
│       │   └── admin.js       #   管理后台 API
│       ├── components/        # 可复用组件
│       │   ├── NavBar.vue     #   顶部导航栏（登录态感知）
│       │   └── Paginator.vue  #   通用分页组件
│       └── views/             # 页面视图
│           ├── Home.vue       #   主页：推荐 + 课程列表
│           ├── Login.vue      #   登录页
│           ├── Register.vue   #   注册页
│           ├── CourseDetail.vue   # 课程详情（收藏/评分/相似课程）
│           ├── MyFavorites.vue    # 我的收藏
│           ├── MyRatings.vue      # 我的评分
│           ├── BrowseHistory.vue  # 浏览历史
│           ├── UserCenter.vue     # 个人中心
│           ├── ChangePassword.vue # 修改密码
│           └── admin/             # 管理后台
│               ├── AdminLayout.vue    # 管理布局（侧边栏）
│               ├── AdminDashboard.vue # 仪表盘
│               ├── AdminCourses.vue   # 课程管理
│               ├── AdminUsers.vue     # 用户管理
│               └── AdminLogs.vue      # 操作日志
│
├── scripts/                   # 独立脚本
│   ├── init_db.py             #   初始化数据库表结构
│   ├── seed_data.py           #   种子测试数据（6 用户/18 课程/5 分类/12 标签）
│   └── train_similarity.py    #   离线训练课程相似度矩阵
│
├── SQL/                       # 数据库迁移 SQL
│   ├── creatdb.sql            #   完整建库建表脚本
│   ├── course_recommend_system.sql  # Navicat 导出的完整库结构
│   ├── add_rating_triggers.sql     # 评分触发器（自动维护均分）
│   ├── add_admin_logs.sql          # 管理员操作日志表
│   └── add_user_avatar.sql         # 用户头像字段
│
└── courses.sql                # 500 条课程数据 dump
```

---

## 快速开始

### 环境要求

- Python 3.10+
- Node.js 18+
- MySQL 8.0+

### 1. 数据库准备

```bash
# 创建数据库并导入表结构
mysql -u root -p < SQL/creatdb.sql

# 可选：导入 500 条课程数据
mysql -u root -p course_recommend_system < courses.sql
```

### 2. 后端启动

```bash
# 配置环境变量
cp .env.example .env
# 编辑 .env，填入你的 MySQL 连接信息和 JWT 密钥

# 安装依赖
pip install -r requirements.txt

# 应用数据库触发器（维护评分聚合）
mysql -u root -p course_recommend_system < SQL/add_rating_triggers.sql

# 初始化种子数据（可选）
python scripts/seed_data.py

# 训练课程相似度矩阵（可选，推荐系统核心依赖）
python scripts/train_similarity.py

# 启动服务
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

访问 http://127.0.0.1:8000/docs 查看 Swagger API 文档。

### 3. 前端启动

```bash
cd frontend
npm install
npm run dev
```

访问 http://localhost:5173，默认连接 `http://127.0.0.1:8000` 后端。

可通过环境变量自定义后端地址：

```bash
VITE_API_BASE_URL=http://your-backend:8000 npm run dev
```

### 4. 测试账号

运行 `seed_data.py` 后可用（密码均为 `123456`）：

| 角色 | 用户名 | 说明 |
|------|--------|------|
| 管理员 | admin | 可访问管理后台 |
| 学生 | student1 ~ student5 | 各有不同的评分和收藏数据 |

---

## 部署注意事项

1. **JWT 密钥**：生产环境务必修改 `.env` 中的 `JWT_SECRET_KEY`，使用 `secrets.token_urlsafe(32)` 生成
2. **CORS**：`main.py` 中 `allow_origins` 当前仅白名单本地开发地址，部署时需更新为实际域名
3. **静态文件**：`/images` 路径通过自定义端点提供，自动匹配扩展名；`/user-image` 通过 StaticFiles 挂载
4. **数据库连接池**：`app/core/database.py` 未显式配置池大小，高并发场景建议调整 `pool_size` 和 `max_overflow`
5. **相似度训练**：`train_similarity.py` 需定期离线运行以反映最新评分数据
6. **SQL 触发器**：`add_rating_triggers.sql` 需在数据库端手动执行，重建数据库时不要遗漏
7. **无 HTTPS 强制**：生产环境应在反向代理（Nginx/Caddy）层配置 TLS 终止
8. **无速率限制**：登录接口无暴力破解防护，生产环境建议接入 slowapi 或反向代理限流
