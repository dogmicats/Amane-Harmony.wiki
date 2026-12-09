# Amane-Harmony Wiki

给自建 [Amane](https://github.com/sqzw-x/amane) 媒体库的鸿蒙原生客户端 + 旁挂服务。

**当前文档对应 3.0.0。** 除了原有的高级筛选、随机剧照瀑布流、多源自动补字幕、演员墙与 mpv 播放，3.0.0 新增**自然语言搜索**、**剧情章节拆解与视觉小说**、**剧照画廊与以图找相似**、**演员新作追更雷达与写真/剧照反差翻转**、**剧情桥段标签**以及**一片一色氛围光**。AI 接口与本地视觉模型均按需开启，不配不影响正常使用；**从 2.9.x 升级到 3.0.0 需重拉一次 Docker 镜像**以启用新增的 `ffmpeg` 与视觉依赖。

## 从这里开始

| 要做的事 | 页面 |
|---|---|
| 第一次部署旁挂服务 | [安装](安装) |
| 装 App 到手机 | [安装](安装#装-app) |
| 看功能与截图 | [功能](功能) |
| 了解 3.0 AI 与视觉引擎配置 | [AI 与视觉引擎指南](https://github.com/dogmicats/Amane-Harmony/blob/main/docs/AI_VISION.md) |
| 已经有旧版，想升级 | [升级服务端](升级服务端) |
| 出问题了 | [常见问题](常见问题) |
| 想知道能不能用我的上游版本 | [兼容性](https://github.com/dogmicats/Amane-Harmony/blob/main/docs/COMPATIBILITY.md) |
| 用 AI 助手代劳部署 | [安装](安装#一句话交给-ai-助手) |

## 三个部件

- **Amane**：上游镜像，负责刮削、入库、转码与直出。本项目不改它。
- **amane-user**：旁挂服务（8770），负责收藏、历史、首页聚合、高级筛选（含共演检索）、自然语言搜索、图片与播放代理（网盘源块缓存 + 并行预取）。需与 Amane 同机或共享同一个 data 目录，它直读 `amane.db`。
- **Amane-Harmony**：手机上的 App，连上面两个服务。

## 架构

```
手机 App（ArkUI + mpv）
   │ 元数据 / 收藏 / 历史      │ 播放流（Range）
   ▼                          ▼
amane-user :8770  ── ExtensionHost（由 server/extensions.json 加载，12 个公开扩展）
                     ├─ actors / facets / subtitles / stills / highlights / trailers
                     ├─ collections / ratings / watch_later
                     └─ plot_chapters / radar / vision（3.0 新增：剧情小说 / 发售雷达 / 视觉搜片）
   │ 只读 SQLite + HTTP
   ▼
amane :8000（官方镜像）
```

## 版本

当前文档对应 **3.0.0**。变更见 [CHANGELOG](https://github.com/dogmicats/Amane-Harmony/blob/main/CHANGELOG.md)。
