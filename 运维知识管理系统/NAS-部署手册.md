# FRP 内网穿透 NAS 文件云盘部署手册

> **面向读者**：现场部署工程师  
> **文档版本**：v1.0 — 2026-06-21  
> **适用场景**：阿里云 ECS（Windows Server）\+ 威联通（QNAP）NAS，公网 → FRP → NAS SFTP 文件云盘方案

---

## 目录

1. [架构概述](#1-架构概述)
2. [前提条件](#2-前提条件)
3. [ECS 侧部署（frps 服务端）](#3-ecs-侧部署frps-服务端)
4. [QNAP NAS 侧部署（frpc 客户端）](#4-qnap-nas-侧部署frpc-客户端)
5. [多团队扩展](#5-多团队扩展)
6. [Spring Boot 应用部署](#6-spring-boot-应用部署)
7. [端到端验证](#7-端到端验证)
8. [性能说明](#8-性能说明)
9. [常见问题排查](#9-常见问题排查)
10. [附录](#10-附录)

---

## 1. 架构概述

```
┌────────────┐        ┌──────────────────┐        ┌───────────────┐
│  用户浏览器 │  ---→  │ 阿里云 ECS        │  ---→ │ 威联通 NAS     │
│            │        │ (Windows Server) │        │ (Container    │
│            │        │                  │        │  Station)     │
│            │        │  Spring Boot App │        │               │
│            │        │       ↓          │  TLS   │   frpc        │
│            │        │   JSch SFTP      │  隧道  │   ↓           │
│            │        │       ↓          │  ←---→ │  SSH (22)     │
│            │        │  frps :7000      │        │               │
└────────────┘        └──────────────────┘        └───────────────┘
                              │
                       阿里云安全组放行:
                       7000 (frp 控制)
                       6001-6xxx (各NAS数据端口)
                       8080 (应用端口)
```

**数据流**：用户 → 应用 API → JSch → `127.0.0.1:6xxx` → frps 转发 → TLS 隧道 → frpc → NAS `127.0.0.1:22`

**关键端口区分**：

| 端口 | 用途 | 说明 |
|------|------|------|
| 7000 | frp 控制通道 | frpc ↔ frps 通信，所有 NAS 共用 |
| 6001, 6002… | 数据通道 | 每个 NAS 独享，映射到 NAS 的 SSH 22 |

---

## 2. 前提条件

### 2.1 ECS 侧

- [ ] 阿里云 ECS（Windows Server）已开通，有固定公网 IP
- [ ] 已安装 Java 运行环境（JDK 17+）
- [ ] 已安装 MySQL（或其他关系型数据库）
- [ ] 阿里云安全组可自由添加规则

### 2.2 用户现场（NAS 所在的局域网）

- [ ] 威联通（QNAP）NAS 已安装 Container Station
- [ ] 局域网可出站访问外网 TCP 7000 端口
  - **验证方法**：浏览器访问 `http://portquiz.net:7000`，显示 "reached" 即为可达
  - 若 7000 不通，改用 443（需同步修改 frps 和 frpc 配置）
- [ ] NAS 上已创建专用 SFTP 用户（或已知 admin 凭据）

### 2.3 工具准备

- [ ] 下载 frp Windows 版（推荐 `frp_0.68.1_windows_amd64.zip`）：https://github.com/fatedier/frp/releases
- [ ] 下载 NSSM（用于注册 Windows 服务）：https://nssm.cc/download
- [ ] OpenSSL（Windows 版，用于生成 TLS 证书）

---

## 3. ECS 侧部署（frps 服务端）(留存记录用，仅NAS侧扩容业务不需要)

> **执行位置**：阿里云 ECS Windows Server，远程桌面登录

### 3.1 安装 frps

```powershell
# 1. 创建目录
mkdir C:\frp

# 2. 将下载的 frp_0.68.1_windows_amd64.zip 解压到 C:\frp
确保 C:\frp\frps.exe 存在
```

### 3.2 生成 TLS 证书

以管理员身份打开 PowerShell （需提前下载openssl）：

```powershell
cd C:\frp

# 生成自签名证书（有效期 10 年）
openssl req -x509 -newkey rsa:4096 -keyout server.key -out server.crt -days 3650 -nodes -subj "/CN=frp"

# 确认文件已生成
dir server.*
```

### 3.3 配置 frps.toml

将 `/部署资源/frp_0.68.1_windows_amd64.zip` 中的 `frps.toml` 放到 `C:\frp\` 下，并改成下述配置：

```toml
bindPort = 7000

# 强密码，推荐 32 位以上随机字符串。可在powershell中运行下列命令获得:
# -join ((48..57) + (65..90) + (97..122) | Get-Random -Count 32 | ForEach-Object {[char]$_})
auth.token = "rd9Svh0JaPDLubK1ofbXjeKHzeNy5ORF"

# 强制 TLS 加密
transport.tls.force = true
transport.tls.certFile = "C:\\frp\\server.crt"
transport.tls.keyFile = "C:\\frp\\server.key"
```

> ⚠️ `auth.token` 务必替换为随机强密码。所有 frpc 必须使用相同 token。

### 3.4 防火墙配置

#### 阿里云安全组

1. 登录阿里云控制台 → ECS → 安全组
2. 添加入方向规则：

| 端口 | 协议 | 源地址 | 说明 |
|------|------|--------|------|
| 7000 | TCP | 0.0.0.0/0 | frp 控制通道 |
| 6001, 6002... | TCP | 0.0.0.0/0 | 不同团队的NAS监听数据端口池 |

#### Windows 防火墙

关闭防火墙或给frp放行。

### 3.5 验证 frps 前台运行

```cmd
>cd C:\frp
>frps.exe
```

预期输出：
```
frps uses command line arguments for config
frps tcp listen on 0.0.0.0:7000
frps started successfully
```

按 `Ctrl+C` 停止，准备注册为后台服务。

### 3.6 注册为 Windows 服务（NSSM）

以管理员身份打开 cmd（**不是 PowerShell**，NSSM 在 cmd 下更稳定）：

```cmd
cd C:\frp

:: 安装服务
nssm install frps C:\frp\frps.exe

:: 配置启动参数
nssm set frps AppParameters "-c C:\frp\frps.toml"
nssm set frps AppDirectory C:\frp
nssm set frps Start SERVICE_AUTO_START

:: 启动
nssm start frps
```

验证服务状态：

```powershell
Get-Service frps
```

> **NSSM 常见问题**：
> - 若提示"服务已标记为删除"，先执行 `sc delete frps`，再重新 `nssm install`
> - NSSM 会生成日志在 `C:\frp\` 下，排查问题时查看

---

## 4. QNAP NAS 侧部署（frpc 客户端）

> **执行位置**：威联通 NAS 管理界面 → Container Station  
> **重要原则**：**先创建配置文件，再启动容器**。否则 Docker 挂载空目录时会用容器内的默认文件覆盖。

### 4.1 安装Container Station
在 `App Center` 搜索 `Container Station` 点击 `安装` 。

### 4.2 创建配置文件

在 NAS 共享文件夹中创建目录和文件。**推荐使用 File Station** 操作：在 `/share/Public/` 下新建文件夹 `frp`，上传 `/部署资源/frp_0.68.1_windows_amd64.zip/frpc.toml`：

```toml
# 你的ECS公网IP
serverAddr = "121.40.25.254"
serverPort = 7000

# 与frps相同的token
auth.token = "rd9Svh0JaPDLubK1ofbXjeKHzeNy5ORF"

transport.tls.enable = true

[[proxies]]
name = "nas-ssh-proxy"
type = "tcp"
localIP = "127.0.0.1"
localPort = 22
# 需和阿里云安全组端口池中的端口一致
remotePort = 6001
```

> 📖 参见：[阿里云安全组 → 端口池](#阿里云安全组)

> ⚠️ **关键说明**：
> - `remotePort` 每个 NAS 必须**不重复**。建议按团队编号：6001、6002…
> - `localIP = "127.0.0.1"` 搭配 **Host 网络模式**才能正确指向 NAS 本机
> - **不设 `transport.tls.trustAll`**：新版本 frpc 不支持该字段，删除即可，TLS 仍然生效
> - 若曾遇到过 `unknown field "trustAll"` 错误，就是因为 frpc 版本较新，已移除该字段

### 4.3 Container Station 部署

#### 步骤 1：拉取镜像

打开Container Station →（左侧）`容器` →（主页面）`创建`，映像名填写 `docker.m.daocloud.io/snowdreamtech/frpc`  → `下一步`。

图片：Container Station

#### 步骤 2：创建容器

名称填 `frpc` （教程由于已经创建同名容器，因此取了其他名称，该名称对功能无影响），重新启动策略选择 `始终` 。

图片：创建容器基础设置

点击 `高级设置` ，进行如下设置：
##### 步骤2.1：存储设置

点击右上角 **添加卷 ▼** 按钮，选择 **绑定挂载主机路径**，在弹出的窗口中填写：

| 字段 | 值 |
|------|-----|
| 主机路径 | `/share/Public/frp/frpc.toml`  📖 参见：[4.2 创建配置文件](#42-创建配置文件)|
| 容器路径 | `/etc/frp/frpc.toml` |
| 权限 | RW |

点击 **应用**。

图片：存储设置

##### 步骤2.2：命令设置

新版 Container Station 使用"命令覆盖"设计，按以下步骤配置：

| 配置项 | 操作 |
|--------|------|
| 命令 | 选择 **覆盖**，右侧输入框填写 `frpc -c /etc/frp/frpc.toml` |
| 入口点 | 保持默认 `docker-entrypoint.sh`（**不可修改**） |
| 分配互动进程 (`-i`) | 保持默认即可 |
| 分配 TTY 进程 (`-t`) | 保持默认即可 |

> ⚠️ **警告**：入口点必须保持 `docker-entrypoint.sh`，改动会导致容器无法启动。

图片：命令设置

##### 步骤2.3：网络设置

网络模式选择 **自定义 → Host**，点击 **应用**。

图片：网络设置

| 配置项 | 值 |
|--------|-----|
| 镜像 | `docker.m.daocloud.io/snowdreamtech/frpc` |
| 网络模式 | **Host**（重要：确保 `localIP = 127.0.0.1` 指向 NAS 本机） |
| 自动启动 | **总是**（确保 NAS 重启后 frpc 自动恢复） |


#### 步骤 2.4：完成容器创建
点击 `下一步` → `完成` 。  
验证：
Container Station → 容器 → 选中 frpc → 日志，预期出现：

```
try to connect to server...
proxy added: [nas-ssh-proxy]
[nas-ssh-proxy] start proxy success
```

图片：完成容器创建

### 4.4 SSH 连接测试

从 ECS（或任何外网机器）测试：

```bash
# 6001是本NAS挂载到ECS的远程端口。  
# admin是NAS上开放ssh的用户名。  
# 121.40.25.254是ECS的IP。
ssh -p 6001 admin@121.40.25.254
```

 
首次连接提示：
```
The authenticity of host ... can't be established.
Are you sure you want to continue connecting (yes/no)?
```

输入 `yes`，成功进入 NAS：

```
[admin@NAS ~]$
```
> ✅ 表示 frp 穿透完全打通。

---

## 5. 米团管理员平台NAS设备注册

### 5.1 端口分配表

| 团队 | 数据端口 (remotePort) | 说明 |
|------|----------------------|------|
| 团队 1 | 6001 | |
| 团队 2 | 6002 | |
| 团队 3 | 6003 | |
| … | 60xx | 依次递增 |

> 每新增一个 NAS → 分配一个新端口 → 创建对应的 frpc.toml → 在应用数据库中注册设备。

### 5.2 数据库表设计

> 本次 NAS 集成业务**仅新增这一张表**（`t_nas_device`），无其他表。

该表对应一个**后台管理页面**（尚未开发，先占位）——部署人员在部署成功后访问该页面进行设备登记，中心化服务从这张表读取各 NAS 的连接信息。

```sql
CREATE TABLE t_nas_device (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    team_id         BIGINT NOT NULL,
    nas_name        VARCHAR(100)        COMMENT 'NAS 名称，给用户看',
    frp_remote_port INT UNIQUE NOT NULL COMMENT '对应该NAS的frp数据端口',
    sftp_username   VARCHAR(50)         COMMENT 'SFTP 登录用户名',
    sftp_password   VARCHAR(255)        COMMENT 'AES-256-CBC 加密存储',
    root_path       VARCHAR(255)        COMMENT '文件操作根目录，如 /share/Public/cloud',
    state           TINYINT DEFAULT 1   COMMENT '1=正常 2=软删除 3=禁用',
    last_heartbeat  DATETIME            COMMENT '最后一次心跳时间',
    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

**设计要点**：
- ECS 公网 IP 不入库，通过应用配置文件注入 `${nas.frp.ecs.host}`
- 密码必须加密存储（AES-256-CBC），列表接口返回脱敏（`****`）
- `state` 支持软删除，不物理删除配置

### 5.3 添加新 NAS 的操作流程

1. 在 ECS 阿里云安全组中放行该NAS远程端口。
2. 在 `admin后台` 的 `平台信息` —— `NAS设备管理` 页中新增设备。
图片：NAS设备管理界面
3. 输入好各项信息并保存后，点击 `测通` ，观察到 `连通正常` 说明该NAS设备已成功注册进米团平台。
图片：NAS设备测试连接

---

## 6. 中心化云盘服务

> 云盘服务（SpringMVC + WAR + Tomcat）已部署在 ECS 上，采用**中心化架构**——服务本身不会随 NAS 部署而变动。
>
> **对现场部署人员无感**，无需关心应用的构建、配置和部署。

### 6.1 与部署人员的关系

部署人员只负责两件事：

1. **在用户现场完成 NAS 的 frpc 部署**（参考[第 4 节](#4-qnap-nas-侧部署frpc-客户端)）
2. **在后台管理页面登记设备信息**（参考[第 5.3 节](#53-添加新-nas-的操作流程)）

中心化服务会自动从数据库读取各团队 NAS 的连接信息，完成 SFTP 文件操作。


### 6.2 认证演进路线

| 阶段 | 方案 | 安全性 |
|------|------|--------|
| 一期（当前） | 所有 frpc 共用 token + SSH 密码认证 | 中（依赖 token 保密） |
| 二期（推荐） | SSH 公钥认证：ECS 生成 ED25519 密钥对 → 公钥部署至各 NAS 专用用户 `~/.ssh/authorized_keys` → JSch 使用 `addIdentity()` | 高 |

---

## 7. 性能说明

### 7.1 ECS 带宽限制

- ECS 公网出口带宽仅 **3 Mbps**（约 0.38 MB/s）
- 实测上传 **427 MB 文件耗时约 18.5 分钟**
- **上传和下载均受此限制**（因为所有数据需经 ECS 中转）

### 7.2 建议

- 小文件场景（文档、代码、配置文件）：3 Mbps 基本够用
- 大文件（视频、数据集）：建议升级 ECS 带宽，或引入分片上传 + 断点续传
- 方案汇报时应主动说明此限制
- 后续可考虑直接 SMB/CIFS 局域网访问 NAS（绕过 ECS 中转），但需各团队能访问 NAS 网络

---

## 8. 常见问题排查

### frpc 容器启动失败

| 现象 | 原因 | 解决 |
|------|------|------|
| 日志：`connect: connection refused` | frps 7000 端口不可达 | 检查 ECS 安全组/防火墙是否放行 7000 |
| 日志：`authorization failed` | frpc 和 frps 的 token 不一致 | 核对 frpc.toml 和 frps.toml 的 auth.token |
| 日志：`unknown field "trustAll"` | frpc 版本太新，已移除该字段 | **删除** `transport.tls.trustAll = true` 这一行 |
| 日志：`su-exec: -c: No such file` | 容器命令写成了 `-c /etc/frp/frpc.toml` | 改为 `frpc -c /etc/frp/frpc.toml` |

### SSH 连接失败

| 现象 | 原因 | 解决 |
|------|------|------|
| `Connection refused` | 安全组未放行数据端口 | 在阿里云安全组中放行对应的 6001 等端口 |
| `Authentication failed` | NAS 用户名/密码错误 | 检查 `t_nas_device` 中存储的凭据 |
| 能进 SSH 但找不到文件 | 路径映射问题 | SSH/SFTP 默认路径是 `/home/admin/`，File Station 默认看 `/share/Public/`。`root_path` 字段要指到正确的共享文件夹 |

### NAS 文件路径问题

QNAP NAS 有两个常见的"看似找不到文件"的情况：

1. **SSH 上传 vs File Station 查看**：通过 SSH/SFTP 上传的文件默认落在 `/home/<用户名>/`，而 File Station 默认浏览 `/share/Public/`。移动文件：
   ```bash
   mv /home/admin/文件名 /share/Public/
   ```

2. **回收站**：每个共享文件夹有自己的回收站：`/share/xxx/@Recycle`（如 `/share/Public/@Recycle`）

### 镜像拉取失败

Docker Hub 在国内经常超时。优先使用：

- 镜像：`docker.m.daocloud.io/snowdreamtech/frpc`
- Container Station 设置中配置 Registry 镜像加速器：`https://docker.m.daocloud.io`

### frpc 的 frpc.toml 被容器覆盖

**症状**：刚写好的 frpc.toml 内容被还原成了默认配置

**原因**：Docker 挂载时，如果主机路径上的文件不存在，容器会用内部默认文件填充

**解决**：**必须先手动创建 frpc.toml，再启动容器**

---

## 9. 附录

### 9.1 部署检查清单

- [ ] ECS 安全组放行 7000、6001-6050、8080
- [ ] Windows 防火墙放行 frps.exe 或 7000 端口
- [ ] frps 注册为 Windows 服务且开机自启
- [ ] NAS Container Station frpc 容器设为"自动启动"
- [ ] frpc 日志出现 `start proxy success`
- [ ] 外网 SSH 测试通过：`ssh -p 6001 user@ECS_IP`
- [ ] 在后台管理页面登记设备信息
- [ ] 连通性测试通过（调用 API）

### 9.2 端口速查

| 端口 | 位置 | 用途 |
|------|------|------|
| 7000 | ECS 阿里云安全组 | frp 控制（所有 NAS 共用） |
| 6001-6050 | ECS 阿里云安全组 | 各 NAS SSH 数据端口 |
| 22 | NAS 本机（不暴露公网） | SSH 服务（frpc 转发目标） |

### 9.3 关键命令速查

```powershell
# --- ECS Windows ---
Get-Service frps                          # 查看 frps 服务状态
nssm restart frps                         # 重启 frps
C:\frp\frps.exe -c C:\frp\frps.toml      # 前台调试运行

# --- NAS ---
# Container Station → 容器 → frpc → 日志  查看运行状态
# /share/Public/frp/frpc.toml             配置文件位置

# --- SSH 测试 ---
ssh -p 6001 admin@<ECS公网IP>             # 从外部测试穿透
```

---

> **后续补充项**：
> 1. QNAP NAS 上创建专用 SFTP 用户并赋予共享文件夹权限的 SOP
> 2. 后台管理页面开发完成后，补充页面操作截图和说明
