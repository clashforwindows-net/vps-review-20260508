# VPS 影音媒体中心与自动化下载栈完全实战指南

> 把一台 VPS 变成 7×24 小时在线的私人影音媒体中心：从选机、目录规划、Docker Compose 一键编排，到 Jellyfin 硬解转码、跨设备串流与自动化追更，一份指南全打通。本仓库聚焦「媒体服务」场景的 VPS 选购与部署，与纯跑分、建站类评测互补。

## 目录

- [为什么用 VPS 做媒体中心](#为什么用-vps-做媒体中心)
- [场景需求与配置选型](#场景需求与配置选型)
- [商家选择与购买要点](#商家选择与购买要点)
- [系统初始化与目录规划](#系统初始化与目录规划)
- [Docker Compose 全家桶编排](#docker-compose-全家桶编排)
- [下载引擎配置](#下载引擎配置)
- [Jellyfin 媒体库与硬解转码](#jellyfin-媒体库与硬解转码)
- [自动化追更：Sonarr / Radarr / Prowlarr](#自动化追更sonarr--radarr--prowlarr)
- [跨设备远程串流方案](#跨设备远程串流方案)
- [安全加固与合规声明](#安全加固与合规声明)
- [性能监控与成本核算](#性能监控与成本核算)
- [常见问题 FAQ](#常见问题-faq)
- [相关资源与推荐入口](#相关资源与推荐入口)
- [免责声明](#免责声明)

## 为什么用 VPS 做媒体中心

NAS 放家里受上行带宽限制，出差在外常常卡成幻灯片；成品影音盒子又无法灵活装软件。VPS 方案的优势：

| 对比维度 | 家用 NAS | 云 VPS |
|---------|---------|--------|
| 上行带宽 | 30–50 Mbps（家宽） | 100–1000 Mbps（机房） |
| 7×24 在线 | 依赖家中供电与网络 | 机房 SLA 99.9% |
| 硬件转码 | 看 CPU/GPU 型号 | 云厂商高主频 CPU 占优 |
| 内网穿透 | 需要 frp/ZeroTier | 天然公网 IP |
| 成本 | 硬件一次性数千元 | 月付几十元起 |

适合场景：个人影音收藏管理、家庭共享、出差/留学远程看片、RSS 自动下载整理。**请只使用你拥有版权或已获授权的内容**，本指南不鼓励任何盗版行为。

## 场景需求与配置选型

先按用途确定配置，避免盲目上高配：

| 使用场景 | CPU/内存 | 硬盘 | 带宽 | 月成本参考 |
|---------|---------|------|------|-----------|
| 轻量串流（偶尔看 1080p） | 1核 / 1–2G | 50–100G | 1–2T 流量 | ¥30–60 |
| 家庭主力（多设备 4K 串流） | 2核 / 4G | 200G+ | 3–5T 流量 | ¥80–150 |
| 重度自动化（追更+转码+分享） | 4核 / 8G | 500G+ | 不限/大流量 | ¥200+ |

关键参数理解：

- **CPU 主频比核心数更重要**：视频转码是典型的单线程/少线程负载，4.0GHz+ 的高主频 CPU 比 8 核低频更实用。
- **内存决定同时串流数**：Jellyfin 转码每个 1080p 流约需 1–1.5G 内存做缓冲，4G 内存约可支撑 2–3 路。
- **流量包要盯紧**：一部 1080p 电影约 2–4G，4K 约 10–20G，按每月观看量反推流量包大小。
- **硬盘 IO**：机械盘做仓库盘够用，但 BT 做种大量随机读写建议 SSD，可显著降低 CPU 等待。

## 商家选择与购买要点

选择「媒体中心专用」VPS 时的考察清单：

1. **流量是否有限制**：优先「大流量」或「不限流量」套餐；部分商家对 BT/PT 有额外限制，购买前先看 ToS。
2. **带宽方向**：下载速度看「入站带宽」，国内观看看「回国链路质量」，两者都要测。
3. **数据安全**：选有自动快照/备份的商家，媒体库重建成本远高于机器本身。
4. **退款政策**：至少 7 天退款期，方便实测串流速度。
5. **工单响应**：媒体服务挂掉时，客服响应速度直接决定体验。

> 💡 省钱技巧：黑五/新年促销时年付常打 5–7 折；先买月付实测两周，确认速度与稳定性后再转年付。

## 系统初始化与目录规划

推荐 Debian 12 / Ubuntu 24.04 LTS。登录后先做基础初始化：

```bash
# 更新系统
apt update && apt upgrade -y && apt install -y curl wget git ufw

# 创建专用用户（避免 root 跑服务）
adduser media
usermod -aG sudo media

# 目录规划（权限清晰，便于备份迁移）
sudo mkdir -p /data/{downloads/{incomplete,complete},media/{movies,tv,music},backup,appdata}
sudo chown -R media:media /data
```

目录规划建议：

| 路径 | 用途 | 备份策略 |
|------|------|---------|
| /data/downloads/incomplete | 下载临时文件 | 不备份 |
| /data/downloads/complete | 下载完成（未整理） | 不备份 |
| /data/media/movies | 电影库（硬链接/整理后） | 随媒体库 |
| /data/media/tv | 剧集库 | 随媒体库 |
| /data/appdata | 容器配置与元数据 | 每日备份 |
| /data/backup | 导出备份 | 异地同步 |

> ⚠️ 重要：下载目录与媒体库尽量放**同一文件系统**，可启用硬链接（hardlink）秒级「转移」文件，避免重复占用硬盘与二次 IO。

## Docker Compose 全家桶编排

安装 Docker 后，用一份 compose 文件管理全部服务（本仓库推荐栈）：

```bash
curl -fsSL https://get.docker.com | sh
systemctl enable --now docker
```

`/data/appdata/docker-compose.yml`：

```yaml
services:
  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Shanghai
      - WEBUI_PORT=8080
    volumes:
      - /data/appdata/qbittorrent:/config
      - /data/downloads:/downloads
    ports:
      - "8080:8080"
      - "6881:6881"
      - "6881:6881/udp"
    restart: unless-stopped

  jellyfin:
    image: jellyfin/jellyfin:latest
    container_name: jellyfin
    environment:
      - TZ=Asia/Shanghai
      - PUID=1000
      - PGID=1000
    volumes:
      - /data/appdata/jellyfin:/config
      - /data/media:/media
      - /data/downloads/complete:/downloads
    ports:
      - "8096:8096"
    devices:
      - /dev/dri:/dev/dri   # 有核显/独显直通时启用硬解
    restart: unless-stopped

  prowlarr:
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Shanghai
    volumes:
      - /data/appdata/prowlarr:/config
    ports:
      - "9696:9696"
    restart: unless-stopped

  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Shanghai
    volumes:
      - /data/appdata/sonarr:/config
      - /data/media/tv:/tv
      - /data/downloads:/downloads
    ports:
      - "8989:8989"
    restart: unless-stopped

  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Shanghai
    volumes:
      - /data/appdata/radarr:/config
      - /data/media/movies:/movies
      - /data/downloads:/downloads
    ports:
      - "7878:7878"
    restart: unless-stopped

  watchtower:
    image: containrrr/watchtower:latest
    container_name: watchtower
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    command: --interval 86400 --cleanup
    restart: unless-stopped
```

启动与常用维护命令：

```bash
cd /data/appdata && docker compose up -d          # 启动全家桶
docker compose logs -f jellyfin                   # 查看日志
docker compose pull && docker compose up -d       # 手动升级
docker compose restart qbittorrent                # 重启单服务
```

## 下载引擎配置

### qBittorrent 关键设置

Web UI 默认端口 8080，首次登录（admin/adminadmin）后立即修改。推荐调整：

- **连接 → 监听端口**：6881，并启用 UPnP/NAT-PMP（VPS 有公网 IP 时可关闭以提升安全）。
- **速度限制**：全局下载限速建议设为带宽的 80%，避免占满导致 SSH 卡顿。
- **磁盘缓存**：设为 256–1024 MB，减少磁盘碎片与 IO 压力。
- **做种策略**：按分享率 1.0 或做种时间自动停止，节省上行流量。
- **RSS 下载**：内置 RSS 订阅 + 正则过滤，可替代部分订阅场景。

### 硬链接与原子整理

qBittorrent 的「保存管理」中勾选 **Torrent 内容管理**，配合 Sonarr/Radarr 将文件硬链接到媒体库目录：

```bash
# 验证硬链接是否生效（两个路径 inode 相同即为同一文件，不占双份空间）
ls -li /data/downloads/complete/movie.mkv /data/media/movies/movie.mkv
```

## Jellyfin 媒体库与硬解转码

### 添加媒体库

控制台 → 媒体库 → 添加媒体库：

| 媒体库类型 | 路径 | 首选元数据语言 |
|-----------|------|---------------|
| 电影 | /media/movies | zh-CN |
| 电视剧 | /media/tv | zh-CN |

刮削器建议顺序：**TheTVDB / TMDB** 优先，备选 TVMaze；元数据语言设为中文后，媒体文件名需规范（`电影名 (年份).mkv` / `剧名 S01E01.mkv`）。

### 硬解（硬件转码）配置

VPS 若提供核显（如 Intel Xeon 带 QuickSync 的独服/KVM 大内存机型），把 `/dev/dri` 直通进容器后：

1. 控制台 → 播放 → 转码：勾选「允许硬件加速」。
2. 选择 **VAAPI**（Intel）或 **NVENC**（N 卡独服）。
3. 开启「启用 VPP 色调映射」以改善 HDR→SDR 观感。
4. 转码路径指向内存盘可显著提速：`mkdir /dev/shm/jellyfin && chmod 777 /dev/shm/jellyfin`。

无硬解条件时，关闭「允许转码」并强制客户端直连播放原盘/原码率，倒逼客户端兼容性，同时为 VPS 省 CPU。

### 转码性能参考

| CPU 型号（示例） | 1080p H.264 转码 | 4K HDR→1080p |
|-----------------|-----------------|--------------|
| 2 核 3.5GHz（共享） | 1–2 路 | 0.5–1 路 |
| 4 核 4.0GHz+ | 3–4 路 | 1–2 路 |
| 带 QSV 核显直通 | 8–12 路 | 3–6 路 |

## 自动化追更：Sonarr / Radarr / Prowlarr

Prowlarr 负责聚合索引器并统一分发 API Key 给 Sonarr/Radarr：

1. Prowlarr → 添加索引器（勾选你所用公开/私有索引站点）。
2. 设置 → 应用 → 添加 Sonarr/Radarr，填入对方地址与 API Key，自动同步索引器。
3. Sonarr/Radarr → 下载客户端 → 添加 qBittorrent（地址 `http://qbittorrent:8080`，用户名/密码）。
4. 在 Sonarr 中添加剧集并选择质量档位（如 1080p BluRay），Radarr 同理添加电影「监视」列表。

推荐质量档位策略：**首选 1080p HEVC**（体积小、兼容性好）；4K 只对特效大片单独开档，避免硬盘与流量双爆。

定时检查任务可让容器内 cron 触发：

```bash
# 每日 04:00 触发 Sonarr/Radarr 刷新与搜刮
echo "0 4 * * * docker exec sonarr curl -s http://localhost:8989/api/v3/command -d '{\"name\":\"RescanMovie\"}' -H 'X-Api-Key: 你的KEY' >/dev/null 2>&1" | crontab -
```

## 跨设备远程串流方案

| 方案 | 优点 | 缺点 | 适用 |
|------|------|------|------|
| Jellyfin 公网直连（HTTPS+反代） | 通用、客户端全 | 暴露端口需加固 | 家庭/好友共享 |
| Tailscale/ZeroTier 组网 | 不暴露公网、加密 | 需装客户端 | 个人设备 |
| 反向代理 + 子路径 | 可绑域名+证书 | 配置略复杂 | 长期固定使用 |

Jellyfin 官方客户端全平台覆盖（Android/iOS/TV/Windows/macOS），开启「局域网不转码、外网按需转码」的智能策略即可：

```yaml
# Caddy 反代示例：/etc/caddy/Caddyfile
media.example.com {
    reverse_proxy 127.0.0.1:8096
    encode gzip
    header * X-Content-Type-Options "nosniff"
}
```

## 安全加固与合规声明

- 仅开放必要端口：8080（qB 管理）、8096（Jellyfin）、9696/8989/7878（建议只绑定内网或 Tailscale IP，不暴露公网）。
- 所有管理面板启用强密码 + 2FA；qBittorrent 建议关闭「未授权 IP 可访问 WebUI」。
- ufw 默认拒绝入站，只放行所需端口。
- **合规红线**：只下载/传播你有权使用的影视内容；公共 BT 站点请留意所在地区法律；本指南作者与 VPS 商家不对滥用行为负责。
- 定期 `docker compose pull` 升级镜像，修复已知 CVE。

## 性能监控与成本核算

### 一键体检脚本

```bash
#!/usr/bin/env bash
# media-vps-health.sh —— 媒体 VPS 健康体检
echo "===== 磁盘 ====="; df -h /data
echo "===== 内存 ====="; free -h
echo "===== 负载 ====="; uptime
echo "===== Docker 容器状态 ====="; docker ps --format "table {{.Names}}\t{{.Status}}"
echo "===== 实时转码进程 ====="; ps aux | grep -E "ffmpeg|jellyfin" | grep -v grep | wc -l
echo "===== 带宽占用 Top5 ====="; ss -s | head -5
```

### 月成本记账表

| 项目 | 预估月成本 | 说明 |
|------|-----------|------|
| VPS 月费 | ¥50–150 | 2核4G 级别 |
| 域名（可选） | ¥5–10 | 反代与证书用 |
| 流量超额 | ¥0–30 | 选大流量包可省 |
| 合计 | ¥55–190 | 低于主流视频平台年费摊月 |

> 💡 与「流媒体会员全家桶」对比：年付主流平台会员合计常超 ¥1500，自建媒体中心在内容自主权与多设备共享上有独特价值，但需自行承担运维成本。

## 常见问题 FAQ

**Q: VPS 被墙/回国慢怎么办？**
A: 串流体验主要取决于回国链路。优先选 CN2 GIA / CMIN2 / 优化回程线路的商家；亦可配合中转（见本系列其他仓库的加速专题）。

**Q: 转码卡顿、CPU 100%？**
A: 先确认是否误开 4K 转码；其次关闭「自动调整画质」；最后检查是否缺硬解。多数情况是客户端未开直连导致。

**Q: qBittorrent 下载没速度？**
A: 依次检查：端口是否被防火墙拦截（`ss -lntup | grep 6881`）、是否限制全局速度、Tracker 是否可连通、是否被商家限 BT。

**Q: 媒体库刮削不到中文信息？**
A: 文件名必须规范；在 Jellyfin 中把元数据语言改为中文；仍不行则手动匹配 TMDB ID。

**Q: 如何整体迁移到新 VPS？**
A: rsync `/data/appdata` 与 `/data/media` 到新机（保持目录结构一致），新机 `docker compose up -d` 即可，容器配置全部随卷迁移。

**Q: 需要多大硬盘？**
A: 按收藏习惯估算：一部 1080p 电影 5–10G、一季剧集 15–40G；建议起步 200G，配合商家在线扩容。

**Q: 流量不够看怎么办？**
A: 优先让客户端直连原码率（不转码=不重复计费）；设置 qB 做种限速；升级大流量包或换不限流量商家。

**Q: 家人不会配置客户端？**
A: 手机/电视装 Jellyfin 官方 App，扫码登录即可；把服务器地址与账号写进家庭共享说明。

## 相关资源与推荐入口

- https://vpsvip.net - VPSVIP 官网（VPS 选购指南与优惠情报）
- https://clashvip.net - ClashVIP 官网
- https://nav.clashvip.net - ClashVIP 精选导航
- https://clashhub.net - ClashHub 社区
- https://bbs.clashhub.net - ClashHub 论坛
- https://clash-for-windows.net - Clash for Windows 官方网站
- https://jellyfin.org - Jellyfin 官方文档
- https://docs.linuxserver.io - LinuxServer 镜像文档
- https://www.bt.cn - 宝塔面板（可视化运维备选）

## 免责声明

1. 本仓库内容仅供技术学习与信息参考。
2. 请确保你拥有所下载与分享内容的合法权利，遵守当地法律法规。
3. 使用第三方脚本前请自行审查，服务器数据请定期备份。
4. 服务商政策可能变动，购买前请阅读其服务条款。

## 许可证

MIT License

---
更新时间：2026-09-09
