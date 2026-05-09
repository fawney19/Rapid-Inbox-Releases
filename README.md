# Rapid Inbox Releases

Public binary releases for Rapid Inbox. Source code remains private.

## 安装教程

Rapid Inbox 当前发布 Linux x86_64 二进制包，适合安装到带 `systemd` 的服务器上。安装脚本会创建并启用 `rapid-inbox` 服务。

### 1. 准备服务器

需要的基础命令：

```bash
sudo apt update
sudo apt install -y curl unzip
```

如果你使用的是其他 Linux 发行版，请用对应包管理器安装 `curl` 和 `unzip`。

### 2. 安装最新版

推荐安装到 `/opt/rapid-inbox`：

```bash
sudo mkdir -p /opt/rapid-inbox
curl -fsSL https://github.com/fawney19/Rapid-Inbox-Releases/releases/latest/download/update.sh | sudo APP_DIR=/opt/rapid-inbox sh
```

首次运行会下载最新 release，复制程序文件，并生成 `/opt/rapid-inbox/.env`。脚本会提示你先编辑配置，这是正常行为。

编辑配置：

```bash
sudo nano /opt/rapid-inbox/.env
```

至少修改管理员密码：

```env
STORAGE_DIR=./storage
ADMIN_PASSWORD=replace-with-a-long-password
PORT=8000
SMTP_PORT=25
```

保存后启动服务：

```bash
sudo /opt/rapid-inbox/deploy.sh
```

### 3. 固定版本安装

例如安装 `v0.2.0`：

```bash
sudo mkdir -p /opt/rapid-inbox
curl -fsSL https://github.com/fawney19/Rapid-Inbox-Releases/releases/latest/download/update.sh | sudo APP_DIR=/opt/rapid-inbox RAPID_INBOX_VERSION=v0.2.0 sh
```

### 4. 查看服务状态和日志

```bash
sudo systemctl status rapid-inbox --no-pager
sudo journalctl -u rapid-inbox -f
sudo tail -f /opt/rapid-inbox/logs/rapid-inbox.log
```

默认访问地址：

```text
http://SERVER_IP:8000
```

默认管理员账号是 `admin`，密码来自 `.env` 里的 `ADMIN_PASSWORD`。

### 5. 开放端口

如果使用 `ufw`：

```bash
sudo ufw allow 8000/tcp
sudo ufw allow 25/tcp
```

默认端口：

- Web UI/API: `8000`
- SMTP: `25`

如果服务器无法直接绑定 25 端口，请确认云厂商是否开放 SMTP 入站流量，或先在 `.env` 里把 `SMTP_PORT` 改成其他端口测试。

### 6. DNS 配置

假设服务器 IP 是 `203.0.113.10`，应用域名是 `inbox.example.com`，收信域名是 `example.com`：

```text
inbox.example.com.  A   203.0.113.10
example.com.        MX  10 inbox.example.com.
```

配置后可以打开：

```text
http://inbox.example.com:8000
```

### 7. 升级

升级到最新版：

```bash
curl -fsSL https://github.com/fawney19/Rapid-Inbox-Releases/releases/latest/download/update.sh | sudo APP_DIR=/opt/rapid-inbox sh
```

升级到指定版本：

```bash
curl -fsSL https://github.com/fawney19/Rapid-Inbox-Releases/releases/latest/download/update.sh | sudo APP_DIR=/opt/rapid-inbox RAPID_INBOX_VERSION=v0.2.0 sh
```

升级会保留：

- `/opt/rapid-inbox/.env`
- `/opt/rapid-inbox/storage`
- `/opt/rapid-inbox/logs`

### 8. 卸载

只停止并移除 systemd 服务，保留数据：

```bash
sudo /opt/rapid-inbox/uninstall.sh
```

移除服务并删除运行目录，包括配置、数据和日志：

```bash
sudo /opt/rapid-inbox/uninstall.sh --purge
```

## Release 文件

每个版本通常包含：

- `rapid-inbox-linux-x86_64.zip` - Linux x86_64 部署包
- `update.sh` - 下载并安装/升级 release 的脚本

