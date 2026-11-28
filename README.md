# TVBox / 影视仓 配置

给海信电视（VIDAA 安卓分支）用的影视仓配置。所有源都经实际测试，不是抄来的列表。

## 配置地址（影视仓 → 设置 → 配置地址）

```
https://cdn.jsdelivr.net/gh/leonxu-ai/tvbox-src@main/config.json
```

jsDelivr 没反应时换这几个（内容完全一样）：

```
https://ghfast.top/https://raw.githubusercontent.com/leonxu-ai/tvbox-src/main/config.json
https://gh-proxy.com/https://raw.githubusercontent.com/leonxu-ai/tvbox-src/main/config.json
https://fastly.jsdelivr.net/gh/leonxu-ai/tvbox-src@main/config.json
```

## 里面是什么

| 项目 | 数量 | 怎么验证的 |
|---|---|---|
| 点播站点 | 26 个 | 列表接口出片单 → 详情接口出播放地址 → 搜「庆余年」实测命中 |
| 直播频道 | 50 个（CCTV1–17 + 33 卫视） | m3u8 可拉 → 解析出分片 → **实际拉首个 .ts 分片成功** |
| 直播线路 | 95 条主备 + 1 条自动更新列表 | 同上 |

- 全部 26 个站点都是 `type: 1` 标准 JSON API，**不需要 spider jar**，零依赖。
- `lives` 里最后一条指向 best-fan 的每日自动构建列表，作为长期兜底。
- 冗余地址：`config-full.json` 是 548 站点全量版（死站多，别当主力）。

## 文件

| 文件 | 说明 |
|---|---|
| `config.json` | 精简版（推荐） |
| `config-full.json` | 完整版，548 站点 |
| `live.m3u` | 纯直播 m3u，给 Kodi / VLC / 其它播放器 |
| `spider.png` | spider jar 改名而来（jsDelivr 拒绝分发 .jar），MD5 `3f9b9cac793a3e9b818131c8a7208800` |

## 更新

源会失效。要刷新时在本地跑 `tools/` 下的六个脚本（probe_sources → verify_sites →
verify_deep → merge_live → verify_segments → gen_config），然后 `publish.py` 推上来。

jsDelivr 对 `@main` 有约 12 小时缓存；要立刻生效就用上面的 ghfast / gh-proxy 地址（它们实时读 raw）。
