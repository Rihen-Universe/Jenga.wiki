# 🤖 Build Android

Créer des applications Android natives avec NDK.

## 🔧 Setup

### Android NDK
```bash
export ANDROID_NDK_HOME="/path/to/ndk"
```

### Configuration
```python
with project("AndroidApp"):
    androidapp()
    packagename("com.example.myapp")
    targetsdkversion(30)
```

## 🔨 Build
```bash
jenga build --platform Android
```

## 📦 Créer APK
```bash
jenga package --platform Android --format APK
```

## 📚 Voir Aussi
- [Android Packaging](Android-Packaging)
- [App Signing](App-Signing)
