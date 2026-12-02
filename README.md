<p align="center">
  <img src="assets/readme-banner.webp" alt="疾风劲草 Bridge 功能图解：选题导入、题卡双向定位和 AI 草稿" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="非商业许可" src="https://img.shields.io/badge/license-Noncommercial-285dc5?style=flat-square"></a>
  <a href="https://github.com/642827083/Jifengjincao-Bridge/releases/latest"><img alt="正式版 1.0.5" src="https://img.shields.io/badge/release-v1.0.5-285dc5?style=flat-square"></a>
  <img alt="MarginNote 4.4.5+" src="https://img.shields.io/badge/MarginNote-4.4.5%2B-142344?style=flat-square">
  <img alt="macOS | iPadOS" src="https://img.shields.io/badge/platform-macOS%20%7C%20iPadOS-1d2a4a?style=flat-square">
</p>

<p align="center"><b>简体中文</b> · <a href="README.en.md">English</a></p>

<h1 align="center">疾风劲草 Bridge</h1>

**疾风劲草 Bridge** 是一个 MarginNote 插件，把 [疾风劲草考研数学题库](https://bbkaoyan.cn/) 的历年真题和模拟卷导入当前学习集。你可以从试卷、题篮或找题结果选题，保存题干和答案解析，再在网站原题与脑图题卡之间往返。

## ✨ 功能

| 功能 | 说明 |
| --- | --- |
| **选题和整卷导入** | 从试卷、最新一轮 AI 找题结果或题篮勾选已加载的题目，也可在独立导入页选择试卷。按科目、真题或模拟卷及原卷归类，保留原卷题号。 |
| **一键导入本题** | 启用「显示导入本题」后，可以把当前题目放在选中卡片下面，或插在它后面作为同级卡片。 |
| **题干、图片和答案解析** | 保留 Markdown、LaTeX、选项和题图。图片保存到 MarginNote，可离线查看。可选导入知识点，或把答案和解析存为子卡。重复导入跳过已有题卡，也可补缺失的答案或解析。 |
| **双向定位** | 从题卡查看原题，或在网站定位题卡。优先查找当前学习集，支持跨学习集及多题卡选择。 |
| **题卡维护** | 修复题卡格式，批量折叠或展开插件生成的原题评论，也可为新导入和修复后的题卡开启自动折叠。正文、个人笔记和手写会保留。 |
| **AI 草稿** | 将卡片首条图文、已保存的脑图或卡片手写、提示词任选组合，填到网站 AI 输入框。发送前可以检查和编辑草稿。 |

## 🚀 安装

1. 使用 **MarginNote 4.4.5 或以上**，打开扩展设置中的「允许未认证的扩展」，并安装、启用 [MN Utils](https://mnaddon.craft.me/mnapi)。
2. 从 [GitHub Releases](https://github.com/642827083/Jifengjincao-Bridge/releases/latest) 下载最新的 **.mnaddon** 安装包，用 MarginNote 打开并按提示安装。
3. 打开目标学习集，从插件栏启动 **Jifengjincao Bridge**。在「数学」页按网站要求登录。

## 🧭 用法速查

| 我要做什么 | 在哪里操作 |
| --- | --- |
| **选题或导入整卷** | 点网站顶部「AI 组件」旁的「选题导入」，或在插件「导入」页选择试卷。勾选题目并选择「题目」或「题目＋答案」。 |
| **把单题插入指定位置** | 在「设置 → 题目工具」开启「显示导入本题」，设置位置为子节点或同级节点，然后选中脑图卡片并从题目页点击「导入本题」。 |
| **在网页上找到题卡** | 点击题目旁的「定位卡片」或「定位题目」。「设置 → 题目工具」可选择仅定位或定位并聚焦。 |
| **从脑图回到网站** | 点击题卡的「查看原题」。旧卡的原题入口需要整理时，可用「设置 → 题卡工具 → 修复题卡格式」。 |
| **把资料加入 AI 草稿** | 在「设置 → AI 工具」选择要用的卡片内容、手写来源或已保存的提示词，再点击网站 AI 输入框旁的「上传」。关联题号时优先查找对应题卡，普通对话可使用单独选中的卡片。 |

## 🔒 数据与限制

- 题库访问沿用当前网站会话。模拟卷和 AI 功能取决于账号在网站上的权限。导入记录保存在本机，不保存密码、Cookie 或图片数据。
- 点击「上传」会把所选内容加入网站草稿，图片走网站的附件流程。每次最多 5 个附件，图片总量最多 10 MiB。提问由你发送。
- 手写上传需要支持官方媒体接口的 **MarginNote 5** 版本。上传前请先退出手写编辑，确保笔迹已保存。折叠评论也需要宿主提供对应接口。
- Focus Switch 的「问 AI」联动仍在测试，支持从题卡打开对应原题的 AI 解题面板。

## 🛠 开发

```bash
npm ci
npm test
npm run check
npm run build
npm run build:release
```

开发构建生成 `Jifengjincao Bridge Test.mnaddon`。正式构建生成 `Jifengjincao Bridge-v<版本号>.mnaddon`，同名包已存在时停止构建。

`src/` 是原生插件源码，`web/src/` 是网页源码，`test/` 是测试，`scripts/` 是构建、校验及界面回放工具，`assets/` 是当前资源，`docs/` 是开发与验证记录。`dist-test/`、`dist-release/` 和 `src/web-dist/` 可由构建重新生成。安装包和社区介绍保留在本地。

- [站点适配与导入方案](docs/bbkaoyan-to-mn-plan.md)
- [MarginNote API 核验](docs/mn-api-research.md)
- [实施与验证记录](docs/implementation-validation.md)

## 🙏 致谢

- [mn-docs](https://mn-docs.museday.top)——社区维护的 MarginNote 插件 API 文档。
- MarginNote 团队与 [MarginNote 中文社区](https://bbs.marginnote.com.cn)。

## 📄 许可

[非商业许可](LICENSE) © 2026 [乔木Joe](https://github.com/642827083)。
