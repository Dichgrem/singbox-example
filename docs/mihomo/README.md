# Mihomo 客户端配置说明

本目录配套仓库中的 `config/mihomo/client/` 示例配置，面向 **Mihomo（Clash.Meta）内核** 及兼容客户端。

## 目录结构

```text
config/mihomo/client/
├── windows/   # 桌面端通用：Clash Verge Rev / Mihomo Party / Linux / macOS
├── android/   # Android：ClashMetaForAndroid / FlClash
└── kernel/    # Linux 命令行或 systemd 服务 + TUN
```

每个平台目录包含 4 个变体：

| 文件 | DNS 策略 | 解析模式 |
| --- | --- | --- |
| `ipv4only_realip.yaml` | 只返回 A 记录（关闭 AAAA） | `redir-host` 真实 IP |
| `ipv4only_fakeip.yaml` | 只返回 A 记录（关闭 AAAA） | `fake-ip` 假 IP |
| `ipv4+6_realip.yaml` | A + AAAA 双栈 | `redir-host` 真实 IP |
| `ipv4+6_fakeip.yaml` | A + AAAA 双栈 | `fake-ip` 假 IP + IPv6 假 IP 段 |

> 即使 `ipv4only` 变体，顶层 `ipv6: true` 也会开启，目的是让 TUN 接管 IPv6 流量，避免浏览器 WebRTC 通过原生 IPv6 绕过代理；IPv4-only 是通过 `dns.ipv6: false` 和不下发 `fake-ip-range6` 实现的。

## 快速开始

### 1. 替换占位符

配置中的节点信息全部是占位符，使用前请替换 `proxies` 中所有字段：

| 字段 | 占位符 | 说明 |
| --- | --- | --- |
| `server` | `xxx.xxx.xxx.xxx` | 节点 IP 或域名 |
| `port` | `8443` | 节点端口 |
| `uuid` | `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx` | VLESS UUID（32 位） |
| `servername` | `xxxxxxxxxxxx` | Reality 的 SNI |
| `reality-opts.public-key` | `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx` | Reality 公钥，base64url 43 字符 |
| `reality-opts.short-id` | `0123456789ab` | Reality short-id，偶数位十六进制 |
| `password` | `xxxxxxxxxxxxxxxx` | Hysteria2 密码 |

说明：

- Mihomo 启动时会校验 Reality 公钥（43 字符 base64url）和 short-id（十六进制），所以占位符保留了合法格式：
  - `public-key` 占位符是 43 个 `x`
  - `short-id` 占位符 `0123456789ab` 是合法的十六进制格式
- 占位符配置可以通过 `mihomo -t` 静态检查，但实际连接前必须全部替换为真实值。
- 节点名称默认为 `Server1`（VLESS Reality）、`Server2`（Hysteria2）、`Server3`（VLESS Reality），可按需改名，但需要同步修改 `proxy-groups` 中的引用。

### 2. 校验配置

```bash
mihomo -t -d /tmp/mihomo-test -f config/mihomo/client/kernel/ipv4only_realip.yaml
```

`-d` 指定数据目录，可给一个临时空目录用于校验。

### 3. 启动（Linux kernel）

```bash
sudo install -d /var/lib/mihomo
sudo cp config/mihomo/client/kernel/ipv4only_realip.yaml /var/lib/mihomo/config.yaml
# 先替换 /var/lib/mihomo/config.yaml 中的占位符
sudo mihomo -d /var/lib/mihomo -f /var/lib/mihomo/config.yaml
```

如果想启动在 `ipv4+6` 或 `fakeip` 变体上，替换对应文件名即可。切换变体时建议清理旧缓存：

```bash
sudo rm -f /var/lib/mihomo/cache.db
```

不同变体也可以使用不同的 `-d` 数据目录，互不干扰。

### 4. 各平台说明

- **Windows**：使用 Clash Verge Rev / Mihomo Party 导入 YAML。TUN 需要管理员权限或客户端的服务模式；系统代理在客户端 GUI 中开关，配置文件本身没有系统代理选项。
- **Android**：使用 ClashMetaForAndroid / FlClash。VPN/TUN 由 App 接管，分应用代理也在 App 设置中配置；配置里的 `tun` 块中保留了 `include-package` / `exclude-package` 注释示例，可按需取消注释（部分客户端会覆盖该配置）。
- **kernel**：需要 root 权限创建 TUN。`-d` 目录会保存 `cache.db`、`ruleset/` 和 `ui/`。

### 5. 默认端口

| 服务 | 地址 |
| --- | --- |
| mixed 代理（HTTP/SOCKS） | `127.0.0.1:7890` |
| DNS | `127.0.0.1:1053` |
| Controller（windows / android） | `127.0.0.1:9090` |
| Controller（kernel） | `0.0.0.0:9191` |
| TUN 网卡（windows / kernel） | `stun` |

Dashboard 地址：`http://127.0.0.1:9090/ui`（kernel 为 `http://127.0.0.1:9191/ui`）。首次启动会从 `external-ui-url` 下载面板到数据目录。

## 配置说明

### 基础与 profile

- `mixed-port: 7890`、`bind-address: 127.0.0.1`、`allow-lan: false`：仅本机监听
- `mode: rule`、`log-level: info`
- `external-controller`、`external-ui`、`external-ui-url`：Clash API 与面板
- `profile.store-selected: true`：记住策略组选择
- fakeip 变体额外开启 `profile.store-fake-ip: true`

### 节点与策略组

两个 VLESS Reality 节点（`Server1` / `Server3`）字段：

```yaml
type: vless
server: xxx.xxx.xxx.xxx
port: 8443
uuid: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
udp: true
tls: true
servername: xxxxxxxxxxxx
flow: xtls-rprx-vision
skip-cert-verify: false
client-fingerprint: firefox
reality-opts:
  public-key: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
  short-id: 0123456789ab
```

Hysteria2 节点（`Server2`）字段：

```yaml
type: hysteria2
server: xxx.xxx.xxx.xxx
port: 8443
password: xxxxxxxxxxxxxxxx
skip-cert-verify: true
```

`proxy-groups` 使用自定义 `PROXY` selector，包含 `Server1` / `Server2` / `Server3` / `DIRECT`。`GLOBAL` 是 Mihomo 内置保留策略组名，不要自定义同名策略组。

### sniffer

```yaml
sniffer:
  enable: true
  force-dns-mapping: true
  parse-pure-ip: true
  sniff:
    HTTP:
      ports: [80, 8080-8880]
      override-destination: true
    TLS:
      ports: [443, 8443]
    QUIC:
      ports: [443, 8443]
```

- `HTTP / TLS / QUIC` 嗅探用于从流量中提取域名/SNI，保证域名规则在工作在不经过本地 DNS 的场景下也能匹配
- `force-dns-mapping: true`：对 redir-host 映射得到的流量也强制嗅探
- `parse-pure-ip: true`：对没有域名的纯 IP 流量尝试嗅探

### DNS

共同配置：

- `listen: 127.0.0.1:1053`
- `default-nameserver: [223.5.5.5]`
- `proxy-server-nameserver: [223.5.5.5]`：直连解析代理节点域名，避免 DNS 循环
- `nameserver` 默认走代理组：
  ```yaml
  nameserver:
    - https://8.8.8.8/dns-query#PROXY
  ```
  `#PROXY` 表示通过 `PROXY` 组当前选中的节点发起 DoH 请求
- `nameserver-policy`：
  - `"rule-set:geosite-cn"` → `https://dns.alidns.com/dns-query`：国内域名本地解析
  - `"cdn.jsdelivr.net"` → `https://dns.alidns.com/dns-query`：规则集直连下载时不依赖代理 DNS
  - `+.lan` / `+.local` / `+.localdomain` / `+.home.arpa` / `+.msftconnecttest.com` / `+.msftncsi.com` → `system`

两种解析模式：

- **realip**：`enhanced-mode: redir-host`，域名由 `nameserver` / `nameserver-policy` 返回真实 IP
- **fakeip**：`enhanced-mode: fake-ip`
  - `fake-ip-range: 198.18.0.1/15`
  - `ipv4+6` 额外有 `fake-ip-range6: 2001:2::1/64`
  - `fake-ip-filter` 中包含 `"rule-set:geosite-cn"`，让国内域名返回真实 IP；其余域名返回假 IP
  - 另外放行局域网、系统连通性检测等域名
- `ipv4only` 变体在 DNS 层设置 `ipv6: false`，不返回 AAAA；`ipv4+6` 设置为 `ipv6: true`

### TUN 与 IPv6

```yaml
tun:
  enable: true
  stack: mixed
  auto-route: true
  auto-detect-interface: true
  strict-route: true
  mtu: 9000
  device: stun              # windows / kernel
  dns-hijack:
    - any:53
    - tcp://any:53
  inet6-address:
    - fdfe:dcba:9876::1/126
```

- `strict-route: true` 配合 `auto-route` 防止流量绕过 TUN
- `inet6-address` 为 TUN 分配 IPv6 地址；结合顶层 `ipv6: true`，即使 `ipv4only` 配置也会接管 IPv6 流量，防止 WebRTC 等应用通过 IPv6 直连泄露
- `dns-hijack` 劫持 53 端口的 UDP/TCP DNS 查询到 Mihomo DNS 模块

### 规则集

规则集来自 `MetaCubeX/meta-rules-dat` 的 MRS 格式，通过 `proxy: DIRECT` 直连下载并缓存在 `./ruleset/`（相对 `-d` 数据目录）：

| 规则集 | behavior | 使用场景 |
| --- | --- | --- |
| `geosite-cn` | domain | 所有变体 |
| `geoip-cn` | ipcidr | 所有变体 |
| `geosite-geolocation-!cn` | domain | `realip` 变体 |

每次启动会检查更新（`interval: 86400`）。下载时域名解析已通过 `nameserver-policy` 固定到 AliDNS，避免启动阶段出现依赖代理的循环。

### 分流规则

规则顺序如下：

1. **私网 / 保留地址直连**：IPv4 与 IPv6 私有/环回/链路本地/组播 CIDR，使用 `no-resolve`
2. **结构性 UDP 兜底**（位于所有域名直连规则之前）：
   ```yaml
   - AND,((NETWORK,UDP),(NOT,((RULE-SET,geoip-cn)))),PROXY
   ```
   含义：任何 UDP 流量，只要目标 IP 不在 `geoip-cn` 中，就优先走 `PROXY`
   - 解决 `redir-host` 将 DNS 域名注入连接元数据后，被 `geosite-cn` 误收录的海外域名（如部分 STUN 服务器）在无 SNI 的 UDP 场景下被误判为直连的问题
   - 不依赖具体端口或域名：STUN/TURN 使用任意端口、任意域名都能覆盖
   - 国内 IP 的 UDP 流量不会命中此条，会继续往下走并保持直连，不影响国内 STUN/TURN
3. **国内域名直连**：`RULE-SET,geosite-cn,DIRECT`
4. **realip 变体专用**：
   ```yaml
   - RULE-SET,geosite-geolocation-!cn,PROXY
   - RULE-SET,geoip-cn,DIRECT
   ```
   海外域名优先走代理，避免海外域名解析到国内 IP 时被 `geoip-cn` 误判直连
5. **fakeip 变体专用**：
   ```yaml
   - RULE-SET,geoip-cn,DIRECT,no-resolve
   ```
   只匹配直连 IP 的目标，域名不触发额外解析
6. **最终规则**：`MATCH,PROXY`

## 验证与排错

### 校验全部配置

```bash
for f in config/mihomo/client/*/*.yaml; do
  mihomo -t -d /tmp/mihomo-test -f "$f"
done
```

### 通过 Controller API 检查运行状态

```bash
curl http://127.0.0.1:9191/version
curl http://127.0.0.1:9191/proxies/PROXY
curl http://127.0.0.1:9191/rules
curl http://127.0.0.1:9191/connections
```

通过 mixed 端口测试代理：

```bash
curl -x http://127.0.0.1:7890 -I https://www.google.com
curl -x http://127.0.0.1:7890 -I https://www.baidu.com
```

### 常见现象

| 现象 | 排查方向 |
| --- | --- |
| 海外站点 `Server Not Found` | 确认 `nameserver` 使用 `#PROXY`，且 `PROXY` 当前选中节点可用；或占位符未替换 |
| 启动报 `invalid REALITY public key` / `invalid REALITY short ID` | 检查公钥是否为 base64url 43 字符、short-id 是否为偶数位十六进制 |
| 规则集下载失败 | 检查 `cdn.jsdelivr.net` 是否可直连；`proxy: DIRECT` 与 `nameserver-policy` 已配置，必要时手动放一个可用的 `./ruleset/*.mrs` |
| 切换 `realip` / `fakeip` 或 `ipv4only` / `ipv4+6` 后行为异常 | 删除 `cache.db` 或使用新的 `-d` 目录，避免旧缓存/假 IP 映射干扰 |
| TUN 未生效 | `kernel` 需 root；Windows 需要管理员或服务模式；Android 由 App 的 VPN 开关接管 |
| 暴露 Controller 风险 | `kernel` 配置的 Controller 监听 `0.0.0.0:9191` 且未设置 `secret`，请通过防火墙限制或自行添加 `secret` |

## 安全提示

- 如果需要保存真实配置，建议放在仓库外的私有文件（例如 `/var/lib/mihomo/config.yaml`），并限制文件权限
- 暴露到局域网的 Controller 建议配置 `secret`，不要无认证开放
