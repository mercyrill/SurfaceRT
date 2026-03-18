
# Installation Complète de Kali Linux sur Surface RT (Version GitBook-ready)

**Référence du fil Reddit d'origine :**  
https://www.reddit.com/user/Silver-Ad-3496/comments/1hqs0wh/the_most_compatible_and_perfect_kali_linux_for/

# 1. Message 1 — Guide original par Yassine Aouad

## 1.1 Prérequis
- Clé USB (2 Go minimum, FAT32)
- Câble USB A ↔ USB A
- Téléchargements nécessaires :
  - Image Kali Linux pour Surface RT : https://mega.nz/file/wIpnSSCY#jo6zwXYRZp-QNQMiyOaAx-m91isvqkFTCz5AwoSsw5A
  - Surface RT UEFI Downstream Boot v1 : https://archive.org/details/surface-rt-uefi-downstream-boot-v-1
  - Raspberry Pi Imager (v1.7.5) : https://github.com/raspberrypi/rpi-imager/releases/download/v1.7.5/imager-1.7.5.exe

## 1.2 Étapes d'installation
### Étape 1 — Copier les fichiers UEFI
Téléchargez, décompressez et copiez les fichiers sur la clé USB.

### Étape 2 — Éteindre la Surface RT
Maintenez le bouton d'alimentation pour l'éteindre.

### Étape 3 — Démarrage USB
Maintenez Volume - puis appuyez sur Power.
Naviguez avec Volume +/-, validez avec le bouton Windows.

### Étape 4 — Choisir « USB Mass Storage - eMMC »
Sélectionnez et validez.

### Étape 5 — Connexion PC
Retirez la clé USB et connectez la Surface RT au PC via USB A ↔ A.

### Étape 6 — Flash Kali Linux
Sélectionnez `Kali-Surface-RT.img.gz` dans Raspberry Pi Imager et flashez la Surface RT.

### Étape 7 — Finalisation
Éteignez puis rallumez l'appareil.

### Étape 8 — Premier démarrage
Patientez durant plusieurs redémarrages.

## 1.3 Gestion de l'alimentation de l'écran
Modifiez `~/.xprofile` pour ajuster la mise en veille.

---

# 2. Message 2 — Retour d’expérience par French_Cricket

## 2.1 Adaptations du processus
### Étape 1 — Réinitialisation
Retour à configuration d'origine.

### Étape 2 — Jailbreak
Utilisation de Golden Keys / Yahallo.

### Étape 3 — Préparation micro-SD
Gravez l’image sur une micro‑SD, démarrez sur clé USB, puis copiez vers eMMC.

### Étape 4 — Préparation clé USB
Ajoutez `usb-linux-boot.zip` et le kernel modifié. Modifiez `startup.nsh` :
```
root=/dev/sda2
rootwait
```

### Étape 5 — Premier démarrage Raspberry Pi OS
Démarrage minimal.

### Étape 6 — Installation
Copiez la micro-SD vers l’eMMC via « SD Card Copier ».

## 2.2 Passage du système en français
```
dpkg-reconfigure locales
export LANG=fr_FR.UTF-8
init 6
```

### Installer LibreOffice FR
```
sudo apt install libreoffice-l10n-fr
```

---

# 3. Fin du document
