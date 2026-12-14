# Netcore N60 Pro 固件（社区版 · PassWall2）

基于 padavanonly ImmortalWrt 24.10-6.6 的 N60 Pro 有线主路由固件：代理为 PassWall2 + sing-box，去广告为 AdGuardHome，带 MTK 硬件加速与闭源无线驱动。

## 固件概览

- 设备：Netcore N60 Pro（MT7986，512MB RAM / 128MB Flash）
- 底版：ImmortalWrt 24.10（padavanonly 社区源码），内核 6.6
- 包管理：opkg
- 镜像：sysupgrade.bin
- 定位：有线主路由，无线默认关闭（可手动开启）

## 插件与功能

### 代理

- **PassWall2**：sing-box 核心，nftables 透明代理，带 HAProxy 负载均衡、chinaDNS-NG 国内外 DNS 分流、tcping 节点测速与 GeoIP/GeoSite 规则数据
- 节点与分流规则不预置，刷机后在 LuCI → PassWall2 自行添加订阅或节点

### 去广告与 DNS

- **AdGuardHome**：DNS 去广告与过滤，带 LuCI 界面；不预置启用，刷机后在 LuCI → AdGuardHome 配置上游与过滤规则

### 网络

- **TurboACC-MTK**：HNAT/WARP 硬件加速
- **MT WiFi**：MTK 闭源无线驱动与配置界面
- **EQoS-MTK**：带宽限速（默认关）
- **WireGuard**、**DDNS**（默认关）、**UPnP**（默认关）、**banip** IP 黑名单（默认关）
- **udpxy + igmpproxy**：IPTV 组播转单播
- **WoL**：网络唤醒

### 系统与维护

- **nlbwmon** 流量统计、**statistics** 系统监控
- **watchcat**：断网自动重启（预置国内 DNS 探测）
- **ttyd** 网页终端、**commands** 自定义命令、**package-manager** 软件包管理
- **p910nd**：USB 打印机共享

### 存储

- USB 存储与 ext4/vfat/exFAT/NTFS3/F2FS 文件系统、parted/e2fsprogs 分区工具，支持 U 盘 extroot 扩容 /overlay

## 默认配置

- LAN 192.168.10.1/24，DHCP 192.168.10.100–249，租期 7 天
- IPv6：WAN6 DHCPv6 前缀委派，LAN 以 RA + DHCPv6 分发 /64
- 无线默认关闭；时区 Asia/Shanghai，国内 NTP；Argon 主题，简体中文
- 每周日 03:00 自动重启
- zram 压缩交换 128MB；extroot 上存在 swapfile 时开机自动启用
- 内核调优：conntrack 上限 65536，UDP 超时 30/60 秒，TCP TIME_WAIT 30 秒，收发缓冲上限 10MB
- 日志归档到 extroot：系统与内核日志保留 30 天（无 extroot 时不归档）
- 默认关闭：UPnP、banip、EQoS、DDNS（均已编入，按需开启）

## 使用说明

- 首次刷机请不保留设置，默认 LAN 等配置才会生效；保留设置升级会保留现有配置
- 代理与去广告：PassWall2 与 AdGuardHome 均需刷机后自行配置节点、上游 DNS 与规则
- U 盘扩容：U 盘第一分区格式化为 ext4 后，在 LuCI → 系统 → 自定义命令运行「U盘扩容 /overlay (extroot)」
- 自定义命令还预置了静态 IP 自检、路由统一查看

## 刷机注意

- sysupgrade.bin 可在 LuCI 系统升级或 U-Boot 恢复页刷入；恢复页刷入不保留设置
