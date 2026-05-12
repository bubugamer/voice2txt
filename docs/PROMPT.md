# Voice2Txt - 语音文件转文本 macOS 应用

请实现一个 macOS 语音文件转文本桌面应用（Swift，macOS 14+），具体要求：

## 1. 核心功能

用户通过拖拽或文件选择器上传音频文件（支持 .mp3、.wav、.m4a、.caf、.aac、.flac 格式），使用 Apple Speech Recognition framework 将语音转录为文本。转录完成后，文本显示在界面中，用户可一键复制到剪贴板。

## 2. 语言设置

默认语言为简体中文（zh-CN），确保开箱即用就能识别中文。同时在界面提供语言切换选项（英语、简体中文、繁体中文、日语、韩语）。语言选择存储在 UserDefaults 中。

## 3. 界面设计

应用以 LSUIElement 模式运行（仅菜单栏图标，无 Dock 图标）。点击菜单栏图标弹出主面板（NSPanel, nonactivatingPanel），使用 NSVisualEffectView（.hudWindow 材质），无边框无红绿灯无 titlebar，整体风格优雅精致。面板布局：

- **顶部拖拽区域**：虚线边框圆角矩形，支持拖入音频文件，也可点击打开文件选择器。拖入后显示文件名和时长信息。
- **中部转录状态区**：转录进行中显示进度动画（带百分比进度条），转录完成后显示结果文本（可滚动、可选中复制）。
- **底部工具栏**：语言选择下拉菜单、「复制全文」按钮、「导出 .txt」按钮。
- 面板入场/退场使用平滑弹簧动画（入场 0.35s，退场 0.22s）。

## 4. 首次启动体验与权限管理（重要）

由于 LSUIElement 模式下用户无法直观判断 app 是否启动成功（无窗口、无 Dock 图标），必须做好以下处理：

### 4.1 首次启动引导
- app 首次启动时（通过 UserDefaults 标记），自动弹出主面板，让用户立即看到 app 已启动。
- 主面板顶部短暂显示一条欢迎提示（如"Voice2Txt 已启动，点击菜单栏图标随时使用"），3 秒后自动淡出。

### 4.2 权限状态透明化
- 本 app 需要的权限：**Speech Recognition**（Apple 语音识别框架必需）。
- 在菜单栏菜单中显示权限状态行，如 `Speech Recognition: ✓ Granted` 或 `Speech Recognition: ✗ Missing`。
- 如果权限缺失，点击该状态行可跳转到系统偏好设置对应页面。
- 在用户首次尝试转录时，如果尚未授权，主动请求权限并给出清晰提示。

### 4.3 避免权限混淆
- 构建产物应使用固定的 Bundle Identifier（如 `com.voice2txt.app`），避免多次重建导致系统将不同构建视为不同 app，产生权限授权混乱。
- Makefile 的 `install` 目标应将 app 安装到 `~/Applications/Voice2Txt.app`，引导用户始终运行同一份，不要直接从 `dist` 目录运行。

## 5. LLM 纠错增强

接入 LLM 提升识别准确率，尤其是中英文混杂的情况。通过 OpenAI 兼容 API（可配置 API Base URL、API Key、Model）对转录文本进行 refine。LLM 的 system prompt 要求非常保守地纠错：只修复明显的语音识别错误（如中文谐音错误、英文技术术语被错误转为中文如「配森」→「Python」、「杰森」→「JSON」），绝对不要改写、润色或删除任何看起来正确的内容，如果输入看起来正确则必须原样返回。

## 6. LLM 设置

在菜单栏提供 LLM Refinement 子菜单，包含启用/禁用开关和 Settings 入口。Settings 窗口包含 API Base URL、API Key、Model 三个输入框，API Key 输入框要能完全清空，以及 Test 和 Save 按钮。转录完成后如果 LLM 已启用且已配置，自动进入 Refining 阶段，界面显示「Refining...」状态，LLM 返回后更新最终文本。

## 7. 构建与分发

使用 Swift Package Manager 构建，提供 Makefile（build / run / install / clean），构建产物为签名的 .app bundle。`install` 目标将 app 复制到 `~/Applications/Voice2Txt.app` 并提示用户从该位置启动。
