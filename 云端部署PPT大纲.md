# 云端部署 PPT 大纲

## 基于阿里云 ECS Windows Server + 零依赖 Node.js HTTP 服务

---

### Slide 1 — 封面

**标题**：论文查询助手 — 云端部署方案

**副标题**：基于阿里云 ECS Windows Server 与零依赖 Node.js HTTP 服务

**信息**：端口 5007 · 公网 IP 120.26.255.32 · 2026-07

---

### Slide 2 — 部署架构总览

```
┌──────────────────────────────────────────┐
│               互联网用户                   │
│        http://120.26.255.32:5007         │
└──────────────────┬───────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────┐
│        阿里云安全组（入站规则）              │
│     TCP 5003 · TCP 5007 · 来源 0.0.0.0/0 │
└──────────────────┬───────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────┐
│    阿里云 ECS Windows Server              │
│     ┌─────────────────────────────────┐  │
│     │  node.exe (零依赖)               │  │
│     │  ├─ server.js        → :5003    │  │
│     │  └─ server_5007.js   → :5007    │  │
│     │      ├ 静态文件服务               │  │
│     │      └ API 代理转发               │  │
│     └─────────────────────────────────┘  │
│     ┌─────────────────────────────────┐  │
│     │  Windows 计划任务 (schtasks)      │  │
│     │  └ 开机自启 · 进程保活            │  │
│     └─────────────────────────────────┘  │
└──────────────────────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────┐
│           外部依赖                        │
│  ┌─────────────────┐ ┌────────────────┐ │
│  │ 阿里云 ECS       │ │ Dify Cloud API │ │
│  │ (Web 托管)      │ │ (AI 工作流)    │ │
│  └─────────────────┘ └────────────────┘ │
└──────────────────────────────────────────┘
```

**要点**：
- 用户直接访问公网 IP，经安全组过滤进入服务器
- Node.js 单一进程同时处理静态文件 + API 代理
- 计划任务保证进程异常退出后自动恢复

---

### Slide 3 — 基础设施选型

**为什么选阿里云 ECS？**

| 维度 | 说明 |
|------|------|
| 国内访问延迟 | < 50ms，优于海外云平台 |
| 学生免费额度 | 试用期内 CPU/内存免费，仅收少量磁盘费 |
| 灵活性 | 完全控制 OS 和运行环境，无平台锁定 |
| Windows 支持 | 协作者可用远程桌面管理 |

**服务器规格**：

| 项目 | 配置 |
|------|------|
| 实例类型 | 2vCPU / 2GB RAM |
| 系统 | Windows Server 2019/2022 |
| 磁盘 | 40GB 高效云盘 |
| 公网 IP | 120.26.255.32（弹性 IP） |

---

### Slide 4 — 为什么用零依赖 Node.js？

**对比**：

| 方案 | 优点 | 缺点 |
|------|------|------|
| **Node.js 零依赖（本方案）** | 仅用 `http`/`https`/`fs`/`path`/`url` 内置模块；无需 npm install；node.exe 单文件部署 | 功能精简，仅做静态服务+代理 |
| Nginx 反向代理 | 高性能、成熟稳定 | 需安装配置，Windows 版维护不便 |
| IIS | Windows 原生 | 配置复杂，不适合轻量服务 |
| Docker | 环境隔离好 | Windows Docker 资源开销大 |

**结论**：对于本项目（单页面静态文件 + 单一 API 代理），Node.js 零依赖方案是最轻量、最易维护的选择。

---

### Slide 5 — 部署流程总览（6 步）

```
Step 1 ──→ Step 2 ──→ Step 3 ──→ Step 4 ──→ Step 5 ──→ Step 6
本地构建    SFTP上传   服务脚本     计划任务    防火墙      验证
                                 +安全组
```

| 步骤 | 耗时 | 工具 |
|:---:|:---:|------|
| 1. 本地构建 | 30s | Vite (`npm run build`) |
| 2. SFTP 上传 | 10s | Python + paramiko |
| 3. 服务脚本 | 5min | Node.js 编写 server.js |
| 4. 计划任务 | 2min | `schtasks` 命令行 |
| 5. 防火墙+安全组 | 5min | `netsh` + 阿里云控制台 |
| 6. 验证 | 2min | `netstat` + `curl` + 浏览器 |

---

### Slide 6 — Step 1: 本地构建

```bash
# 安装依赖（仅首次）
npm install

# TypeScript 编译 + Vite 打包
npm run build
```

**构建产物**：

```
dist/
├── index.html                         → 入口 HTML（~0.5KB）
└── assets/
    ├── index-XXXXXXXX.js              → React 应用（~370KB gzipped）
    └── index-XXXXXXXX.css             → 样式含深色模式（~28KB）
```

**关键点**：
- Vite 自动为 JS/CSS 生成内容哈希文件名，天然支持缓存更新
- 所有代码打包为 2 个文件 + 1 个 HTML，零运行时依赖

---

### Slide 7 — Step 2: SFTP 上传

**使用 Python + paramiko 自动上传**：

```python
import paramiko, os

ssh = paramiko.SSHClient()
ssh.connect('120.26.255.32', username='Administrator', password='xxx')
sftp = ssh.open_sftp()

# 递归上传 dist/ 到服务器
for root, dirs, files in os.walk('dist'):
    for f in files:
        local = os.path.join(root, f)
        remote = f"C:/arxiv_paper_search/{os.path.relpath(local, 'dist')}"
        sftp.put(local, remote)

sftp.close()
```

**服务器目录结构**：

```
C:\arxiv_paper_search\
├── node.exe               ← Node.js 便携版（单文件）
├── server.js              ← 端口 5003 服务脚本
├── server_5007.js         ← 端口 5007 服务脚本
├── index.html             ← 静态文件
└── assets\
    ├── index-XXXXXXXX.js
    └── index-XXXXXXXX.css
```

---

### Slide 8 — Step 3: 服务脚本 server.js

**核心代码结构**：

```javascript
const http  = require('http');   // HTTP 服务
const https = require('https');  // 代理转发（连接 Dify API）
const fs    = require('fs');     // 读取静态文件
const path  = require('path');   // 路径拼接
const url   = require('url');    // URL 解析

// ↓ 全部是 Node.js 内置模块，零外部依赖
```

**路由逻辑**：

```
请求进入
  ├── pathname.startsWith('/api/dify/') ？
  │   ├── YES → HTTPS 代理转发到 api.dify.ai
  │   └── NO  → 静态文件服务（SPA fallback）
```

---

### Slide 9 — 路由 1: API 代理转发

```javascript
if (p.startsWith('/api/dify/')) {

  // 路径转换: /api/dify/workflows/run → /v1/workflows/run
  const target = p.replace('/api/dify', '/v1');

  // 查询参数: url.parse().search 可能为 null，必须兜底
  const qs = url.parse(req.url).search || '';  // ← 关键修复

  // 发起 HTTPS 请求到 Dify Cloud
  const proxy = https.request({
    hostname: 'api.dify.ai',
    path: target + qs,
    method: req.method,
    headers: {
      'Authorization': req.headers.authorization || '',
      'Content-Type': req.headers['content-type'] || 'application/json'
    }
  }, (resp) => {
    res.writeHead(resp.statusCode, resp.headers);
    resp.pipe(res);  // 流式透传响应
  });

  // 透传请求体
  if (req.method === 'POST') req.pipe(proxy);
  else proxy.end();
}
```

**代理链路**：

```
浏览器 → localhost:5173 → Vite 代理 → api.dify.ai (开发环境)
浏览器 → 120.26.255.32:5007 → Node.js 代理 → api.dify.ai (生产环境)
```

---

### Slide 10 — 路由 2: 静态文件 + SPA Fallback

```javascript
// 默认路径 → index.html
let fp = path.join(STATIC, p === '/' ? 'index.html' : p);

fs.readFile(fp, (err, data) => {
  if (err) {
    // 文件不存在 → fallback 到 index.html（SPA 路由）
    fs.readFile(path.join(STATIC, 'index.html'), (e, d) => {
      res.writeHead(200, { 'Content-Type': 'text/html' });
      res.end(d);
    });
    return;
  }
  // 正常返回文件
  res.writeHead(200, {
    'Content-Type': mime[path.extname(fp)] || 'text/plain'
  });
  res.end(data);
});
```

**MIME 映射**：

```javascript
const mime = {
  '.html': 'text/html', '.js': 'text/javascript',
  '.css': 'text/css', '.svg': 'image/svg+xml',
  '.png': 'image/png', '.json': 'application/json'
};
```

**启动**：

```javascript
const PORT = 5007;
http.createServer((req, res) => { ... })
    .listen(PORT, () => console.log('Server running on port ' + PORT));
```

---

### Slide 11 — Step 4: 计划任务保活

**为什么用 schtasks？**

| 方案 | 问题 |
|------|------|
| `start /B node.exe server.js` | SSH 断开后进程被杀死 |
| `sc create` (Windows 服务) | Node.js 非 Windows 服务程序，需额外包装 |
| **schtasks 计划任务** ✅ | 系统级管理，开机自启，稳定可靠 |

**创建任务**：

```cmd
schtasks /create /tn PaperSearch5007
  /tr "C:\arxiv_paper_search\node.exe C:\arxiv_paper_search\server_5007.js"
  /sc once /st 00:00
  /ru Administrator /rp <password>
  /f
```

**参数说明**：

| 参数 | 含义 |
|------|------|
| `/tn` | 任务名称 |
| `/tr` | 执行命令（node.exe + server 路径） |
| `/sc once` | 单次触发模式 |
| `/st 00:00` | 触发时间（配合 `/sc once` 可随时手动启动） |
| `/ru /rp` | 运行账户和密码 |
| `/f` | 强制创建（覆盖已存在的同名任务） |

**日常管理**：

```cmd
schtasks /run   /tn PaperSearch5007    # 启动任务
schtasks /end   /tn PaperSearch5007    # 停止任务
schtasks /query /tn PaperSearch5007    # 查看状态
schtasks /delete /tn PaperSearch5007 /f # 删除任务
```

---

### Slide 12 — Step 5: 防火墙与安全组

**第一层：Windows 防火墙**

```cmd
netsh advfirewall firewall add rule
  name="Search5007"
  dir=in action=allow
  protocol=TCP
  localport=5007
```

**第二层：阿里云安全组**

阿里云控制台 → ECS 实例 → 安全组 → 配置规则 → 添加入站规则：

| 端口 | 协议 | 来源 | 用途 |
|:---:|------|------|------|
| 5003 | TCP | 0.0.0.0/0 | 旧版论文查询助手 |
| 5007 | TCP | 0.0.0.0/0 | 新版论文查询助手 |
| 3389 | TCP | 限制来源 IP | 远程桌面管理 |

**两层防护的意义**：安全组控制云层面访问，Windows 防火墙控制 OS 层面访问，双重保障。

---

### Slide 13 — Step 6: 验证部署

**① 检查端口监听**：

```powershell
netstat -ano | findstr :5007
```
预期输出：
```
TCP    0.0.0.0:5007    0.0.0.0:0    LISTENING    <PID>
```

**② 本地 HTTP 测试**：

```powershell
Invoke-WebRequest http://localhost:5007/ -UseBasicParsing
```
预期：`StatusCode : 200`

**③ 外网浏览器测试**：

浏览器打开 `http://120.26.255.32:5007`，预期看到论文查询助手页面。

**④ 功能验证**：

- 页面正常加载（HTML + JS + CSS 完整）
- 输入 API Key → 搜索 → 返回结果
- 深色模式切换正常
- 论文选择器、收藏、BibTeX 功能正常

---

### Slide 14 — 部署中遇到的关键问题与修复

| # | 问题 | 现象 | 根因 | 修复方案 |
|:---:|------|------|------|------|
| 1 | **API 404** | 所有搜索返回 404 | `url.parse().search` 为 `null` 时拼接成 `/v1/workflows/runnull` | 改为 `url.parse(req.url).search \|\| ''` |
| 2 | **端口 5002 被占用** | 服务无法启动 | Windows 系统服务 `nidmsrv.exe` 占用 5002 | 切换至 5003 端口 |
| 3 | **SSH 启动进程失败** | `start /B` 后进程消失 | Paramiko SSH 通道关闭后子进程被终止 | 改用 `schtasks` 计划任务 |
| 4 | **频繁 502/504** | Dify 返回超时错误 | ArXiv API 偶发响应慢 | 前端 8s 重试 + 代理超时增至 300s |
| 5 | **安全组漏配** | 外网无法访问 | 新端口未在阿里云安全组中放行 | 每次新增端口需同步添加 |

---

### Slide 15 — 多版本并行策略

**当前服务器同时运行两个版本**：

```
Port 5003 → server.js          → 旧版（WL1 功能）
Port 5007 → server_5007.js     → 新版（全部功能）
```

**优势**：

| 优势 | 说明 |
|------|------|
| 零停机升级 | 新版部署在 5007，旧版 5003 不受影响 |
| 快速回滚 | 新版出问题直接切回旧端口 |
| AB 测试 | 可邀请用户对比新旧版本体验 |
| 独立运维 | 两个服务各自计划任务管理，互不干扰 |

---

### Slide 16 — 部署脚本化

**Python 一键部署脚本**（`deploy.py`）：

```python
# 1. 停止旧服务
ssh.exec_command('schtasks /delete /tn PaperSearch5007 /f')
ssh.exec_command('taskkill /F /IM node.exe')

# 2. SFTP 上传构建产物
sftp = ssh.open_sftp()
for f in dist_files:
    sftp.put(local_path, remote_path)

# 3. 防火墙放行
ssh.exec_command('netsh advfirewall firewall add rule ...')

# 4. 创建并启动计划任务
ssh.exec_command('schtasks /create /tn PaperSearch5007 ...')
ssh.exec_command('schtasks /run /tn PaperSearch5007')

# 5. 验证
result = ssh.exec_command('netstat -ano | findstr :5007')
```

**完整部署耗时**：< 1 分钟（含上传 + 服务重启）

---

### Slide 17 — 运维监控清单

| 监控项 | 命令 | 正常状态 |
|--------|------|------|
| 端口监听 | `netstat -ano \| findstr :5007` | `LISTENING` |
| HTTP 响应 | `curl http://localhost:5007/` | `200` |
| 任务状态 | `schtasks /query /tn PaperSearch5007` | `Running` |
| 磁盘空间 | `dir C:\arxiv_paper_search` | > 1GB 剩余 |

**故障恢复流程**：

```
发现问题 → 检查端口 → 重启任务
                      ↓ 仍不通
              检查防火墙 + 安全组
                      ↓ 仍不通
              检查 Dify API 连通性
                      ↓
              查看 Node.js 错误日志
```

---

### Slide 18 — 总结

**部署方案核心特点**：

| 特点 | 说明 |
|------|------|
| 🪶 **零依赖** | Node.js 仅用内置模块，无需 npm install |
| 🔒 **双防火墙** | Windows 防火墙 + 阿里云安全组 |
| 🔄 **自动保活** | schtasks 计划任务管理进程生命周期 |
| 📦 **一键部署** | Python 脚本自动化 SFTP + 重启 |
| 🔀 **双端口** | 5003/5007 并行，支持灰度发布 |

**访问地址**：

> 🌐 http://120.26.255.32:5007

---

**PPT 制作建议**：
- Slide 2（架构图）适合用 SmartArt 或手绘框图
- Slide 9-10（代码）可直接截图 IDE 中的代码，配合高亮
- Slide 13（验证）可截图浏览器控制台或终端
- Slide 14（问题修复）用红色/绿色对比呈现
