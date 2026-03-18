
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
1. Téléchargez et décompressez les fichiers de Surface RT UEFI Downstream Boot v1.
2. Copiez tous les fichiers extraits sur la clé USB formatée en FAT32.

### Étape 2 — Éteindre la Surface RT
1.Appuyez longuement sur le bouton d’alimentation pour éteindre la Surface RT.

### Étape 3 — Démarrage USB

1. Branchez la clé USB sur la Surface RT.
2. Appuyez longuement sur le bouton **Volume -**.
3. Tout en maintenant **Volume -** enfoncé, appuyez une fois sur le bouton d’alimentation pour allumer l’appareil.
4. Ne relâchez pas le bouton **Volume -** avant que du texte n’apparaisse à l’écran.
5. Utilisez les boutons **Volume +** et **Volume -** pour naviguer dans le menu, et utilisez le bouton Windows situé en bas de l’écran pour confirmer vos sélections.

### Étape 4 — Choisir « USB Mass Storage - eMMC »

1. Dans le menu qui apparaît, utilisez **Volume +** et **Volume -** pour naviguer.
2. Sélectionnez **USB Mass Storage - eMMC** et confirmez avec le bouton **Windows**.

### Étape 5 — Connexion PC

1. Retirez la clé USB.
2. Connectez la Surface RT à un PC à l’aide du **câble USB A vers USB A**.

### Étape 6 — Flash Kali Linux

1. Lancez **Raspberry Pi Imager** sur votre PC.
2. Sélectionnez l’image **Kali-Surface-RT.img.gz** que vous avez téléchargée précédemment.
3. Choisissez la Surface RT comme périphérique cible dans Raspberry Pi Imager.
4. Cliquez sur **Graver** pour flasher l’image Kali Linux directement sur la Surface RT.

### Étape 7 — Finaliser l’installation

1. Une fois le flashage terminé, éjectez la Surface RT du PC.
2. Éteignez complètement la Surface RT en maintenant le bouton d’alimentation enfoncé jusqu’à ce qu’elle s’éteigne.
3. Une fois éteinte, allumez-la normalement en appuyant sur le bouton d’alimentation.

### Étape 8 — Attendre le démarrage de Kali Linux

1. La Surface RT va démarrer, attendez quelques minutes qu’elle se lance.
2. La Surface peut redémarrer plusieurs fois pour terminer la configuration de Kali Linux.
3. Laissez l’appareil terminer le démarrage jusqu’à ce que l’environnement Kali Linux apparaisse à l’écran.

## 1.3 Configuration post-install

### Clavier absent

Si le clavier n’apparaît pas lorsque vous cliquez sur un champ de texte, cliquez sur le programme embarqué, jaune et bleu, en haut du panneau pour l’activer.

### Gestion de l'alimentation de l'écran

J’ai activé l’économiseur d’écran afin que l’écran s’éteigne après 2 minutes d’inactivité. Si vous souhaitez modifier ou désactiver ce paramètre, voici les étapes à suivre :

#### Modifier le temps d’inactivité (délai d’expiration de l’écran)

Ouvrez le fichier **~/.xprofile** avec un éditeur de texte :

```
sudo nano ~/.xprofile
```

Vous trouverez ces lignes dans le fichier :

```
xset s 120
xset dpms 120 120 120
```

Enregistrez et quittez l’éditeur :
- Appuyez sur **Ctrl + O**, puis sur **Entrée** pour enregistrer.
- Appuyez sur **Ctrl + X** pour quitter.

Appliquez les modifications immédiatement en exécutant la commande :

```
source ~/.xprofile
```

#### Désactiver la mise hors tension automatique de l’écran

Si vous préférez désactiver la mise hors tension automatique de l’écran, vous pouvez commenter les lignes correspondantes dans le fichier **~/.xprofile**.

Ouvrez le fichier **~/.xprofile** :

```
sudo nano ~/.xprofile
```

Ajoutez un "#" au début des lignes relatives à "xset" pour les désactiver :

```
#xset s 120
#xset dpms 120 120 120
```

Enregistrez et quittez :
- Appuyez sur **Ctrl + O**, puis sur **Entrée** pour enregistrer.
- Appuyez sur **Ctrl + X** pour quitter.

Rechargez la configuration pour désactiver immédiatement la mise hors tension automatique :

```
source ~/.xprofile
```

**Félicitations ! Vous avez maintenant installé et configuré Kali Linux sur votre Surface RT.**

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
