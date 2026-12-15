# Loon 全能去广告 Pro (Google & 国内 App)

面向 iOS / iPadOS **Loon** 的完整去广告插件：融合域名级广告/追踪拦截（`REJECT`）与主流国内 App 同域开屏广告接口重写（`[Rewrite]` + `[MITM]`）。

## 文件说明

| 文件 | 用途 |
| --- | --- |
| `Loon-AdBlock.plugin` | **推荐**：完整插件（219 条域名拦截 + 29 条 App 开屏/广告接口重写 + 18 个 MITM 主机名） |
| `Loon-AdBlock.list` | 纯规则版（219 条域名级 `REJECT`，不含 Rewrite/MITM） |

## 订阅地址

- **插件（Raw）**：
  `https://raw.githubusercontent.com/yanxing60/loon-adblock/main/Loon-AdBlock.plugin`
- **插件（jsDelivr 镜像）**：
  `https://cdn.jsdelivr.net/gh/yanxing60/loon-adblock@main/Loon-AdBlock.plugin`
- **纯规则列表（Raw）**：
  `https://raw.githubusercontent.com/yanxing60/loon-adblock/main/Loon-AdBlock.list`

## 覆盖范围

- **Google / AdMob / Analytics**：`doubleclick.net`、`googlesyndication.com`、`googleadservices.com`、`google-analytics.com`、`app-measurement.com`、`firebase-analytics` 相关域等
- **国际广告联盟与弹窗网络**：常见 Banner / 弹窗 / 原生广告 / 视频广告域
- **海外移动广告 SDK**：常见海外 App 广告与归因 SDK
- **统计 / 归因追踪**：友盟、Branch、AppsFlyer 等（分组标明「可按需关闭」，若影响 App 登录/分享/跳转可单条注释）
- **国内广告联盟与 App 广告子域**：穿山甲、优量汇、百度联盟等及主流 App 的广告 CDN/接口子域
- **App 同域开屏/广告接口重写**：微博、小红书、百度贴吧、高德、爱奇艺、优酷、豆瓣、快手、淘宝系（返回空 JSON / 空内容 / 1x1 GIF）

## 使用方法

1. 打开 Loon → **插件** → 右上角 `+` → 粘贴上面的插件 Raw URL 下载。
2. **仅 [Rule] 部分**无需证书或 MITM，下载后即拦截大部分广告域名。
3. 如需 **App 开屏广告重写（[Rewrite]）**生效：
   - 在 Loon 中开启「HTTPS 解密 (MITM)」；
   - 安装并信任 Loon 根证书（设置 → 通用 → 关于本机 → 证书信任设置）。
4. **顺序要求**：如果同时使用 [Loon-Google-AI](https://github.com/yanxing60/loon-google-ai) 分流插件，请务必在 Loon「插件」列表中把**本去广告插件排在 Google & AI 插件之前**；否则 `doubleclick.net`、`googlesyndication.com` 等域名会被 Google 规则的 `PROXY` 先行匹配，无法 `REJECT`。

## 误杀排查

- 若某 App 分享、登录、跳转异常：优先在 `[Rule]` 中注释掉「统计/归因（可按需关闭）」分组的 `umeng` / `branch` / `app.link` 等条目。
- 若某 App 开屏异常：注释 `[Rewrite]` 中对应 App 的那一行即可。
- 修改或清理对应 App 缓存后重新冷启动 App，开屏重写才会生效。

## 纯规则版

不想开启 MITM 的话，可以直接把 `Loon-AdBlock.list` 作为「远程规则」订阅，只使用域名拦截部分。
