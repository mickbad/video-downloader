# video-downloader

Simple video downloader with yt-dlp support!

Visit the [Website here](https://mickbad.github.io/video-downloader/)

Support indie dev here :)

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-☕-FFDD00?style=for-the-badge)](https://buymeacoffee.com/mickbad)

[![Download](https://img.shields.io/badge/Download%20%2F%20T%C3%A9l%C3%A9charger-Releases-2EA44F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mickbad/video-downloader/releases)

**[🇬🇧 English](#english) · [🇫🇷 Français](#français)**

---

<a id="english"></a>

# 🇬🇧 English

## What is video-downloader?

**video-downloader** is a desktop app (Windows, macOS and Linux) that lets you download videos and music from the Internet, keep them organised in your own library, and edit them with a set of easy-to-use audio tools: cut, normalise, change the key or the speed, stretch a song to a new length, and even turn a track into a karaoke version.

No technical knowledge is needed: paste a link, download, and open the tools you want.

**See the release page to download the app.**

[![Download](https://img.shields.io/badge/Download%20%2F%20T%C3%A9l%C3%A9charger-Releases-2EA44F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mickbad/video-downloader/releases)

## Main window

Your downloads and your own files are listed in one place, each with its title, size and duration. From each line you can listen to a short preview, open the file or its folder, and access all the editing tools.

![Video Downloader MacOS](video-downloader-macos.png)

## Downloading

Paste the link of a video or a song and choose whether you want it as a **video** or as an **audio** file. The app supports a wide range of video websites thanks to yt-dlp. You can follow the progress of each download, with the percentage and the estimated time remaining, and restart a download that failed.

![Main download MacOS](video-downloader-macos-main-download.png)

## Your libraries

- **Downloads**: everything you downloaded from the Internet, newest first. You can clean up the list in one click (your files stay on your computer).
- **Local files**: add your own MP3 and MP4 files from your computer to use the same tools on them.

On every file you can:

- play a short preview to check what it is;
- open the file, or the folder that contains it;
- edit the **ID3 tags** of an MP3 (title, artist, album…);
- run an **AI analysis** to get a transcription of an audio file;
- open the **editing tools** (see below);
- delete it.

## Editing tools

Open the tools of any audio or video file with the **Mixing** button.

![Video Downloader MacOS](video-downloader-macos-mixing.png)

| Tool | What it does for you |
|---|---|
| **Cut ranges** | Keep only the parts you want. Add one or several ranges, adjust them with the sliders or by typing the times, then apply. |
| **Audio normalisation** | Evens out the volume so the whole file plays at a comfortable, consistent level. |
| **Silence removal** | Removes the silence at the beginning and the end, or every silence in the file. |
| **Convert to audio** | Extracts the sound of a video into an audio file. |
| **Key and tempo** | Change the key of a song (up to one octave up or down, semitone by semitone) and its speed (from 0.5× to 2×), independently of each other. |
| **New duration** | Make a song shorter or longer (from half to twice its length). The app repeats or removes musically matching passages and blends them smoothly, so it still sounds natural. |
| **Voice separation** | Splits a song into separate tracks: voice, instruments and, depending on the mode, drums, bass, guitar or piano. |
| **Karaoke video** | Creates a karaoke video from a song, with the vocals removed. |

Every tool creates a **new file** and adds it to your library: your original file is never modified.

## Karaoke mode

Karaoke mode separates vocals and instruments from an audio file. An Internet connection is required to download the separation models.

![Video Downloader MacOS](video-downloader-macos-karaoke.png)

## Good to know

- Videos are downloaded with the embedded [yt-dlp](https://github.com/yt-dlp/yt-dlp) program. Please refer to the yt-dlp project to see the full list of supported websites.
- An Internet connection is needed to download media and for the AI and server-based tools (karaoke video, transcription).
- Some tools take a little time on long files: a progress window shows the percentage and the estimated time remaining.
- Some online tools are limited to media of a maximum duration.

## Support the project

**video-downloader** is made by an independent developer. If it is useful to you, you can support its development:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-☕-FFDD00?style=for-the-badge)](https://buymeacoffee.com/mickbad)

---

<a id="français"></a>

# 🇫🇷 Français

## Qu'est-ce que video-downloader ?

**video-downloader** est une application de bureau (Windows, macOS et Linux) qui permet de télécharger des vidéos et de la musique depuis Internet, de les ranger dans votre propre bibliothèque et de les retoucher avec des outils audio simples : découper, normaliser, changer la tonalité ou la vitesse, allonger ou raccourcir un morceau, et même en faire une version karaoké.

Aucune connaissance technique n'est nécessaire : collez un lien, téléchargez, puis ouvrez les outils dont vous avez besoin.

**Rendez-vous sur la page des releases pour télécharger l'application.**

[![Download](https://img.shields.io/badge/Download%20%2F%20T%C3%A9l%C3%A9charger-Releases-2EA44F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mickbad/video-downloader/releases)

## Fenêtre principale

Vos téléchargements et vos propres fichiers sont listés au même endroit, avec leur titre, leur taille et leur durée. Depuis chaque ligne, vous pouvez écouter un court extrait, ouvrir le fichier ou son dossier, et accéder à tous les outils de retouche.

![Video Downloader MacOS](video-downloader-macos.png)

## Téléchargement

Collez le lien d'une vidéo ou d'un morceau et choisissez si vous le voulez en **vidéo** ou en fichier **audio**. L'application prend en charge un grand nombre de sites vidéo grâce à yt-dlp. Vous suivez l'avancement de chaque téléchargement, avec le pourcentage et le temps restant estimé, et vous pouvez relancer un téléchargement qui a échoué.

![Main download MacOS](video-downloader-macos-main-download.png)

## Vos bibliothèques

- **Téléchargements** : tout ce que vous avez téléchargé depuis Internet, du plus récent au plus ancien. Vous pouvez nettoyer la liste en un clic (vos fichiers restent sur votre ordinateur).
- **Fichiers locaux** : ajoutez vos propres fichiers MP3 et MP4 depuis votre ordinateur pour utiliser les mêmes outils dessus.

Sur chaque fichier, vous pouvez :

- écouter un court extrait pour vérifier de quoi il s'agit ;
- ouvrir le fichier, ou le dossier qui le contient ;
- modifier les **tags ID3** d'un MP3 (titre, artiste, album…) ;
- lancer une **analyse IA** pour obtenir la transcription d'un fichier audio ;
- ouvrir les **outils de retouche** (voir ci-dessous) ;
- le supprimer.

## Outils de retouche

Ouvrez les outils de n'importe quel fichier audio ou vidéo avec le bouton **Mixage**.

![Video Downloader MacOS](video-downloader-macos-mixing.png)

| Outil | Ce qu'il fait pour vous |
|---|---|
| **Plages de coupure** | Ne garde que les passages qui vous intéressent. Ajoutez une ou plusieurs plages, réglez-les avec les curseurs ou en saisissant les temps, puis appliquez. |
| **Normalisation audio** | Uniformise le volume pour que tout le fichier soit joué à un niveau confortable et régulier. |
| **Gestion des silences** | Supprime les silences au début et à la fin, ou tous les silences du fichier. |
| **Conversion en audio** | Extrait le son d'une vidéo dans un fichier audio. |
| **Tonalité et tempo** | Change la tonalité d'un morceau (jusqu'à une octave vers le haut ou vers le bas, demi-ton par demi-ton) et sa vitesse (de 0,5× à 2×), indépendamment l'une de l'autre. |
| **Nouvelle durée** | Raccourcit ou allonge un morceau (de la moitié au double de sa durée). L'application répète ou supprime des passages musicalement compatibles et les fond ensemble en douceur, pour que le résultat reste naturel. |
| **Séparation des voix** | Sépare un morceau en pistes distinctes : voix, instruments et, selon le mode, batterie, basse, guitare ou piano. |
| **Vidéo karaoké** | Crée une vidéo de karaoké à partir d'un morceau, sans la voix. |

Chaque outil crée un **nouveau fichier** qui est ajouté à votre bibliothèque : votre fichier d'origine n'est jamais modifié.

## Mode karaoké

Le mode karaoké sépare les voix et les instruments d'un fichier audio. Une connexion Internet est nécessaire pour télécharger les modèles de séparation.

![Video Downloader MacOS](video-downloader-macos-karaoke.png)

## Bon à savoir

- Les vidéos sont téléchargées grâce au programme [yt-dlp](https://github.com/yt-dlp/yt-dlp), embarqué dans le logiciel. Reportez-vous au projet yt-dlp pour consulter la liste complète des sites pris en charge.
- Une connexion Internet est nécessaire pour télécharger les médias et pour les outils IA et serveur (vidéo karaoké, transcription).
- Certains outils demandent un peu de temps sur les fichiers longs : une fenêtre de progression indique le pourcentage et le temps restant estimé.
- Certains outils en ligne sont limités à des médias d'une durée maximale.

## Soutenir le projet

**video-downloader** est développé par un développeur indépendant. S'il vous est utile, vous pouvez soutenir son développement :

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-☕-FFDD00?style=for-the-badge)](https://buymeacoffee.com/mickbad)
