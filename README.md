<p align="center">
  <img src="images/icon.png" alt="RawNoir" width="128" height="128">
</p>

<h1 align="center">RawNoir</h1>

<p align="center">
  <strong>RAW development built for black &amp; white photography on Mac.</strong><br>
  <em>Le développement RAW pensé pour le noir et blanc, sur Mac.</em>
</p>

<p align="center">
  <a href="https://jakc79.github.io/RAWNoir/">Website / Site</a> ·
  <a href="https://testflight.apple.com/join/cTU3H4Qu">Join the beta / Rejoindre la bêta</a> ·
  <a href="https://github.com/Jakc79/RAWNoir/issues">Feedback / Retours</a>
</p>

---

## English

RawNoir is a RAW developer for black-and-white photography. Open your RAW files, adjust them step by step, and export an uncompromising 16-bit TIFF. Editing is non-destructive and fully local, with Metal acceleration.

### Public beta

- Distributed through **TestFlight**: [join the beta](https://testflight.apple.com/join/cTU3H4Qu).
- **Free 30-day trial**, complete and watermark-free. The 30 days run from the moment you start the trial (reinstalling does not reset them), and a reminder appears during the last 5 days.
- After the trial, RawNoir remains usable and your adjustments (`.RAWN` files) are kept, but exported, printed or Nik-bound images carry a diagonal "RAWNoir" watermark. A one-time purchase of the full version removes it for good.

### Requirements

- Mac with Apple silicon (M1 or later)
- macOS 15.6 or later
- Download of about 500 MB (the SAM 2 Large object selection model is included and runs offline)

### Installation

The beta is distributed through **TestFlight**, Apple's official app for trying apps before release. There is no `.dmg` file and no security warning to get around.

1. Install **TestFlight** from the Mac App Store.
2. Open the invitation link: https://testflight.apple.com/join/cTU3H4Qu
3. In TestFlight, click **Install** next to RawNoir.
4. Launch RawNoir from TestFlight or from the Applications folder.

TestFlight notifies you of each new beta build: just click **Update**.

### Optional: Adobe lens profiles

To use Adobe lens correction profiles (LCP), install the free [Adobe DNG Converter](https://helpx.adobe.com/camera-raw/desktop/dng-and-file-formats/adobe-dng-converter.html). It puts the profiles in `/Library/Application Support/Adobe/CameraRaw/LensProfiles`, the folder RawNoir reads. If Lightroom Classic or Adobe Camera Raw is already installed, the profiles are already there.

This is not required: without these profiles, RawNoir uses the correction data recorded by the camera, Apple's RAW engine or the Lensfun database.

### Features

- Several demosaicing methods, Bayer and X-Trans sensors, sensor pattern removal
- Noir-Σ noise reduction applied to the sensor data, plus AI denoising of the sensor mosaic (RawNIND, on the GPU, offline), blended with Noir-Σ by a slider (Bayer sensors)
- B&W filters and mixer, tone curve, automatic adjustment
- Local corrections with one-click subject, background, people or object selection (SAM 2 Large model included)
- Optical sharpening (deconvolution), lens correction (camera data, Lensfun, LCP profiles)
- 16-bit TIFF export (grayscale or RGB), JPEG, printing, hand-off to the Nik Collection
- Common RAW formats: Olympus / OM System, Canon, Nikon, Sony, Fujifilm, Panasonic, Leica, Pentax, DNG…
- Interface in English, French, Spanish and German

### Feedback

Please open an [issue](https://github.com/Jakc79/RAWNoir/issues). Tell me your camera model, your Mac and macOS version, and what happened. Example files help a lot.

### About this repository

This repository hosts the **website and the beta information only**. RawNoir's source code is not public.

---

## Français

RawNoir est un développeur de fichiers RAW pensé pour la photographie en noir et blanc. Ouvrez vos fichiers RAW, réglez-les pas à pas, puis exportez un TIFF 16 bits sans compromis. Le développement est non destructif et entièrement local, avec accélération Metal.

### Bêta publique

- Distribuée par **TestFlight** : [rejoindre la bêta](https://testflight.apple.com/join/cTU3H4Qu).
- **Essai gratuit de 30 jours**, complet et sans filigrane. Les 30 jours courent à partir du moment où vous démarrez l'essai (réinstaller ne les remet pas à zéro), et un rappel s'affiche pendant les 5 derniers jours.
- Après l'essai, RawNoir reste utilisable et vos réglages (fichiers `.RAWN`) sont conservés, mais les images exportées, imprimées ou envoyées vers Nik portent un filigrane « RAWNoir » en diagonale. Un achat unique de la version complète le retire définitivement.

### Configuration requise

- Mac avec puce Apple (M1 ou plus récent)
- macOS 15.6 ou plus récent
- Téléchargement d'environ 500 Mo (le modèle de sélection d'objets SAM 2 Large est inclus et fonctionne hors ligne)

### Installation

La bêta est distribuée par **TestFlight**, l'application officielle d'Apple pour essayer des apps en avant-première. Pas de fichier `.dmg` à ouvrir, et aucun avertissement de sécurité à contourner.

1. Installez **TestFlight** depuis le Mac App Store.
2. Ouvrez le lien d'invitation : https://testflight.apple.com/join/cTU3H4Qu
3. Dans TestFlight, cliquez sur **Installer** à côté de RawNoir.
4. Lancez RawNoir depuis TestFlight ou depuis le dossier Applications.

TestFlight vous prévient à chaque nouvelle version de la bêta : il suffit de cliquer sur **Mettre à jour**.

### Facultatif : profils d'objectif Adobe

Pour profiter des profils de correction d'objectif Adobe (LCP), installez gratuitement [Adobe DNG Converter](https://helpx.adobe.com/camera-raw/desktop/dng-and-file-formats/adobe-dng-converter.html). Il place les profils dans `/Library/Application Support/Adobe/CameraRaw/LensProfiles`, le dossier lu par RawNoir. Si Lightroom Classic ou Adobe Camera Raw est déjà installé, les profils sont déjà présents.

Ce n'est pas indispensable : sans ces profils, RawNoir utilise les données de correction enregistrées par le boîtier, le moteur RAW d'Apple ou la base Lensfun.

### Fonctions

- Plusieurs méthodes de dématriçage, capteurs Bayer et X-Trans, suppression de la trame du capteur
- Réduction du bruit Noir-Σ appliquée aux données du capteur, et débruitage par IA de la mosaïque (RawNIND, sur le GPU, hors ligne), mélangé à Noir-Σ par un curseur (capteurs Bayer)
- Filtres et mélangeur N&B, courbe de tonalité, réglage automatique
- Corrections locales avec sélection du sujet, de l'arrière-plan, des personnes ou d'un objet d'un simple clic (modèle SAM 2 Large inclus)
- Netteté optique (déconvolution), correction d'objectif (données du boîtier, Lensfun, profils LCP)
- Export TIFF 16 bits (niveaux de gris ou RGB), JPEG, impression, passage vers la Nik Collection
- Formats RAW courants : Olympus / OM System, Canon, Nikon, Sony, Fujifilm, Panasonic, Leica, Pentax, DNG…
- Interface en français, anglais, espagnol et allemand

### Retours

Ouvrez une [issue](https://github.com/Jakc79/RAWNoir/issues) en indiquant votre boîtier, votre Mac, votre version de macOS et ce qui s'est passé. Un fichier d'exemple aide beaucoup.

### À propos de ce dépôt

Ce dépôt héberge **uniquement le site et les informations sur la bêta**. Le code source de RawNoir n'est pas public.

---

## Credits / Crédits

RawNoir uses [LibRaw](https://www.libraw.org) (CDDL 1.0, source code available at libraw.org) and [SAM 2](https://github.com/facebookresearch/sam2) (Apache 2.0). Lens profiles come from [Lensfun](https://lensfun.github.io) (CC BY-SA 3.0). The RawNIND model weights are by B. Brummer and C. De Vleeschouwer, UCLouvain (CC BY 4.0, converted to Core ML). Adobe, Adobe DNG Converter, Lightroom and Camera Raw are trademarks of Adobe. Nik Collection is a trademark of its respective owners and is not included. Camera brand names are used only to indicate file format compatibility.

© 2026 RawNoir
