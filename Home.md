# Amane-Harmony Wiki

给自建 [Amane](https://github.com/sqzw-x/amane) 媒体库的鸿蒙原生客户端 + 旁挂服务。

**当前文档对应 2.9.2。** 新增字幕自动化工作台与异步任务中心（全库体检、双源内容打分挑最优、进度可看可取消）、我的口味与推荐系统，并换上全新 3D 液态玻璃丝带图标、默认「蔷薇」主题与重塑的播放器/底栏手感；2.9.2 起待下载和几个发现页可以左右滑卡选片，手动搜字幕能看候选评分、片库已有字幕直接选。客户端与旁挂服务请配套升级；只升手机、保留旧服务端时，自动补字幕与多库甄选会受限。

## 从这里开始

| 要做的事 | 页面 |
|---|---|
| 第一次部署旁挂服务 | [安装](安装) |
| 装 App 到手机 | [安装](安装#装-app) |
| 看功能与截图 | [功能](功能) |
| 已经有旧版，想升级 | [升级服务端](升级服务端) |
| 出问题了 | [常见问题](常见问题) |
| 想知道能不能用我的上游版本 | [兼容性](https://github.com/dogmicats/Amane-Harmony/blob/main/docs/COMPATIBILITY.md) |
| 用 AI 助手代劳部署 | [安装](安装#一句话交给-ai-助手) |

## 三个部件

- **Amane**：上游镜像，负责刮削、入库、转码与直出。本项目不改它。
- **amane-user**：旁挂服务（8770），负责收藏、历史、首页聚合、共演 / 甄选检索、搜索联想、图片与播放代理（网盘源块缓存 + 并行预取）。需与 Amane 同机或共享同一个 data 目录，它直读 `amane.db`。
- **Amane-Harmony**：手机上的 App，连上面两个服务。

## 架构

```
手机 App（ArkUI + mpv）
   │ 元数据 / 收藏 / 历史      │ 播放流（Range）
   ▼                          ▼
amane-user :8770  ── ExtensionHost（由 server/extensions.json 加载）
                     ├─ actors / facets / subtitles / stills / highlights
                     └─ trailers / collections / ratings / watch_later
   │ 只读 SQLite + HTTP
   ▼
amane :8000（官方镜像）
```

## 版本

当前文档对应 **2.9.2**。变更见 [CHANGELOG](https://github.com/dogmicats/Amane-Harmony/blob/main/CHANGELOG.md)。
