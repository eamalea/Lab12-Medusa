# Livrable 1 : Preuve d'installation

## 1. Version de Frida (PC)
*Exécutez `frida --version` et collez la version :*
```bash
$ frida --version
[Collez la version ici]
```

## 2. Version de la liaison Python Frida
*Exécutez `python -c "import frida; print(frida.__version__)"` :*
```bash
$ python -c "import frida; print(frida.__version__)"
[Collez la version ici]
```

## 3. Détection de l'appareil (ADB)
*Exécutez `adb devices` :*
```bash
$ adb devices
List of devices attached
[Collez la sortie ici]
```
*Note : L'appareil doit être affiché avec le statut `device` (et non `unauthorized`).*
