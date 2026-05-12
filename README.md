# Voice2Txt

macOS menu-bar 语音文件转文本工具。拖入音频文件，自动转录为文字。

## 功能

- **音频转文字** — 支持 .mp3 / .wav / .m4a / .caf / .aac / .flac，基于 Apple Speech Recognition 框架
- **多语言** — 简体中文（默认）、繁體中文、English、日本語、한국어
- **LLM 纠错** — 可选接入 OpenAI 兼容 API，自动修正语音识别中的谐音错误和术语误转（如「配森」→「Python」）
- **Menu-bar 应用** — 常驻菜单栏，不占 Dock，随用随开
- **权限透明** — 菜单栏直接显示 Speech Recognition 权限状态，首次启动自动弹面板引导

## 使用

1. 点击菜单栏波形图标，选择 **Open Voice2Txt**
2. 拖入音频文件或点击选择文件
3. 等待转录完成，可复制全文或导出 .txt

## 构建

需要 macOS 14+、Xcode Command Line Tools。

```bash
make build    # 构建 dist/Voice2Txt.app
make run      # 构建并启动
make install  # 安装到 ~/Applications（推荐，避免权限混淆）
make clean    # 清理构建产物
```

## LLM 纠错配置

菜单栏 → LLM Refinement → Settings，填入：

| 字段 | 说明 |
|------|------|
| API Base URL | OpenAI 兼容接口地址，如 `https://api.openai.com/v1` |
| API Key | API 密钥 |
| Model | 模型名，如 `gpt-4o-mini` |

配置后在菜单栏启用 LLM Refinement，转录完成会自动纠错。

## 技术栈

- Swift / AppKit / macOS 14+
- Apple Speech Recognition (SFSpeechRecognizer)
- Swift Package Manager
- NSPanel + NSVisualEffectView (HUD 材质)

## 项目结构

```
Sources/Voice2Txt/
├── main.swift                # 入口
├── AppDelegate.swift         # 菜单栏、权限状态、语言/LLM 菜单
├── MainPanel.swift           # 主面板 (无边框 HUD 风格 + 弹簧动画)
├── DropZoneView.swift        # 拖拽/选择音频文件
├── TranscriptionView.swift   # 转录进度 + 结果展示
├── BottomToolbar.swift       # 语言切换、复制、导出
├── TranscriptionService.swift    # 语音识别转录
├── LLMService.swift          # OpenAI 兼容 API 纠错
├── LLMSettingsWindow.swift   # LLM 设置窗口
├── LanguageManager.swift     # 语言偏好
└── PermissionManager.swift   # 权限管理
```

## License

MIT
