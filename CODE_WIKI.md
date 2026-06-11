# AI Generated Dashboard - Code Wiki

## 项目概述

**AI Generated Dashboard** 是一个现代化的全栈 Next.js 应用，利用 AI 分析和可视化任意数据库数据，将原始数据库数据转化为有价值的数据可视化面板，而不需要任何后端和前端代码。

- **版本**: 0.2.3
- **技术栈**: Next.js 16, TypeScript, Tailwind CSS, shadcn/ui, SQLite, knex.js, Vega-Lite, Zustand, Vercel AI SDK, Vitest, pnpm
- **支持数据库**: MySQL, PostgreSQL, SQLite

---

## 项目架构

```
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend (Next.js App Router)           │
├─────────────────────────────────────────────────────────────────┤
│  Pages & Components                                             │
│  ├── src/app/           - Next.js App Router 页面               │
│  │   ├── page.tsx       - 首页                                   │
│  │   ├── layout.tsx     - 根布局                                 │
│  │   └── actions/       - Server Actions (数据操作)              │
│  │       ├── dataSource.ts  - 数据源 CRUD                         │
│  │       ├── view.ts       - 视图 CRUD                           │
│  │       ├── aiConfig.ts   - AI 配置管理                         │
│  │       └── auth.ts       - 管理员认证                          │
│  │   └── api/chat/      - AI 对话 API 路由                       │
│  │       └── route.ts    - 流式对话接口                          │
│  │                                                              │
│  ├── src/components/    - React 组件                            │
│  │   ├── cards/         - 卡片组件                               │
│  │   │   ├── datasource/  - 数据源管理相关组件                    │
│  │   │   └── view/        - 视图相关组件                         │
│  │   ├── messages/      - AI 对话消息组件                        │
│  │   └── ui/            - shadcn/ui 基础组件                     │
│  │                                                              │
│  ├── src/lib/           - 核心库                                 │
│  │   ├── ai.ts          - AI 模型和工具创建                      │
│  │   ├── db.ts          - 数据库连接管理                         │
│  │   └── logger.ts      - 日志工具                              │
│  │                                                              │
│  ├── src/store/         - Zustand 状态管理                      │
│  │   └── useDataSourceStore.ts                                   │
│  │                                                              │
│  ├── src/hooks/         - 自定义 React Hooks                    │
│  │   └── useAdminAuth.ts  - 管理员认证 Hook                      │
│  │                                                              │
│  └── src/types/         - TypeScript 类型定义                    │
│      └── database.ts    - 数据库相关类型                         │
├─────────────────────────────────────────────────────────────────┤
│                         Backend (Meta Database)                  │
├─────────────────────────────────────────────────────────────────┤
│  SQLite (meta.db)                                                │
│  ├── data_sources 表    - 存储数据源连接信息                     │
│  ├── views 表          - 存储可视化视图配置                      │
│  └── ai_configs 表     - 存储 AI 模型配置                        │
└─────────────────────────────────────────────────────────────────┘
```

---

## 核心模块说明

### 1. 数据库层 (`src/lib/db.ts`)

负责管理元数据库（meta.db）和数据源数据库连接。

**主要函数**:

| 函数名 | 说明 |
|--------|------|
| `getMetaDbInstance()` | 获取元数据库单例（用于存储仪表盘配置） |
| `getMetaDb()` | 获取元数据库实例（保证已初始化） |
| `getDatasourceDbInstance(connectionInfo, dbType)` | 获取特定数据源的数据库实例，支持 sqlite/mysql/postgresql |
| `initDatabase()` | 初始化数据库表结构（data_sources, views, ai_configs） |

**数据库表结构**:

```sql
-- data_sources 表
CREATE TABLE data_sources (
  id INTEGER PRIMARY KEY,
  type TEXT NOT NULL,           -- sqlite, mysql, postgresql
  connection_info TEXT NOT NULL, -- JSON 格式的连接信息
  name TEXT NOT NULL,           -- 数据源别名
  database TEXT NOT NULL,       -- 数据库名称/路径
  table_count INTEGER DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- views 表
CREATE TABLE views (
  id INTEGER PRIMARY KEY,
  data_source_id INTEGER NOT NULL REFERENCES data_sources(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  description TEXT,
  query_sql TEXT NOT NULL,
  layout_w INTEGER DEFAULT 1,
  layout_h INTEGER DEFAULT 1,
  layout_order INTEGER DEFAULT 0,
  viz_config TEXT NOT NULL,    -- Vega-Lite JSON 配置
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- ai_configs 表
CREATE TABLE ai_configs (
  id INTEGER PRIMARY KEY,
  base_url TEXT NOT NULL,
  model_id TEXT NOT NULL,
  api_key TEXT NOT NULL,
  is_active BOOLEAN DEFAULT TRUE
);
```

---

### 2. AI 模块 (`src/lib/ai.ts`)

负责 AI 模型初始化和工具创建。

**主要函数**:

| 函数名 | 说明 |
|--------|------|
| `getModel(baseURL?, modelId?, apiKey?)` | 初始化 OpenRouter AI 模型 |
| `createTools(dbType, connectionInfo)` | 创建 AI 工具集（runSql, generateView） |

**AI 工具**:

1. **`runSql`**: 执行 SQL 查询获取数据
   - 输入: `{ sql: string }`
   - 返回: 查询结果或错误信息

2. **`generateView`**: 生成数据可视化视图配置
   - 输入: `{ title, description?, query_sql, viz_config, layout_w?, layout_h?, layout_order? }`
   - 返回: 验证后的视图配置
   - viz_config 必须是有效的 Vega-Lite JSON 格式，data 设为 `{ values: [] }`

---

### 3. Server Actions (`src/app/actions/`)

#### 3.1 数据源操作 (`dataSource.ts`)

| 函数名 | 说明 |
|--------|------|
| `getDataSource()` | 获取第一个/最新的数据源 |
| `addDataSource(payload)` | 添加新数据源（验证连接并统计表数量） |
| `getTables(id)` | 获取数据源中的所有表名 |
| `getTableSchemas(dataSourceId, tableNames)` | 获取指定表的 Schema（列名、类型） |
| `runSqlAction(dbType, connectionInfo, sql)` | 执行 SQL 语句 |
| `deleteDataSource(id)` | 删除数据源 |

#### 3.2 视图操作 (`view.ts`)

| 函数名 | 说明 |
|--------|------|
| `getViews(dataSourceId)` | 获取指定数据源的所有视图 |
| `saveView(viewData)` | 保存新视图 |
| `updateView(id, viewData)` | 更新视图配置 |
| `deleteView(id)` | 删除视图 |

#### 3.3 AI 配置操作 (`aiConfig.ts`)

| 函数名 | 说明 |
|--------|------|
| `getAIConfig(mask?)` | 获取 AI 配置（可选脱敏） |
| `saveAIConfig(payload)` | 保存 AI 配置 |

#### 3.4 认证操作 (`auth.ts`)

| 函数名 | 说明 |
|--------|------|
| `verifyAdminPassword(password)` | 验证管理员密码 |

---

### 4. API 路由 (`src/app/api/chat/route.ts`)

处理 AI 流式对话请求。

**端点**: `POST /api/chat`

**请求体**:
```typescript
{
  messages: UIMessage[],      // 对话消息历史
  selectedTables: string[],  // 选择的表名
  connection_info: string,    // 数据源连接信息 (JSON)
  dbType: string             // 数据库类型
}
```

**响应**: 流式 AI 消息响应

**系统提示词工作流程**:
1. 理解用户需求
2. 使用 `runSql` 工具探索数据
3. 使用 `generateView` 工具生成视图
4. 确认视图是否符合预期

---

### 5. 状态管理 (`src/store/useDataSourceStore.ts`)

使用 Zustand 管理全局状态。

```typescript
interface DataSourceState {
  currentDataSource: DataSource | null;  // 当前数据源
  aiConfig: AIConfig | null;             // AI 配置
  setCurrentDataSource: (ds: DataSource | null) => void;
  setAIConfig: (config: AIConfig | null) => void;
}
```

---

### 6. 关键组件

#### 6.1 页面组件

| 组件 | 文件 | 说明 |
|------|------|------|
| Home | `src/app/page.tsx` | 首页，整合所有功能模块 |

#### 6.2 导航组件

| 组件 | 文件 | 说明 |
|------|------|------|
| Navbar | `src/components/Navbar.tsx` | 顶部导航栏 |
| ModelSettings | `src/components/ModelSettings.tsx` | AI 模型设置对话框触发器 |

#### 6.3 数据源管理组件

| 组件 | 文件 | 说明 |
|------|------|------|
| DataSourceManager | `src/components/cards/datasource/DataSourceManager.tsx` | 数据源管理卡片 |
| DataSourceInfo | `src/components/cards/datasource/DataSourceInfo.tsx` | 数据源信息展示 |
| NoDataSourceFound | `src/components/cards/datasource/NoDataSourceFound.tsx` | 无数据源时显示 |
| AddDataSourceDialog | `src/components/cards/datasource/AddDataSourceDialog.tsx` | 添加数据源对话框 |
| AIConfigAlert | `src/components/cards/datasource/AIConfigAlert.tsx` | AI 未配置警告 |

#### 6.4 视图相关组件

| 组件 | 文件 | 说明 |
|------|------|------|
| ViewGrid | `src/components/cards/view/ViewGrid.tsx` | 视图网格容器 |
| ViewCard | `src/components/cards/view/ViewCard.tsx` | 单个视图卡片（含图表） |
| AddViewCard | `src/components/cards/view/AddViewCard.tsx` | 添加视图卡片/对话框 |
| ViewSettingsDialog | `src/components/cards/view/ViewSettingsDialog.tsx` | 视图设置对话框 |
| AIChatStep | `src/components/cards/view/steps/AIChatStep.tsx` | AI 对话步骤 |
| TableSelectionStep | `src/components/cards/view/steps/TableSelectionStep.tsx` | 表选择步骤 |

#### 6.5 AI 消息组件

| 组件 | 文件 | 说明 |
|------|------|------|
| GenerateViewPreview | `src/components/messages/GenerateViewPreview.tsx` | 生成的视图预览 |
| RunSqlMessage | `src/components/messages/RunSqlMessage.tsx` | SQL 执行结果展示 |
| ThinkingProcess | `src/components/messages/ThinkingProcess.tsx` | AI 思考过程展示 |
| SqlResultTable | `src/components/messages/SqlResultTable.tsx` | SQL 结果表格 |

#### 6.6 图表组件

| 组件 | 文件 | 说明 |
|------|------|------|
| VegaChart | `src/components/VegaChart.tsx` | Vega-Lite 图表封装 |

#### 6.7 认证组件

| 组件 | 文件 | 说明 |
|------|------|------|
| AdminPasswordDialog | `src/components/AdminPasswordDialog.tsx` | 管理员密码验证对话框 |
| SettingsDialog | `src/components/SettingsDialog.tsx` | 设置对话框 |

---

### 7. 自定义 Hooks

| Hook | 文件 | 说明 |
|------|------|------|
| useAdminAuth | `src/hooks/useAdminAuth.ts` | 管理管理员认证流程，支持密码本地缓存 |

---

## 依赖关系

```
├── next@16.1.6                    # React 框架
├── react@19.2.3                  # UI 库
├── @ai-sdk/react@3.0.118          # Vercel AI SDK (React 集成)
├── ai@6.0.111                     # Vercel AI SDK (核心)
├── @openrouter/ai-sdk-provider    # OpenRouter 模型提供商
├── vega-lite@6.4.2               # 图表规范
├── react-vega@8.0.0               # Vega React 组件
├── knex@3.1.0                     # SQL 查询构建器
├── better-sqlite3@12.6.2          # SQLite 驱动
├── mysql2@3.19.1                  # MySQL 驱动
├── pg@8.20.0                      # PostgreSQL 驱动
├── zustand@5.0.11                 # 状态管理
├── zod@3.25.76                    # 数据验证
├── react-hook-form@7.53.0         # 表单管理
├── @hookform/resolvers            # 表单验证解析器
├── consola@3.4.2                  # 日志工具
└── lucide-react@0.577.0           # 图标库
```

---

## 环境变量

| 变量名 | 必填 | 说明 | 默认值 |
|--------|------|------|--------|
| `ADMIN_PASSWORD` | 是 | 管理员登录密码 | `admin456` |
| `NEXT_PUBLIC_BASE_PATH` | 否 | 构建时路径前缀，如 `/dashboard` | 空 |

---

## 运行方式

### 开发环境

```bash
# 安装依赖
pnpm install

# 启动开发服务器
pnpm dev
# 访问 http://localhost:3000
```

### 生产构建

```bash
# 构建
pnpm build

# 启动生产服务器
pnpm start
```

### Docker 部署

```bash
# 构建镜像（自定义路径前缀）
docker build --build-arg NEXT_PUBLIC_BASE_PATH=/dashboard -t ai-generated-dashboard .

# 运行容器
docker run -p 3000:3000 \
  -e ADMIN_PASSWORD=your_secure_password \
  -v /path/to/sqlite.db:/app/data/db/sqlite.db:ro \
  ai-generated-dashboard
```

### Docker Compose

```yaml
version: '3'
services:
  app:
    image: wangyucode/ai-generated-dashboard
    ports:
      - 3000:3000
    environment:
      - ADMIN_PASSWORD=your_secure_password
    volumes:
      - <your_local_db_file_path>:/app/data/db/sqlite.db:ro
```

---

## 数据流

### 1. 添加数据源流程

```
用户输入数据源信息
    ↓
addDataSource() 验证连接
    ↓
统计表数量并存储到 meta.db
    ↓
更新 currentDataSource 状态
```

### 2. 创建视图流程

```
用户选择数据表
    ↓
AIChatStep 打开对话框
    ↓
用户发送分析需求
    ↓
/api/chat 流式响应
    ↓
AI 调用 runSql 工具查询数据
    ↓
AI 调用 generateView 生成可视化配置
    ↓
用户预览并保存视图
    ↓
saveView() 存储到 meta.db
```

### 3. 渲染视图流程

```
ViewCard 组件加载
    ↓
从 meta.db 获取视图配置
    ↓
runSqlAction() 执行查询获取数据
    ↓
VegaChart 组件渲染 Vega-Lite 图表
```

---

## 类型定义

### DataSource (`src/types/database.ts`)

```typescript
export interface DataSource {
  id: number;
  type: string;              // sqlite, mysql, postgresql
  connection_info: string;   // JSON string
  name: string;
  database: string;
  table_count: number;
  created_at: string;
}
```

### AIConfig (`src/app/actions/aiConfig.ts`)

```typescript
export interface AIConfig {
  id: number;
  base_url: string;
  model_id: string;
  api_key: string;
  is_active: boolean;
}
```

### View

```typescript
interface View {
  id: number;
  title: string;
  description?: string;
  query_sql: string;
  viz_config: string;       // Vega-Lite JSON string
  layout_w: number;
  layout_h: number;
  layout_order: number;
}
```

---

## 测试

```bash
# 运行测试
pnpm test

# 代码检查
pnpm lint

# 代码格式化
pnpm format
```

---

## 项目规范

1. **代码风格**: 保持简洁、可读、易维护，不做过度设计
2. **简写规则**: `if` 内仅单行代码时，使用单行简写，例如: `if(earlyReturn) return;`
3. **代码质量**: 所有代码需通过 `pnpm lint` 和 `pnpm test` 检查
