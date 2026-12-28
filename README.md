# 📺 TVBox 影视仓 / 影视 播放源整合

> 把零散、失效、需要代理的源，整理成**电视能直接打开**的订阅文件。点播 + 直播，每日自动测活更新。

![点播主订阅](https://img.shields.io/badge/点播主订阅-104源-brightgreen) ![快速精选](https://img.shields.io/badge/快速精选-88源-success) ![直播频道](https://img.shields.io/badge/直播频道-1302-blue) ![直播可播](https://img.shields.io/badge/实测可播-339频道-blueviolet) ![更新](https://img.shields.io/badge/每日自动更新-orange) ![License](https://img.shields.io/badge/license-MIT-lightgrey) [![每日源自动更新](https://github.com/lhw828/tvbox-sources/actions/workflows/daily_test.yml/badge.svg?branch=main)](https://github.com/lhw828/tvbox-sources/actions/workflows/daily_test.yml)

---

## 📊 当前状态（打开即见）

> 本节由脚本自动更新，数字均为**直连实测**（模拟电视、无代理），不是理论值。

<!-- STATUS:START -->
> 最近一次点播检测：2026-12-29 02:12:53 CST（直连(模拟电视,无代理)）
> 点播：收录 **244** 源 → 电视可用 **107** 源（主订阅 **107** ｜ 快速精选 **100** ｜ 改写救活 **35** ｜ 失效隔离 **137** ｜ 前置广告降权 **0**）
> 直播：最近构建 2026-12-27 22:55:28 CST ｜ **1287** 频道（实测可播 **318**） / **1963** 条线路 ｜ 线路台账 **1139** 条（本次可播 **476**） ｜ 分 **10** 组
<!-- STATUS:END -->

### 订阅地址（复制即用）

电视**无需代理、无需翻墙**，整条复制粘贴到影视仓 / TVBox 的订阅地址栏即可。

**📺 点播（看剧 / 电影）**

- **主订阅（推荐）**：<https://cdn.jsdelivr.net/gh/lhw828/tvbox-sources@main/subscriptions/tvbox.json>
- **快速精选**（低延迟）：<https://cdn.jsdelivr.net/gh/lhw828/tvbox-sources@main/subscriptions/tvbox_fast.json>
- **纯链接 TXT**：<https://cdn.jsdelivr.net/gh/lhw828/tvbox-sources@main/subscriptions/tvbox.txt>
- **按来源分组**（含「大象」分组）：<https://cdn.jsdelivr.net/gh/lhw828/tvbox-sources@main/subscriptions/by_source.json>

**📡 直播（电视频道）**

- **稳定源（推荐）**：<https://cdn.jsdelivr.net/gh/lhw828/tvbox-sources@main/subscriptions/iptv_own.json>
- **实测可播精选**：<https://cdn.jsdelivr.net/gh/lhw828/tvbox-sources@main/subscriptions/iptv_verified.m3u>
- **全量 m3u**：<https://cdn.jsdelivr.net/gh/lhw828/tvbox-sources@main/subscriptions/iptv_own.m3u>

### 核心特点

- **点播**：按「无广告优先 → 组内延迟」排序，名称前的 `001./002.` 即排名；低延迟精选单独放 `tvbox_fast.json`；带前置广告的源（如影视仓/OK影视分发域名）即便快也整体后置、不进精选。
- **直播**：同频道多线路合并，按质量轮转——优质线路（连续成功≥3次）靠前、冷藏线路（连续失败≥3次）置末尾，每周日全量复扫一次让冷藏线路"复活"，某条挂了电视端可自动切下一条。
- **稳定 / 短效分离**：央视频匿名签发、聚盒聚合等易过期源不进每日流水线，单独存放，避免误选失效线路。
- **多上游互备**：老刘备、Kimentanm、范明明、YanG、akira 三源、NativeWasmTv、vbskycn/iptv、iptv-org/iptv —— 单一来源挂了不影响整体。
- **零代理直连**：GitHub 源统一改写为 `cdn.jsdelivr.net`；失效源隔离、失败自动回退，永不返回空订阅。

### 更新与兜底

- 每日**北京时间 15:37**（UTC 07:37，低负载时段）自动跑点播 + 直播两套流水线，可用则更新、失效则移出；Actions 页面可随时手动触发。
- 每次推送后自动刷新 jsDelivr CDN，订阅几分钟内生效；若未生效可加 `?t=时间戳`，`@main` 与 `@refs/heads/main` 等价。
- 任一构建步骤失败或可用源骤降超 50% 时，自动从 `data/last_good/` 回退上次成功快照，电视端永不报错。

---

## 📡 如何使用（电视端）

在影视仓 / TVBox / 影视 的「设置 → 订阅 / 配置地址 / 仓库」中粘贴上方地址即可。直播稳定源与短效备用源**互不干扰**：

| 类别 | 来源 | 更新方式 | 订阅地址 |
|---|---|---|---|
| **✅ 稳定源（推荐）** | 老刘备 / Kimentanm / 范明明 / YanG / akira / NativeWasmTv / vbskycn/iptv / iptv-org/iptv | 每日自动刷新与探测 | [`iptv_own.json`](https://cdn.jsdelivr.net/gh/lhw828/tvbox-sources@main/subscriptions/iptv_own.json) |
| **⚠️ 短效备用源** | 央视频匿名签发 / 聚盒聚合 | **不进每日流水线**，按需手动刷新 | [`live_unstable.json`](https://cdn.jsdelivr.net/gh/lhw828/tvbox-sources@main/subscriptions/live_unstable.json) |

> 稳定源线路优先级：优质 → 实测可播 → 电视专用协议(mitv/rtmp) → 运营商直连 → 普通 m3u8 → 带鉴权 → 冷藏。`mitv://` 为小米电视专用协议，探测工具测不出但电视上可播，已保留。
> 上游备用（vbskycn `iptv4.txt`、iptv-org `cn.m3u`）优先级最低（9 / 10），同频道有其他可播线路时不会抢占前排；iptv-org 源已静态过滤地区锁、非全天、海外 CDN 与鉴权频道。详情见 [`reports/live_own_report.md`](reports/live_own_report.md)。统计与台账见 `data/live_line_quality.json`。

---

## 🏆 相比其他源项目的优势

| 对比项 | 常见做法 | 本项目 |
|---|---|---|
| **电视直连** | GitHub 源需代理 / gh-proxy，代理常失效 | 统一改写为 `cdn.jsdelivr.net`，**电视零代理直连** |
| **失效源处理** | 挂了仍留在列表里，电视端反复卡顿 | 每日实测，**失效自动隔离**，不污染主订阅 |
| **前置广告** | 低延迟广告源霸占前排 | 识别落地页广告并**整体降权**，不进精选 |
| **直播质量** | 静态列表，线路挂了就黑屏 | **多线路 + 质量轮转**，优质靠前、失败冷藏、每周复活 |
| **稳定性分级** | 签发源/短效源混在主列表，频繁失效 | 稳定源与短效源**物理分离**，各按合适频率更新 |
| **失败兜底** | 更新失败返回空订阅，电视端直接报错 | `last_good` 快照**自动回退**，永不返回空 |
| **可维护性** | 手工整理，难以持续 | 全脚本化 + **每日自动更新 + CDN 自动刷新** |

---

## 📁 目录结构

```
tvbox-sources/
├── subscriptions/          # 最终给电视用的订阅文件（直接用这里）
│   ├── tvbox.json / tvbox_fast.json / tvbox.txt / by_source.json   # 点播
│   ├── iptv_own.json / iptv_own.m3u / iptv_verified.m3u            # 直播稳定源
│   ├── live_*.txt          # 稳定源分组明细
│   ├── live_unstable.*     # 短效备用源(m3u/txt/json)
│   └── ntv_all.m3u / ntv_webview.txt   # nTv 插件清单(非影视仓)
├── sources/                # 分类隔离：dead.json(失效) / rewritten.json(改写) / adult.json(大象) / ad_gated.json(广告降权)
├── data/
│   ├── all_sources.json / extra_seeds.json / juhe_sources.json   # 源集合与种子
│   ├── tv_result.json      # 直连检测原始结果
│   ├── iptv_own_channels.json / live_line_quality.json           # 直播频道与线路台账
│   └── last_good/          # 上次成功的订阅快照（失败时回退）
├── reports/                # 检测报告与资产清单
├── scripts/                # 抓取 / 测活 / 构建 / 一键更新脚本
│   ├── update_all.sh       # 点播一键更新
│   ├── update_live.sh      # 直播稳定源一键更新(含 iptv-org 抓取)
│   ├── iptvorg_fetch.py    # iptv-org/iptv 中国大陆源抓取+静态预筛
│   ├── live_quality.py     # 直播线路质量轮转台账
│   └── purge_jsdelivr.py   # CDN 缓存刷新
└── .github/workflows/daily_test.yml   # 每日自动检测并更新
```

---

## 🔄 本地更新

```bash
pip install requests
bash scripts/update_all.sh           # 更新点播源
bash scripts/update_live.sh          # 更新直播稳定源（每日流水线）
bash scripts/update_unstable_live.sh # 按需刷新短效源（央视频签发/聚盒/webview）
python scripts/purge_jsdelivr.py     # 手动清 CDN 缓存（可选）
```

> 短效源**不要**每日跑。电脑直连外网不通时可设 `TVBOX_PROXY=http://127.0.0.1:2080`（仅用于抓取上游；电视可用性检测始终走直连）。
> 新增稳定直播源：编辑 `scripts/live_probe_all.py` 与 `scripts/build_own_live.py` 的 `SOURCE_FILES`。

---

## 🔧 改写规则

| 原始形式 | 电视友好地址 |
|---|---|
| `raw.githubusercontent.com/u/r/branch/path`、`github.com/u/r/blob/branch/path` | `cdn.jsdelivr.net/gh/u/r@branch/path` |
| `gh-proxy.com` / `ghproxy.net` / `fastgit.cc` / `ghfast.top` 等代理前缀 | `cdn.jsdelivr.net/gh/...` |
| `raw.bgithub.xyz/u/r/branch/path` | `cdn.jsdelivr.net/gh/u/r@branch/path` |
| 含中文的路径 | 自动做百分号编码 |

只有改写后**直连复测通过**的才进入主订阅；改不活的进 `sources/dead.json`。

---

## ⚠️ 免责声明

- 本项目**不存储任何视频内容**，仅整理公开网络的订阅配置地址；
- 所有资源来自互联网，仅供学习研究，请勿用于商业用途；
- 源的可用性随时间变化，不保证长期有效；请使用方遵守当地法律法规。

---

## 📄 License

[MIT](LICENSE)
