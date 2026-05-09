# Rapid Inbox Releases

Public binary releases for Rapid Inbox. Source code remains private.

## Install

```bash
mkdir mail
cd mail
curl -fsSL https://github.com/fawney19/Rapid-Inbox-Releases/releases/latest/download/update.sh | sudo sh
```

第一次运行会生成 `.env` 并提示你编辑配置。改完后再运行：

```bash
sudo ./deploy.sh
```

至少把 `.env` 里的 `ADMIN_PASSWORD` 改掉。

## Update

在同一个目录里重新运行：

```bash
curl -fsSL https://github.com/fawney19/Rapid-Inbox-Releases/releases/latest/download/update.sh | sudo sh
```

指定版本：

```bash
curl -fsSL https://github.com/fawney19/Rapid-Inbox-Releases/releases/latest/download/update.sh | sudo RAPID_INBOX_VERSION=v0.2.0 sh
```

默认服务名是 `rapid-inbox`，日志在 `logs/rapid-inbox.log`。

