# Lab 12 : Bypass de Détection de Root avec Medusa & Frida (Plan B)

Ce dépôt contient le guide de TP, l'arborescence de rendu et les templates de scripts locaux pour réaliser le **Lab 12 - Bypass de Root Android** à l'aide de l'outil **Medusa** et de **Frida** comme solution de repli (Plan B).

---

## 🎯 Objectifs Pédagogiques

* **Réaliser pas à pas** un bypass de la détection de root Android avec l'outil d'instrumentation **Medusa**.
* **Comprendre** le fonctionnement interne des vérifications de root Java (Build.TAGS, File.exists, Runtime.exec, RootBeer) et native C/C++ (open, access, stat).
* **Déployer** `frida-server` et configurer le pont adb.
* **Mettre en œuvre un Plan B** avec des scripts d'instrumentation Frida personnalisés si Medusa échoue ou n'est pas disponible.
* **Valider** l'efficacité des hooks à l'aide de journaux de console et de rapports visuels.

---

## 📂 Structure du Workspace

```text
lab12-medusa/
├── scripts/
│   ├── bypass_root.js       # Script Frida pour bypasser la couche Java (Plan B)
│   ├── bypass_native.js     # Script Frida pour bypasser la couche Native (Plan B)
│   └── anti_frida.js        # Script Frida anti-détection (anti-instrumentation)
├── livrables/
│   ├── preuve_installation.md # Version d'outils, Python, ADB
│   ├── preuve_deploiement.md   # Démarrage de frida-server et frida-ps outputs
│   ├── preuve_medusa.md       # Rendu et logs avec Medusa
│   └── preuve_plan_b_frida.md # Rendu et logs avec Frida pur (Plan B)
├── .gitignore
└── README.md                # Ce guide
```

---

## 🚀 Étape par Étape : Guide Medusa

### Étape 1 : Préparation de l'environnement Android & Frida
1. Installez Frida et ses outils sur le PC :
   ```bash
   pip install --upgrade frida frida-tools
   ```
2. Vérifiez la détection de votre appareil ou émulateur :
   ```bash
   adb devices
   ```
3. Identifiez l'architecture CPU de la cible et poussez-y le binaire `frida-server` adapté (téléchargé depuis les releases Frida) :
   ```bash
   adb shell getprop ro.product.cpu.abi
   adb push frida-server /data/local/tmp/
   adb shell chmod 755 /data/local/tmp/frida-server
   adb shell "/data/local/tmp/frida-server -l 0.0.0.0"
   ```
4. Configurez les redirections de port :
   ```bash
   adb forward tcp:27042 tcp:27042
   adb forward tcp:27043 tcp:27043
   ```
5. Validez la communication : `frida-ps -Uai` (doit renvoyer la liste des applications installées).

### Étape 2 : Installation de Medusa
1. Clonez la boîte à outils Medusa (ou installez-la via le package correspondant) :
   ```bash
   git clone <URL_du_depot_Medusa>
   cd Medusa
   pip install -r requirements.txt
   ```
2. Affichez l'aide CLI : `python medusa.py --help` ou `medusa --help`.

### Étape 3 : Lancement du bypass de root avec Medusa
Injectez le module de contournement root au démarrage de l'application cible :
```bash
# Exemple de spawn direct
python medusa.py --usb --spawn com.example.rootcheck --module root-bypass
```
Ou si l'application est déjà ouverte pour contourner les plantages :
```bash
python medusa.py --usb --attach "NomDuProcessus" --module root-bypass
```

---

## 🛡️ Plan B : Bypass avec Frida pur (Alternative)

Si Medusa rencontre des problèmes de compatibilité, utilisez Frida avec les scripts pré-remplis dans le dossier `/scripts/` :

### Injection Java
```bash
frida -U -f com.example.rootcheck -l scripts/bypass_root.js --no-pause
```

### Injection Java + Hooks Natifs
```bash
frida -U -f com.example.rootcheck -l scripts/bypass_root.js -l scripts/bypass_native.js --no-pause
```

---

## 🛠️ Dépannage (Troubleshooting)

### Medusa ne détecte pas l'appareil USB
* Assurez-vous que `adb devices` liste bien le périphérique en mode `device`.
* Vérifiez que le serveur Frida est démarré sur l'appareil et écoute sur toutes les interfaces (`-l 0.0.0.0`).
* Vérifiez que le client Frida local et le serveur ont exactement la même version majeure.

### L'application plante (Crash) au chargement
* Utilisez le mode `--attach` (ou `-n` avec Frida) après le lancement stable de l'application.
* Ouvrez le script de bypass Java et mettez en commentaire les blocs de hooks un par un (ex: Problèmes liés aux hooks de `Runtime.exec`) pour identifier la cause.

---

## 🏆 Rendu des Livrables

Complétez les fichiers markdown du dossier `/livrables/` :
* **[`livrables/preuve_installation.md`](./livrables/preuve_installation.md)** (25 pts)
* **[`livrables/preuve_deploiement.md`](./livrables/preuve_deploiement.md)** (25 pts)
* **[`livrables/preuve_medusa.md`](./livrables/preuve_medusa.md)** (25 pts)
* **[`livrables/preuve_plan_b_frida.md`](./livrables/preuve_plan_b_frida.md)** (25 pts)
