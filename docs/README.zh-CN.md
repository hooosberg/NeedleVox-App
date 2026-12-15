<p align="center">
  <img src="../assets/app-icon.png" alt="轻声说 NeedleVox 图标" width="128" />
</p>

<h1 align="center">轻声说 NeedleVox</h1>

<p align="center">
  <strong>专为 Vibe Coding 打造的 ~3.2 MB 原生离线 Mac 语音输入工具</strong><br />
  直连苹果端侧神经语音引擎 · 1 秒液态玻璃实时预览 · 三库分离惰性长期记忆 · 一次买断无订阅
</p>

<p align="center">
  <a href="https://needlevox.hooosberg.com/zh">中文官网</a> ·
  <a href="https://needlevox.hooosberg.com/zh/compare">2026 竞品横评</a> ·
  <a href="https://needlevox.hooosberg.com/downloads/needlevox/NeedleVox.dmg">下载 v0.5.3（~3.6 MB 苹果公证 DMG）</a> ·
  <a href="https://needlevox.hooosberg.com/zh/pricing">早鸟买断 $24.99</a> ·
  <a href="https://github.com/hooosberg/SOP.md">SOP.md 理论地基</a> ·
  <a href="https://github.com/hooosberg/tedcub">Tedcub</a> ·
  <a href="../README.md">English</a>
</p>

> [!NOTE]
> **官方发布页、文档与问题反馈仓库（闭源商业软件）**：本公开仓库仅用于发布 **NeedleVox（轻声说）** 已苹果公证的 macOS `.dmg` 安装包、使用文档与 Issue 反馈，原生 Swift 应用源码为闭源私有维护。

---

**轻声说 NeedleVox** 是一款仅 **~3.2 MB**（公证安装包 **~3.6 MB**、待机内存约 **~20 MB** / 活跃 **~75–135 MB**）的原生 Swift macOS 离线语音输入软件，专为 Apple Silicon（M1/M2/M3/M4）开发者与高频 AI 编程（Vibe Coding）人群打造。

传统本地大模型语音软件动辄需下载 0.5–3 GB 模型、推理占用 1–3 GB 内存，在写代码、跑编译、开 AI 代理时争夺宝贵统一内存；纯云端 Electron 语音工具年费高达 $144+ 且依赖全程联网；苹果自带听写虽然省内存，却会留下一堆“呃、嗯、那个”、结巴重复与认错的技术术语。**轻声说 NeedleVox 在体积、速度与准确率之间给出了极简平衡解**：

- **零内置模型包袱（~3.2 MB 体积 · ~20 MB 待机内存）**：直接调用苹果端侧神经语音架构，不跟 IDE、Docker 和本地开发服务抢占宝贵内存。
- **1 秒底部液态玻璃实时滚动预览 + 松手整段干净上屏**：按住快捷键（默认 `左 ⌥ Option`，双击支持免提连说）说话，底部深色液态玻璃胶囊 1 秒内实时滚动展示清洗后的最新文字，松手后整段一次性干净粘贴到任意输入框，且不污染系统剪贴板历史。
- **毫秒级本地口语清洗**：本地零延迟过滤废话、语气词、结巴重复与个人口头禅，并实时执行多对一专业术语纠偏。
- **三库分离惰性长期记忆（不塞本地大模型、不收月费）**：按语种在本地明文沉淀三个文件——`raw_corpus.txt`（原始语料）、`negative_corpus.json`（负向去杂规则）、`positive_corpus.json`（正向多对一专词映射），内置热度时间衰变分级与最近 20 版自动历史备份。每用一两周点一下**「复制 AI 优化提示词」**发给手边的 AI 智能体（Claude Code / Codex / Antigravity / Cursor），它直接原地帮你升级词库、软件热加载生效，越用越懂你的口音与专业黑话。
- **100% 离线隐私优先**：绝不保存录音文件、绝不上传云端、无需注册登录。内置 **10 种界面语言**与 **14 种独立离线语音包**。

---

## 2026 核心竞品实盘横向对比

*安装包体积实测自 2026 年官方 Apple Silicon 发行包（MiB）；内存、隐私与定价严格核对各产品公开文档，克制标注不做夸大。*

| 产品 | 安装包与磁盘体积 | 内存占用 (RAM) | 隐私与音频流向 | 专属词库进化 | 收费方式 |
|---|---|---|---|---|---|
| **轻声说 NeedleVox（本品）** | **~3.2 MB 应用（DMG ~3.6 MB）** | **~20 MB 待机（活跃 ~75–135 MB）** | **100% 本机离线（免账号、0 录音留存）** | **明文三库 + 外接 AI 代理（20 版快照）** | **30 天完整试用 · 早鸟 $24.99 买断（3 台 Mac）** |
| **macOS 系统自带听写** | 系统内置 | 按需调度（无常驻进程） | 端侧离线（新款 Apple 芯片） | 无自定义规则（保留口语废话） | 免费（系统内置） |
| **Typeless** | ~215 MB DMG（Electron + Swift） | 数百 MB（Electron 多进程） | 云端实时处理（声明零留存，需联网） | 个人词典 + 风格自适应（需账号） | 免费限周词数 · $12/月(年付) 或 $30/月 · Ultra $200/月 |
| **Wispr Flow** | ~320 MB DMG（Electron） | 数百 MB（Electron 多进程） | 云端实时处理（需联网；Pro 可关训练） | 个人词典（云端同步，需账号） | 免费限周额度 · $12/月(年付) 或 $15/月 |
| **Superwhisper** | ~46 MB 压缩包 + 0.5–3 GB 模型 | 本地大模型推理 1–3 GB | 本地离线或云端可选 | 自定义词库 + 提示词模式 | 基础本地版免费 · $8.49/月、$84.99/年或 $249.99 买断 |
| **VoiceInk** | ~40 MB DMG + 0.5–3 GB 模型 | 空载 ~150–300 MB；推理 0.8–2.5 GB | 100% 本地离线（可选云端 LLM） | 自定义词库 + 快捷替换（可选 LLM） | 7 天试用 · $25–$49 买断（1–3 台；GPL 开源） |
| **闪电说（FlashSay）** | ~44 MB DMG + 本地语音模型 | 轻量待机百 MB 级；挂本地 LLM 另占数 GB | 本地语音优先 / 云端改写可选 | 个人词典、知识库与技能 | 免费 0.5h/月（可自接 Key）· Pro ¥19.9/月起（无买断） |

完整多维度拆解见官网对比页：[https://needlevox.hooosberg.com/zh/compare](https://needlevox.hooosberg.com/zh/compare)

---

## 定价与 30 天完整免费试用

每个下载版本都自带 **30 天全功能离线免费试用**——免注册、免绑卡、无任何功能阉割：

| 方案 | 价格 | 设备授权 | 授权权益 |
|---|---|---|---|
| **免费试用** | **$0 / 30 天** | 1 台 Mac | 全部功能离线完整体验 |
| **个人专业版（永久买断）** | **早鸟 $24.99** *（原价 $49）* | 最多 **3 台 Mac** | 一次买断永久使用 · 离线 Ed25519 验签 · 14 天无理由全额退款 |
| **团队 / 工作室版（永久买断）** | **早鸟 $69** *（原价 $129）* | 最多 **10 台 Mac** | 一次买断永久使用 · 团队与商业席位 · 14 天无理由全额退款 |

---

## 下载与校验（`v0.5.3` · Build `10`）

- **Homebrew 一键安装（推荐）：**
  ```bash
  brew install --cask hooosberg/tap/needlevox
  ```
- **系统要求**：macOS 26.0+（Apple Silicon M1 / M2 / M3 / M4）
- **官网高速直链**：[https://needlevox.hooosberg.com/downloads/needlevox/NeedleVox.dmg](https://needlevox.hooosberg.com/downloads/needlevox/NeedleVox.dmg)
- **GitHub Release 镜像**：[Releases v0.5.3](https://github.com/hooosberg/NeedleVox-App/releases/latest)
- **签名与公证**：已通过 Apple Developer ID（Hooosberg Studio）签名及苹果官方 Notary 公证装订
- **SHA-256（`NeedleVox.dmg` · `3,729,873` 字节 / `~3.56 MiB`）**：
  ```text
  f6ce90d1799e9f17bc05bbf977e3f115e2fa9d92ef14090b7ab3ae27d840f78a
  ```

---

## 基于 SOP.md 长期记忆哲学打造 · 理论地基与兄弟应用

为什么 **轻声说 NeedleVox** 不塞 2 GB 本地大模型，只靠 **~3.2 MB** 就能让个人词库越用越准？核心秘密在于它的**三库分离惰性长期记忆**直接脱胎于 **[SOP.md](https://github.com/hooosberg/SOP.md)** 的架构哲学——用人类可读的纯文本外置记忆、靠热/温/冷时间衰变过滤噪声，并按需交由你手边的外部 AI 代理原地进化。点击下方图标，直达这套长期记忆的理论源头与同源桌面工作台：

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/hooosberg/SOP.md">
        <img src="https://raw.githubusercontent.com/hooosberg/SOP.md/main/docs/assets/sop-md-icon.svg" alt="SOP.md 图标" width="72" height="72" />
      </a><br />
      <strong><a href="https://github.com/hooosberg/SOP.md">SOP.md</a></strong><br />
      <sub>理论地基与开源协议</sub><br /><br />
      <sub>NeedleVox 三库分离惰性记忆背后的理论母体——面向 AI 智能体的纯文本工作流契约、半衰期时间衰减路由（<code>trails.log</code>）与跨会话长期记忆规范。</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/hooosberg/tedcub">
        <img src="https://raw.githubusercontent.com/hooosberg/tedcub/main/docs/assets/tedcub-icon.png" alt="Tedcub 图标" width="72" height="72" />
      </a><br />
      <strong><a href="https://github.com/hooosberg/tedcub">Tedcub</a></strong><br />
      <sub>同源开源应用 · 桌面聊天操作系统</sub><br /><br />
      <sub>同样基于 <code>SOP.md</code> 理论落地的本地优先桌面端——将分段长记忆、多角色群聊任务脑图与 10 秒零配置对接已有 AI 融为一体（正好可直接搭配完成 NeedleVox 的语料库 AI 进化）。</sub>
    </td>
  </tr>
</table>

---

## 快速链接

- **中文官网**：[https://needlevox.hooosberg.com/zh](https://needlevox.hooosberg.com/zh)
- **早鸟买断与激活码找回**：[https://needlevox.hooosberg.com/zh/pricing](https://needlevox.hooosberg.com/zh/pricing)
- **使用说明与 AI 语料库进化教程**：[https://needlevox.hooosberg.com/zh/guide](https://needlevox.hooosberg.com/zh/guide)
- **隐私政策**：[https://needlevox.hooosberg.com/zh/privacy](https://needlevox.hooosberg.com/zh/privacy)
- **问题反馈**：[GitHub Issues](https://github.com/hooosberg/NeedleVox-App/issues)
- **售后邮箱**：`support@hooosberg.com`

> *说明：本仓库仅用于托管公开文档、问题反馈与官方公证安装包。轻声说 NeedleVox 客户端源码为商业闭源软件，不包含在本仓库中。*
