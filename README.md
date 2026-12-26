# Motion Prompt 中文版

**简体中文** | [한국어](README.ko.md) | [English](README.en.md) | [日本語](README.ja.md)

面向 AI 创作的视觉提示词与动态示例库。全库共 11 个专题、264 个编号条目，覆盖动态图形、运镜与转场、UI 组件、网页与落地页动效、摄影与布光、AI 绘画风格以及演示文稿图解图表。每条都提供实时动态示例、中文释义、提问示例、三段式效果拆解（可展开原版英文技术参数）、可复制的中文提示词，以及无依赖的 Canvas 2D 参考实现。

| 动态图形（中文） | 运镜与转场（中文） |
|---|---|
| ![动态图形中文示例 01–08](assets/preview-motion-zh.gif) | ![运镜与转场中文示例 01–08](assets/preview-camera-zh.gif) |

| 动态图形（原版日语） | 运镜与转场（原版英语） |
|---|---|
| ![动态图形原版日语示例 01–08](assets/preview-motion.gif) | ![运镜与转场原版英语示例 01–08](assets/preview-camera.gif) |

- **在线中文示例库**：https://paipiange2.github.io/motion-prompt-zh/
- **创作者案例页**：https://paipiange2.github.io/motion-prompt-zh/found.html
- **多语言术语表索引**：[`packs/README.md`](packs/README.md)

## 项目来源

本项目基于日本创作者 **大滝昇平（Shohei Ohtaki）** 开源的 [showheyohtaki/motion-prompt](https://github.com/showheyohtaki/motion-prompt)（MIT 许可证）整理汉化，原作者 X 账号：[@showheyohtaki](https://x.com/showheyohtaki)。

原作者在 X 上发布的相关原帖（日语）：

- [网页灵感原帖](https://x.com/showheyohtaki/status/2108065874511077598)（灵感来源，非原样收录；仓库内的 `lp` / `lp2` / `lp3` 专题由原作者另行设计实现）
- [运镜](https://x.com/showheyohtaki/status/2109112248832503895)
- [动态图形](https://x.com/showheyohtaki/status/2109840044554891464)

中文版与原项目的关系及主要整理内容：

1. **完整中文与韩语内容**：在保留原项目日语、英语、西班牙语及繁体中文数据的基础上，为全部 264 条补写简体中文与韩语（`ko`）名称、含义、提问示例、摘要、三段式效果拆解与适用场景；详情弹窗支持一键展开「原版技术参数（英文）」，中文与韩语参考代码文本（`api/v1/zh-Hans/e/*.txt`、`api/v1/ko/e/*.txt`）也同时保留原版英文参数。
2. **多语言界面切换**：示例库与案例页默认展示简体中文，支持 `中文 / JA / EN / KO` 切换与 `?lang=zh-Hans|ja|en|ko` 参数；画布内的日文标签已本地化为中文并补全中文字体；案例页在中文模式下默认仅展示中文简介，点击「加载原帖」后再连接 X。
3. **多语言 API 与 Agent Skill**：构建脚本生成 `api/v1/zh-Hans/` 与 `api/v1/ko/`（以及 `ja`、`en`）下的目录索引、提示词与参考代码，配套的 `motion-prompt` 技能与 CLI 默认使用 `zh-Hans`（兼容 `--lang zh`、`ko`/`kr`、`ja`、`en`），支持中韩英日检索与本地回调挑选。
4. **完整保留原作署名与协议**：沿用原仓库 [MIT 许可证](LICENSE) 与 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)，保留原版 [README.en.md](README.en.md) 与 [README.ja.md](README.ja.md)，并新增 [README.ko.md](README.ko.md)；案例页收录的 X 原帖版权归各自作者所有。

## 中文目录

| 编号 | 专题 | 数量 | 中文术语表 | 其他语言 |
|---|---|---|---|---|
| 001–024 | `motion` — 动态图形 | 24 | [简体中文](packs/motion/README.zh-Hans.md) | [한국어](packs/motion/README.ko.md) · [繁體中文](packs/motion/README.zh-Hant.md) · [English](packs/motion/README.md) · [日本語](packs/motion/README.ja.md) · [Español](packs/motion/README.es.md) |
| 025–048 | `camera` — 运镜与转场 | 24 | [简体中文](packs/camera/README.zh-Hans.md) | [한국어](packs/camera/README.ko.md) · [繁體中文](packs/camera/README.zh-Hant.md) · [English](packs/camera/README.md) · [日本語](packs/camera/README.ja.md) · [Español](packs/camera/README.es.md) |
| 049–072 | `ui` — UI 组件 | 24 | [简体中文](packs/ui/README.zh-Hans.md) | [한국어](packs/ui/README.ko.md) · [繁體中文](packs/ui/README.zh-Hant.md) · [English](packs/ui/README.md) · [日本語](packs/ui/README.ja.md) · [Español](packs/ui/README.es.md) |
| 073–096 | `lp` — 网页动效 | 24 | [简体中文](packs/lp/README.zh-Hans.md) | [한국어](packs/lp/README.ko.md) · [繁體中文](packs/lp/README.zh-Hant.md) · [English](packs/lp/README.md) · [日本語](packs/lp/README.ja.md) · [Español](packs/lp/README.es.md) |
| 097–120 | `photo` — 摄影与布光 | 24 | [简体中文](packs/photo/README.zh-Hans.md) | [한국어](packs/photo/README.ko.md) · [繁體中文](packs/photo/README.zh-Hant.md) · [English](packs/photo/README.md) · [日本語](packs/photo/README.ja.md) · [Español](packs/photo/README.es.md) |
| 121–144 | `motion2` — 动态图形 2 | 24 | [简体中文](packs/motion2/README.zh-Hans.md) | [한국어](packs/motion2/README.ko.md) · [繁體中文](packs/motion2/README.zh-Hant.md) · [English](packs/motion2/README.md) · [日本語](packs/motion2/README.ja.md) · [Español](packs/motion2/README.es.md) |
| 145–168 | `lp2` — 网页动效 2 | 24 | [简体中文](packs/lp2/README.zh-Hans.md) | [한국어](packs/lp2/README.ko.md) · [繁體中文](packs/lp2/README.zh-Hant.md) · [English](packs/lp2/README.md) · [日本語](packs/lp2/README.ja.md) · [Español](packs/lp2/README.es.md) |
| 169–192 | `camera2` — 运镜与转场 2 | 24 | [简体中文](packs/camera2/README.zh-Hans.md) | [한국어](packs/camera2/README.ko.md) · [繁體中文](packs/camera2/README.zh-Hant.md) · [English](packs/camera2/README.md) · [日本語](packs/camera2/README.ja.md) · [Español](packs/camera2/README.es.md) |
| 193–216 | `artstyle` — 绘画风格 | 24 | [简体中文](packs/artstyle/README.zh-Hans.md) | [한국어](packs/artstyle/README.ko.md) · [繁體中文](packs/artstyle/README.zh-Hant.md) · [English](packs/artstyle/README.md) · [日本語](packs/artstyle/README.ja.md) · [Español](packs/artstyle/README.es.md) |
| 217–240 | `diagram` — 图解与图表 | 24 | [简体中文](packs/diagram/README.zh-Hans.md) | [한국어](packs/diagram/README.ko.md) · [繁體中文](packs/diagram/README.zh-Hant.md) · [English](packs/diagram/README.md) · [日本語](packs/diagram/README.ja.md) · [Español](packs/diagram/README.es.md) |
| 241–264 | `lp3` — 网页动效 3 | 24 | [简体中文](packs/lp3/README.zh-Hans.md) | [한국어](packs/lp3/README.ko.md) · [繁體中文](packs/lp3/README.zh-Hant.md) · [English](packs/lp3/README.md) · [日本語](packs/lp3/README.ja.md) · [Español](packs/lp3/README.es.md) |

各专题的视觉风格相互独立：`motion` / `motion2` 为深蓝底配四色强调；`camera` / `camera2` 为浅灰空间配蓝色主体；`ui` 为暖白界面配模拟光标；`lp` / `lp2` / `lp3` 用模拟浏览器窗口演示网页交互；`photo` 按场景独立配色并淡入对比；`artstyle` 基于同一底图以斜向擦除展示 24 种绘画风格；`diagram` 逐步搭建并复位 24 种常用汇报图表。所有条目均可在[在线示例库](https://paipiange2.github.io/motion-prompt-zh/)实时观看。

## 使用方式

### 1. 直接在网页中查找并复制中文提示词（无需安装）

打开 [在线中文示例库](https://paipiange2.github.io/motion-prompt-zh/)：

1. 按专题筛选，或直接搜索中文名、繁体名、英文术语、适用场景（如「希区柯克」「滑动变焦」「水彩」「弹跳」）或三位编号（如 `032`）。
2. 点开卡片查看放大预览、提问示例、效果拆解和原版英文技术参数，点击「复制提示词」即可粘贴到任意 AI 对话中。
3. 需要组合多个效果时，逐个点击卡片上的「选择」，在页面底部填写备注，然后点「复制所选内容」或「复制分享链接」（如 `?lang=zh-Hans&pick=032`）。

### 2. 安装 `motion-prompt` 技能，在浏览器勾选后直发 AI

在 Claude Code、Codex 或其他支持 Agent Skills 的编程工具中安装技能后，无需记忆术语和编号：

```sh
npx skills add paipiange2/motion-prompt-zh
```

1. 告诉 AI：
   ```text
   打开 motion-prompt 中文示例库。
   ```
2. 浏览器自动打开示例库。勾选需要的卡片，在底部填写备注（例如「第一个用于片头，第二个用于转场」）。
3. 点击「发送给 AI」，回到对话说明具体需求：
   ```text
   用刚才选的效果，为我的产品片头做一段 5 秒动画。
   ```

若已记住编号，也可以跳过示例库直接指定：

```text
用 motion-prompt 的 #012 和 #045，为这个产品视频做一个转场。
```

```text
把 motion-prompt #032 的滑动变焦写成适用于视频生成模型的提示词，主体是桌上的咖啡杯。
```

### 3. 直接在提示词中使用术语名称

查阅[中文目录](#中文目录)或示例库，把术语名称搭配时长、幅度和作用对象写进提示词即可，适用于编程 AI、视频/图像生成模型或团队沟通文档。

## Skill 与 CLI 参考

需要 Node.js 18 或更高版本，无第三方 npm 依赖。

### 安装方式

**命令行安装（Agent Skills）**：

```sh
npx skills add paipiange2/motion-prompt-zh
```

**让 AI 自动安装**（复制发给 Claude Code 或 Codex）：

```text
请阅读 https://github.com/paipiange2/motion-prompt-zh ，在当前环境安装 motion-prompt 技能，并用三句话告诉我怎么使用中文版。
```

**作为 Claude Code 插件安装**：

```text
/plugin marketplace add paipiange2/motion-prompt-zh
/plugin install motion-prompt@motion-prompt
```

**手动复制**：将仓库中的 `skills/motion-prompt` 目录复制到：

| 路径 | 生效范围 |
|---|---|
| `~/.claude/skills/` | Claude Code 全局 |
| `~/.agents/skills/` | Codex 等全局 |
| 项目内 `.claude/skills/` | Claude Code 当前项目 |
| 项目内 `.agents/skills/` | Codex 等当前项目 |

### 供 AI Agent 参考的安装步骤

1. 用 `node --version` 确认 Node.js >= 18。
2. 在项目目录运行 `npx skills add paipiange2/motion-prompt-zh -y`（若无法运行，可浅克隆本仓库后将 `skills/motion-prompt` 复制到 `.claude/skills/` 或 `.agents/skills/`）。
3. 运行 `node <skill-dir>/scripts/motion-prompt.mjs info` 校验数据源与条目数（预期 264 条；退出码 3 表示需要放行外网访问）。
4. 阅读 `<skill-dir>/SKILL.md`，并用三句话向用户说明用法。请勿修改用户现有配置或其他技能。

### CLI 常用命令

```sh
node skills/motion-prompt/scripts/motion-prompt.mjs <command> [options]
```

| 命令 | 说明 |
|---|---|
| `pick` | 打开示例库并等待用户点「发送给 AI」，按顺序打印所选条目与备注（支持 `--pack camera,camera2`、`--lang zh-Hans\|ko\|ja\|en`、`--timeout <秒>`、`--no-open`、`--local`） |
| `search <词...>` | 检索中文、韩文、英文或日文关键词，例如 `search 滑动变焦`、`search 돌리 줌`、`search typewriter` |
| `list` / `list --pack <pack>` | 列出全部专题概览，或列出单个/多个专题的所有条目 |
| `get <id> [...]` | 输出最多 8 个条目的说明、效果拆解、英文原版参数与 Canvas 2D 代码 |
| `prompt <id> [...]` | 输出可直接复制的提示词 |
| `kit <pack>` | 输出指定专题的共用常量与辅助函数 |
| `info` | 显示数据源、条目数量、版本和缓存目录 |

默认语言为 `zh-Hans`（兼容 `--lang zh`），可通过 `--lang ko`（兼容 `kr`）、`--lang en` 或 `--lang ja` 切换输出语言。CLI 仅发起静态 GET 请求，不上传任何本地项目文件；`pick` 仅在 `127.0.0.1` 临时监听并校验一次性随机 token。

静态 API 默认读取以下地址（在完整克隆的仓库内会优先读取本地 `api/v1`）：

1. `https://paipiange2.github.io/motion-prompt-zh/api/v1/`
2. 备用地址：`https://raw.githubusercontent.com/paipiange2/motion-prompt-zh/main/api/v1/`

常用环境变量：

| 变量 | 说明 |
|---|---|
| `MOTION_PROMPT_BASE` | 自定义本地 `api/v1` 目录路径或远程 URL（支持逗号分隔多个源） |
| `MOTION_PROMPT_CACHE` | 缓存目录（默认 `~/.cache/motion-prompt`，不可写时回退系统临时目录） |
| `MOTION_PROMPT_TTL` | 目录缓存有效秒数（默认 `21600`，即 6 小时） |

## 本地预览

克隆仓库后，在根目录启动任意静态 HTTP 服务即可预览（不要直接以 `file://` 打开，否则浏览器会拦截 `fetch` 读取 `api/v1` 和 `examples/found.json`）：

```sh
git clone https://github.com/paipiange2/motion-prompt-zh.git
cd motion-prompt-zh
python -m http.server 8766 --bind 127.0.0.1
```

在浏览器打开 `http://127.0.0.1:8766/` 即可浏览全部 264 个动态示例，打开 `http://127.0.0.1:8766/found.html` 查看创作者案例。

如果修改了 `packs/*/meta.json` 或 `packs/*/pack.js`，可用内置工具重新校验与构建：

```sh
node tools/build.mjs --check
node tools/build.mjs
```

也可以在克隆目录内直接用 CLI 启动本地挑选模式：

```sh
node skills/motion-prompt/scripts/motion-prompt.mjs pick --local
```

数据文件格式规范见 [FORMAT.md](FORMAT.md)。

## 制作自己的示例库

[`make-your-own/`](make-your-own/README.md)（另有[日文版](make-your-own/README.ja.md)）包含可复制给编程 AI 的提示词、视频渲染脚本以及完整示例：

| 目标 | 提示词 |
|---|---|
| 将同一套示例翻译到其他语言 | [`01-translate.md`](make-your-own/prompts/en/01-translate.md) |
| 为自己的专业领域制作一套视觉术语库 | [`02-your-own-field.md`](make-your-own/prompts/en/02-your-own-field.md) |
| 生成单页速查图 | [`03-cheatsheet-image.md`](make-your-own/prompts/en/03-cheatsheet-image.md) |

如果希望补充新专题、修正翻译或推荐案例，请参阅 [CONTRIBUTING.md](CONTRIBUTING.md)（或[日文版](CONTRIBUTING.ja.md)），也可以在 [GitHub Issues](https://github.com/paipiange2/motion-prompt-zh/issues) 提交反馈。

## 许可与致谢

- **许可证**：[MIT License](LICENSE) © 2026 Shohei Ohtaki。代码、动效与示例均允许商业使用；复用条目代码时请保留文件首行的许可证与出处注释（`// Motion Prompt #ID · MIT License (c) 2026 Shohei Ohtaki · ...`）。
- **灵感与第三方声明**：动态示例库结合 Agent Skill 的形态与 CLI 接口设计灵感来自 [Lucian UX/UI Prompt](https://lucianlabs.dev/uxui-prompt/)，详见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。
- **多语言社区译者**：原仓库多语言术语表起步于 [@daddydanielt](https://github.com/daddydanielt)（繁体中文）、[@herberthcr](https://github.com/herberthcr)（西班牙语）与 [@xhonye](https://github.com/xhonye)（简体中文）的贡献，特此致谢。
- **更正与移除**：如需更正条目或移除案例页收录，请通过 [GitHub 反馈表单](https://github.com/paipiange2/motion-prompt-zh/issues/new?template=3-removal.yml) 联系。
