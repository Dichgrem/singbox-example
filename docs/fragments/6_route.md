非kernel：
```json
{
  "route": {
    "rules": [
      {
        "action": "sniff",
        "sniffer": ["http", "tls", "quic", "dns"]
      },
      {
        "inbound": "tun-in",
        "port": 53,
        "action": "hijack-dns"
      },
      {
        "inbound": "dns-in",
        "action": "hijack-dns"
      },
      {
        "ip_is_private": true,
        "outbound": "direct"
      },
      {
        "rule_set": "geosite-cn",
        "outbound": "direct"
      },
      {
        "action": "resolve"
      },
      {
        "type": "logical",
        "mode": "and",
        "rules": [
          {
            "rule_set": "geoip-cn"
          },
          {
            "rule_set": "geosite-geolocation-!cn",
            "invert": true
          }
        ],
        "outbound": "direct"
      }
    ],
    "rule_set": [
      {
        "tag": "geosite-geolocation-!cn",
        "type": "remote",
        "format": "binary",
        "url": "https://cdn.jsdelivr.net/gh/SagerNet/sing-geosite@rule-set/geosite-geolocation-!cn.srs",
        "http_client": "rule-set-direct"
      },
      {
        "tag": "geosite-cn",
        "type": "remote",
        "format": "binary",
        "url": "https://cdn.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@sing/geo/geosite/cn.srs",
        "http_client": "rule-set-direct"
      },
      {
        "tag": "geoip-cn",
        "type": "remote",
        "format": "binary",
        "url": "https://cdn.jsdelivr.net/gh/Loyalsoldier/geoip@release/srs/cn.srs",
        "http_client": "rule-set-direct"
      }
    ],
    "final": "GLOBAL",
    "default_http_client": "rule-set-direct",
    "default_domain_resolver": "public"
  }
}
```

### http_clients（sing-box 1.14.0 新增）

rule-set 下载通道的顶层声明（1.14 起 `download_detour` 废弃，1.16 移除），无 detour 表示系统直连下载：

```json
"http_clients": [
  {
    // 直连下载 rule-set（无 detour = 系统直连；1.14 禁止 detour 到空 direct）
    "tag": "rule-set-direct"
  }
],
```

kernel:
```json
  "route": {
    "rules": [
      {
        "action": "sniff",
        "sniffer": [
          "http",
          "tls",
          "quic",
          "dns"
        ]
      },
      {
        "inbound": "tun-in",
        "port": 53,
        "action": "hijack-dns"
      },
      {
        "inbound": "dns-in",
        "action": "hijack-dns"
      },
      {
        "ip_is_private": true,
        "outbound": "direct"
      },
      {
        "rule_set": "geosite-cn",
        "outbound": "direct"
      },
      {
        "action": "resolve"
      },
      {
        "type": "logical",
        "mode": "and",
        "rules": [
          {
            "rule_set": "geoip-cn"
          },
          {
            "rule_set": "geosite-geolocation-!cn",
            "invert": true
          }
        ],
        "outbound": "direct"
      }
    ],
```

## 说明

- sniff 字段为协议嗅探，会主动从 HTTP Header/TLS ClientHello/QUIC SNI 提取域名，这样``"rule_set": "geosite-cn"``才可以正常工作。`sniff` 必须放在所有依赖域名的规则之前，否则首包只有 IP，域名类规则匹配不到。
- resolve 为规则动作，把目标从域名解析成 IP。TUN 入口的流量本身带目标 IP，走不到这一步；mixed（系统代理）入口只有域名，不加 `resolve` 的话 ``"rule_set": "geoip-cn"`` 永远匹配不上，未收录在 geosite-cn 里的国内站会被当成海外流量走代理。解析结果会进 DNS 缓存，对 IP 目标则是空操作。
- geosite-geolocation-!cn 配合 `invert` 做防误判：只有「IP 属于国内」且「域名不属于海外」才直连，避免被污染或走海外 CDN 的域名因为解析到国内 IP 而被误直连。
- fakeip 变体的目标地址是 fake IP（198.18.0.0/15），IP 类规则本来就匹配不到，所以只调整 sniff 顺序，不加 `resolve` 和 `geolocation-!cn`。
- tun-in 表示劫持所有经过 TUN 的 53 端口流量，因为现在越来越多应用绕过系统 DNS.momo 的配置中没有 tun-in,因为 momo 运行在 OpenWrt 路由器上，一般无法绕过.
- hijack-dns 字段为 DNS 劫持，防止 DNS 绕过 sing-box.
- ip_is_private 表示私有 IP 直连，如10.0.0.0/8和192.168.0.0/16等等.
- geosite-cn 表示中国域名直连.
- geoip-cn 表示中国 IP 直连.
- rule_set 表示从远程下载的中国域名和IP规则，使用 sing-box 原生.srs格式.
- http_client 为 rule-set 的下载通道（sing-box 1.14.0 新增，替代已废弃的 download_detour），无 detour 表示系统直连下载；default_http_client 为 route 默认下载通道，对应顶层 http_clients 中声明的 tag.
- final 为 "GLOBAL" 表示未匹配规则的流量全部走 GLOBAL，GLOBAL 又指向 selector 或者 urltest.
- 该配置效果为连接进入 sing-box -> 协议嗅探（sniff）-> DNS 劫持（hijack-dns）-> 局域网/IP直连 -> 国内域名直连 -> 域名解析成 IP（resolve）-> 国内 IP 且非海外域名直连 -> 其余流量走 GLOBAL.
