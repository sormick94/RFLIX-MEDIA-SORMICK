<p align="center">
  <img src="docs/images/logo.png" alt="RFLIX media Sormick" width="140">
</p>

<h1 align="center">RFLIX media Sormick</h1>

<p align="center">
  <b>Tous vos clouds réunis dans un seul centre multimédia.</b><br>
  Musique, films et séries, livres, radios et TV en direct, sur Windows, Android et Google TV.
</p>

<p align="center">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white">
  <img alt="Android" src="https://img.shields.io/badge/Android-7%2B-3DDC84?logo=android&logoColor=white">
  <img alt="Google TV" src="https://img.shields.io/badge/Google%20TV-Android%20TV-4285F4?logo=googletv&logoColor=white">
  <img alt="Langues" src="https://img.shields.io/badge/langues-16-a855f7">
  <img alt="Licence" src="https://img.shields.io/badge/licence-MIT-green">
</p>

<p align="center">
  <a href="#-télécharger">Télécharger</a> ·
  <a href="#-fonctionnalités">Fonctionnalités</a> ·
  <a href="#-installation">Installation</a> ·
  <a href="#-questions-fréquentes">FAQ</a> ·
  <a href="docs/COMPILER.md">Compiler soi-même</a>
</p>

---

RFLIX media Sormick se connecte à **tous les stockages cloud de votre fichier `rclone.conf`** : Google Drive, OneDrive, Dropbox, pCloud, Mega, SFTP, NAS, WebDAV, S3, clouds chiffrés… Il les présente comme une seule bibliothèque multimédia.

Vos fichiers restent où ils sont. Rien n'est copié ni envoyé ailleurs : l'application lit directement vos clouds.

> *English: RFLIX media Sormick turns every cloud storage in your `rclone.conf` into a single media center (music, movies & TV shows, e-books, radio, live TV) on Windows, Android phones and Google TV. The interface is available in 16 languages, including English.*

## 📸 Aperçu

| Films & séries | Musique |
|---|---|
| ![Films](docs/images/windows-movies.png) | ![Musique](docs/images/windows-music.png) |
| **Radios du monde entier** | **TV en direct (IPTV)** |
| ![Radios](docs/images/windows-radios.png) | ![IPTV](docs/images/windows-iptv.png) |

<details>
<summary><b>Google TV et téléphone</b></summary>

| Google TV : musique | Google TV : films |
|---|---|
| ![Musique TV](docs/images/tv-musique.jpg) | ![Films TV](docs/images/tv-films.jpg) |
| **Google TV : ajouter une bibliothèque** | **Téléphone : ajouter une bibliothèque** |
| ![Bibliothèque TV](docs/images/tv-bibliotheque.jpg) | <img src="docs/images/telephone-bibliotheque.jpg" alt="Bibliothèque téléphone" width="260"> |

</details>

## ✨ Fonctionnalités

| | |
|---|---|
| ☁️ **Tous vos clouds** | Connexion automatique à tous les comptes d'un fichier `rclone.conf`, chiffré ou non. Tous les fournisseurs pris en charge par [rclone](https://rclone.org/overview/) fonctionnent, soit plus de 70. |
| 📁 **Explorateur** | Parcourez tous vos clouds. Aperçu des images, vidéos, musiques, PDF, livres, textes et codes ; copier, déplacer, renommer, télécharger. |
| 🎵 **Musique** | Bibliothèques réparties sur plusieurs clouds, pochettes, **photos des artistes**, drapeaux des langues, paroles synchronisées, filtres par artiste, album, genre ou langue, favoris et playlists. |
| 🎬 **Films & séries** | Affiches et fiches automatiques, séries rangées par saisons, reprise de lecture, description dans votre langue. |
| 💬 **Sous-titres OpenSubtitles** | Recherche intégrée au lecteur, détection automatique, choix parmi les 16 langues, **réglage du décalage**. Aucun fichier `.srt` n'est ajouté dans vos dossiers. |
| ▶️ **Lecteur universel** | Lit presque tout : MKV, AVI, MP4, HEVC, AV1, AC3, DTS, FLAC… Choix de la piste audio et des sous-titres. |
| 📻 **Radios** | Des dizaines de milliers de radios ([Radio Browser](https://www.radio-browser.info)) classées par pays, langue et genre, avec choix de la qualité. |
| 📺 **TV / IPTV** | Chaînes gratuites du monde entier ([iptv-org](https://github.com/iptv-org/iptv)) avec guide des programmes, ou vos propres listes M3U. |
| ⏺️ **Enregistrement** | Enregistrez une radio ou une chaîne TV, sur l'appareil ou directement sur le cloud de votre choix. |
| 📚 **Livres** | EPUB, PDF, MOBI, AZW3, FB2, CBZ… avec couvertures, reprise de lecture et thèmes de lecture. |
| 🎮 **Jeux** | Vos jeux web préférés sous forme de vignettes. |
| 📡 **Chromecast** | Envoyez musique, films et chaînes TV sur votre téléviseur (Windows et téléphone). |
| 🌐 **Accès web** | Ouvrez votre médiathèque depuis un navigateur sur votre réseau local. |
| 🔒 **Vie privée** | Verrouillage par code PIN, sauvegarde des réglages **chiffrée par mot de passe**. |
| 🌍 **16 langues** | Français, English, Português, Español, Italiano, Deutsch, Русский, Polski, 中文, العربية, 日本語, Монгол, Bahasa Indonesia, Tetun, Kiswahili, हिन्दी. |

### Pensé pour chaque écran

- **Windows** : grande fenêtre, raccourcis clavier, lecteur avec accélération matérielle.
- **Téléphone Android** : barre d'onglets en bas, gestes tactiles, lecture en arrière-plan.
- **Google TV / Android TV** : tout se fait à la télécommande, avec une sélection toujours visible. Les recherches n'ouvrent pas de clavier sans votre accord, et les textes sont lisibles depuis le canapé.

## 📥 Télécharger

Rendez-vous sur la page **[Releases](../../releases/latest)** et choisissez le fichier qui correspond à votre appareil :

| Appareil | Fichier |
|---|---|
| Windows 10 / 11 (installateur) | `RFLIX media Sormick Setup x.y.z.exe` |
| Windows 10 / 11 (sans installation) | `RFLIX-media-Sormick-Portable-x.y.z.exe` |
| Windows 10 / 11 (paquet MSIX, x64 + ARM64) | `RFLIX-media-Sormick-x.y.z.msixbundle` + `msix-cert.cer` + `INSTALLER-CERTIFICAT-MSIX.bat` |
| Téléphone ou tablette Android 7+ | `RFLIX-media-Sormick-Android-x.y.z.apk` |
| Google TV / Android TV | `RFLIX-media-Sormick-GoogleTV-x.y.z.apk` |

## 🛠 Installation

### Ce qu'il vous faut

Un fichier **`rclone.conf`** qui contient vos clouds. Si vous n'en avez pas encore, installez [rclone](https://rclone.org/downloads/) sur un ordinateur, puis lancez `rclone config` ([guide officiel](https://rclone.org/docs/)). Vous n'avez besoin de le faire qu'une fois : le même fichier sert sur tous vos appareils.

### Windows

1. Téléchargez l'installateur ou la version portable, puis lancez-le.
2. Windows peut afficher **« Windows a protégé votre ordinateur »**, car l'application n'est pas signée par un éditeur payant. Cliquez sur **Informations complémentaires**, puis **Exécuter quand même**.
3. Dans **Connexion**, choisissez votre `rclone.conf`. rclone est téléchargé automatiquement s'il manque.

<details>
<summary>Installer le paquet MSIX</summary>

1. Téléchargez `msix-cert.cer` et `INSTALLER-CERTIFICAT-MSIX.bat` dans le même dossier.
2. Double-cliquez sur `INSTALLER-CERTIFICAT-MSIX.bat`, puis répondez **Oui** quand Windows demande l'autorisation. C'est à faire une seule fois par PC.
3. Double-cliquez sur le fichier `.msixbundle`, puis cliquez sur **Installer**.

</details>

### Téléphone Android

1. Téléchargez l'APK **Android** sur le téléphone, puis ouvrez-le.
2. Autorisez l'installation depuis votre navigateur ou votre gestionnaire de fichiers si Android le demande.
3. Ouvrez **RFLIX Media**, puis choisissez votre `rclone.conf`.

### Google TV / Android TV

1. Installez l'application **Downloader** (Play Store de la TV), ou copiez l'APK sur une clé USB.
2. Téléchargez ou ouvrez l'APK **GoogleTV**, puis autorisez l'installation quand la TV le demande.
3. RFLIX Media apparaît dans la rangée des applications. Choisissez votre `rclone.conf`, ou importez la sauvegarde chiffrée faite sur un autre appareil (**Exporter / Importer**).

## 🔑 Clés facultatives (gratuites)

L'application fonctionne sans aucune clé. Pour aller plus loin, ajoutez-les dans **Réglages** :

| Service | Pour quoi faire | Où l'obtenir |
|---|---|---|
| TMDB | Affiches et titres dans votre langue | [themoviedb.org](https://www.themoviedb.org/settings/api) |
| OMDb | Notes IMDb, réalisateur, acteurs | [omdbapi.com](https://www.omdbapi.com/apikey.aspx) |
| OpenSubtitles | Recherche de sous-titres | [opensubtitles.com](https://www.opensubtitles.com/consumers) |

## ❓ Questions fréquentes

**Mes fichiers sont-ils envoyés quelque part ?**
Non. L'application lit vos clouds directement depuis votre appareil. Il n'y a ni compte RFLIX, ni serveur RFLIX, ni publicité, ni statistiques d'utilisation. Seules les recherches d'affiches, de paroles, de sous-titres et de photos d'artistes interrogent les services publics cités plus haut. Voir la [politique de confidentialité](PUBLICATION-STORE/politique-de-confidentialite.html).

**Un nouveau fournisseur de cloud est sorti, est-il pris en charge ?**
Oui, dès que rclone le prend en charge. Sur Windows, cliquez sur **Mettre à jour rclone** dans l'écran Connexion. Sur Android et Google TV, installez la dernière version de l'application.

**Mes clouds chiffrés (`crypt`) et mon `rclone.conf` protégé par mot de passe fonctionnent-ils ?**
Oui, les deux.

**Où vont les téléchargements et les enregistrements ?**
Sur Windows, ils vont dans le dossier que vous choisissez. Sur Android, ils vont dans `Android/media/com.sormick.rflix/`, visible dans l'application *Fichiers*. Vous pouvez aussi enregistrer directement sur l'un de vos clouds.

**Certains formats vidéo ne se lisent pas sur Android.**
Les formats WMV et RealVideo ne sont pas pris en charge par le lecteur Android. Utilisez le bouton **Ouvrir avec** pour les lire dans une autre application, VLC par exemple.

## 🧑‍💻 Compiler depuis les sources

Tout est expliqué dans **[docs/COMPILER.md](docs/COMPILER.md)**. En bref, sur Windows :

| Je veux… | Double-cliquez |
|---|---|
| Essayer sans compiler | `TESTER-SANS-COMPILER.bat` |
| L'installateur et la version portable `.exe` | `COMPILER-EN-EXE.bat` |
| Le paquet MSIX | `COMPILER-MSIX.bat` |
| Les APK Android et Google TV | `COMPILER-ANDROID.bat` |

Les actions GitHub (onglet **Actions**) fabriquent aussi l'`.exe`, le MSIX et les APK sans rien installer.

```bash
npm install
npm test
npm start
```

## 🤝 Contribuer

Les signalements de bugs et les idées sont les bienvenus dans l'onglet **[Issues](../../issues)**. Merci de préciser :

- l'appareil (Windows, téléphone ou Google TV) et sa version ;
- ce que vous avez fait et ce qui s'est passé ;
- une capture d'écran si possible.

Ne publiez jamais votre `rclone.conf` : il contient vos accès.

## 📜 Licence et remerciements

RFLIX media Sormick est distribué sous licence **MIT** (voir [LICENSE](LICENSE)).

Ce projet repose sur d'excellents logiciels libres, notamment [rclone](https://rclone.org), [FFmpeg](https://ffmpeg.org), [Electron](https://www.electronjs.org), [Capacitor](https://capacitorjs.com), [Media3 / ExoPlayer](https://github.com/androidx/media), [epub.js](https://github.com/futurepress/epub.js) et [hls.js](https://github.com/video-dev/hls.js). Il utilise aussi les données de [Radio Browser](https://www.radio-browser.info), [iptv-org](https://github.com/iptv-org/iptv), [OpenSubtitles](https://www.opensubtitles.com), [TMDB](https://www.themoviedb.org), [Wikipédia et Wikidata](https://www.wikidata.org) et [Deezer](https://www.deezer.com). La liste complète et les licences sont dans [TIERS-LICENCES.txt](TIERS-LICENCES.txt).

RFLIX media Sormick n'est affilié à aucun de ces projets ni services. Les chaînes TV et radios proviennent de listes publiques : l'application n'héberge aucun contenu.
