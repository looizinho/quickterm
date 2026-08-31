# Copilot Instructions for QuickTerm

This file provides guidance to help Copilot sessions work effectively in the QuickTerm repository. For comprehensive project details, see [CLAUDE.md](../CLAUDE.md).

## Quick Start Commands

**Build & Run:**
```sh
make build          # Builds the app (arm64-only)
make run            # Runs the built app
make run args="..."  # Runs CLI with arguments
make test           # Runs all tests
```

**Single Test Execution:**
```sh
swift test --build-path "build/test" --filter AnsiTests          # Run AnsiTests
swift test --build-path "build/test" --filter "AnsiTests/test"   # Run specific test
```

**Code Quality:**
```sh
make lint    # Lint Swift code (requires: brew install swiftformat)
make format  # Auto-format Swift code
```

**Development Setup:**
```sh
make setup   # Install git hooks
make clean   # Remove build artifacts
make logs    # Tail application logs
```

## Architecture Overview

QuickTerm is a native macOS 11+ app with **four Swift modules**:

### **QuickTermShared** 
Shared types between UI and broker: `CommandConfiguration`, `CommandError`, `BrokerProtocol`, `CommandExecutorProtocol`. Contains XPC serialization logic.

### **QuickTermLibrary**
Reusable components:
- `Ansi.swift` – ANSI escape sequence parsing & rendering (`ANSIParser`, `DecoratedString`, `ANSIGraphicsMode`)
- `Spotlight/` – Spotlight-like UI components
- Extensions and utilities

### **QuickTerm** (Main UI Application)
Entry point: `Sources/QuickTerm/main.swift`. Key controllers:
- `AppDelegate.swift` – App lifecycle, global hotkey registration (⌥⌘T), menu bar UI
- `Config.swift` – YAML config loading/watching at `~/.config/quickterm/config.yml`
- `CommandExecutor.swift` – Bridges CLI arguments to command execution
- `TerminalSessionManager.swift` – Manages visible windows
- Subdirs: `Views/`, `Components/`, `Controllers/`, `Terminal/`, `Extensions/`

### **QuickTermBroker** (XPC Service)
Background daemon bundled as `.xpc` in `QuickTerm.app/Contents/XPCServices/`. The CLI and UI communicate via `NSXPCConnection`.

## Key Patterns

**Daemon + XPC**: CLI sends commands to broker via XPC, broker delegates to UI.

**Configuration**: YAML at `~/.config/quickterm/config.yml` is watched at runtime. Changes reload automatically in UI; CLI parses config on each invocation.

**Global Hotkey**: Registered via the HotKey dependency. Defaults to `⌥⌘T`, configured in YAML.

**ANSI Support**: In-progress feature for colored/decorated terminal output. See `Sources/QuickTermLibrary/Ansi.swift` and `Tests/QuickTermLibraryTests/AnsiTests.swift`.

## Dependencies

- **swift-argument-parser** (v0.4.3+) – CLI argument parsing
- **HotKey** (v0.1.3+) – Global hotkey registration
- **Yams** (v4.0.6+) – YAML parsing/generation

## Important Files

- **Makefile** – Build orchestration (uses `swift build` under the hood)
- **Package.swift** – Swift package manifest with targets & dependencies
- **.swiftformat** – SwiftFormat config for code style
- **SupportingFiles/** – Per-module metadata (Info.plist, Entitlements.plist, resources, icons)

## Directory Structure

```
Sources/
├── QuickTerm/          # Main UI app
│   ├── Views/          # SwiftUI views
│   ├── Components/     # SwiftUI components
│   ├── Controllers/    # View/window controllers
│   ├── Terminal/       # Process execution & terminal sessions
│   ├── Extensions/     # Swift extensions (Color, etc.)
│   ├── AppDelegate.swift
│   ├── Config.swift
│   ├── CommandExecutor.swift
│   ├── TerminalSessionManager.swift
│   └── main.swift
├── QuickTermBroker/    # XPC service
├── QuickTermLibrary/   # Reusable components
│   ├── Ansi.swift      # ANSI parsing & rendering
│   ├── Spotlight/      # Spotlight-like UI
│   └── ...
├── QuickTermShared/    # Shared types & protocols
└── ...

Tests/
└── QuickTermLibraryTests/
    ├── AnsiTests.swift  # Comprehensive ANSI parser tests
    └── ...

SupportingFiles/
├── QuickTerm/          # App metadata & resources
├── QuickTermBroker/    # XPC service metadata
└── ...
```

## Code Conventions

**Naming**: Swift conventions – `CamelCase` for types/protocols, `camelCase` for variables/functions. Avoid abbreviations.

**Comments**: Only for non-obvious logic. Prefer clear code over verbose comments.

**Error Handling**: Use `Result` types or explicit error parameters. Avoid force-unwrapping except in safe contexts.

**SwiftUI**: Prefer `@Observable` for state management. Keep views focused – extract complex logic to view models.

**XPC Communication**: Use `NSXPCConnection` with the `BrokerProtocol` interface. Keep payloads serializable (primitives, Codable types).

**Process Execution**: Use `Process` in `Terminal/` layer. Always handle interrupts and cleanup.

**Configuration**: Load from YAML in `Config.swift`, watch for changes, and broadcast updates via notification center.

## Testing

Tests live in `Tests/QuickTermLibraryTests/`. Run:
- `make test` – All tests
- `swift test --build-path "build/test" --filter <TestName>` – Specific test

The ANSI parser has comprehensive test coverage for escape sequence patterns.

## Platform Notes

- **Minimum**: macOS 11
- **Architecture**: arm64-only (Apple Silicon). Builds verify this with `lipo`.
- **Xcode Requirement**: Needed as a build dependency for `xcrun` and `xctest`.

## Common Tasks

**Adding a new SwiftUI view:**
1. Create file in `Sources/QuickTerm/Views/` or `Components/`
2. Use `@Observable` for state
3. Keep logic minimal – extract to view models if complex

**Extending ANSI support:**
1. Add new escape sequence handling to `ANSIParser` in `Ansi.swift`
2. Add test case to `AnsiTests.swift`
3. Update `DecoratedString` rendering if needed

**Adding a new CLI option:**
1. Add to argument parser in `Sources/QuickTerm/main.swift` (uses swift-argument-parser)
2. Update `CommandConfiguration` in `QuickTermShared`
3. Sync serialization logic for XPC

**Changing configuration:**
1. Update YAML parsing in `Config.swift`
2. Broadcast changes via notification center
3. Update config template if adding new keys

## Development Workflow

1. **Setup**: `make setup` (installs git hooks)
2. **Develop**: Edit files in `Sources/`
3. **Test**: `make test` or single test filter
4. **Lint**: `make lint` (or `make format` to auto-fix)
5. **Run**: `make run` for UI, `make run args="cmd"` for CLI
6. **Commit**: Hooks run automatically

## Debugging

- **Logs**: `make logs` tails application logs
- **CLI Dump**: `quick --dump` shows parsed config as JSON
- **Build Issues**: Check Makefile targets; use `SWIFT_FLAGS="--sanitize address" make build` for sanitizers
- **Configuration Path**: `quick --print-config-path` shows config location
