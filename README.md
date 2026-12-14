# N60 Pro 标准版 (standard) — ImmortalWrt 24.10-6.6

基于 padavanonly/immortalwrt-mt798x-6.6（分支 openwrt-24.10-6.6）的定制固件，面向磊科 N60 Pro（512MB 内存 / 128MB 闪存），有线主路由用途，无线默认关闭。

## 一、固件配置

### 底版

- ImmortalWrt 24.10，内核 6.6 LTS，包管理 opkg
- MTK 闭源加速栈：HNAT + WARP + TurboACC-MTK（WARP_CHIPSET=mt7986）
- 闭源 mt_wifi 驱动（已装，默认关闭）

### 默认设置

- LAN：192.168.10.1/24，DHCP 192.168.10.100–249，租期 7 天
- 无线：默认关闭（两个射频均 disabled；开无线在 LuCI 里启用并设 SSID/密码）
- root：无密码，首次进 LuCI 后立即设置
- 时区：Asia/Shanghai（CST-8），NTP 为国内服务器
- LuCI：Argon 主题，简体中文

### 文件说明

- `.github/workflows/build.yml`：GitHub Actions 工作流（手动触发 + 每周日 03:00 定时检查上游：比对 padavanonly 分支 HEAD 与库内 `last-built-upstream-sha.txt`，有更新才编，无更新跳过；手动触发永远编；编成后自动把本次上游 sha 写回该文件）
- `n60-pro.config`：编译配置（目标机型 + 软件包清单，91 个包，SHA256 前 16 位 `9b62c5eec4ae5487`）
- `diy-part1.sh`：第三方源（passwall2、passwall_packages）+ AdGuardHome LuCI clone
- `diy-part2.sh`：编译后处理（Rust 编译修复；NAS 菜单分项移动（有哪项移哪项，p910nd 移到服务）；mtwifi 生成默认禁用无线）
- `files/etc/uci-defaults/99-n60pro-defaults-20261214`：首次启动设置（LAN 10.1、关无线、Argon、中文、时区）

## 二、功能效果

| 功能 | 插件与效果 |
|---|---|
| 代理 | PassWall2 + sing-box（只留 sing-box 内核）；HAProxy 负载均衡已开，自动切换在 LuCI 里配 |
| 去广告 | AdGuardHome + LuCI（v1.8，diy-part1.sh 从上游 clone，24.10 feed 里没有该包） |
| 远程访问 | WireGuard（luci-proto-wireguard + wireguard-tools） |
| 动态域名 | DDNS |
| 限速 | eqos-mtk |
| 流量统计 | nlbwmon、vnstat2、statistics |
| 上网管控 | banip |
| IPTV | igmpproxy + udpxy（组播代理 + 单播转发，中国大陆 IPTV 用；VLAN/接口刷后按运营商配） |
| IPv6 | odhcp6c（WAN6 DHCPv6 拿前缀委派）+ odhcpd-ipv6only（LAN RA + DHCPv6 分 /64）+ luci-proto-ipv6；防火墙默认拦入站 |
| 端口转发 | UPnP（miniupnpd） |
| 唤醒 | WoL |
| 硬件加速 | TurboACC-MTK + HNAT + WARP、BBR |
| 无线 | mt_wifi + LuCI；默认关闭 |
| USB 存储 | USB2/3、ext4/vfat/exfat/NTFS3/F2FS、parted、e2fsprogs；只做 /overlay 扩容，不做文件共享 |
| USB 打印机 | p910nd（kmod-usb-printer），9100 端口共享（用户定保留） |
| 中国大陆优化 | chinadns-ng 国内外分流、国内 NTP、时区 Asia/Shanghai、简体中文、igmpproxy + udpxy（IPTV 组播） |
| 网页终端 | ttyd |
| 自定义命令 | luci-app-commands |
| 定时重启 | luci-app-autoreboot（默认不启用） |
| 断网自愈 | watchcat（ping 223.5.5.5 / 119.29.29.29，6h） |
| 通用优化 | nlbwmon 缓冲与 sysctl rmem/wmem 上限 10485760；UDP conntrack 超时 30/60 |
| 固定 IP | DHCP 静态租约 |
| 升级 | opkg 界面 |

效果说明：

- 定位：家庭网络中枢、上网管理控制中枢；不做 NAS 相关功能（硬盘休眠、磁盘管理已删，顶级 NAS 菜单随之消失；打印机共享用户定保留，菜单移到服务下）。
- 简洁稳定：一功能只留一个实现（去广告只留 AdGuardHome、代理只留 sing-box、QoS 只留 eqos-mtk、DNS 分流只留 chinadns-ng），不加实验性插件；91 包。
- 去广告只留 AdGuardHome（DoH/DoT、查询日志、按客户端统计）。
- AdGuardHome 的 LuCI（v1.8）由 diy-part1.sh 从上游 clone；该 LuCI 包自带 `/etc/init.d/AdGuardHome`，与本体包的 init 脚本并存，刷后核查只启用一个。
- PassWall2 自动切换：负载均衡组（leastPing，设为默认节点）或主节点挂备用节点（auto_switch）；sing-box 自带 urltest 是另一条路。
- HNAT 硬件加速可能绕过 PassWall2 与 AdGuardHome，须实机验证。
- QoS 只留 eqos-mtk（SQM 启用前须关 HNAT，等于放弃硬件加速）。
- 中国大陆：chinadns-ng 做国内外 DNS 分流（国内走国内 DNS、国外走代理 DNS），NTP 用国内服务器，时区 Asia/Shanghai；IPTV 组播用 igmpproxy + udpxy；PassWall2 国内直连、国外走代理（分流规则在 LuCI 里配）。AdGuardHome 上游建议刷后改国内 DNS（阿里 223.5.5.5 / 腾讯 119.29.29.29），国外再走 DoH。
- 安全隐私：防火墙默认 WAN→LAN 拦截，不对外开 LuCI/SSH；UPnP 已编入但默认不启用，用时在 LuCI 里手动开；AdGuardHome 拦截广告与追踪，banip 封禁恶意 IP；不做文件共享，攻击面随 NAS 删除而缩小。
- IPv6：WAN6 用 DHCPv6 拿前缀委派，LAN 用 RA + DHCPv6 分 /64，防火墙默认拦 IPv6 入站；三项 IPv6 包已在配置里显式 pin 住（#7 清单已在位，防依赖变化被丢）。
- 内网设备：DHCP 静态租约给局域网设备固定 IP；PassWall2 支持按 IP 分流（国内直连、国外走代理）；WoL 可远程唤醒局域网设备；nlbwmon 可看设备流量；不给局域网设备做任何端口转发，外网访问只走 WireGuard + DDNS。注意：只有某项国内服务被代理干扰时，才把该 IP 加直连名单——加了后该 IP 全部流量都不走代理，国外站会打不开。固定 IP 与分流规则刷后在 LuCI 里配。
- IPTV：igmpproxy + udpxy 已编入；刷后按运营商配 VLAN/接口（电信/联通/移动的 IPTV VLAN 各地不同，须按光猫与当地口径配），再设 igmpproxy 上行/下行与 udpxy 端口。

## 三、使用方法

### 刷机

产物只有 sysupgrade `.bin`，走 U-Boot 网页恢复页直刷；没有 `.itb`。

刷机前备份节点（订阅链接/截图）与 LuCI 备份：旧 PassWall 配置不会自动迁移到 PassWall2，节点须重建；建议不保留设置。

**改 LAN 生效的前提**：99 启动脚本只在全新刷机后首次启动跑一次。LuCI 里刷机时不要勾“保留设置”；U-Boot 恢复页直刷从不保留设置。刷后电脑须改自动获取（DHCP）或固定 192.168.10.x，再进 http://192.168.10.1/；电脑仍是 6.1 段静态 IP 或旧租约时，看到的网关还是 6.1，那是电脑的旧配置，不是路由器的。

### 刷后检查

1. 设管理员密码。
2. 确认无线两个射频均为禁用。
3. 不应有顶级 NAS 菜单；服务菜单里应有“p910nd - 打印服务器”，不应有“硬盘休眠”（已删）。
4. AdGuardHome 只启用一个 init 脚本。
5. PassWall2 自动切换在 LuCI 里配：负载均衡组（leastPing，设为默认节点）或给主节点挂备用节点开自动切换。
6. 测 HNAT 是否绕过 PassWall2 与 AdGuardHome。
7. IPv6：WAN6 拿到前缀委派，LAN 设备拿到 /64 地址，测 ping6 与 test-ipv6.com。
8. 内网设备：DHCP 静态租约给局域网设备固定 IP；PassWall2 支持按 IP 分流（默认），不加直连名单（加了后该 IP 全部流量都不走代理，国外站会打不开）；WireGuard 连上后能访问局域网设备，不做端口转发。
9. IPTV：按运营商配好 VLAN/接口后，机顶盒能看直播，udpxy 单播转发正常。

### 注意事项

- 128MB 闪存：sing-box 约 30MB、AdGuardHome 约 40MB，/overlay 余量有限；空间紧张时插 USB 3.0 U 盘扩容 /overlay（USB 驱动已编进固件）。
- NTFS 靠内核 ntfs3；ntfs-3g 与之冲突，不得加回。
- 每次重新运行都会拉取最新源码和软件包。
- 不保留设置重刷会丢 U 盘 extroot 挂载点配置：盘里数据还在，刷完按原步骤（挂载点 /overlay、ext4）再加一次。

## 四、配置调整变更历史

### 标准版 #8 变更说明（2026-12-07，相对 #7）

新增（+3 包，均为显式 pin 住已有底包）：odhcpd-ipv6only（LAN RA + DHCPv6 分 /64）、odhcp6c（WAN6 拿前缀委派）、luci-proto-ipv6；99 脚本新增 IPv6 一节（WAN6 DHCPv6 + reqprefix auto、LAN ip6assign 64、RA server + DHCPv6 server + ra_management 1）。

删除（−4 包）：luci-app-accesscontrol（死行，24.10 编不出，#7 清单为 0）；hd-idle + 界面（NAS 硬盘休眠）；luci-app-diskman + 中文包（NAS 磁盘管理）。p910nd 打印机曾随 NAS 删，用户定保留，已加回。

修改：LAN 6.1 改 10.1（DHCP 10.100–249，须不保留设置刷机）；diy-part2 NAS 菜单移动改分项判断（有哪项移哪项）；NAS 代理策略更正为走分流（国内直连、国外走代理，直连名单按 IP，加了后 Google 打不开）。

包数 94→92，配置 SHA256 `eb109fa7…`。#8 .bin 已编成：44,881KB（约 46MB），小于 #7 的 48MB，128MB 闪存不会超。

2026-12-07 21:57 补记（LAN 仍是 6.1 的原因与修复）：#8 刷后网关仍是 6.1。核查：build.yml 确有 `mv files openwrt/files`，99 脚本在镜像里；脚本写法也正确。最可能的原因：① 刷机时勾了“保留设置”，旧的 /etc/config/network（6.1）被恢复；② 电脑仍是 6.1 段静态 IP 或旧 DHCP 租约，看到的网关是电脑自己的旧配置。修复：99 脚本加固——LAN 掩码、DHCP 范围（100–249）与租期显式写死，并写 logger（刷后在系统日志搜 n60pro-defaults 可核对是否跑过）。本次重编为标准版 #9，包数不变（92 包）。重刷须不保留设置（U-Boot 恢复页直刷从不保留设置，最稳）；刷后电脑须改自动获取（DHCP）或固定 192.168.10.x，否则电脑仍走旧网关 6.1。

2026-12-08 更正（#9 实测推翻上段推测）：#9 产物下载解包实测，99 脚本内容正确（10.1、掩码、DHCP 100–249、12h、logger），但在镜像里的路径是 `/files/etc/uci-defaults/99-n60pro-defaults-20261214`，不在 `/etc/uci-defaults/` 下，首次启动根本不会执行。#8 刷后仍 6.1 的真正原因是这个，不是保留设置或电脑旧 IP。成因：build.yml 的 `mv files openwrt/files` 在 openwrt/files 已存在时把 files 整个移进其内，变成 openwrt/files/files/...，叠加后即镜像里的 `/files/...`。修复见 #10。

### 标准版 #9 变更说明（2026-12-08，相对 #8）

相对 #8 只改 99 启动脚本加固，不改配置与包清单：LAN 掩码、DHCP 范围（100–249）与租期（12 小时）显式写死，并写 logger；包数不变（92 包，配置 SHA256 `eb109fa7…`）。目的：让新刷的默认网关就是 10.1，不用再手动改。

编成：运行 #9（run 47837187659），耗时 2h 18m 3s，Success，提交 `9129542`；产物 `ImmortalWrt-24.10-6.6-Padavanonly-N60Pro_netcore_n60-pro_202612080020`，87 MB ZIP，SHA256 `8de0c353b0572a1021c456461e6e6159584e9b9d4faa86e0fe0f329b1be85a86`。2026-12-08 已下载解包核对：.bin 为 `immortalwrt-mediatek-filogic-netcore_n60-pro-squashfs-sysupgrade.bin`，45,957,933 字节，SHA256 `3176d659…`，与包内 sha256sums 一致；manifest 395 行（非 92，92 为源配置口径，产物直接数为 395 行、config.buildinfo 的 `CONFIG_PACKAGE_=y` 为 137 行）；p910nd、AdGuardHome、PassWall2、sing-box 均在位，accesscontrol/hd-idle/diskman 确认已删，IPv6 三项在位。但 99 脚本在镜像里放错位置（见 #8 补记的 12-08 更正），LAN 不会变 10.1，**这版别刷**。

2026-12-08 用户定：这版暂不刷，留待后面使用（当前路由器 LuCI 里已手动改成 10.1 且能进、BBR 已选，不急）。刷时：先备份节点与 LuCI，走 U-Boot 恢复页直刷，不要勾“保留设置”；刷完在系统日志搜 n60pro-defaults 核对 99 脚本跑过，再核 LAN 10.1、DHCP 池与 IPv6；U 盘 extroot 挂载点配置会丢，盘里数据还在，刷完按原步骤再加一次。

### 标准版 #10 变更说明（2026-12-08，相对 #9）

只改 build.yml 的 `Load custom configuration` 一步，不改配置与包清单（92 包口径不变）：`mv files openwrt/files` 改为 `mkdir -p openwrt/files` + `cp -a files/. openwrt/files/` 合并，目标已存在也不嵌套；并加门禁——99 脚本必须在 `openwrt/files/etc/uci-defaults/99-n60pro-defaults-20261214`，且不得出现 `openwrt/files/files`，否则编译直接失败，不出坏固件。目的：让 99 脚本真正落到镜像的 `/etc/uci-defaults/` 下，新刷默认网关就是 10.1。编成后须先解包核对 99 脚本路径再刷。

编成：运行 #10（run 47970414434），2026-12-08 10:23 手动触发，耗时 51m 49s，Success，提交 `84d4d03`；产物 `ImmortalWrt-24.10-6.6-Padavanonly-N60Pro_netcore_n60-pro_202612081115`，87 MB，SHA256 `0a1780dd2efbba3b08a61d17684bd7d98c7bd520af169243025a4f7c72725c33`。99 脚本位置已解包核对通过（2026-12-08 13:31：99 脚本在镜像里正确位置 /etc/uci-defaults/99-n60pro-defaults-20261214，内容正确，rootfs 无顶层 /files 目录；可以刷）。

### 修订记录

| 时间 | 版本 | 变更内容 |
|---|---|---|
| 2026-11-16 21:03 | 社区版基线 #4 | B 库建库；基线编成（.bin 41,921KB，ImmortalWrt 24.10-SNAPSHOT r33648，内核 6.6.133） |
| 2026-11-18 11:13 | 标准版 #5 | 标准版首次编成（97 包，.bin 55,522,093 字节，SHA256 `a2ba92fb…`） |
| 2026-11-18 22:12 | 标准版 #6 | 编成（97 包，.bin 55,522,093 字节，SHA256 `d4997eb9…`）；NAS 菜单并入服务、无线默认关双保险 |
| 2026-11-18 22:47 | 标准版 #6（未重编） | 文件浏览器已删（配置 94 包，SHA256 `a6f87c4d…`），已推库 |
| 2026-11-18 23:58 | 标准版 #6（未重编） | README 按四类口径重写并增加修订记录（本条） |
| 2026-11-19 02:11 | 标准版 #7 | 编成（94 包，文件浏览器已删；.bin 48,046,893 字节，SHA256 `1fdfe433…`） |
| 2026-11-19 08:09 | 标准版 #7（未重编） | README 口径调整：删“未包含”与“当前构建”两节，历史记录只留修订记录；README 只说明当前版本 |
| 2026-11-20 10:40 | 标准版 #7（未重编） | README 修正：上网管控删 accesscontrol，只留 banip（#7 manifest 414 行核对无此包） |
| 2026-12-07 | 标准版 #8 | 编成（92 包，.bin 44,881KB，约 46MB；运行 #8，耗时 1h 11m 40s，Success）；LAN 改 10.1（推翻 11-18 留 6.1）；删 accesscontrol 死行；删 hd-idle/diskman，p910nd 保留；IPv6 三项显式 pin 住 + 99 脚本加 IPv6 设置；中国大陆优化与安全隐私写入说明；已推（commit `7e0419f4`） |
| 2026-12-08 | 标准版 #9 | 编成（运行 #9，耗时 2h 18m 3s，Success，提交 `9129542`；产物 87 MB ZIP，SHA256 `8de0c353…`；.bin 45,957,933 字节，SHA256 `3176d659…`，已下载解包核对）；99 脚本加固（LAN 掩码、DHCP 100–249、租期 12h 显式写死，加 logger），包数不变（92 包）；**实测 99 脚本在镜像里放错位置（/files/...），LAN 不会变 10.1，别刷**；2026-12-08 10:25 用户定只删 #9：运行记录与产物已删（运行页与产物页均 404），本地 ZIP 已删；此版已不存在，别刷 |
| 2026-12-08 | 标准版 #10 | 编成（运行 #10，耗时 51m 49s，Success，提交 `84d4d03`；产物 87 MB，SHA256 `0a1780dd…`；99 脚本位置已解包核对通过，可以刷）；只改 build.yml：`mv files openwrt/files` 改为 `cp -a files/. openwrt/files/` 合并 + 99 脚本位置门禁，修 99 脚本放错位置的问题；配置与包清单不变 |
| 2026-12-08 | 标准版 #10（未重编） | build.yml 加定时检查：每周日 03:00 比对上游 HEAD，有更新才编（commit `3a7117c`）；手动触发永远编；编成后自动记录上游 sha 到 `last-built-upstream-sha.txt`；上游最后一次提交为 2026-07-23（`ec9ef10e…`），已四个多月未动，定时检查大概率跳过 |
| 2026-12-11 | 标准版 #10（未重编） | 99 脚本加 swap 自启（/overlay/swapfile 存在时首次启动 swapon 并写 rc.local 持久化；随下次编译生效） |
| 2026-12-11 | 标准版 #10（未重编） | 删 luci-app-attendedsysupgrade（92→91 包；ASU 只编官方原版，误点会刷掉定制，定制更新只走 GitHub 编译） |
| 2026-12-11 | 标准版 #10（未重编） | DHCP 租期 12 小时改 7 天（用户定；99 脚本 + README 同步；随下次编译生效） |
| 2026-12-12 | 标准版 #10（未重编） | 通用优化进固件：sysctl rmem/wmem 上限 10485760 + UDP conntrack 超时 30/60（files/etc/sysctl.conf）、99 脚本预置 nlbwmon 缓冲 10485760 与 watchcat 国内双目标（223.5.5.5 / 119.29.29.29，6h）；build.yml 加门禁；均已实机验收，随下次编译生效 |
| 2026-12-12 | 未重编 | 日志保留：系统日志环形 512KB + 落盘轮转（30 天）、内核 dmesg 增量归档（30 天/512MB 上限）；归档带 extroot 守卫，未扩容不写内置闪存；实机验收，随下次编译生效 |
| 2026-12-13 | 未重编 | CI/脚本优化：make 回退简化、WARP debug 两项关闭（待编译验证） |
| 2026-12-13 | 未重编 | 日志容量口径分开（system/kern 各 512MB 上限） |
| 2026-12-13 | 未重编 | 护 U 盘：zram-swap 128MB（优先级 100）+ 日志归档往日文件 gzip 压缩 |
| 2026-12-13 | 未重编 | sysctl 护栏：conntrack_max=65536、tcp time_wait=30、swappiness=10 |

## 2026-12-13 编译层批次

- 删除 arpbind、autoreboot（改 cron 周日 03:00，sleep 70 防无 RTC 循环）、ntfs3/f2fs/f2fs-tools。
- luci-app-package-manager 为上游默认包集/luci 集合强制依赖，接受编入；删 GUI 决定因上游强制依赖无法落地。
- kmod-fs-ntfs3/kmod-fs-f2fs/f2fs-tools 为上游依赖强制拉回，接受编入；USB 保守瘦身后续再处理。
- 新增 collectd-mod-conntrack；UPnP/eqos/banip/DDNS 保留编入、出厂默认关。
- 99 脚本防覆盖守卫（初始化标记）、孤儿配置守卫清理、静态 IP 自检 `/usr/sbin/lan-ip-audit.sh` + 自定义命令。
- 工作流门禁：defconfig 死行报告、禁入插件硬拦、镜像体积警告/硬拦。

## 2026-12-14 批次（8 项中适用 5 项，用户批准）

- extroot fstab 自愈（99 迁移块：merged fstab 始终含 /overlay 条目；sda1 有旧 upper 但未挂载时补条目重启一次，标记防循环）。
- 99 脚本版本化文件名 99-n60pro-defaults-20261214（防 extroot whiteout 遮蔽，每批 bump 日期）。
- sysctl 护栏移 /etc/sysctl.d/99-n60pro.conf（不进保留清单，固件版恒生效；sysctl.conf 同值防旧副本反盖）。
- 新增一键 extroot 脚本 /usr/bin/n60pro-extroot.sh（安全版：只归档 upper/work 到 upper-old-<时间>，保留 swapfile/openclash-logs/system-logs，不清整盘）+ LuCI 自定义命令。
- 新增只读 /usr/sbin/route-audit.sh 路由统一查看 + LuCI 自定义命令。
- 不适用：OpenClash 内核自动匹配、Zashboard 删除、adblock-fast 五列表（本库 PassWall2 + AdGuardHome）。

## 刷机前检查清单（2026-12-14 run #22 事故后新增）

保留设置刷机时 sysupgrade 先把配置备份打包进 tmpfs，备份包 + 固件包必须小于 tmp 空闲，否则静默失败（卡在 Saving config files、不重启）。刷前 SSH 查：

```sh
df -h /tmp; du -sh /overlay/upper/etc/openclash/* 2>/dev/null | sort -h | tail -5
```

- upper 里不要留内核备份（meta-backup 等大文件），固件迁移块会自动清理已知残留（zashboard、meta-backup），但新产生的大文件靠刷前自查。
- tmp 空闲不足时先删 /tmp 残留文件（如旧 sysupgrade.tgz），或停 OpenClash 腾内存。
- LuCI 刷写无反应且未重启时，查 `logread | grep upgrade` 是否停在 Saving config files；清理后可用 SSH `sysupgrade -v /tmp/firmware.bin` 带日志重刷。
- 刷后验收：extroot 挂载、内核版本、enable/config_path、面板、插件日志页、route-audit、bt-bypass 规则计数。
- 刷后查内部 overlay（/mnt/ubi0_2）占用：配置备份先恢复进内部 overlay 再挂 extroot，sysupgrade.tgz 与 Geo/core 副本会残留写满内部 overlay（run #22 实测 99%），迁移块已自动清理，仍建议刷后 `df -h /mnt/ubi0_2` 确认。
