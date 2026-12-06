# BiliBili CDN Switch v2（Loon 自选节点插件）

[![Loon](https://img.shields.io/badge/Loon-3.5.1%2B-2563EB?style=flat-square)](https://nsloon.app/)
[![Zero JS](https://img.shields.io/badge/External%20JS-None-10B981?style=flat-square)](#)
[![No BoxJs](https://img.shields.io/badge/BoxJs-Not%20Required-FB7299?style=flat-square)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-64748B?style=flat-square)](./LICENSE)

> **一句话说人话**：给 B 站视频换一条不堵车的高速公路——**在 Loon 里填一个域名就行，不用装 BoxJs，没有外部脚本，也不怕插件更新覆盖。**

---

## 1. 它到底做了什么？

![一图看懂：它怎么帮 B 站视频换一条不堵的路](./assets/how-it-works.svg)

---

## 2. 怎么装？3 步搞定

**复制下方插件链接，粘贴到 Loon「配置 → 插件」添加：**

```text
https://raw.githubusercontent.com/w-kun/Loon-BiliBili-CDN-Switch/main/BiliBili_CDN_Switch_v2.plugin
```

> iPhone / iPad 已安装 Loon 可尝试一键拉起：[点此在 Loon 中导入](loon://import?plugin=https://raw.githubusercontent.com/w-kun/Loon-BiliBili-CDN-Switch/main/BiliBili_CDN_Switch_v2.plugin)

![Loon 插件面板与三步上手图解](./assets/panel-setup.svg)

---

## 3. 管什么 vs 刻意不管什么？

![精准分流：插件管什么 vs 刻意不管什么](./assets/coverage-map.svg)

> 已与官方 `Biliverse/Redirect v0.2.24` 的 **12 条基础视频 URL 重写规则**做过 528 组模拟请求核对，默认模式下的海外视频匹配范围完全一致；PCDN / MCDN 因涉及专用端口与参数解析，刻意不硬改以保证播放稳定。

---

## 4. 为什么不用 BoxJs 或手写本地规则？

| 方案 | 换一次 CDN 要改几处 | 怕不怕插件更新覆盖 | 额外依赖 |
| :--- | :--- | :--- | :--- |
| 官方 Redirect + BoxJs | 需进数据查看器改 JSON，下拉框无法自填 | 不怕，但步骤繁琐 | BoxJs + 外部 JS |
| 手改 Loon 本地 `[Rewrite]` | 每次打开配置文件手改正则 | 不怕，但不方便频繁测速 | 无 |
| **本插件（CDN Switch v2）** | **Loon 插件面板 1 个输入框直接改** | **独立插件，不会覆盖** | **零依赖（纯原生规则）** |

---

## 5. 常用参考节点（测速用）

不同地区与运营商速度差异很大，下面仅列出社区脚本 [`maxzrb/bilibiliccb`](https://github.com/maxzrb/bilibiliccb) 中收录的部分候选域名，建议按实际播放体验自行切换测试：

| 地区 | 候选 CDN 域名（直接填入输入框，勿加 `https://`） |
| :--- | :--- |
| 北京（默认） | `cn-bj-fx-01-04.bilivideo.com` |
| 北京备用 1 | `cn-bj-cc-03-14.bilivideo.com` |
| 北京备用 2 | `cn-bj-se-01-03.bilivideo.com` |
| 山东济南 | `cn-sdjn-cm-02-01.bilivideo.com` |
| 山东青岛 | `cn-sdqd-cu-01-01.bilivideo.com` |

> **小提示**：目标节点必须是 `*.bilivideo.com` 且能正常提供视频资源；如果切换后出现 `403` 或一直转圈，换一个节点或暂时关掉「启用 CDN 重定向」即可恢复。

---

## 6. 怎么确认真的生效了？

1. 完全划掉并重新打开哔哩哔哩 App，播放一个视频。
2. 打开 Loon **「请求记录」**，点开任意一条 `upos-*-mirrorakam.akamaized.net` 或 `upos-sz-mirror*ov.bilivideo.com` 请求。
3. 看到 **「修改后地址」** 变成你填写的域名，且视频能持续缓冲、无 `403` 报错，就大功告成了。

---

## 交互式图解（离线可玩）

想亲手测试哪些链接会被改写、填错域名时安全校验怎么拦住它？下载仓库里的 [`docs/eli5-guide.html`](./docs/eli5-guide.html) 用任意浏览器直接打开，就能运行与本插件完全一致的**实时规则模拟器**。

---

## 致谢与说明

- 匹配范围参考并核对了 [Biliverse/Redirect](https://github.com/Biliverse/Redirect) `v0.2.24` 的基础重写规则。
- 参考节点示例来自 [maxzrb/bilibiliccb](https://github.com/maxzrb/bilibiliccb)。
- 仅包含纯 Loon 原生配置规则（[查看完整 32 行源码](./BiliBili_CDN_Switch_v2.plugin)），无任何远端脚本或数据上报。
