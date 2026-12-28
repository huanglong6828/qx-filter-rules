# hongguo-lite-qx

红果短剧去广告的 Quantumult X 规则集（基础版），基于 [hongguo-lite](https://github.com/k6nfmm7dbr-commits/hongguo-lite) v1.0 转换，并结合 2026-12-20 / 12-24 手机实测抓包及社区清单（BanAD.list、home-dns-adblock、openwrt-shortdrama-adblock）补充。

## 文件

- `hongguo-lite-qx.list`：QX 分流规则（可直接粘贴到主配置 `[filter_local]` 开头，或作为远程分流订阅使用）
- `hongguo-lite-qx.conf`：独立 QX 配置（仅用于只想去广告、不需要代理时；不要覆盖已有主配置）

## 远程分流用法

在 Quantumult X 主配置 `[filter_remote]` 最上面加入：

```text
https://raw.githubusercontent.com/huanglong6828/hongguo-lite-qx/main/hongguo-lite-qx.list, tag=红果去广告, force-policy=reject, update-interval=86400, opt-parser=false, enabled=true
```

保存并重载配置后，在「网络活动」中确认 `p3-ad-sign.byteimg.com`、`lf*-mgsdk*.dailygn.com` 等域名显示 `REJECT`，正片 `*-reading-video.qznovelvod.com` 仍为 `DIRECT`。

## 注意

- 无需 JavaScript、MITM 或证书；需使用规则分流模式。
- 不拦视频 CDN（`qznovelvod.com` 的 `*-reading-video*`、`douyinvod.com`、`douyincdn.com` 等）和业务 API 主域。
- 规则作用于所有使用这些域名的 App，不限于红果短剧。
- 看广告领奖励/解锁可能失败；若金币/奖励功能异常，可先注释 `vas-lf-x.snssdk.com` 等统计规则。
- 本地补充规则不属于上游 v1.0，回滚时删除对应规则即可。

## License

MIT（规则来源于 hongguo-lite，Copyright (c) 2026 k6nfmm7dbr-commits；本地补充部分同样以 MIT 提供）。
