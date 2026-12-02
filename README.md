# Paradigm Reboot Web

《Paradigm: Reboot》用户中心，PHP 8 实现，直接读写
[paradigm-reboot-server](https://github.com/XiaoXinQwQOvOawa/paradigm-reboot-server)
的 MySQL。

## 功能

- 登录、注册（邮箱验证码 + 邀请码 + 可选 Turnstile）、找回密码
- 控制台、玩家档案、Rating 排行榜、单曲 Rating 榜、Rating 记录
- 设置：AC / DP / NAVI、密码、游戏用户名、QQ 头像
- 网站通知、管理后台（用户、邀请码、玩家工具、系统工具）

## 环境要求

- PHP >= 8.1，`pdo_mysql`、`curl`、`session`（Redis 会话需要 `phpredis`）
- MySQL 8.0，由游戏服务端建表
- 游戏服务端的 `data/`（`songs.json`）

## 安装

```bash
cp config.example.php config.php
```

编辑 `config.php`：

- `db`：与游戏服务端 `.env` 的 `MYSQL_*` 一致
- `game_data_dir`：指向游戏服务端的 `data/`
- `default_ac` / `default_dp` / `default_navi`：与服务端 `CONFIG_DEFAULT_*` 一致
- `resend`、`site_url`、`admin_emails`、`invite_required`

站点根目录指向仓库根目录，禁止访问 `config.php` 与 `includes/`：

```nginx
location ^~ /includes/ { deny all; }
location ~ ^/(config\.php|config\.example\.php)$ { deny all; }
```

Apache 用仓库自带的 `.htaccess`。游戏服务端启动过一次、表建好后，打开站点用游戏账号
登录，在「管理后台 → 邀请码」生成邀请码。

## 说明

- 网站自建表在首次访问时自动创建
- 显示的 UID 是游戏内 `#编号`（`usernameCode`），按注册顺序分配，改名不变
- 管理员用 `admin_emails`、`web_admins` 表或 `admin_uids` 指定
- 网站封禁不影响游戏账号；改密码不会立即吊销已签发的游戏 JWT
- 删除账号会同时清理成绩、存档、排名记录、Rating 历史与邀请码占用

## 许可

GPL-3.0，见 [LICENSE](LICENSE)。本项目与 TunerGames 无关。