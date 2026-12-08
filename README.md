<div align="center">

# AIElements

**用 SwiftUI、Jetpack Compose 和 ArkUI 构建原生 AI 聊天界面**

*Native shadcn/ui components, AI Elements patterns, and streaming UI for Apple platforms, Android, and HarmonyOS.*

[![License MIT](https://img.shields.io/badge/license-MIT-2563eb)](LICENSE)
[![SwiftUI](https://img.shields.io/badge/SwiftUI-iOS_17%2B_%C2%B7_macOS_14%2B-c4512a)](Package.swift)
[![Jetpack Compose](https://img.shields.io/badge/Compose-Android_API_26%2B-26734d)](Android/README.md)
[![ArkUI](https://img.shields.io/badge/ArkUI-HarmonyOS_API_12%2B-474ca8)](HarmonyOS/README.md)

[快速开始](#快速开始) · [接入已有应用](#接入已有应用) · [流式 UI](#流式-ui) · [组件截图](Documentation/Images/Shadcn/README.md) · [参与贡献](#参与贡献)

</div>

AIElements 为聊天和 Agent 应用提供从消息输入到工具结果的原生界面。你可以单独嵌入一个模型选择器，也可以组合出带附件、审批和行内引用的完整对话。组件负责呈现状态并回传交互事件，模型调用、工具执行和数据保存由宿主应用处理。

![Message 组件在 shadcn/ui、macOS、iPhone、iPad、Android 和 HarmonyOS Previewer 中的浅色与深色效果](Documentation/Images/Shadcn/message.webp)

*同一条消息，六列同宽对照。上排为浅色，下排为深色，鸿蒙列取自 SDK Previewer。* [浏览全部 67 项对照图](Documentation/Images/Shadcn/README.md)

## 组件与能力

| 你要做什么 | 可以使用什么 | 示例 |
| --- | --- | --- |
| 构建对话与 Agent 工作流 | **21 个 AI Elements 模式**。用 Chat 和 Prompt Input 收发消息，用 Tool 和 Confirmation 展示工具调用、审批与结果，用 Inline Citation 标注回答来源。 | [工具调用预览](Documentation/Images/tool-dark.png) · [Swift 示例源码](Tools/Catalog/Examples) |
| 为原生应用添加控件 | **67 个 shadcn/ui 组件**。通过各端的 `AIShadcnView` 嵌入日期选择器、可筛选和分页的数据表、带必填校验的问卷等。 | [三端 API 示例](Documentation/Shadcn-Components.md) · [数据表预览](Documentation/Images/Shadcn/data-table.webp) |
| 在回复中逐步生成界面 | **15 种协议节点**。通过 JSONL 陆续推送卡片、表单、表格和图表，用户可以在后续数据到达前开始操作。 | [仪表盘事件流](Sources/AIElementsUIProtocol/Resources/dashboard.jsonl) · [协议文档](Documentation/StreamingUI.md) |

<details>
<summary>按用途查看全部 21 个 AI Elements 模式</summary>

| 用途 | 画廊中的名称 |
| --- | --- |
| 编写与阅读消息 | Chat、Message、Prompt Input、Suggestion、Model Selector、Context |
| 核对回答的来源 | Inline Citation、Sources |
| 跟进任务进度 | Plan、Queue、Task、Subagent、Reasoning、Chain of Thought |
| 处理工具调用与结果 | Tool、Confirmation、Checkpoint、Terminal、File Tree、Stack Trace、Test Results |

</details>

## 快速开始

克隆仓库，选择一个平台运行组件画廊。示例使用本地数据，无需模型 API 密钥。

```sh
git clone https://github.com/elloray/AIElements.git
cd AIElements
```

| 平台 | 开发环境 | 运行画廊 |
| --- | --- | --- |
| macOS 14+ | Swift 5.9+ | 在仓库根目录运行 `swift run AIElementsGallery` |
| iOS / iPadOS 17+ | Xcode，iOS 17 或更高版本模拟器 | 打开 [AIElementsDemo.xcodeproj](Examples/AIElementsDemo.xcodeproj)，选择 `AIElementsDemo` 和 iPhone 或 iPad 模拟器，点击 Run |
| Android 8.0+（API 26） | Android Studio、JDK 17、Android SDK 35 | 打开 [Android 工程](Android)，选择 `gallery` 并运行 |
| HarmonyOS NEXT 5.0+（API 12） | DevEco Studio、HarmonyOS API 12 SDK | 打开 [HarmonyOS 工程](HarmonyOS)，同步依赖后运行 `gallery` |

打开 **Generative UI**，点击 **Replay** 可以看到一份报表逐步生成。要试用单个组件，进入 **shadcn/ui** 并按英文名搜索，例如 `Data Table`。

## 接入已有应用

### SwiftUI

在 Xcode 中选择 **File → Add Package Dependencies…**，输入仓库地址 `https://github.com/elloray/AIElements.git`，选择 **Branch → main**，将 `AIElements` 产品加入应用 target。使用 Swift Package Manager 时，在包依赖和 target 依赖中分别添加以下声明。需要固定版本时可指定提交 SHA。

```swift
// Package 的 dependencies 数组
.package(url: "https://github.com/elloray/AIElements.git", branch: "main")

// 应用 target 的 dependencies 数组
.product(name: "AIElements", package: "AIElements")
```

把下面的视图放入应用即可发送一条本地消息。提交时将文字和附件一起加入对话，再清空输入区。要显示模型回复，可在收到响应时追加一条角色为 `.assistant` 的消息，后续文本片段更新同一条消息。

```swift
import SwiftUI
import AIElements

struct AssistantView: View {
    @State private var draft = ""
    @State private var attachments: [AIAttachment] = []
    @State private var messages: [AIChatMessage] = []

    var body: some View {
        VStack(spacing: 16) {
            AIChat(messages: messages)
            AIPromptInput(text: $draft, attachments: $attachments) { submission in
                messages.append(AIChatMessage(
                    role: .user,
                    text: submission.text,
                    parts: submission.attachments.map { .attachment($0) }
                ))
                draft = ""
                attachments.removeAll()
            }
        }
        .padding()
    }
}
```

组件默认跟随系统浅深色。iOS 的交互控件默认保留至少 44 pt 的独立触控区。主题、自定义消息和异步审批的用法见 [SwiftUI 使用指南](Documentation/Usage.md)。

### Jetpack Compose 与 ArkUI

| 平台 | 集成方式 | 完整示例 |
| --- | --- | --- |
| Android | 在 `settings.gradle.kts` 引入仓库的 `:aielements` 和 `:protocol` 模块，在应用模块添加 `implementation(project(":aielements"))`。 | [Gradle 配置与 Compose 聊天页](Android/README.md#add-to-an-existing-app) |
| HarmonyOS | 在宿主模块的 `oh-package.json5` 添加本地依赖 `@aielements/arkui`，指向组件源码目录或构建好的 HAR。 | [OHPM 配置与 ArkUI 聊天页](HarmonyOS/README.md#接入已有项目) |

## 流式 UI

服务端可以先发一张带标题的卡片，等查询返回后再填入图表。三端渲染器读取同一份 UTF-8 JSONL 协议，每行是一个事件。`surface.begin` 建立界面，`surface.update` 按节点 ID 更新内容，`surface.complete` 完成本轮更新。按钮点击和表单变更会回传给宿主处理。

在 macOS 的仓库根目录运行以下命令，可以查看示例的原始事件并验证整条流。

```sh
./aielements ui stream > dashboard.jsonl
./aielements ui validate dashboard.jsonl
```

要将数据接入 SwiftUI，可随网络分块调用 `AIUIStore.receive(_:)`，由 `AIUIRenderer` 显示当前界面。协议文档包含完整视图、事件格式、中断恢复和动作回传示例。[流式 UI 接入指南](Documentation/StreamingUI.md)

## AI 编程工具：CLI + Skill

在 macOS 14+、Swift 5.9+ 环境中，从仓库根目录运行 `./aielements` 即可查询组件。首次运行时会自动构建 CLI。使用 `shadcn-` 前缀可以精确查询通用控件。

```sh
./aielements list --search chat
./aielements show shadcn-data-table
./aielements example prompt-input
```

也可以把以下提示发给 AI 编程工具，将最后一行换成你的需求。

```text
使用 https://github.com/elloray/AIElements 为我的 Swift 项目开发界面。
优先使用已有的本地仓库，或先克隆一份。
读取 Tools/Skills/aielements-swiftui/SKILL.md，用 ./aielements 查询组件和示例。
在现有应用中添加一个支持发送附件和展示来源引用的聊天页。
```

[组件查询与项目生成命令](Documentation/CLI.md) · [aielements-swiftui Skill](Tools/Skills/aielements-swiftui/SKILL.md)

## 参与贡献

欢迎提交组件改进、平台适配和可复现的问题。报告界面差异时，请附上组件名、平台和系统版本、复现步骤，以及对应浅色或深色外观的截图。[提交 Issue](https://github.com/elloray/AIElements/issues) · [提交 Pull Request](https://github.com/elloray/AIElements/compare)

从仓库根目录选择与改动相关的检查。鸿蒙协议测试需要 Node.js、npm 和 Python 3。

| 改动范围 | 本地验证 |
| --- | --- |
| SwiftUI、Swift 协议或 CLI | `swift test` |
| Android 组件或协议 | `(cd Android && ./gradlew :protocol:test :aielements:testDebugUnitTest)` |
| HarmonyOS 协议、表格或图表逻辑 | `sh HarmonyOS/tests/run.sh` |

修改共享协议时，请同步更新 [Schema 和 JSON/JSONL 样本](Sources/AIElementsUIProtocol/Resources)，并运行各端的协议测试。复现截图所用的画布宽度、设备和采集方法见[视觉对照说明](Documentation/Shadcn-Components.md#如何看视觉对照)。

## 致谢与许可

AIElements 由 elloray 独立维护，是 shadcn/ui 的非官方原生实现。组件设计与参考示例来自 [shadcn/ui](https://github.com/shadcn-ui/ui)。感谢 shadcn/ui 贡献者，以及提供字体的 [Geist](https://github.com/vercel/geist-font) 和提供图标的 [Lucide](https://lucide.dev)。

项目代码使用 MIT 许可。shadcn/ui 参考材料、Geist 字体和 Lucide 图标分别遵循原有许可，完整版权声明随仓库提供。[MIT License](LICENSE) · [第三方声明](THIRD_PARTY_NOTICES.md)
