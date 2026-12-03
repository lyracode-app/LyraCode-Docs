# Android plugin SDK

Lyra Code loads Android APKs through ComboLite. The current host accepts plugin API 3. Plugins register capabilities in a manifest, use one callback for executable contributions, and can implement full pages in Compose.

## Build and install

The example is in `examples/combolite-plugin`. The Kotlin interfaces are in `combolite/src/main/kotlin/com/lyracode/plugin/api/LyraExtensions.kt`. Set up the JDK and Android SDK with the [build guide](/en/developer/build), then run the example build.

```bash
./gradlew :plugin-example:assembleDebug
./gradlew :app:testDebugUnitTest --tests '*PluginExtensionTest'
```

On Windows, use `gradlew.bat`. In Lyra Code, open **Settings → Plugins → Import plugin APK** and select `examples/combolite-plugin/build/outputs/apk/debug/plugin-example-debug.apk`. Use Kotlin, Compose, and Android SDK versions compatible with the host. Declare the host's ComboLite, Compose API, and Koin dependencies as `compileOnly`. Follow the example to avoid bundling duplicate runtime classes. Assign a resource package ID distinct from the host's `0x7f` and from other plugins. The example uses `--package-id 0x85`. When bundling native libraries, cover the ABIs of the devices you target.

Declare the entry in the Android manifest under `application`. Implement `IPluginEntryClass` with `pluginModule`, `onLoad(context)`, `onUnload()`, and `Content()`. Keep the public no-argument constructor. Put a plugin's full UI and settings in `Content()`, available from the card's Open action. Implement `LyraPagePlugin.Page(name, target)` to offer additional named pages from embedded links.

```xml
<meta-data android:name="plugin.entryClass" android:value="com.example.lyra.MyPlugin" />
```

## Capability manifest

Put UTF-8 JSON at `assets/lyra-extension.json` in the APK. The limit is 65,536 bytes. Declare `"version": 3`. `minHostApi` defaults to 3 if omitted. The installer checks the API before installing. Each capability has a `type` and a `name`. Names match `[a-z][a-z0-9_]{0,38}` and are unique within a type. New agent tools and protocols receive stable public IDs derived from their package IDs.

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

| Capability | Declaration and behavior |
| --- | --- |
| `agent.tool` | Defaults to `add`, with a `description` and object JSON Schema `parameters`. Use `replace` or `disable` with the existing tool's name as `target`. Replacements keep the original parameters |
| `web.provider` | Defaults to `replace` and handles both `web_search` and `read_web_page`. Also supports disabling both |
| `model.provider` | Provide a `label` and optional `defaultPath`. The protocol appears in the provider's API format selection |
| `operation.hook` | Set `target` to `model.request` or `agent.tool` and subscribe to `before` or `after` in `events` |
| `plugin.service` | Declare a positive integer `apiVersion` for a JSON service that other plugins can call |
| `ui.content` | Select a UI location with `target` and set `add`, `replace`, or `disable`. Additions and replacements include `content` |
| `ui.theme` | `value.light` and `value.dark` can set `background`, `primary`, `surface`, `surfaceVariant`, and `outline` using `#RRGGBB` |
| `ui.layout` | `value.flatCards` removes backgrounds and borders from connected cards. Corners and padding range from 0 to 48 dp, spacing from 0 to 32 dp |
| `ui.message_usage` | `value` can toggle `input`, `output`, `cache`, and filtered `endpoint` display. `endpointPrefix` selects a provider by URL |
| `ui.text` | Set `target` to the Android resource name, `value` to the text, and optionally specify a `locale`. Applies to host strings read via `uiText`, with fallback on a formatting error |
| `ui.translation` | Register an app language and an APK string dictionary. Enabled languages appear in Text language |

`priority` ranges from −100 to 100 and defaults to 0. The highest-priority matching rule applies to a tool, theme, layout, or usage display. Ties are resolved by APK package ID. A plugin can declare one web provider, one theme, one layout, and one usage contribution.

## Pages, replacement, and translations

| Target | Context |
| --- | --- |
| `app.shell` | The main app shell and navigation |
| `app.page.chat`, `app.page.files`, `app.page.terminal`, `app.page.logs`, `app.page.statistics`, `app.page.tasks`, `app.page.archive`, `app.page.settings` | The main navigation pages |
| `settings.index`, `settings.<route>` | The settings index and individual pages such as `settings.web_search` and `settings.model` |
| `message.<role>` | Message cards such as `message.user`, `message.assistant`, and `message.tool`. Supports `{{id}}`, `{{role}}`, and `{{text}}`, with text limited to 4,096 characters |
| `chat.composer` | Chat input. A button with `hostAction: true` can call `send` or `stop`. The send action reads the input named `message` and uses the current conversation flow |

Targets may end in a wildcard, such as `settings.*`. Matching uses plugin priority, exactness of the target, package ID, and capability name. A location uses one replacement or disable rule. Other contributions can append to default or replaced content. Disabling hides the entire location. Plugins control the content and layout of their replacements. To disable a problematic plugin, open **Settings → Plugins** or long-press the launcher icon and select **Manage plugins**. When a plugin replaces or disables the entire `app.shell`, Android Back also opens the plugin manager.

Declarative nodes include `column`, `row`, `text`, `input`, `button`, `page`, `space`, and `divider`. Plugin buttons send `event: "action"`, `action`, `values`, and the location's `data`. Return `{"content": {…}}` to update the currently displayed content. The following node opens a full Compose page in the plugin process.

```json
{
  "type": "page",
  "name": "browser",
  "label": { "default": "Open browser", "zh-CN": "打开浏览器", "zh-TW": "開啟瀏覽器" }
}
```

Node `text`, node `label`, and protocol display names accept a string or a locale map. Lookup tries the full language tag, region or script, language, then `default`. Put native Compose page text in Android resource directories such as `res/values`, `res/values-zh-rCN`, and `res/values-zh-rTW`, then read it with `stringResource` in the language selected within Lyra Code. The importer records the APK label in the Android system language when importing the plugin.

### Provide a new app language

Each `ui.translation` contribution adds one language. Set `locale` to a BCP 47 tag, such as `ja` or `pt-BR`. English and Chinese language families are built into the host. The `label` is shown in the language picker and accepts a string or a locale map. Enable the plugin and select the language in **Settings → Text language**. **Follow system** continues to use the host's built-in language rules. If the last dictionary for the selected language is disabled or removed, the app switches to English.

```json
{
  "type": "ui.translation",
  "name": "japanese",
  "locale": "ja",
  "label": "日本語",
  "strings": "ja.json"
}
```

Place the named UTF-8 JSON file under `assets/lyra-translations/`. It maps host Android `<string name="…">` resource names to translations, for example `{"nav_tab_settings":"設定", "plugins_tool_count":"ツール %1$d 件"}`. Find the source strings in `app/src/main/res/values/`. An APK can supply up to eight languages, with up to 1 MiB and 10,000 keys per dictionary. Reading a dictionary requires no executable callback.

Preserve the source argument indexes and types in formatted messages. Use indexed placeholders like `%2$s` to change their order. Enabled dictionaries for the same locale are tried per key, ordered by priority and then package ID. A missing key, blank value, incompatible placeholders, or formatting error falls through to the next dictionary and eventually to the host's English text. Unknown keys take effect when the corresponding resource exists. `ui.text` continues to override individual strings read through `uiText`. Language packs cover individual host string resources. Android system UI, string arrays, web content, and hardcoded text use their own translation sources.

Build the Japanese example in `examples/japanese-translation-plugin` with `./gradlew :plugin-japanese-example:assembleDebug`. Import the APK and select **日本語** in Text language. The sample leaves some strings untranslated to demonstrate fallback.

## Executable capabilities

Implement `LyraCapabilityPlugin.invokeCapability(type, name, request, host)` and return a `JSONObject`. The name is local to the manifest, and the host sets `request.target`. A browser can use a full plugin page for its UI and register search and retrieval for the agent with `web.provider`. Read tool arguments from `request.arguments`. The built-in `web_search` uses `query` and optional `limit`, and `read_web_page` uses `url`. Return `{"content":"…","ok":true}`. The host applies foreground approval, tool visibility, user disablement, and workspace write coordination. Approval is bound to the selected plugin version.

### Model protocols

Select the plugin protocol in **Advanced → API format** when editing a provider. The request contains `model`, `endpoint`, `apiKey`, `messages`, `tools`, and `purpose`. Title and history compression requests may also specify `maxOutputTokens`. Keep provider credentials out of logs. To try the example protocol offline, use base URL `https://example.invalid`, path `/reply`, and model `demo`.

```json
{
  "content": "Optional answer text",
  "thinking": "",
  "toolCalls": [{ "id": "call_1", "name": "web_search", "arguments": { "query": "Lyra Code" } }],
  "usage": { "input_tokens": 16, "output_tokens": 8, "cached_input_tokens": 4 }
}
```

Response fields are optional. Tool names must appear in that request's `tools`, and each call ID must be unique for the turn. The current adapter handles chat, titles, and history compression. Native streaming, model discovery, connection tests, and media generation have separate host entry points. Usage display can match providers by URL prefix. Displayed URLs omit credentials, query strings, and fragments.

### Hooks, services, and plugin control

A hook receives `before` or `after` in `request.event` and metadata in `request.data`. A before hook can return `{"cancel":true}`. A model before hook can also return `{"model":"another-model"}`. Model after hooks receive completion status and available usage. Tool events run after foreground approval and contain conversation and tool metadata. Hooks run in priority order and callback errors are recorded in diagnostics.

```kotlin
val power = host.callService("com.lyracode.example.plugin", "power", 1, JSONObject())
```

Consumers use `dependencies` to declare the service plugin's package ID and required APK `versionCode`. A missing, disabled, too old, or cyclic dependency keeps the dependant's extensions inactive. Service calls also check the requested minimum `apiVersion` and reject cycles or call chains beyond eight levels. For `isPluginEnabled` or `setPluginEnabled`, the target plugin must list the caller in `allowControlBy`.

## Updates, isolation, and debugging

- Normal imports keep the package ID and signer and advance `versionCode`. The host attempts an in-process plugin update and rolls back the APK if reload fails. Make migrations for plugin-owned data safe to retry.
- The debug host can **Reload debug APK** at the same version and still checks the signer. Close an open plugin page or wait for callbacks before reloading. Users can disable a plugin first to block new calls.
- The card's **Plugin diagnostics** displays API and APK versions, dependencies, runtime state, and matching rules. Use `adb logcat -s LyraPlugins PluginLifecycleManager LyraPluginExample` or attach Android Studio to the process with a `:plugins` suffix.
- Tools and web calls have a 20-second deadline, protocols 45 seconds, services and page actions 5 seconds, and hooks 1 second. JSON IPC is limited to 192,000 UTF-16 code units in each direction. Apply I/O deadlines, respond to interrupts, and cancel tasks, close resources, and unregister listeners on unload.
- The host and APKs share Android UID and app permissions. Treat plugin APKs as trusted code. A fatal crash can interrupt other plugins in the shared `:plugins` process. The main app uses reconnectable IPC to isolate those failures.
- If a plugin takes over a page or the plugin process stops responding, long-press the Lyra Code icon on a launcher that supports shortcuts and select **Disable all plugins**. Android registers this static shortcut at installation. The host persists the disabled state, stops the plugin process, and opens the built-in interface. Installed plugins stay in **Settings → Plugins** for individual removal or re-enabling. The state survives restart and invalidates earlier approvals.
- Plugins still use the host UID. The emergency shortcut stops further plugin activity. Restore database changes that were already committed or file changes from a backup.
- Test competing rules, missing or cyclic dependencies, API mismatches, callback errors and timeouts. After updating, check pages, protocols, tools, and persisted data. When replacing the app shell, verify that the user can still open the plugin manager and disable the replacement.

## Extending additional areas

A full plugin Compose page can supply its own themes, icons, files, and media, and can embed document rendering, extraction, or editor components. The capability table defines the existing integration points. For example, API 3 can replace the file manager page, while its existing file action menus and editor engine lack plugin registration points.

The following are proposed contracts for extending those existing surfaces.

| Host contract | Plugin contributions |
| --- | --- |
| Theme tokens, asset references, semantic icons, and rendering layers | Opacity, static and animated backgrounds, and theme packs. The host manages rendering lifecycles, layering, and fallback |
| Context commands and file type handlers | File menu commands, installed APK extraction, archive decoding, and document previews. The host dispatches by location, MIME, and operation using authorized file handles |
| Editor sessions and providers | Highlight styles, color operations, completion, and diagnostics. Plugins work with versioned document snapshots, selections, and edit transactions |
| Full feature pages | Plugin-owned UI, storage, and permissions for features such as password vaults. System autofill also requires an Android platform service |

Once a host contract is stable, plugins can add MIME types, commands, theme packs, or service implementations through the same contract.
