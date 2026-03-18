
# Installation Complète de Kali Linux sur Surface RT

**Référence du fil Reddit d'origine :**
[Lien vers la discussion Reddit](https://www.reddit.com/user/Silver-Ad-3496/comments/1hqs0wh/the_most_compatible_and_perfect_kali_linux_for/)

## Table des matières
1. [Message 1 — Guide original par Yassine Aouad](#message-1)
   - [Prérequis](#prérequis)
   - [Étapes d'installation](#etapes)
   - [Gestion de l’alimentation](#alimentation)
2. [Message 2 — Retour d’expérience par French_Cricket](#message-2)
   - [Adaptations du processus](#adaptations)
   - [Configuration en français](#francais)
3. [Fin du document](#fin)

---

## <a name='message-1'></a>Message 1 — Guide original par Yassine Aouad

# La Kali Linux la PLUS compatible et PARFAITE pour Surface RT

## <a name='prérequis'></a>Prérequis
- **Clé USB** : Au moins 2 Go, formatée en FAT32.
- **Câble USB A vers USB A** : Pour connecter la Surface RT à un autre appareil.
- **Téléchargements nécessaires** :
  - Image Kali Linux pour Surface RT
  - Surface RT UEFI Downstream Boot v1
  - Raspberry Pi Imager (1.7.5)

---

## <a name='etapes'></a>Étapes d'installation

### Étape 1 — Copier les fichiers UEFI
Téléchargez, décompressez et copiez les fichiers sur la clé USB.

### Étape 2 — Éteindre la Surface RT
Maintenir le bouton d’alimentation jusqu’à extinction.

### Étape 3 — Démarrer sur la clé USB
Maintenir Volume -, appuyer sur Power, naviguer avec Volume +/-, valider avec le bouton Windows.

### Étape 4 — Choisir « USB Mass Storage - eMMC »
Sélectionner l’option et valider.

### Étape 5 — Préparation
Retirer la clé USB et connecter la Surface RT au PC via USB A ↔ A.

### Étape 6 — Flasher l’image Kali Linux
Utiliser Raspberry Pi Imager pour flasher l’image sur la Surface RT.

### Étape 7 — Finalisation
Éteindre puis rallumer.

### Étape 8 — Premier démarrage
Attendre quelques minutes et plusieurs redémarrages.

---

## <a name='alimentation'></a>Gestion de l’alimentation de l’écran
Modifications dans `~/.xprofile` pour changer les délais d’inactivité.

---

## <a name='message-2'></a>Message 2 — Retour d’expérience par French_Cricket

# Retour d’expérience — Installation fonctionnelle

## <a name='adaptations'></a>Adaptations du processus

### Étape 1 — Réinitialisation
Retour aux paramètres d’origine.

### Étape 2 — Jailbreak
Utilisation de **Golden Keys / Yahallo** car le boot downstream est instable.

### Étape 3 — Préparation micro-SD
Gravage de l’image Kali sur SD, puis copie vers eMMC via clé USB.

### Étape 4 — Préparation clé USB
Ajout des fichiers `usb-linux-boot.zip` et du kernel modifié. Modification du `startup.nsh`.

### Étape 5 — Démarrage Raspberry Pi OS
Démarrage minimal.

### Étape 6 — Installation finale
Copie de la SD vers l’eMMC via *SD Card Copier*. Démarrage direct réussi.

---

## <a name='francais'></a>Configuration complète en français

### Locales
```
dpkg-reconfigure locales
export LANG=fr_FR.UTF-8
init 6
```

### LibreOffice en français
```
sudo apt install libreoffice-l10n-fr
```

---

## <a name='fin'></a>Fin du document
