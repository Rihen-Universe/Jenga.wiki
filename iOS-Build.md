# 📱 Build iOS

Créer des applications iOS.

## 🔧 Setup (macOS uniquement)

### Xcode
```bash
xcode-select --install
```

### Configuration
```python
with project("iOSApp"):
    iosapp()
    bundleidentifier("com.example.myapp")
    iostargetversion(14)
```

## 🔨 Build
```bash
jenga build --platform iOS
```

## 📦 Créer IPA
```bash
jenga package --platform iOS --format IPA
```

## 📚 Voir Aussi
- [iOS Packaging](iOS-Packaging)
- [App Signing](App-Signing)
