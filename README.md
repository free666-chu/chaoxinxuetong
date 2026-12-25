# 超星学习通 · 课程页播放自动化脚本

> 单文件浏览器脚本：接管课程播放页的倍速、续播、小节推进与异常恢复。仓库只发布脚本本身，不含账号信息、课程内容或任何平台数据。

![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![single file](https://img.shields.io/badge/build-none-1f1f1f?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-0f9c3c?style=flat-square)
![release](https://img.shields.io/badge/release-v2.3.4-D4AF37?style=flat-square)

---

## 版本与发行包

仓库通过 Releases 分发，两个阶段的产物形态不同：

| 版本 | 形态 | 发行资产 | 说明 |
| :-- | :-- | :-- | :-- |
| [v2.3.4](https://github.com/free666-chu/xuexitong-auto-script/releases/tag/v2.3.4) | Windows 桌面托管程序 | `xuexitong-agent-2.3.4-lite.zip` · 20.00 MB | 托管开关默认关闭，开才刷；播放器与账号层重做 |
| [v2.3.3](https://github.com/free666-chu/xuexitong-auto-script/releases/tag/v2.3.3) | Windows 桌面托管程序 | `xuexitong-agent-2.3.3-lite.zip` · 19.04 MB | 个人数据移出程序目录（`%LOCALAPPDATA%\XTAgent`）、自带字库 |
| [v2.3.2](https://github.com/free666-chu/xuexitong-auto-script/releases/tag/v2.3.2) | Windows 桌面托管程序 | `xuexitong-agent-2.3.2-lite.zip` · 9.11 MB | 多视频小节与文档类任务点 |
| [v2.3.1](https://github.com/free666-chu/xuexitong-auto-script/releases/tag/v2.3.1) | Windows 桌面托管程序 | `xuexitong-agent-2.3.1-lite.zip` · 9.09 MB | 一键补齐环境、题库缓存、重做循环 |
| [v2.2.2](https://github.com/free666-chu/xuexitong-auto-script/releases/tag/v2.2.2) | Windows 桌面托管程序 | `xuexitong-agent-2.2.2.zip` · 4.92 MB | 稳定性修复 |
| [v2.2.1](https://github.com/free666-chu/xuexitong-auto-script/releases/tag/v2.2.1) | Windows 桌面托管程序 | `xuexitong-agent-2.2.1.zip` · 4.92 MB | 首个公开版本 |
| [1.1.0](https://github.com/free666-chu/xuexitong-auto-script/releases/tag/1.1.0) | 单文件浏览器脚本 | `1.0.0.txt` · 约 28 KB | 早期控制台脚本，下文描述的即此形态 |

2.2.x 之后是独立的 Windows 托管程序（Node.js + 本地控制台），解压后双击 `一键安装.bat` 补齐环境，再双击 `启动.bat` 运行；不再需要在浏览器控制台里粘贴脚本。1.1.0 的单文件脚本仍保留在 Releases 中，功能与下文一致。

---

## 这是什么

一段在浏览器控制台里运行的 JavaScript（IIFE），不是独立应用，也不调用任何平台私有接口。它的全部动作都发生在**你已经登录的课程播放页 DOM 上**：读取左侧课程目录树（`#coursetree`）、定位页面里的 `<video>`、设置倍速、处理暂停与卡住、视频结束后切到下一小节。

脚本以单文件形式通过 [Releases](https://github.com/free666-chu/xuexitong-auto-script/releases) 分发，仓库里不放构建产物。

## 它做哪些事

| 能力 | 说明 |
| :-- | :-- |
| 倍速播放 | 默认 1.5x，运行时可改 |
| 自动续播 | 检测到暂停立即恢复；直接恢复失败时退回静音恢复 |
| 播放保活 | 监听 `blur` / `visibilitychange` / `mouseleave`，避免切标签页被暂停 |
| 小节推进 | 视频结束 → 同章节下一节 → 下一章；遇到「章节测验」步骤按「下一步」按钮推进 |
| 失败重试 | 播放失败按 2 秒间隔重试，最多 10 次 |
| 卡住检测 | 连续 7 秒无进度视为卡住，冷却 1.5 秒后恢复 |
| 重复注入保护 | 再次注入会先销毁上一个实例（`window.__xuexitongPlayerV3`） |
| 安全停止 | 找不到可识别步骤时停止并提示，不做盲点循环 |

## 环境要求

| 项 | 要求 |
| :-- | :-- |
| 浏览器 | Chrome / Edge 等 Chromium 内核，支持 F12 控制台 |
| 页面 | 已登录的课程播放页，且能读到课程目录树 `#coursetree` |
| 网络 | 页面未内置 jQuery 时，需能加载 `code.jquery.com` 上的 jQuery 3.6.0 |
| 依赖 | 无构建、无 npm、无后端服务、无额外权限 |

## 运行方式

1. 浏览器打开课程播放页，等左侧目录树加载完成
2. 按 `F12` 切到 **Console**
3. 把 release 里的单文件脚本整段粘贴进控制台，回车
4. 看到 `=== 学习通自动刷课脚本 V3 优化版启动 ===` 即表示已接管当前页面

运行后控制台会暴露一个对象 `app`：

| 调用 | 作用 |
| :-- | :-- |
| `app.configs.playbackRate = 2` | 修改倍速（默认 1.5） |
| `app.configs.maxRetries = 20` | 修改播放失败重试次数 |
| `app.run()` | 手动启动 / 从暂停中恢复 |
| `app.nextUnit()` | 手动切到下一小节 |
| `app.destroy()` | 停止脚本并解绑全部事件监听 |

页面刷新或跳到新页面后脚本失效，需要重新粘贴。

## 配置项

| 字段 | 含义 | 默认 |
| :-- | :-- | :-- |
| `playbackRate` | 播放倍速 | `1.5` |
| `autoplay` | 是否自动起播 | `true` |
| `retryInterval` | 播放失败重试间隔（毫秒） | `2000` |
| `maxRetries` | 最大重试次数 | `10` |
| `videoCheckInterval` | 视频状态轮询间隔（毫秒） | `1000` |
| `guardNoProgressMs` | 判定卡住的无进度时长（毫秒） | `7000` |
| `guardResumeCooldownMs` | 恢复播放的冷却时间（毫秒） | `1500` |
| `autoAdvanceNoVideo` | 小节内没视频时是否自动跳过 | `false` |

## 目录结构

```
xuexitong-auto-script/
├── LICENSE               MIT 许可证
└── （仓库不含源码目录，脚本通过 Releases 分发）

Releases
├── 1.1.0
│   └── 1.0.0.txt                  单文件脚本，约 28 KB
├── v2.3.4`n│   └── xuexitong-agent-2.3.4-lite.zip 桌面托管程序（不含 runtime）`n├── v2.3.3`n│   └── xuexitong-agent-2.3.3-lite.zip 桌面托管程序（不含 runtime）`n├── v2.2.1 / v2.2.2
│   └── xuexitong-agent-*.zip      桌面托管程序
└── v2.3.1 / v2.3.2
    └── xuexitong-agent-*-lite.zip 桌面托管程序（不含 runtime）
```

## 已知限制

- 依赖页面 DOM 结构（`#coursetree`、`<video>`、步骤标题文案），页面改版后需要更新选择器
- 只在课程播放页生效，不处理登录、作业、考试
- 遇到「章节测验」只点「下一步」，不做任何自动作答
- 纯前端脚本，无法绕过平台的服务端校验逻辑

## 使用范围

- 本仓库面向浏览器自动化技术的学习与个人环境实验
- 课程学习、作业、测验与考试请本人完成，并遵守所在学校的规定与平台服务条款
- 仓库与发布件中不含任何账号凭据、课程内容或平台数据

## License

MIT
