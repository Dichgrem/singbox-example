# Changelog

## v5.89.0

- 客户端路由：`sniff` 挪到规则最前（原先在末尾，域名类规则对 TUN 首包无效）
- 客户端路由（realip）：`geoip-cn` 前新增 `resolve`，让 mixed/系统代理入口的纯域名连接也能按 IP 判定
- 客户端路由（realip）：`geoip-cn` 改为 `logical and` + `geosite-geolocation-!cn` 取反，避免海外域名解析到国内 IP 时误直连
- 新增规则集 `geosite-geolocation-!cn`（SagerNet sing-geosite，jsdelivr 镜像）
- 文档：`6_route.md` 同步新顺序与规则说明

## v5.88.0

- 修复 sing-box 内核下载地址：Alpine 改用官方 `-musl` 资产（命名由 `_` 改为 `-`），并同步修正解压目录名
- 修复 Debian 32 位架构 deb 资产名：386 → i386、armv7 → armhf
- Alpine s390x 回退到上游静态 plain 构建（上游未发布 s390x musl）

## v5.87.0

- sing-box 1.14.0 兼容：Trojan Let's Encrypt 内联 `tls.acme` 迁移为 `tls.certificate_provider`
- Reality 服务端配置改用 `route.final`（移除旧式 `type: default` 规则）

## 客户端配置迁移（sing-box 1.14.0）

- rule-set 下载通道 `download_detour` → `http_client`（新增顶层 `http_clients` 与 `route.default_http_client`）
- 移除已废弃的 `dns.independent_cache`（1.14 起 DNS 缓存自动按 transport 独立）
- 文档同步更新（2_dns.md / 6_route.md）

## v5.86.0(dev)

- 新增 TCP 内核参数优化（Python 计算引擎，BDP 感知缓冲区，双场景自适应）

## v5.85.5

- Subhatch token 回退到查询字符串传参
- 自动更新开关拆分为独立的开/关菜单选项
- SSH 密钥设置检测已存在密钥时提前退出

## v5.85.0

- 提取共享辅助函数，修复 shellcheck 警告，强化安全
- 新增服务器初始化向导（apt 升级 + 基础包 + BBR 一键设置）
- 新增重装脚本安装/卸载功能
- 新增 SSH 密钥登录设置
- 修复 Trojan 协议名拼写错误（trajan → trojan）
- 拆分 sing-box 下载函数，跳过已是最新时的重启

## v5.70.5

- 新增 ECS VPS 测评工具（DEV 功能：安装/卸载，不自动运行）
- Banner 版本行显示当前频道 `[stable]` / `[beta]`

## v5.70.0

- 新增更新频道切换（stable → main 分支，beta → dev 分支）
- 频道选择持久化到 `/etc/sing-box/.aio_channel`
- 切换后提示是否立即更新，不自动执行

## v5.60.0

- 新增 Subhatch 节点链接上传（选择性上传，配置持久化）
- 异步检查脚本和 sing-box 更新，主菜单实时提示新版本

## v5.30.0

- DEV 自动更新功能（脚本 + 内核一键更新，失败自动回退）
- systemd 定时器每日自动更新（`aio-update.timer`）

## v5.15.0

- 自动注册 `aio` 命令（symlink 到 `/usr/local/bin/aio`）
- ASCII Shadow 风格 Banner

## v5.11.0

- 异步版本检查（后台检测脚本和 sing-box 新版本）

## v5.9.0

- 新增 Trojan 协议（支持自签名 / Let's Encrypt 证书）
- Let's Encrypt ACME 集成（自动申请，失败回退自签名）

## v5.5.0

- 新增 AnyTLS Reality 协议
- 新增 Shadowsocks 协议（2022-blake3-aes-128-gcm）

## v5.2.0

- Hysteria2 切换至 sing-box 内核（原独立 hysteria 二进制）
- 节点名称嵌入配置文件

## v5.0.0

- 主菜单分离内核版本和协议安装状态显示
- 新增节点命名步骤（安装时询问节点名称）

## v4.1.0

- 新增 TUIC 协议（sing-box 内核）
- 端口冲突检测（安装前检查端口是否被占用）

## v4.0.0

- 从 `sb.sh` 重命名为 `allinone.sh`
- 模块化子菜单设计（每个协议独立操作菜单）
- 合合 sing-box + Hysteria2 为统一脚本

## v3.x 及更早

- Reality VLESS 安装/管理
- Hysteria2 安装/管理（独立 hysteria 二进制）
- BBR 设置
- 脚本自更新
- 二维码显示
