# 🍎 Build macOS

Compiler pour macOS avec Clang (Xcode).

## 🔨 Setup

### Installation Xcode
```bash
xcode-select --install
```

### Build
```bash
jenga build
```

## ⚙️ Configuration
```python
with filter("system:MacOS"):
    defines(["MACOS"])
    links(["pthread"])
```

## 📦 Frameworks
```python
links(["Cocoa.framework", "OpenGL.framework"])
```

## 📚 Voir Aussi
- [iOS Build](iOS-Build)
- [Toolchains](Toolchains)
