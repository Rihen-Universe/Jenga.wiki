# 📕 Tutoriel Partie 3 : Expert

Fonctionnalités expertes : projets externes, tests, et packaging.

## 🎯 Objectifs
- Inclure des projets externes
- Ajouter des tests unitaires
- Créer des packages (APK, IPA, etc.)

**Niveau** : Avancé | **Temps** : 1h30 | **Prérequis** : [Tutorial Part 2](Tutorial-Part-2)

## 📖 Chapitre 10 : Projets Externes

### Inclusion
```python
# Inclure tous les projets
include("external/MathLib/mathlib.jenga")

# Inclusion sélective
include("external/Graphics/graphics.jenga", ["Core", "OpenGL"])
```

## 📖 Chapitre 11 : Tests Unitaires

### Framework Unitest
```python
with project("Tests"):
    consoleapp()
    files(["tests/**.cpp"])
    dependson(["Unitest"])
```

## 📖 Chapitre 12 : Packaging

### Android APK
```bash
jenga package --platform Android --format APK
```

### iOS IPA
```bash
jenga package --platform iOS --format IPA
```

## ✅ Résumé
✅ Projets externes | ✅ Tests | ✅ Packaging

**Félicitations !** Vous maîtrisez Jenga ! 🎉
