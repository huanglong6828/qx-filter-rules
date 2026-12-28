# qx-filter-rules

红果短剧去广告的 Quantumult X 分流规则（基础版，73 条），基于 hongguo-lite v1.0 转换，并结合实测抓包与社区开源清单补充。无需 JavaScript、MITM 或证书。

## 文件

- `hongguo-lite-qx.list`：QX 分流规则，推荐用于现有主配置
- `hongguo-lite-qx.conf`：独立 QX 配置，仅适用于不需要代理、只想去广告的场景

## 使用方式一：远程分流（推荐）

在 Quantumult X 主配置（如墨鱼自用 QX 配置）的 `[filter_remote]` **最上面**加入一行：

```text
https://raw.githubusercontent.com/huanglong6828/qx-filter-rules/main/hongguo-lite-qx.list, tag=红果去广告, force-policy=reject, update-interval=86400, opt-parser=false, enabled=true
```

如 GitHub Raw 访问不稳定，可改用 jsDelivr 镜像：

```text
https://cdn.jsdelivr.net/gh/huanglong6828/qx-filter-rules@main/hongguo-lite-qx.list, tag=红果去广告, force-policy=reject, update-interval=86400, opt-parser=false, enabled=true
```

保存并重载配置后，QX 的「配置文件 → 远程分流」中会出现“红果去广告”。放在 `[filter_remote]` 最上面可确保先于宽泛直连规则命中。QX 以后会按 `update-interval` 自动更新规则。

## 使用方式二：本地规则（粘贴到 filter_local）

1. 先备份当前主配置。
2. 打开 Quantumult X → 配置文件 → 编辑当前主配置。
3. 搜索 `[filter_local]`，把 `hongguo-lite-qx.list` 的全文粘贴到 `[filter_local]` 下一行、原有分流规则之前。
4. **只贴 `.list` 的规则内容**，不要把独立 `.conf` 里的 `[general]`、`[policy]`、`[server_*]`、`[rewrite_*]`、`[http_backend]`、`[mitm]`、`final, direct` 贴进去，也不要新增第二个 `[filter_local]`。
5. 保存并重载配置，运行模式保持「规则分流」。

注意：方式一与方式二**二选一**，不要重复添加。如果重新从远程导入覆盖主配置，本地改动可能被冲掉，需要重新添加。

## 补充：独立配置用法

如果只想去广告、不需要任何代理，可把 `hongguo-lite-qx.conf` 作为独立配置导入使用（不含节点，未匹配流量 `final, direct`）。**不要用独立配置覆盖已有的代理主配置**，否则节点、策略组和重写都会被替换。

## 验证

打开红果后，在 QX「网络活动」中确认：

- `p3-ad-sign.byteimg.com`、`lf*-mgsdk*.dailygn.com`、`ads*-normal*.zijieapi.com`、`*-reading-ad.qznovelvod.com` 等显示 `REJECT`
- 正片 `*-reading-video*.qznovelvod.com`、`v5-cold*.douyinvod.com` 等保持 `DIRECT`

部分广告内容被拦后，App 可能仍显示黑屏或空白的广告位容器，属正常现象。

## 注意

- 规则作用于所有使用这些域名的 App，不限于红果短剧；需使用规则分流模式。
- 不拦正片视频 CDN（`*-reading-video*.qznovelvod.com`、`douyinvod.com`、`douyincdn.com` 等）和业务 API 主域。
- 看广告领奖励/解锁可能失败；若金币/奖励类功能异常，可先注释 `vas-lf-x.snssdk.com` 等统计规则。
- 不保证去除全部广告；回滚时删除对应规则或远程分流条目即可。

## 开源引用

- [hongguo-lite](https://github.com/k6nfmm7dbr-commits/hongguo-lite)（原仓库已不可访问）— MIT，基础规则来源
- [xuxuliooo/Rules](https://github.com/xuxuliooo/Rules) — `list/BanAD.list`
- [abclq/home-dns-adblock](https://github.com/abclq/home-dns-adblock)
- [nethao/openwrt-shortdrama-adblock](https://github.com/nethao/openwrt-shortdrama-adblock)

各项目内容版权归原作者所有，引用部分遵循原项目许可（MIT）；本仓库整理补充部分同样以 MIT 提供。
