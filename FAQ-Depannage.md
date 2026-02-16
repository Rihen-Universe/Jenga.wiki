## FAQ-Depannage

# FAQ / Dépannage

## Questions fréquentes

### Q : Jenga ne trouve pas le compilateur.

**R** : Vérifiez que le compilateur est installé et accessible dans le PATH. Vous pouvez spécifier un chemin explicite dans une toolchain personnalisée.

### Q : Erreur "Circular dependency detected".

**R** : Vos projets s'importent mutuellement. Utilisez `jenga info --verbose` pour visualiser les dépendances et refactorisez pour éliminer le cycle.

### Q : Comment accélérer les builds ?

**R** :
- Utilisez le cache (activé par défaut).
- Activez les précompiled headers (`pchheader`).
- Compilez en parallèle (automatique).
- Utilisez la commande `watch` pour les builds incrémentaux.

### Q : La commande `jenga docs` ne génère que du Markdown.

**R** : C'est normal pour l'instant. Les formats HTML et PDF sont en cours de développement.

### Q : Comment cross-compiler pour Linux depuis Windows ?

**R** : Utilisez une toolchain Clang avec le flag `--target=x86_64-unknown-linux-gnu` et éventuellement un sysroot. Voir l'exemple `14_cross_compile`.

### Q : Android build échoue avec "NDK not found".

**R** : Définissez les variables d'environnement `ANDROID_SDK_ROOT` et `ANDROID_NDK_HOME`, ou utilisez `androidsdkpath()` et `androidndkpath()` dans votre `.jenga`.

### Q : Comment inclure des bibliothèques externes ?

**R** : Utilisez `include("chemin/vers/fichier.jenga")` pour importer les projets externes, puis `links(["NomProjet"])` pour les lier.

### Q : Puis‑je générer un projet Visual Studio ?

**R** : Oui, avec `jenga gen vs2022`. Les générateurs CMake, Makefile et Xcode sont également disponibles.

### Q : Les tests unitaires ne compilent pas.

**R** : Assurez‑vous d'avoir configuré `unitest()` dans votre workspace. Vérifiez que les fichiers de test incluent bien `<Unitest/Unitest.h>`.

## Erreurs courantes

### `ERROR: Cannot find .jenga file`
Vous n'êtes pas dans le répertoire contenant le fichier `.jenga` ou vous devez spécifier `--jenga-file`.

### `LINK : fatal error LNK1104: cannot open file 'kernel32.lib'`
Sous Windows, MSVC n'est pas correctement configuré. Lancez `jenga` depuis l'invite de commandes développeur Visual Studio.

### `undefined reference to 'main'`
Votre projet est de type `consoleapp()` mais vous n'avez pas de fonction `main`. Ajoutez-la ou changez le type de projet.

## Support

- [Documentation en ligne](https://github.com/RihenUniverse/Jenga/wiki)
- [Rapporter un bug](https://github.com/RihenUniverse/Jenga/issues)
- [Discussions](https://github.com/RihenUniverse/Jenga/discussions)

Pour toute question, n'hésitez pas à ouvrir une issue ou à participer aux discussions GitHub.