# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

GitHub Copilot for Xcode — a native macOS app that adds GitHub Copilot (completions, chat, agent mode, code review, NES) to Xcode. It's a Swift app built around an Xcode Source Editor Extension (which is sandboxed and limited) that talks over XPC to a privileged background service, which in turn manages a Node.js-based Copilot Language Server (`@github/copilot-language-server`) as a subprocess speaking LSP/JSON-RPC.

## Repository layout

- **`Copilot for Xcode/`** — the host app target. Contains the settings UI shell and `App.swift`. Product name has spaces, hence the quoted paths everywhere.
- **`EditorExtension/`** — the Xcode Source Editor Extension target. Sandboxed; its sole job is forwarding editor content to `ExtensionService` via XPC and applying the returned edits. Each Xcode command (accept suggestion, open chat, prompt-to-code, etc.) is its own `*Command.swift` file here.
- **`ExtensionService/`** — the non-sandboxed background service where almost all real functionality is implemented (`main.swift`, `AppDelegate.swift`, `XPCController.swift`).
- **`CommunicationBridge/`** — a small XPC relay that lets the sandboxed `EditorExtension` reach the non-sandboxed `ExtensionService` (the extension can't XPC directly to an arbitrary service, so this bridge, running as a `launchAgent`, is the trusted go-between).
- **`Core/`** — Swift package with the bulk of the app's business logic and UI. Two key products:
  - `Service` — everything used by `ExtensionService` (chat, suggestions, prompt-to-code, suggestion widget, key bindings, Xcode theme integration).
  - `HostApp` — everything used by the `Copilot for Xcode` settings app (general/advanced/BYOK/tools settings).
- **`Tool/`** — Swift package of lower-level, mostly UI-agnostic building blocks that both `Core` products and the app targets depend on: `GitHubCopilotService` (LSP client + conversation/tooling glue), `XPCShared` (XPC protocols/models shared across processes), `XcodeInspector` (Accessibility-API based introspection of Xcode's live state), `Workspace`/`WorkspaceSuggestionService`, `SuggestionBasic`, `ChatAPIService`, `Persist`, `Preferences`, `GitHelper`, `Terminal`, etc.
- **`Server/`** — a small TypeScript/webpack project (`npm`) whose job is to vendor and bundle `@github/copilot-language-server` (the actual Copilot Node.js LSP server binary) plus the terminal/diff-view web content used inside chat panels. This is *not* a general web app — it's build tooling invoked by an Xcode Run Script phase.
- **`Helper/`, `SandboxedClientTester/`, `PackageAssets/`** — supporting targets/utilities.
- **`Script/`** — local build/uninstall helper shell scripts (see below).
- **`Docs/`** — images referenced by README/docs.

### Process/communication architecture

```
Xcode (sandboxed EditorExtension) --XPC--> CommunicationBridge --XPC--> ExtensionService
                                                                              |
                                                                     (spawns as subprocess)
                                                                              v
                                                              Node.js Copilot Language Server
                                                                    (LSP over JSON-RPC)

Copilot for Xcode.app (HostApp, settings UI) --XPC--> ExtensionService
```

- `Tool/Sources/XPCShared` defines the XPC protocols/models (`XPCServiceProtocol`, `CommunicationBridgeXPCServiceProtocol`, `XPCExtensionService`, `XPCCommunicationBridge`) used by every process boundary above.
- `Tool/Sources/GitHubCopilotService/LanguageServer` owns the LSP client: process launching (`CopilotLocalProcessServer`), JSON-RPC plumbing (`CustomJSONRPCServerConnection`), and typed request/notification handlers (`ServerRequestHandler`, `ServerNotificationHandler`, `Conversation/*Handler.swift` for agent/tool-calling flows, MCP and BYOK model management).
- `Tool/Sources/XcodeInspector` uses the macOS Accessibility API to observe Xcode's active editor/window/selection state, since Xcode has no public API for this.
- `Core/Sources/ChatService`, `Core/Sources/ConversationTab`, `Core/Sources/SuggestionWidget` implement chat, agent mode, and the floating suggestion UI respectively, largely built with **The Composable Architecture (TCA)** (`swift-composable-architecture`) for state management — look for `Reducer`/`FeatureReducers` when tracing UI state.

## Building and running locally

Requires macOS + Xcode, and `node`/`npm` on `PATH` (an Xcode Run Script phase invokes `npm` to build the `Server/` bundle; because run-script phases have a minimal `PATH`, you may need to symlink them, see `DEVELOPMENT.md`):

```sh
sudo ln -s `which npm` /usr/local/bin
sudo ln -s `which node` /usr/local/bin
```

Full local rebuild:

```sh
cd Script
sh ./uninstall-app.sh    # remove any previous installation
rm -rf ../build           # clean build dir
sh ./localbuild-app.sh    # xcodebuild archive + export -> ../build/Export
```

`localbuild-app.sh` runs `xcodebuild -scheme "Copilot for Xcode" -workspace "Copilot for Xcode.xcworkspace" archive` (Release, arm64) then exports the `.app`. Copy the exported app into `/Applications` to test it. Before archiving/releasing for real, update the xcconfig files, `bridgeLaunchAgent.plist`, and `Tool/Sources/Configs/Configurations.swift` — app version is centralized in `Version.xcconfig`.

To run day-to-day: build and run the `ExtensionService`, `CommunicationBridge`, and `EditorExtension` targets/schemes together from Xcode (see Apple's "Testing Your Source Editor Extension" doc). SwiftUI Previews don't work well with the Objective-C package targets when run through an app target — switch the scheme to the package product target to use Previews.

## Tests

Run tests via the `Copilot for Xcode` scheme's Test action (`TestPlan.xctestplan` enumerates the test targets, spanning both the `Core` and `Tool` packages — e.g. `ServiceTests`, `SuggestionInjectorTests`, `SuggestionWidgetTests`, `SuggestionBasicTests`, `SharedUIComponentsTests`, `ChatServiceTests`, `KeyBindingManagerTests`, `GitHubCopilotServiceTests`, `WorkspaceTests`, `WorkspaceSuggestionServiceTests`, `XcodeInspectorTests`, `GitHelperTests`, `SystemUtilsTests`, `ASTParserTests`, `ActiveDocumentChatContextCollectorTests`, `FocusedCodeFinderTests`). New tests must be registered in `TestPlan.xctestplan` or they won't run in CI/Xcode's Test action. The test plan sets `IS_UNIT_TEST=YES` and disables Sparkle auto-update checks.

To run a single test or package's tests without the full app scheme, you can also `cd Core` or `cd Tool` and use `swift test --filter <TestName>` since both are standalone SwiftPM packages (minimum Swift tools version 5.7, macOS 12 platform target) — useful for fast iteration on package-level logic that doesn't depend on the app targets/XPC runtime.

## Code style

- Formatted with **SwiftFormat**; config lives in `.swiftformat` (4-space indent, `--self remove`, `--importgrouping testable-bottom`, `--wraparguments before-first`, max width 100, LF line endings, etc.). Run `swiftformat .` to apply before committing, respecting the `--exclude Pods,**/Generated`.
- Otherwise follows the [Ray Wenderlich Swift Style Guide](https://github.com/raywenderlich/swift-style-guide), except indentation is 4 spaces (Xcode default) rather than the guide's default.

## Key conventions when making changes

- Business logic belongs in the `Core`/`Tool` SwiftPM packages, not in the thin app targets (`Copilot for Xcode`, `EditorExtension`, `ExtensionService`, `CommunicationBridge`). Those targets are mostly composition roots and XPC glue.
- If you change a process boundary (add a method to a service the extension/host app call into `ExtensionService`, or vice versa), update the matching protocol in `Tool/Sources/XPCShared` and implement it on both sides — the sandboxed `EditorExtension` cannot call `ExtensionService` directly, it must go through `CommunicationBridge`.
- Copilot's actual AI capabilities (completions, chat, agent tool-calling, MCP, BYOK models) are implemented by the external `@github/copilot-language-server` Node process; Swift code in `GitHubCopilotService` is a client of that LSP server, not a reimplementation of its logic. When adding a new server request/notification/tool, add a handler under `Tool/Sources/GitHubCopilotService/{LanguageServer,Conversation}` and wire it through `ServerRequestHandler`/`ServerNotificationHandler`/`ClientToolRegistry` as appropriate.
- UI state for chat, agent conversations, and the suggestion widget is managed with The Composable Architecture — prefer extending existing reducers/state over introducing ad hoc state management in those areas.
- The app version is set in a single place: `Version.xcconfig`. Don't hardcode versions elsewhere.
