## Packaging-Deploiement-Publication

# Packaging, Déploiement et Publication

## Packaging

La commande `jenga package` crée un package prêt à être distribué, selon la plateforme cible.

```bash
jenga package [options]
```

Options :
- `--config Debug|Release`
- `--platform <plateforme>` (ex: `Android-ARM64`, `iOS-ARM64`)
- `--output <dossier>`

### Exemples

```bash
# APK Android
jenga package --config Release --platform Android-ARM64

# IPA iOS
jenga package --config Release --platform iOS-ARM64

# Package Web (WASM)
jenga package --config Release --platform Web-WASM32
```

Le type de package dépend de la plateforme :
- Android : `.apk` ou `.aab`
- iOS : `.ipa`
- Windows : `.exe`, `.msi` (non implémenté)
- Linux : `.deb`, `.rpm` (non implémenté)
- Web : `.wasm` + `.js` + `.html`

## Déploiement

La commande `jenga deploy` installe et exécute l'application sur un appareil ou simulateur.

```bash
jenga deploy [options]
```

Options :
- `--device <id>` : identifiant de l'appareil
- `--platform <plateforme>`

Implémentations actuelles :
- Android (via ADB)
- iOS (via Xcode, appareil ou simulateur)
- Xbox (stub)
- Linux (stub)

Exemple :
```bash
jenga deploy --platform Android --device emulator-5554
```

## Publication

`jenga publish` publie un package dans un registre.

```bash
jenga publish [options]
```

Options :
- `--registry nuget|vcpkg|conan|npm|pypi|custom`
- `--package <chemin>`
- `--dry-run` : simuler sans publier

Actuellement, seul NuGet est implémenté de manière fonctionnelle.

## Signature de code

Pour Android et iOS, vous devez signer vos packages.

### Android
```python
androidsign(True)
androidkeystore("mon.keystore")
androidkeystorepass("motdepasse")
androidkeyalias("monalias")
```

Ou en ligne de commande :
```bash
jenga sign monapp.apk --keystore mon.keystore --alias monalias
```

Génération d'un keystore :
```bash
jenga keygen --output mon.keystore --alias monalias
```

### iOS
```python
iossigningidentity("iPhone Distribution")
iosentitlements("monapp.entitlements")
```

## Bonnes pratiques

- Ne jamais committer les mots de passe de keystore.
- Utiliser des variables d'environnement pour les secrets.
- Tester le packaging en `--dry-run` avant publication réelle.