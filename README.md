# qx-filter-rules

红果短剧去广告的 Quantumult X 分流规则（基础版 79 条），基于 hongguo-lite v1.0 转换，并结合实测抓包与社区开源清单补充。无需 JavaScript、MITM 或证书。

## 文件说明

| 文件 | 说明 | 默认启用 |
| --- | --- | --- |
| `hongguo-lite-qx.list` | Quantumult X 分流规则（基础版） | 推荐 |
| `qx-plus-rewrite.list` | 进阶版重写规则（返回空 JSON） | 可选，需 MITM |
| `qx-plus-mitm.txt` | 进阶版 MITM 主机名列表 | 可选，需 MITM |
| `LICENSE` | MIT 许可证 | - |

## 安装

### 方式一：远程分流（推荐）

在 Quantumult X 主配置的 `[filter_remote]` **最上面**加入一行。推荐使用 jsDelivr 镜像（GitHub Raw 在部分网络下会返回 429）：

```text
https://cdn.jsdelivr.net/gh/huanglong6828/qx-filter-rules@main/hongguo-lite-qx.list, tag=红果去广告, force-policy=reject, update-interval=86400, opt-parser=false, enabled=true
```

备用镜像：

```text
https://fastly.jsdelivr.net/gh/huanglong6828/qx-filter-rules@main/hongguo-lite-qx.list, tag=红果去广告, force-policy=reject, update-interval=86400, opt-parser=false, enabled=true
```

GitHub Raw（如返回 429 请改用上面镜像）：

```text
https://raw.githubusercontent.com/huanglong6828/qx-filter-rules/main/hongguo-lite-qx.list, tag=红果去广告, force-policy=reject, update-interval=86400, opt-parser=false, enabled=true
```

保存并重载配置后，QX 的「配置文件 → 远程分流」中会出现“红果去广告”。放在 `[filter_remote]` 最上面可确保先于宽泛直连规则命中。QX 以后会按 `update-interval` 自动更新规则。

### 方式二：本地规则（filter_local）

1. 先备份当前主配置。
2. 打开 Quantumult X → 配置文件 → 编辑当前主配置。
3. 搜索 `[filter_local]`，把 `hongguo-lite-qx.list` 的全文粘贴到 `[filter_local]` 下一行、原有分流规则之前。
4. 保存并重载配置，运行模式保持「规则分流」。

注意：方式一与方式二**二选一**，不要重复添加。如果重新从远程导入覆盖主配置，本地改动可能被冲掉，需要重新添加。

## 重要：屏蔽 QUIC（UDP 443）

QX 的分流规则只能按域名、IP 等匹配，**无法按协议或端口拦截**；而字节系广告 SDK 会通过 QUIC（UDP 443）直连 CDN IP，QUIC 的 SNI 经过加密，域名规则匹配不到，广告内容会绕过 `.list` 的 `REJECT` 规则加载。

请确认主配置 `[general]` 中启用：

```ini
udp_drop_list = 443, STUN, QUIC
```

如果主配置里已有被注释的 `#udp_drop_list = 443, STUN, QUIC`，删掉前面的 `#`；没有则在 `[general]` 下新增这一行。保存并重载配置即可。这样 QUIC 会被丢弃，App 自动回退到 TCP HTTPS，域名规则就能生效。

不要用 `ip-cidr` 去封抓到的 CDN IP：这些 IP 是共享边缘节点且会轮换，容易误伤正片和其他正常业务。

## 可选进阶版（MITM）

基础版把广告域名 `REJECT` 后，App 可能仍显示黑屏/空白的广告位或残留按钮。进阶版把广告请求接口改写为返回空 JSON `{}`（HTTP 200），让 App 认为没有广告，可能消除广告壳。

进阶版**默认不启用**，并且依赖 MITM 解密 HTTPS：

1. 将 `qx-plus-rewrite.list` 里的两条规则加入主配置 `[rewrite_local]`；也可以把该文件的 Raw 地址加入 `[rewrite_remote]` 作为远程重写使用。
2. 将 `qx-plus-mitm.txt` 中的域名追加到主配置 `[mitm]` 的 `hostname = ...` 末尾（保留原有域名，用逗号分隔）。
3. 在 QX 中开启 MITM，并安装、信任 QX 根证书：iOS「设置 → 通用 → VPN 与设备管理」安装描述文件，再到「设置 → 通用 → 关于本机 → 证书信任设置」中信任 QX 证书。
4. 保存并重载配置后测试。

风险与回退：进阶版需要解密 `*.snssdk.com`（字节主 API 域）等域名；如果红果启用了证书固定，会出现打不开或一直转圈。遇到问题时删除 `[rewrite_local]` 中新增的两条规则、从 `[mitm]` 的 hostname 中移除上述域名并关闭 MITM，即可退回基础版。能否消除黑屏广告壳取决于广告是否走 `/api/ad/` 接口，需要实际测试。

## 验证

打开红果后，在 QX「网络活动」中确认：

- `p3-ad-sign.byteimg.com`、`lf*-mgsdk*.dailygn.com`、`ads*-normal*.zijieapi.com`、`*-reading-ad.qznovelvod.com` 等显示 `REJECT`
- 正片 `*-reading-video*.qznovelvod.com`、`v5-cold*.douyinvod.com` 等保持 `DIRECT`

部分广告内容被拦后，App 可能仍显示黑屏或空白的广告位容器，属正常现象；进阶版就是针对这种情况的可选方案。

## 注意事项

- 规则作用于所有使用这些域名的 App，不限于红果短剧；需使用规则分流模式。
- 不拦正片视频 CDN（`*-reading-video*.qznovelvod.com`、`douyinvod.com`、`douyincdn.com` 等）和业务 API 主域。
- 看广告领奖励/解锁可能失败；若金币/奖励类功能异常，可先注释 `vas-lf-x.snssdk.com` 等统计规则。
- 不保证去除全部广告；回滚时删除对应规则或远程分流条目即可。

## 开源引用

- [hongguo-lite](https://github.com/k6nfmm7dbr-commits/hongguo-lite)（原仓库已不可访问）— MIT，基础规则来源
- [xuxuliooo/Rules](https://github.com/xuxuliooo/Rules) — `list/BanAD.list`
- [abclq/home-dns-adblock](https://github.com/abclq/home-dns-adblock)
- [nethao/openwrt-shortdrama-adblock](https://github.com/nethao/openwrt-shortdrama-adblock)

各项目内容版权归原作者所有，引用部分遵循原项目许可（MIT）。

## 许可证

本仓库以 [MIT License](LICENSE) 提供。`hongguo-lite-qx.list` 源自 hongguo-lite（MIT，Copyright (c) 2026 k6nfmm7dbr-commits），上游版权声明保留在规则文件中。
