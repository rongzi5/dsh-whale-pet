# DeepSeek Harness 虎鲸桌宠

[English](README.md) | 中文

为 DeepSeek Harness 提供的常驻 3D 虎鲸伙伴。它栖息在浏览器边缘，会根据工作状态做出反应，也能聊天或通过 Host 派发真实任务。

## 安装

### Desktop：安装 GitHub Release

从 [v0.2.1-rc.3 GitHub Release](https://github.com/rongzi5/dsh-whale-pet/releases/tag/v0.2.1-rc.3) 下载 `deepseek-ai-dsh-client-ui-whale-pet-0.2.1-rc.3.tgz`。打开 DeepSeek Harness Desktop 的 **Plugins** 页面，选择 **Install bundle**，选中下载的 `.tgz` 并确认；如有提示则重启 Desktop。Desktop 自行管理保留的 `desktop` profile，不要对它运行 profile 安装脚本。

### CLI / Web profile

仓库已包含 `lib/` 预构建文件。运行 `dsh` 的机器需要 Node.js 22 或更新版本。下载或克隆仓库后运行：

```sh
node install-profile.mjs web
```

安装器会把插件复制到 `$DSH_HOME/profiles/web/plugins/ui-whale-pet` 并登记到 profile。随后重启 `dsh web` 并强制刷新浏览器。也可以把 `web` 换成其他 CLI/Web profile 名称；此脚本不会安装到 `desktop`。

## 使用与交互

| 操作 | 反应 |
| --- | --- |
| 悬停 | 虎鲸看向指针并回应爱心；睡觉时悬停或拖拽会唤醒它。 |
| 点击身体 | 轮播名字、相伴天数和最近会话回顾。 |
| 点击尾巴 / 背鳍 / 鳍 | 尾巴冒爱心并巡游；背鳍立即巡游；鳍吐泡泡。 |
| 右键 | 打开聊天、记忆、改名、大小、角落吸附、回角落和隐藏选项。Enter/Space 可激活菜单项；Esc 或点击菜单外关闭。 |
| 拖拽 | 命中区域贴合身体轮廓；启用吸附时，松手会滑向最近角落。大力或长时间拖拽会触发短暂眩晕。 |
| `Ctrl`/`Cmd` + `Alt` + `W` | 显示或隐藏桌宠，隐藏时也能使用。 |

会话连续 60 秒无活动、agent 处于空闲且你没有输入时，虎鲸会睡着：闭上眼睛，身体收成圆润、贴近地面的休息姿势，呼吸变慢并轻轻摆动。原有漂浮的 `Zzz` 睡眠标记仍会显示。悬停或拖拽会立即唤醒。

名字、位置、大小、隐藏状态、角落吸附偏好、聊天选择和记忆都会保存在浏览器 `localStorage`。大小范围为 50%–150%。会话反应和进度功能依赖 DSH 会话集成。

## 会话反应、聊天与配置

桌宠会跟随当前 DSH 会话变化：agent 工作时加快游动，长回合时专注，工具失败时示警，任务或里程碑完成时庆祝，你输入时倾听，会话等待审批或答复时提醒。agent 忙碌时点击桌宠可看到简短进度。反应来自会话状态；普通动画不需要 LLM。

在右键菜单选择 **和鲸鲸聊天**。内联输入最多 200 字，按 Enter 发送，按 Esc 或点击外部关闭。回复显示在气泡中，Host 支持 SSE 时会流式出现。模型和思考强度选择器使用 DSH 模型服务，并会记住选择。

浏览器只访问同源 Host 路由 `/api/whale-pet`，API Key 留在服务端。存在 DSH `ctx.llm` 服务时优先使用其配置；直连上游模式按以下顺序取 Key：插件 `config.apiKey`、`DSH_WHALE_API_KEY`（其次 `DEEPSEEK_API_KEY`）、DSH credentials 服务。仅直连模式使用 `DSH_WHALE_API_BASE`（默认 `https://api.deepseek.com`）和 `DSH_WHALE_API_MODEL`（默认 `deepseek-chat`）。若 DSH 的 LLM 或 credentials 已配置，通常无需额外设置 Key。

长期事实和有限的近期对话保存在本地。通过 **鲸鲸记得什么…** 查看、删除或添加事实。需要真实执行的请求可派发为 DSH 子代理任务；普通闲聊直接回复。进度探测为只读，不会写入会话。

## 开发与验证

本包可独立构建，无需 DSH 源码仓库。安装 Node.js 和 npm 后运行：

```sh
npm install
npm run typecheck
npm test
npm run build
```

`npm run build` 会生成 Host 和浏览器端产物到 `lib/`。本地安装到 CLI/Web profile 时，构建后运行 `node install-profile.mjs web`。测试 Desktop bundle 时运行 `npm pack`，再从 Plugins 页面安装归档。本包声明兼容 DSH `>=0.2.0-rc.2 <0.3.0`。

## 模型致谢

原虎鲸模型与视觉参考来自哔哩哔哩视频 [BV17Buf69EVV](https://www.bilibili.com/video/BV17Buf69EVV/)。感谢原作者分享模型演示与设计参考。本项目将模型封装到 DeepSeek Harness 中；致谢不代表授予额外权利。重新分发或使用源模型时，请遵守原作者条款。
