# Development Guide

## Prerequisites

- macOS
- Xcode (run `xcodebuild -runFirstLaunch` after installing or updating)

## Build

```bash
xcodebuild build -scheme CCMenu -destination 'platform=macOS'
```

The built app is located at:
```
~/Library/Developer/Xcode/DerivedData/CCMenu-*/Build/Products/Debug/CCMenu.app
```

## Run

```bash
open ~/Library/Developer/Xcode/DerivedData/CCMenu-*/Build/Products/Debug/CCMenu.app
```

Or open the project in Xcode and press Cmd+R.

## Test

Run unit and integration tests:
```bash
xcodebuild test -scheme CCMenu -destination 'platform=macOS'
```

Run UI tests:
```bash
xcodebuild test -scheme 'CCMenu.UITests' -destination 'platform=macOS'
```

## Build Configurations

- **Debug** - Development builds
- **Testing** - Used for unit/integration tests (passes `-ignoreDefaults true` and `-pauseMonitor true`)
- **Release** - Production builds

## Git Hooks

Set up pre-commit hook to prevent committing development team identifiers:
```bash
git config --local core.hooksPath .githooks/
```
