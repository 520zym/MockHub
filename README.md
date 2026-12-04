# MockHub

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Java](https://img.shields.io/badge/Java-8%2B-orange.svg)](https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.x-green.svg)](https://spring.io/projects/spring-boot)
[![Vue](https://img.shields.io/badge/Vue-3-brightgreen.svg)](https://vuejs.org/)
[![M8ven Score](https://m8ven.ai/badge/mcp/520zym-mockhub-sfyhn9?v=c29e8b5b89a328db34c4f16d73624edb)](https://m8ven.ai/mcp/520zym-mockhub-sfyhn9?s=readme)

内网接口模拟服务，支持 REST 和 SOAP 接口 Mock，提供现代化 Web 管理界面。

**单个 jar 文件即可运行，零外部依赖，专为离线内网环境设计。**

---

## 功能截图

| 登录 | 接口管理 |
|:---:|:---:|
| ![登录](screenshots/login.png) | ![接口管理](screenshots/api-list.png) |

| 团队管理 | 用户管理 |
|:---:|:---:|
| ![团队管理](screenshots/team-manage.png) | ![用户管理](screenshots/user-manage.png) |

| 日志 | 全局设置 · AI 供应商 |
|:---:|:---:|
| ![日志](screenshots/logs.png) | ![全局设置](screenshots/settings.png) |

| 动态变量 | AI 模型选择 |
|:---:|:---:|
| ![动态变量](screenshots/dynamic-variables.png) | ![模型选择](screenshots/ai-model-picker.png) |

| AI 助手 · 对话 | AI 助手 · 会话历史 |
|:---:|:---:|
| ![AI 助手](screenshots/ai-assistant.png) | ![会话历史](screenshots/ai-history.png) |

| MCP Server 配置 | MCP 多返回体确认 |
|:---:|:---:|
| ![MCP 配置](screenshots/mcp-settings.png) | ![MCP 确认](screenshots/mcp-confirm.png) |

---

## 功能特性

### 已实现

- [x] **REST Mock** -- 支持 GET / POST / PUT / DELETE / PATCH，自定义状态码、响应头、响应体
- [x] **SOAP Mock** -- 上传 WSDL 自动解析 Operation，每个 Operation 可独立配置多个返回体、条件规则和兜底响应
- [x] **团队隔离** -- 多团队独立管理接口，Mock 路径按团队标识隔离，互不干扰
- [x] **接口分组** -- 团队下可按业务维度建分组管理接口，支持拖拽排序，列表按分组筛选
- [x] **路径参数** -- 支持 `/api/user/{id}` 风格路径匹配，响应体中通过 `{{path.id}}` 引用参数值
- [x] **动态变量** -- 内置 `{{timestamp}}`、`{{uuid}}`、`{{date}}`、`{{datetime}}`、`{{random_int}}`；编辑器提供「插入变量」按钮和 `{{` 智能补全
- [x] **自定义动态变量** -- 团队级维护命名值集合，支持按分组组织；响应体 `{{pet}}` 从全部值随机挑、`{{pet.mammal}}` 从指定分组随机挑；解析失败 fail-fast 返回统一错误格式
- [x] **多返回体** -- 单个接口可配置多个响应体，支持切换活跃返回体
- [x] **多场景响应** -- 多个返回体可配置匹配条件（Query / JSON Body / Header / SOAP XML Body），命中即返回，未命中走无规则兜底
- [x] **随机返回** -- REST 接口及每个 SOAP Operation 可独立选择等概率随机模式，仅从启用的返回体中选择，无需配置条件与兜底
- [x] **文件服务器模拟** -- 免登录上传、固定 fileId 下载链接、Range 续传，以及按团队管理、检索、标签、统计、预览和批量删除
- [x] **接口描述** -- 支持富文本描述接口用途和说明
- [x] **Monaco Editor** -- 内置代码编辑器，JSON / XML / 纯文本语法高亮和格式化
- [x] **大文本支持** -- 响应体支持 5~6 MB 大文本
- [x] **WSDL 托管** -- 上传的 WSDL 文件可通过 Mock 地址 `?wsdl` 访问，`soap:address` 自动替换为实际地址
- [x] **全局响应头** -- 团队级别的公共响应头，接口级别可覆盖
- [x] **导入导出** -- 按团队导出接口定义（含标签），支持合并或覆盖两种导入模式
- [x] **操作日志 / 请求日志** -- 记录管理操作和 Mock 请求，支持按条数或天数自动清理
- [x] **权限控制** -- 超级管理员 / 团队管理员 / 普通成员 三级权限
- [x] **用户管理** -- 密码修改、超管重置密码
- [x] **CORS 支持** -- Mock 接口默认允许跨域，可通过参数关闭
- [x] **SQLite 存储** -- 嵌入式单文件数据库，无需安装，易于备份
- [x] **接口调用统计** -- 列表展示每个接口的命中次数和最近一次调用时间，识别僵尸 Mock 便于清理
- [x] **AI 生成响应体** -- 在返回体编辑器里根据接口信息生成 JSON / XML 示例，预览确认后写入
- [x] **AI 生成条件规则** -- 自然语言转成现有 conditions 结构，逐条勾选、字段校验
- [x] **AI 匹配诊断** -- 请求日志里重放命中链路，解释为什么命中 / 未命中
- [x] **对话助手** -- 右下角入口，支持统计问答、搜索接口、创建/修改接口草稿（确认卡片）与会话历史
- [x] **AI 供应商与模型** -- 12 个供应商入口（千问AI 内含按量计费 / Token Plan）、默认地址/模型、从 `/models` 实时拉取或手动输入；配置页可直达各平台工作台创建 API Key
- [x] **AI 会话历史** -- 会话持久化，可查看历史、继续对话，并恢复确认卡片状态
- [x] **MCP Server** -- Streamable HTTP JSON-RPC、Token、工具开关、多返回体草稿与修改接口
- [x] **旧版本自动升级** -- 1.4.6 起自动建表、补列、补索引，无需手工改数据库

### 使用体验

- [x] **批量操作** -- 列表多选后批量启用 / 禁用 / 删除 / 移动到分组，跨页选择保留
- [x] **自定义排序** -- 表头点击按修改时间 / 名称 / 路径升降序，状态持久化
- [x] **固定操作列** -- 启用开关与操作按钮固定右侧，横向滚动也始终可见
- [x] **侧边栏折叠** -- 顶栏左上角一键折叠 / 展开侧边栏，让出更多列表空间
- [x] **路径冲突预检** -- 编辑路径时实时校验，命中已存在接口立刻在输入框旁报警，避免提交后才报错
- [x] **未保存提示** -- 编辑页有未保存修改时关闭 / 切走 / 刷新均会拦截，二次确认后离开
- [x] **禁用状态可视化** -- 列表中禁用接口整行降透明度，hover 时恢复

### 计划中 (Roadmap)

- [ ] **Swagger / OpenAPI 导入** -- 从 Swagger JSON/YAML 一键导入接口定义，把"批量创建 Mock"的成本从 N 分钟压到 0 秒
- [ ] **复制为 curl** -- 列表行一键复制 curl 命令，前后端联调对齐请求零摩擦
- [x] **AI 辅助模块（可选）** -- 已在 1.4.6 落地生成、诊断、对话与修改接口能力，默认关闭；未配置时不影响离线使用
    - [x] 根据接口 path/method 生成响应体示例（REST JSON / SOAP XML）
    - [x] 自然语言描述自动转换为多场景匹配条件
    - [ ] cURL 命令一键转换为接口定义（规划中）
    - [x] MockHub MCP Server（Streamable HTTP + Token + 多返回体）

> 欢迎提交 [Issue](../../issues) 反馈需求或 Bug！

---

## AI 助手（Beta）

> 对应 Issue #6 的实现。默认关闭，超级管理员可在「全局设置 → AI 供应商」配置并开启。

### 能力

- **生成响应体**：返回体编辑器工具栏的「AI 生成」，根据接口名称、方法、路径与描述生成 JSON / XML，预览确认后插入。
- **生成条件规则**：响应规则工具条的「AI 生成规则」，把自然语言转成现有 `conditions` 结构；支持 Body / Query / Header 三类来源，不存在的字段会标黄并默认不勾选。
- **匹配诊断**：请求日志详情里的「解释这次匹配」，由服务端重放条件链路，模型只负责组织说明；模型失败时回退到模板。
- **对话助手**：右下角悬浮入口，支持查询近 7 天调用排行、搜索接口、创建接口草稿、修改已有接口的返回值，并可查看/继续历史会话；超管可选择「全部团队」。写操作只生成 `PENDING` 草稿，用户点「确认创建 / 确认修改」后才落库。
- **MCP Server**：把检索、统计、生成与草稿能力开放给 Claude / Cursor / Codex 等客户端；Token 鉴权、工具开关、写策略与 Web 确认页均可在「全局设置 → MCP Server」配置。

### 界面

| AI 供应商 | 模型选择 |
|:---:|:---:|
| ![AI 供应商](screenshots/settings.png) | ![模型选择](screenshots/ai-model-picker.png) |

| AI 助手 · 会话历史 | MCP 多返回体确认 |
|:---:|:---:|
| ![AI 助手](screenshots/ai-assistant.png) | ![MCP 确认](screenshots/mcp-confirm.png) |

### 配置

| 项 | 说明 |
| --- | --- |
| 供应商 | DeepSeek / Kimi / MiniMax / 智谱 GLM / 千问AI（按量计费 / Token Plan）/ 火山方舟 / 百度千帆 / 腾讯混元 / 硅基流动 / OpenAI / Ollama / 自定义；统一走 OpenAI 兼容协议 |
| Base URL | 选择供应商后自动填入默认地址，可修改；例如 DeepSeek `https://api.deepseek.com/v1`、千问AI `https://maas.qianwenaiapi.com/compatible-mode/v1` |
| 默认模型 | 每个供应商有内置推荐列表；也可从服务商 `/models` 实时拉取，或手动输入模型 ID |
| API Key | 仅保存在服务端并以 AES-GCM 密文落库；接口只返回掩码，支持替换与清除 |
| 能力开关 | 生成响应体 / 生成条件规则 / 解释匹配结果 / 创建、修改接口草稿 |
| 使用范围 | 所有成员（继承各自权限）或仅超级管理员 |

### 接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/ai/status` | 当前用户可见的 AI 状态与能力 |
| GET / PUT | `/api/ai/settings` | 读取 / 保存配置（仅超管） |
| GET | `/api/ai/providers` | 内置供应商预设与推荐模型（仅超管） |
| GET | `/api/ai/models` | 用已保存的 Key 从服务商拉取模型列表（仅超管） |
| POST | `/api/ai/settings/test` | 连通性测试（仅超管） |
| POST | `/api/ai/generate-response` | 生成响应体 |
| POST | `/api/ai/generate-conditions` | 生成条件规则 |
| POST | `/api/ai/explain-match` | 解释一次请求的命中链路 |
| POST | `/api/ai/chat` | 对话助手（可选 `conversationId` 继续会话） |
| GET | `/api/ai/conversations` | 当前用户的会话历史 |
| GET / DELETE | `/api/ai/conversations/{id}` | 会话详情 / 删除自己的会话 |
| POST | `/api/ai/actions/{id}/confirm` | 确认待确认操作 |
| POST | `/api/ai/actions/{id}/cancel` | 取消待确认操作 |
| GET / PUT | `/api/mcp/settings` | MCP 开关、写策略与工具开关（仅超管） |
| GET / POST | `/api/mcp/tokens` | MCP Token 列表 / 创建（仅超管，明文只返回一次） |
| DELETE | `/api/mcp/tokens/{id}` | 撤销 MCP Token（仅超管） |
| POST | `/mcp` | MCP Streamable HTTP JSON-RPC 端点（Bearer Token） |

### 安全与边界

- AI 访问继承当前登录用户权限，团队数据保持隔离；生成与对话均校验 `teamId`。
- 写操作采用两阶段流程：模型只产出草稿，服务端确认时重新校验权限与路径冲突，并写入操作日志；修改已有接口只更新指定返回体，不改路径、方法、条件与文件元数据。
- API Key 不返回前端、不写入日志，并以 AES-GCM 密文存储；加密密钥来自 `MOCKHUB_AI_KEY_SECRET` 或 `data/.ai-key`，备份数据库时请一并备份该文件。
- 模型列表只在选择时使用，不落库；`/models` 不可用或返回非对话模型时，用内置推荐或手动输入兜底。
- 请求日志与诊断只使用服务端重放的条件评估结果，模型不参与命中判定。
- 条件来源支持 `BODY / QUERY / HEADER`；Header 名称不区分大小写。
- MCP 写操作默认走「草稿 + Web 确认」；`apply_api_draft` 与直接写入模式默认关闭。
- MCP 端点仅支持 Streamable HTTP 的 JSON 响应，不提供 stdio 或旧版 HTTP+SSE。

---

### MCP 工具

| 工具 | 说明 |
| --- | --- |
| `mockhub.search_apis` | 按关键字搜索当前用户可见接口 |
| `mockhub.get_api_detail` | 读取接口、返回体与条件规则 |
| `mockhub.get_api_stats` | 查询窗口内调用总览与 Top 接口 |
| `mockhub.create_api_draft` | 创建接口草稿，支持 `responses` 多返回体与条件规则；返回 `actionId` 与 `confirmUrl` |
| `mockhub.update_api_draft` | 修改已有接口，支持整体替换 `responses` 或 `addResponses` 追加返回体 |
| `mockhub.apply_api_draft` | 应用草稿（仅在 DIRECT 写策略且工具开启时可用） |
| `mockhub.generate_response_body` | 生成 JSON / XML 响应体 |
| `mockhub.generate_conditions` | 生成 Body / Query / Header 条件 |
| `mockhub.explain_match_result` | 解释一次请求的命中链路 |

客户端配置示例（Cursor / Claude Desktop 的 `mcpServers` 片段）：

```json
{
  "mcpServers": {
    "mockhub": {
      "url": "http://<host>:18080/mcp",
      "headers": { "Authorization": "Bearer mhk_xxxxxxxx" }
    }
  }
}
```

---

### 旧版本升级

从任意历史版本升级到 2026.11.22 时，**不需要手工修改数据库**：停止服务、备份 `data/`、替换 jar 后启动即可。启动时会自动创建新增表，并逐列补齐旧库可能缺失的字段（如 `vendor`、`conditions`、`scenarios`、`tool_update_api_draft` 等），已有数据保持不变。

> 备份时请同时保留 `data/.ai-key`，否则已保存的 AI API Key 无法解密。

---

## 环境要求

- **Java 8** 或更高版本（推荐 Java 8，已严格兼容）
- Windows / Linux / macOS 均可运行

---

## 快速开始

### 1. 下载

从 [Release](../../releases) 页面下载最新版本的压缩包，解压即可使用。

压缩包内包含：

```
mockhub-x.x.x/
├── mockhub-x.x.x.jar    # 可执行文件
├── mockhub.sh            # Linux / macOS 管理脚本
└── mockhub.bat           # Windows 管理脚本
```

### 2. 运行

**直接运行：**

```bash
java -jar mockhub-x.x.x.jar
```

**使用管理脚本：**

```bash
# Linux / macOS
chmod +x mockhub.sh
./mockhub.sh start

# Windows
mockhub.bat start
```

管理脚本支持 `start`、`stop`、`restart`、`status` 命令，无参数时显示交互菜单。

首次启动会自动创建 `data/` 目录和 SQLite 数据库，并初始化默认管理员账号。

### 3. 访问

浏览器打开 `http://localhost:18080`，使用默认账号登录：

- 用户名：`admin`
- 密码：`admin123`

> 首次登录会强制要求修改密码。

### 4. 使用 Mock

创建接口后，Mock 地址格式为：

```
http://{host}:{port}/mock/{teamIdentifier}/your/api/path
```

例如团队标识为 `FE`，配置了 `GET /api/user/info`，则 Mock 地址为：

```
GET http://localhost:18080/mock/FE/api/user/info
```

SOAP 接口上传 WSDL 后，每个 Operation 可独立配置多个返回体。启用多个返回体时，带规则的返回体会按顺序匹配请求，未命中时返回无规则兜底返回体；SOAP Body 条件支持按 XML 元素路径匹配，例如：

```
GetUserRequest.userId == u-1001
```

在 SOAP 返回体的响应规则中选择 Body，点击“粘贴示例”导入 XML，即可搜索字段并点击生成条件。自动生成的路径包含根元素并忽略命名空间前缀，如 `Envelope.Body.GetUserRequest.userId`，沿用现有 `BODY` 条件格式。规则保存后可重新编辑；Query 条件仍可与 Body 条件组合使用。

XML 示例树目前只生成元素文本条件，不生成属性或同名兄弟元素的索引条件；遇到同名兄弟元素、元素名含点号、DOCTYPE 或 XML 格式错误时会提示原因，不导入有歧义的路径。

WSDL 托管地址为：

```
GET http://localhost:18080/mock/FE/soap/user-service?wsdl
```

---

## 文件服务器与随机返回

### 文件服务器模拟

登录后进入侧栏“文件服务器”，可上传文件、按 fileId/文件名/别名检索、按标签筛选、修改别名与标签、查看详情或批量删除。文件归属团队：成员可浏览和上传，团队管理员与超级管理员可修改和删除。

测试程序无需登录，按已存在的团队标识上传：

```bash
curl -F 'file=@./example.pdf' http://localhost:18080/file-server/FE/upload
```

成功响应仍使用 `{code:0,msg:"success",data:{...}}`，`data` 包含 `fileId`、`downloadUrl`、`fileName`、`size`、`uploadedAt` 等字段。下载路径固定为 `/files/{fileId}`，改别名/标签不会改变链接。默认持链接即可下载；匿名上传仅用于可信内网模拟环境。

```bash
# 下载或从本地已有长度续传
curl -C - -o example.pdf http://localhost:18080/files/返回的fileId
# 指定单段字节范围
curl -H 'Range: bytes=0-1023' http://localhost:18080/files/返回的fileId
```

支持 `GET/HEAD`、单段 Range（206/416）、ETag、Last-Modified、If-Range 和条件请求；多段 Range 忽略并返回完整 200。删除后新请求立即返回 404，已经开始的传输可能继续完成。物理文件因占用删除失败时会后台重试。

下载次数按实际开始写出内容的公开 GET 请求累计，续传的每次分段请求分别计数；传输量按应用成功写入响应流的内容字节累计，不等同客户端已收到字节数。HEAD、304、404、416 和文本/Office 管理预览不计数；通过下载流进行的 PDF/音视频/图片预览会计数。

支持 TXT/日志/JSON/XML/HTML、Excel（xls/xlsx）、Word（doc/docx）基础内容预览，PDF/图片/音视频使用浏览器原生能力（具体编码受浏览器支持限制）。HTML 使用 sandbox 与 CSP 禁止脚本和外链资源，SVG 显示源码。Office 预览不是完整排版还原；最多 20MB、Excel 前 10 个工作表/200 行/50 列、总文本 20 万字符，超限提示截断或下载。普通文本超过 2MB 时建议下载。

管理接口均需要登录：`GET /api/files`、`POST /api/files/upload?teamId=...`、`GET/PUT/DELETE /api/files/{fileId}`、`GET /api/files/{fileId}/preview`、`POST /api/files/batch-delete`（请求体 `{"fileIds":["..."]}`）。元数据更新请求体为 `{"alias":"别名","tags":["标签"]}`。

文件存储在 `data.path/file-server`，元数据在同一 SQLite 数据库的新表中，独立于已有 Mock 响应文件及其孤儿清理。备份时应同时保存数据库和文件目录。有文件的团队需先清理文件再删除团队。

默认文件上传上限 100MB。`file-server.max-size-bytes` 与 `spring.servlet.multipart.max-file-size/max-request-size` 应配套调整；既有 Mock 响应文件仍受自身 10MB 服务限制。反向代理部署可设置 `--file-server.public-base-url=https://host/前缀` 生成外部可访问链接，并同步配置代理上传大小与超时。公开文件接口的跨域开关沿用 `mock.cors.enabled`。

### 多返回体的随机模式

在返回体面板选择“等概率随机”：无需条件或默认兜底，每次从当前 REST 接口或 SOAP Operation 的启用响应中随机选择一个；单个启用响应始终返回该项。已配置条件保留但不参与随机选择，切回“条件匹配”后恢复原校验。随机不保证轮流出现或少量请求中次数相同。

随机模式保存时至少需要一个启用的返回体；若运行时配置异常导致没有可选响应，返回明确的 500 错误。

REST 模式使用 `responseMode` 字段，SOAP 使用 `soapConfig.operations[].responseMode`，取值为 `CONDITION` / `RANDOM`。旧数据和未指定模式默认 `CONDITION`；复制、导入导出保留模式。数据库启动时幂等升级到 v5。

## 启动参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--server.port` | `18080` | 服务端口 |
| `--data.path` | `./data` | 数据目录路径（SQLite 数据库、WSDL 文件） |
| `--log.retain.mode` | `count` | 日志保留模式：`count`（按条数）或 `days`（按天数） |
| `--log.retain.count` | `1000` | `count` 模式下保留的最大条数 |
| `--log.retain.days` | `30` | `days` 模式下保留的天数 |
| `--mock.cors.enabled` | `true` | Mock 接口是否允许跨域 |

示例：

```bash
java -jar mockhub-2026.11.22.jar \
  --server.port=9090 \
  --data.path=D:/mockhub/data \
  --log.retain.mode=days \
  --log.retain.days=7
```

---

## 开发者指南

### 技术栈

| 层 | 技术 |
|----|------|
| 后端 | Java 8 + Spring Boot 2.7.x + Spring Security + Apache CXF 3.x |
| 数据库 | SQLite（嵌入式，WAL 模式） |
| 前端 | Vue 3 + Vite + Element Plus + Monaco Editor |
| 认证 | JWT（启动时随机密钥，重启后旧 Token 自动失效） |

### 本地开发

```bash
# 启动后端（项目根目录）
mvn spring-boot:run

# 启动前端（另开终端）
cd frontend
npm install
npm run dev
```

前端开发服务器默认运行在 `http://localhost:5173`，API 请求会代理到后端 `http://localhost:18080`。

### 生产构建

```bash
# 1. 构建前端（产物输出到 src/main/resources/static）
cd frontend
npm run build

# 2. 打包 fat jar
cd ..
mvn clean package -DskipTests
```

构建产物：`target/mockhub-{version}.jar`

---

## 注册为 Windows 服务

使用 [WinSW](https://github.com/winsw/winsw) 可将 MockHub 注册为 Windows 服务，实现开机自启动。

1. 下载 `WinSW-x64.exe`，重命名为 `mockhub-service.exe`，放到 jar 同级目录

2. 在同级目录创建 `mockhub-service.xml`：

```xml
<service>
  <id>MockHub</id>
  <name>MockHub</name>
  <description>MockHub 接口模拟服务</description>
  <executable>java</executable>
  <arguments>-jar mockhub-2026.11.22.jar --server.port=18080 --data.path=./data</arguments>
  <workingdirectory>%BASE%</workingdirectory>
  <logpath>%BASE%\logs</logpath>
  <log mode="roll-by-size">
    <sizeThreshold>10240</sizeThreshold>
    <keepFiles>3</keepFiles>
  </log>
</service>
```

3. 以管理员身份运行：

```bash
mockhub-service.exe install   # 安装服务
mockhub-service.exe start     # 启动服务
mockhub-service.exe status    # 查看状态
mockhub-service.exe stop      # 停止服务
mockhub-service.exe uninstall # 卸载服务
```

---

## 数据备份

所有数据存储在 `data/` 目录下，定期备份该目录即可：

- `mockhub.db` -- 全部业务数据（用户、团队、接口定义、日志等）
- `wsdl/` -- 上传的 WSDL 文件

> 建议在服务停止时备份，或利用 SQLite 的 WAL 模式特性在运行时安全复制。

---

## 开源协议

[MIT License](LICENSE)