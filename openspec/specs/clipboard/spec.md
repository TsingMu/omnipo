# clipboard Specification

## Purpose

Clipboard provides local-only clipboard history inside Omnipo, including first-run acknowledgement, supported content capture, search, history actions, copy-back, auto-paste downgrade, and privacy constraints.
## Requirements
### Requirement: Clipboard First-Run Acknowledgement

Clipboard MUST require an explicit first-run acknowledgement before it begins monitoring or storing clipboard history.

#### Scenario: User opens Clipboard for the first time

- **Given** the user has never acknowledged Clipboard local storage behavior
- **When** the user opens the Clipboard page
- **Then** the app shows a clear notice that clipboard contents will be stored only on the local device
- **And** the notice warns that copied content may include passwords, verification codes, links, file paths, or other sensitive data
- **And** Clipboard monitoring does not start before the user confirms

#### Scenario: User confirms first-run notice

- **Given** the first-run notice is visible
- **When** the user confirms the notice
- **Then** the app stores the acknowledgement locally
- **And** Clipboard monitoring may start
- **And** subsequent Clipboard page visits do not require the same notice again unless the acknowledgement is reset

### Requirement: Local-Only Clipboard History

Clipboard MUST store clipboard history only on the local device and MUST NOT upload clipboard contents to any remote service.

#### Scenario: Clipboard captures content

- **Given** Clipboard has been enabled after first-run acknowledgement
- **When** the system pasteboard changes to supported content
- **Then** the app may persist the clipboard content locally for history purposes
- **And** the content is not uploaded, synced, or sent to any network service

### Requirement: Supported Clipboard Content Types

Clipboard MUST support local history capture for text, rich text, HTML, images, and file paths.

#### Scenario: User copies supported content

- **Given** Clipboard monitoring is active
- **When** the user copies plain text, rich text, HTML, an image, or a file path
- **Then** the app records the content as a clipboard history item of the corresponding content type

### Requirement: Clipboard Search And History Actions

Clipboard MUST allow users to search history, filter by content type, favorite records, delete records, and copy a record back to the system pasteboard. When source application metadata is available, the main Clipboard page and floating panel MUST present it consistently as the first metadata item directly below the content preview.

#### Scenario: User searches clipboard history

- **Given** the app has stored multiple clipboard items locally
- **When** the user enters a search query in the Clipboard page
- **Then** the app shows matching local history items without sending the query off-device

#### Scenario: User copies an existing record again

- **Given** the Clipboard page shows a stored history item
- **When** the user chooses to copy that item
- **Then** the app writes that record back to the system pasteboard

#### Scenario: User views a record with source application metadata

- **Given** a clipboard history item has a non-empty source application bundle identifier
- **When** the Clipboard page or floating panel shows that item
- **Then** the source application is the first metadata item directly below the content preview
- **And** the source application name is preceded by its macOS application icon
- **And** the app prefers the localized Chinese application name or application display name
- **And** the app uses the bundle identifier and a generic application icon when application resources cannot be resolved

#### Scenario: User views a record without source application metadata

- **Given** a clipboard history item has no non-empty source application bundle identifier
- **When** the Clipboard page or floating panel shows that item
- **Then** the app does not fabricate or display a source application label
- **And** content type and relative update time remain visible

### Requirement: Auto-Paste Permission Downgrade

Clipboard MUST degrade auto-paste to copy-only behavior when the app does not have required accessibility permission.

#### Scenario: User requests auto-paste without permission

- **Given** the app does not have accessibility permission
- **When** the user chooses a clipboard action that requests auto-paste
- **Then** the app still copies the selected record back to the system pasteboard
- **And** the app does not block the copy action
- **And** the app clearly explains that auto-paste requires accessibility permission
- **And** the app opens the macOS Accessibility authorization prompt or settings entry

### Requirement: Clipboard Privacy In Logs

Clipboard MUST NOT include clipboard raw content, search queries, file paths, or file names in logs.

#### Scenario: Clipboard logs internal events

- **Given** Clipboard monitoring, searching, saving, or copy-back operations occur
- **When** the app writes operational logs
- **Then** the logs contain only stable codes or sanitized context
- **And** the logs do not contain clipboard raw content, search queries, file paths, or file names

### Requirement: Clipboard Floating Panel Shortcut

Clipboard MUST support a clippy-style shortcut-invoked floating panel. The floating panel MUST reuse Omnipo's unified shortcut service and Clipboard data/action services rather than migrating clippy's `HotKeyManager`, `HotKeyConfig`, or a parallel clipboard stack.

#### Scenario: User invokes the Clipboard panel shortcut after acknowledgement

- **Given** the user has acknowledged local Clipboard storage
- **And** Clipboard monitoring is enabled
- **When** the user presses the configured Clipboard panel shortcut
- **Then** the system shows or toggles the Clipboard floating panel
- **And** the panel focuses search input by default
- **And** the panel MUST list history through the same Clipboard service/repository used by the main Clipboard page

#### Scenario: User double-clicks a Clipboard panel record

- **Given** the Clipboard floating panel is visible
- **And** auto-paste is enabled
- **When** the user double-clicks a Clipboard history record
- **Then** the app writes that record back to the system pasteboard
- **And** the panel hides before the synthetic paste event is sent
- **And** the synthetic paste event targets the application that was frontmost before the panel opened when that target is known

#### Scenario: User invokes the shortcut before acknowledgement

- **Given** the user has not acknowledged local Clipboard storage
- **When** the user presses the configured Clipboard panel shortcut
- **Then** the system MAY open a first-run acknowledgement entry point or route to the Clipboard page
- **And** Clipboard monitoring and persistence MUST NOT start before acknowledgement

#### Scenario: User dismisses the Clipboard floating panel

- **Given** the Clipboard floating panel is visible
- **When** the user presses the same Clipboard panel shortcut again or presses Escape
- **Then** the panel hides without mutating Clipboard history

#### Scenario: User configures the Clipboard panel shortcut

- **Given** the user opens Omnipo Settings
- **When** the user records a valid shortcut for the Clipboard panel
- **Then** the app registers that shortcut through the unified shortcut service
- **And** the app stores the shortcut locally
- **And** the Launcher shortcut remains independently configurable

### Requirement: Clippy-Style Clipboard Settings

Clipboard MUST expose clippy-style clipboard settings inside Omnipo Settings while preserving Omnipo's existing settings service and UI architecture.

#### Scenario: User configures general Clipboard behavior

- **Given** the user opens Omnipo Settings
- **When** the user changes auto-paste or Clipboard panel position
- **Then** the app stores the preference locally
- **And** the Clipboard floating panel uses the saved behavior

#### Scenario: User configures Clipboard retention

- **Given** Clipboard monitoring is active
- **When** the user configures maximum record count, retention days, or maximum storage size
- **Then** the app stores the preference locally
- **And** newly persisted Clipboard history is pruned according to those limits

#### Scenario: User configures Clipboard exclusion rules

- **Given** Clipboard monitoring is active
- **When** the user adds excluded applications or text-pattern exclusion rules
- **Then** matching Clipboard changes are not persisted to history

#### Scenario: User configures advanced Clipboard options

- **Given** the user opens Omnipo Settings
- **When** the user changes menu bar icon visibility, Clipboard polling interval, or image quality
- **Then** the app stores the preference locally
- **And** supported runtime components use the saved preference where applicable

### Requirement: 剪贴板存储不可用时必须安全降级

Clipboard MUST 在其 Application Support 目录、SQLite 数据库、schema 或 payload 存储无法初始化时进入明确的不可用状态。该状态不得启动剪贴板监控，不得被展示为空历史，也不得阻止 Omnipo 其他 capability 启动。

#### Scenario: 启动时数据库无法打开

- **当** Clipboard 数据库在应用启动时无法打开或初始化
- **那么** Omnipo 主窗口和非 Clipboard 功能仍然可用
- **并且** Clipboard 页面显示本地存储不可用
- **并且** Clipboard 不开始读取或持久化新的剪贴板内容

#### Scenario: 在不可用状态执行剪贴板操作

- **当** 用户在 Clipboard 存储不可用时尝试读取、收藏、删除、复制或粘贴历史项目
- **那么** 操作返回稳定的 capability 不可用错误
- **并且** 应用不崩溃
- **并且** 应用不自动删除、覆盖或重建现有数据库

#### Scenario: 记录剪贴板初始化失败

- **当** Clipboard 初始化失败并写入本地日志
- **那么** 日志只包含稳定事件名、错误代码和脱敏上下文
- **并且** 不包含数据库路径、SQLite 原始消息、剪贴板内容或 payload 文件名

### Requirement: Clipboard Image Thumbnail Preview

Clipboard MUST show a small local thumbnail for valid image history items in both the main Clipboard page and the Clipboard floating panel. Thumbnail loading MUST remain local, bounded, asynchronous, and non-blocking.

#### Scenario: User views an image record with a valid payload

- **Given** a visible clipboard history item has content type `image`
- **And** its local image payload is valid and readable
- **When** the main Clipboard page or Clipboard floating panel presents the item
- **Then** the row shows a small thumbnail generated from the local image payload
- **And** the thumbnail preserves the image aspect ratio without cropping its primary content
- **And** the main page and floating panel use consistent preview and fallback behavior
- **And** no image data is sent to a network service

#### Scenario: Thumbnail is still loading

- **Given** a visible image record has started an asynchronous thumbnail request
- **When** the request has not completed
- **Then** the row remains responsive and keeps a stable layout
- **And** the row shows a generic image placeholder in the thumbnail area
- **And** scrolling, selection, search, copy, favorite, and delete actions remain available

#### Scenario: Image payload cannot produce a thumbnail

- **Given** an image record has a missing, unreadable, corrupted, or unsupported local payload
- **When** the app attempts to load its thumbnail
- **Then** the row shows a generic image placeholder instead of a broken or blank preview
- **And** the failure does not remove the history item
- **And** the failure does not disable copy, auto-paste, favorite, or delete actions
- **And** the UI does not expose a payload path or raw decoder error

#### Scenario: User views a non-image record

- **Given** a visible clipboard history item is not an image
- **When** the main Clipboard page or Clipboard floating panel presents the item
- **Then** the row keeps its existing content-type icon and layout
- **And** the app does not request an image thumbnail for that item

#### Scenario: Thumbnail processing handles a large source image

- **Given** an image record contains a source image larger than the row preview area
- **When** the app generates its thumbnail
- **Then** thumbnail decoding is bounded to an implementation-defined maximum pixel dimension appropriate for the preview
- **And** full-size image decoding does not block the main thread
- **And** repeated visible requests may reuse a bounded in-memory cache without creating persistent thumbnail files

#### Scenario: Thumbnail activity is logged

- **Given** thumbnail loading or generation emits an operational log
- **When** the event is recorded
- **Then** the log contains only a stable event name, error code, or sanitized content type
- **And** the log does not contain image data, content hashes, record identifiers, payload file names, or local paths
