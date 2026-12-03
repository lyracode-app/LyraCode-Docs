# Android 插件 SDK

Lyra Code 通过 ComboLite 加载 Android APK。当前宿主只接受插件 API 3。插件通过清单声明能力，通过同一个回调处理可执行能力，也可以使用 Compose 实现独立页面。

## 构建与安装

示例工程为 `examples/combolite-plugin`，Kotlin 接口位于 `combolite/src/main/kotlin/com/lyracode/plugin/api/LyraExtensions.kt`。先按[构建说明](/developer/build)配置 JDK 和 Android SDK，再构建示例。

```bash
./gradlew :plugin-example:assembleDebug
./gradlew :app:testDebugUnitTest --tests '*PluginExtensionTest'
```

Windows 使用 `gradlew.bat`。在 Lyra Code 的 **设置 → 插件 → 导入插件 APK** 中选择 `examples/combolite-plugin/build/outputs/apk/debug/plugin-example-debug.apk`。插件工程使用与宿主兼容的 Kotlin、Compose 和 Android SDK。宿主提供的 ComboLite、Compose API、Koin 用 `compileOnly`，参照示例排除重复打包的运行时。给插件资源配置独立包 ID，避开宿主的 `0x7f` 和其他插件的资源 ID。示例使用 `--package-id 0x85`。如需打包原生库，覆盖目标设备的 ABI。

在 Android 清单的 `application` 中声明入口。该类实现 `IPluginEntryClass` 的 `pluginModule`、`onLoad(context)`、`onUnload()` 和 `Content()`，并保留公开的无参构造方法。完整功能和插件设置可以放入 `Content()`，从插件卡片的统一入口打开。插件还可实现 `LyraPagePlugin.Page(name, target)`，供内嵌入口按名称打开其他完整页面。

```xml
<meta-data android:name="plugin.entryClass" android:value="com.example.lyra.MyPlugin" />
```

## 清单

把 UTF-8 JSON 放在 APK 的 `assets/lyra-extension.json`，最大 65,536 字节。必须声明 `"version": 3`，可省略 `minHostApi`，默认同为 3。安装会校验版本。每条能力必须具备 `type` 和 `name`，同类型下名称唯一，匹配 `[a-z][a-z0-9_]{0,38}`。新增 Agent 工具和协议使用包名衍生的稳定 ID，便于多个插件采用相同的本地名称。

```json
{
  "version": 3,
  "minHostApi": 3,
  "priority": 10,
  "dependencies": [{ "id": "org.example.foundation", "minVersionCode": 3 }],
  "allowControlBy": ["org.example.controller"],
  "capabilities": [
    {
      "type": "model.provider",
      "name": "example_wire",
      "label": { "default": "Example Wire", "zh-CN": "示例协议", "zh-TW": "範例協定" },
      "defaultPath": "/reply"
    },
    {
      "type": "ui.layout",
      "name": "flat",
      "value": { "flatCards": true, "cornerRadius": 14, "itemSpacing": 8 }
    }
  ]
}
```

| 能力类型 | 声明与行为 |
| --- | --- |
| `agent.tool` | 默认 `add`，填写 `description` 和对象类型的 JSON Schema `parameters`。使用 `replace` 或 `disable` 时用 `target` 选择已有 Agent 工具。替换沿用原参数 |
| `web.provider` | 默认 `replace`，同时接管 `web_search` 与 `read_web_page`。也支持整体 `disable` |
| `model.provider` | 填写 `label` 和可选的 `defaultPath`，将新协议加入服务商的「接口格式」 |
| `operation.hook` | 通过 `target` 选择 `model.request` 或 `agent.tool`，通过 `events` 订阅 `before` 或 `after` |
| `plugin.service` | 用正整数 `apiVersion` 声明可被其他插件调用的 JSON 服务 |
| `ui.content` | 用 `target` 选择界面位置，支持 `add`、`replace` 与 `disable`。添加和替换时填写 `content` |
| `ui.theme` | 在 `value.light` 和 `value.dark` 各自配置 `background`、`primary`、`surface`、`surfaceVariant`、`outline`，颜色用 `#RRGGBB` |
| `ui.layout` | `value.flatCards` 移除已接入的卡片底色和边框。圆角及内边距范围为 0–48 dp，间距为 0–32 dp |
| `ui.message_usage` | `value` 可用 `input`、`output`、`cache` 控制用量显示，用 `endpoint` 显示经过过滤的 URL，用 `endpointPrefix` 匹配指定服务商 |
| `ui.text` | `target` 使用 Android 字符串资源名，`value` 提供文本，可选 `locale` 匹配语言。作用于宿主通过 `uiText` 读取的字符串，格式错误时回退 |
| `ui.translation` | 注册宿主尚未内置的语言和 APK 里的字符串词典。注册后用户可在「文本语言」选择该语言 |

`priority` 范围 −100 到 100，默认 0。工具、主题、布局和匹配端点的用量配置由优先级最高的规则生效，同优先级按 APK 包名排序。每个插件最多注册一条网页提供方、一条主题、一条布局和一条用量声明。

## 页面、替换与翻译

| 目标 | 可用上下文 |
| --- | --- |
| `app.shell` | 主应用外壳与导航 |
| `app.page.chat`、`app.page.files`、`app.page.terminal`、`app.page.logs`、`app.page.statistics`、`app.page.tasks`、`app.page.archive`、`app.page.settings` | 各主导航页面 |
| `settings.index`、`settings.<route>` | 设置首页和二级页，例如 `settings.web_search`、`settings.model` |
| `message.<role>` | 如 `message.user`、`message.assistant`、`message.tool`。支持 `{{id}}`、`{{role}}`、`{{text}}`，正文最多 4,096 字符 |
| `chat.composer` | 宿主聊天输入，按钮可用 `hostAction: true` 绑定 `send` 或 `stop`。发送读取名为 `message` 的输入项并走既有会话流程 |

目标可用末尾通配符，例如 `settings.*`。匹配顺序为插件优先级、目标精确程度、包名、能力名。每个位置只采用一个替换或禁用规则。正常或替换内容可追加其他贡献，禁用会隐藏整处位置。替换页由插件决定内容和布局。用户可通过 **设置 → 插件** 或长按启动器图标的 **管理插件** 快捷方式停用问题插件。替换或禁用整个 `app.shell` 时，Android 系统返回也可直接打开插件管理。

声明式节点支持 `column`、`row`、`text`、`input`、`button`、`page`、`space`、`divider`。普通按钮传递 `event: "action"`、`action`、`values` 和区域 `data`，响应返回 `{"content": {…}}` 可更新当前内容。下列入口打开插件进程内的完整 Compose 页面。

```json
{
  "type": "page",
  "name": "browser",
  "label": { "default": "Open browser", "zh-CN": "打开浏览器", "zh-TW": "開啟瀏覽器" }
}
```

页面节点的 `text`、`label` 和协议显示名称接受字符串或语言表。按完整语言标签、地区或书写系统、语言、`default` 的顺序查找。原生 Compose 页面把文本放进 Android 的 `res/values`、`res/values-zh-rCN`、`res/values-zh-rTW` 等资源目录，通过 `stringResource` 按 Lyra Code 的语言设置读取。安装器在导入时按 Android 系统语言读取并记录 APK 名称。

### 提供新的应用语言

每条 `ui.translation` 能力注册一个语言，`locale` 使用 BCP 47 标签，例如 `ja` 或 `pt-BR`。英语与中文系列由宿主内置。`label` 是语言在选择列表里的名称，可使用字符串或语言表。启用插件后，在 **设置 → 文本语言** 选择该语言。「跟随系统」继续使用宿主的内置语言规则。当前语言的最后一个词典被停用或移除后，应用会切换到英语。

```json
{
  "type": "ui.translation",
  "name": "japanese",
  "locale": "ja",
  "label": "日本語",
  "strings": "ja.json"
}
```

将 `strings` 指向 `assets/lyra-translations/` 下的 UTF-8 JSON 文件。JSON 是一张从宿主 Android `<string name="…">` 名称到译文的表，例如 `{"nav_tab_settings":"設定", "plugins_tool_count":"ツール %1$d 件"}`。可从 `app/src/main/res/values/` 取得原文键，每包最多八个语言，每个词典最多 1 MiB 和 10,000 个键。宿主读取词典时无需执行插件代码。

格式化译文须保留原文的参数索引和类型。使用 `%2$s` 等带索引的占位符可以重新排序。同一语言的多个启用词典按插件优先级、包名排序，逐条查找。键缺失、值为空、占位符不兼容或格式化失败时继续查找，最后回退到宿主的英语文本。未知键只会在对应资源出现后才生效。`ui.text` 仍可针对 `uiText` 覆写指定字符串。该接口覆盖通过宿主资源读取的普通字符串。Android 系统界面、字符串数组、网页以及源码中直接写出的文本有各自的翻译来源。

日语示例在 `examples/japanese-translation-plugin`。执行 `./gradlew :plugin-japanese-example:assembleDebug` 后导入生成的 APK，在「文本语言」选择「日本語」。词典保留部分未翻译文本，以便观察逐条回退。

## 可执行能力

实现 `LyraCapabilityPlugin.invokeCapability(type, name, request, host)`，返回 `JSONObject`。其中 `name` 是清单中的本地名称，`request.target` 由宿主填写。浏览器可用完整插件页承载界面，通过 `web.provider` 为 Agent 提供搜索和抓取。工具请求从 `request.arguments` 取参数，内置 `web_search` 使用 `query` 和可选 `limit`，`read_web_page` 使用 `url`。工具返回 `{"content":"…","ok":true}`。前台审批、工具可见性、用户停用和工作区写入协调由宿主处理，审批绑定该次选中的插件版本。

### 模型协议

服务商设置的 **高级 → 接口格式** 可选插件协议。请求带有 `model`、`endpoint`、`apiKey`、`messages`、`tools`、`purpose`，标题和历史压缩还可附带 `maxOutputTokens`。协议收到本次配置的凭证，调试时避免记录密钥。示例协议可用 `https://example.invalid`、路径 `/reply`、模型 `demo` 离线演练。

```json
{
  "content": "Optional answer text",
  "thinking": "",
  "toolCalls": [{ "id": "call_1", "name": "web_search", "arguments": { "query": "Lyra Code" } }],
  "usage": { "input_tokens": 16, "output_tokens": 8, "cached_input_tokens": 4 }
}
```

可省略响应字段。工具名须来自本轮 `tools`，调用 ID 在本轮唯一。原生流式响应、模型发现、连接测试和媒体生成各有宿主入口，当前插件适配器承接聊天、标题和历史压缩。用量可按服务商 URL 前缀显示，URL 展示会过滤用户信息、参数和片段。

### 钩子、服务与控制

钩子在 `request.event` 收到 `before` 或 `after`，业务数据在 `request.data`。前置事件可返回 `{"cancel":true}`，模型前置事件还可返回 `{"model":"another-model"}`。模型后置事件提供完成状态和可用的用量。工具事件在前台批准后分发，提供会话和工具元数据。钩子按优先级运行，普通回调故障记入诊断。

```kotlin
val power = host.callService("com.lyracode.example.plugin", "power", 1, JSONObject())
```

服务消费方用 `dependencies` 声明所需插件包名及最低 APK `versionCode`。缺失、停用、版本过低或循环依赖时，依赖方的扩展不会生效。调用时还会检查服务的最低 `apiVersion`，并拒绝循环服务调用及超过八层的调用。控制方要调用 `isPluginEnabled` 或 `setPluginEnabled`，须获目标插件的 `allowControlBy` 授权。

## 更新、隔离与调试

- 正常导入使用同包名、同签名、较高 `versionCode` 的 APK。宿主尝试在运行时替换，重新加载失败会尝试回滚。插件自己的持久化迁移应支持重试。
- 调试版的 **重载调试 APK** 接受同版本号，仍检查签名。设备上还有旧页面或回调时，先退出页面或等待回调结束再重载。用户可以先停用插件以阻止后续调用。
- 卡片的 **插件诊断** 可检查 API、APK 版本、依赖、运行状态和匹配规则。可用 `adb logcat -s LyraPlugins PluginLifecycleManager LyraPluginExample` 查询日志，或用 Android Studio 附加宿主包名后缀为 `:plugins` 的进程。
- 工具或网页请求限时 20 秒，模型协议 45 秒，服务与声明式按钮 5 秒，钩子 1 秒。单向 JSON IPC 上限为 192,000 UTF-16 字符。插件应配置 I/O 超时，响应中断，并在卸载时取消协程、关闭资源、注销监听。
- 宿主 APK 和插件共享 Android UID 与权限，应按可信代码对待。多个插件共享 `:plugins` 进程，致命错误仍可能中断同进程的其他插件。主应用通过可重连的独立进程调用隔离这类故障。
- 插件接管页面或进程无响应时，可在支持快捷方式的桌面长按 Lyra Code 图标，选择 **禁用所有插件**。这是由 Android 安装时注册的静态快捷方式。宿主会先保存停用状态，再终止插件进程并回到内置界面。插件保留在 **设置 → 插件**，可逐个卸载或手动重新启用。停用状态跨重启保存，之前的启用授权失效。
- 插件仍使用宿主 UID。紧急快捷方式可以停止插件的后续运行，已提交到数据库或写入文件的修改需要用备份恢复。
- 回归时覆盖同目标冲突、缺失及循环依赖、版本不匹配、回调抛错与超时。更新后检查页面、协议、工具清单与持久化数据。测试整壳替换时也应确认能打开插件管理并停用插件。

## 新场景如何接入

插件的独立 Compose 页面可以自带主题、图标、文件和媒体，也可以引入文档渲染、解压和编辑组件。宿主现有页面的可扩展范围以本页能力表为准。例如文件管理器目前可以整页替换，已有文件操作菜单和编辑器内核尚未开放为插件注册位置。

扩展现有页面时，可以按下列契约接入多个需求。这些契约为设计方向。

| 宿主契约 | 插件可提供的实现 |
| --- | --- |
| 主题令牌、资源引用、语义图标和渲染层 | 透明度、静态图和动态背景、主题包。宿主统一管理生命周期、层级和降级 |
| 上下文命令与文件类型处理器 | 文件菜单命令、已安装应用提取、解压和文档预览。宿主按位置、MIME 和操作派发经授权的文件句柄 |
| 编辑器会话和能力提供方 | 高亮主题、颜色操作、补全和诊断。插件通过版本化的文档快照、选区和编辑事务交互 |
| 独立功能页 | 密码库等完整功能的界面、持久化与权限由插件实现。系统级自动填充还涉及 Android 平台服务 |

能力 ID 和输入输出契约随宿主稳定发布。同一契约下可以继续添加 MIME 类型、命令、主题包或服务实现。
