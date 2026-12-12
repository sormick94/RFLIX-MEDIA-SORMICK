<p align="center">
  <img src="docs/images/logo.png" alt="RFLIX media Sormick" width="140">
</p>

<h1 align="center">RFLIX media Sormick</h1>

<p align="center">
  <b>Tous vos clouds réunis dans un seul centre multimédia.</b><br>
  Musique, films et séries, photos, livres, radios et TV en direct, sur Windows, téléphone Android et Google TV.
</p>

<p align="center">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white">
  <img alt="Android" src="https://img.shields.io/badge/Android-7%2B-3DDC84?logo=android&logoColor=white">
  <img alt="Google TV" src="https://img.shields.io/badge/Google%20TV-Android%20TV-4285F4?logo=googletv&logoColor=white">
  <img alt="Langues" src="https://img.shields.io/badge/langues-16-a855f7">
  <img alt="Licence" src="https://img.shields.io/badge/licence-MIT-green">
</p>

<p align="center">
  <a href="https://github.com/sormick94/RFLIX-MEDIA-SORMICK/releases/latest"><img alt="Télécharger la dernière version" src="https://img.shields.io/github/v/release/sormick94/RFLIX-MEDIA-SORMICK?label=t%C3%A9l%C3%A9charger&color=a855f7&style=for-the-badge"></a>
</p>

<p align="center">
  <a href="#-comment-ça-marche">Comment ça marche</a> ·
  <a href="#-fonctionnalités">Fonctionnalités</a> ·
  <a href="#-télécharger">Télécharger</a> ·
  <a href="#-installation">Installation</a> ·
  <a href="#-questions-fréquentes">FAQ</a> ·
  <a href="docs/COMPILER.md">Compiler soi-même</a>
</p>

---

RFLIX media Sormick transforme **tous les stockages cloud de votre fichier `rclone.conf`** en une seule médiathèque : Google Drive, OneDrive, Dropbox, pCloud, Mega, Box, SFTP, NAS, WebDAV, S3, clouds chiffrés…

Vos fichiers restent où ils sont. L'application les lit directement sur vos clouds, sans compte RFLIX, sans serveur RFLIX, sans publicité et sans statistiques d'utilisation.

La même application existe en trois versions, avec les mêmes fonctions, adaptées à chaque écran :

| 🖥 Windows | 📱 Téléphone Android | 📺 Google TV / Android TV |
|---|---|---|
| Souris, clavier, grande fenêtre | Écran tactile, barre d'onglets en bas | Pointeur piloté par la télécommande, textes lisibles depuis le canapé |

> *English: RFLIX media Sormick turns every cloud storage in your `rclone.conf` into a single media center (music, movies & TV shows, photos, e-books, radio, live TV) on Windows, Android phones and Google TV. Your files stay on your clouds: there is no RFLIX account, server, ads or tracking. The interface is available in 16 languages, including English.*

## 📸 Aperçu

| Films & séries | Musique |
|---|---|
| ![Films et séries](docs/images/windows-movies.png) | ![Musique](docs/images/windows-music.png) |
| **Photos et vidéos dans des cadres** | **Livres** |
| ![Photos](docs/images/windows-photos.png) | ![Livres](docs/images/windows-books.png) |
| **TV en direct avec guide des programmes** | **Radios du monde entier** |
| ![TV / IPTV](docs/images/windows-iptv.png) | ![Radios](docs/images/windows-radios.png) |

<details>
<summary><b>Google TV et téléphone</b></summary>

| Google TV : musique | Google TV : films |
|---|---|
| ![Musique sur Google TV](docs/images/tv-musique.jpg) | ![Films sur Google TV](docs/images/tv-films.jpg) |
| **Google TV : chaînes TV** | **Google TV : lecture d'un livre** |
| ![Chaînes TV sur Google TV](docs/images/tv-iptv.jpg) | ![Livre sur Google TV](docs/images/tv-livre.jpg) |
| **Google TV : ajouter une bibliothèque** | **Téléphone : ajouter une bibliothèque** |
| ![Bibliothèque sur Google TV](docs/images/tv-bibliotheque.jpg) | <img src="docs/images/telephone-bibliotheque.jpg" alt="Bibliothèque sur téléphone" width="260"> |

</details>

## 🧭 Comment ça marche

```mermaid
flowchart LR
    A["☁️ Vos clouds<br>Google Drive, OneDrive, NAS…"] -->|lecture directe| B["rclone<br>(dans l'application,<br>sur votre appareil)"]
    B --> C["📚 Bibliothèques RFLIX<br>titres, pochettes, affiches,<br>dates, couvertures"]
    C --> D["▶️ Lecture en continu<br>Windows · téléphone · Google TV"]
```

1. **Vous connectez vos clouds une seule fois.** Vous donnez à l'application votre fichier `rclone.conf`, qui décrit vos comptes cloud. Il est aussitôt **chiffré** sur l'appareil. Supprimez ensuite le fichier d'origine : l'application vous le rappelle.
2. **Vous choisissez les dossiers à utiliser.** Dans Musique, Films & Séries, Photos ou Livres, le bouton **＋ Importer** ajoute un ou plusieurs dossiers de vos clouds, sous-dossiers compris. Ce sont vos *bibliothèques*.
3. **L'application analyse ces dossiers.** Elle dresse la liste des fichiers, puis complète les informations : tags et pochettes des musiques, affiches et descriptions des films, dates et lieux des photos, couvertures des livres. Les nouveaux éléments apparaissent à l'écran au fur et à mesure.
4. **Vous lisez en continu.** Rien n'est copié : le film, la musique ou le livre est lu directement depuis le cloud. Les mises à jour suivantes ne traitent que les fichiers ajoutés ou modifiés.
5. **Vous retrouvez tout sur vos autres appareils.** **Exporter / Importer** transfère vos bibliothèques déjà analysées vers une TV, un téléphone ou un PC, dans un fichier chiffré : rien à refaire.

## ✨ Fonctionnalités

### Vos médias

| | |
|---|---|
| ☁️ **Tous vos clouds** | Tous les fournisseurs pris en charge par [rclone](https://rclone.org/overview/) fonctionnent, soit plus de 70, y compris les clouds chiffrés (`crypt`) et les `rclone.conf` protégés par mot de passe. |
| 🎵 **Musique** | Bibliothèques réparties sur plusieurs clouds, pochettes, **photos des artistes**, paroles synchronisées, tri par artiste, album, genre ou langue, favoris et playlists. Testé avec 40 000 titres. |
| 🎬 **Films & séries** | Affiches et fiches automatiques, séries rangées par saisons, bandes-annonces, reprise de lecture, descriptions dans votre langue. |
| 🖼 **Photos et vidéos** | Photos et vidéos de vos clouds dans **26 styles de cadre** (bois, doré, Polaroïd, pellicule…). Tri par date ou par lieu, visionneuse et diaporama. |
| 📚 **Livres** | EPUB, PDF, MOBI, AZW3, FB2, bandes dessinées CBZ, TXT, Markdown et HTML. Couvertures, reprise de lecture et thèmes de lecture. Pages tournées avec les flèches à l'écran, les boutons ou la télécommande. |
| 📻 **Radios** | Des dizaines de milliers de radios ([Radio Browser](https://www.radio-browser.info)) classées par pays, langue et genre, plus vos propres radios. |
| 📺 **TV / IPTV** | Chaînes gratuites du monde entier ([iptv-org](https://github.com/iptv-org/iptv)), vos listes M3U ou comptes Xtream, avec **guide des programmes**. Un bouton **▶ Ouvrir** et un bouton **📅 Guide TV** sous chaque chaîne. |
| 🎮 **Jeux** | Vos jeux web préférés sous forme de vignettes. |
| 📁 **Explorateur** | Parcourez tous vos clouds : aperçu des images, vidéos, musiques, PDF, livres et textes ; copier, déplacer, renommer, télécharger. |

### Lecture

| | |
|---|---|
| ▶️ **Lecteur universel** | MKV, AVI, MP4, HEVC, AV1, AC3, DTS, FLAC… Choix de la piste audio et des sous-titres. |
| 💬 **Sous-titres** | Recherche [OpenSubtitles](https://www.opensubtitles.com) intégrée au lecteur, dans 16 langues, avec réglage du décalage. Aucun fichier `.srt` n'est ajouté dans vos dossiers. |
| ↗️ **Ouvrir avec** | Ouvrez un film, une musique, une radio, une chaîne ou un livre dans une autre application de l'appareil (lecteur de Windows ou d'Android, VLC, liseuse…). |
| ⬇️ **Sur cet appareil** | **Garder sur l'appareil** des films, des musiques ou des livres pour les lire sans Internet (Windows et téléphone). |
| ⏺️ **Enregistrement** | Enregistrez une radio ou une chaîne TV, sur l'appareil ou directement sur le cloud de votre choix. |
| 📡 **Chromecast** | Envoyez musique, films et chaînes TV sur votre téléviseur (Windows et téléphone). |
| 🖥 **Écran du PC** | Diffusez l'écran de votre PC Windows, avec le son, vers le téléphone ou la Google TV. Le PC peut aussi convertir les vidéos pour proposer plusieurs qualités (1080p à 360p) sur la TV et le téléphone. |
| 🎥 **Enregistrement de l'écran** | Sur Windows, enregistrez tout l'écran ou une fenêtre. |

### Entre vos appareils

| | |
|---|---|
| 📦 **Exporter / Importer** | Un fichier `.rmhx` **chiffré par mot de passe** contient ce que vous choisissez : bibliothèques déjà analysées (cloud par cloud), radios, listes TV, jeux, comptes cloud, réglages. À l'import, rien n'est écrasé ni ajouté en double. Vos médias ne sont jamais copiés dans ce fichier : ils restent sur vos clouds. |
| 📲 **Recevoir depuis un autre appareil** | L'appareil affiche une adresse et un code. Sur un téléphone ou un PC du même Wi-Fi, ouvrez cette adresse dans un navigateur pour envoyer un fichier (`rclone.conf` ou export `.rmhx`). Idéal pour la Google TV : rien à taper à la télécommande. Le lien fonctionne 20 minutes, une seule fois, uniquement sur le réseau local. |
| 🌐 **Accès web** | Ouvrez votre médiathèque depuis un navigateur sur votre réseau local (Windows et téléphone). |

### Confort et sécurité

| | |
|---|---|
| 🔒 **Vie privée** | Verrouillage par code PIN. `rclone.conf` chiffré sur l'appareil. Exports chiffrés par mot de passe. |
| 🌍 **16 langues** | Français, English, Português, Español, Italiano, Deutsch, Русский, Polski, 中文, العربية, 日本語, Монгол, Bahasa Indonesia, Tetun, Kiswahili, हिन्दी. |
| ⚡ **Grandes bibliothèques** | Listes affichées au fur et à mesure du défilement : des dizaines de milliers de titres, de films ou de photos restent fluides, même sur une Google TV. |

### Pensé pour chaque écran

- **Windows** : grande fenêtre, raccourcis clavier, lecteur avec accélération matérielle.
- **Téléphone Android** : barre d'onglets en bas, gestes tactiles, lecture en arrière-plan.
- **Google TV / Android TV** : un **pointeur**, comme une souris, se pilote avec les flèches de la télécommande.
  - **OK** clique.
  - Le pointeur poussé contre le bord d'une liste la fait défiler, de plus en plus vite.
  - Les touches **CH+ / CH-** sautent d'un écran entier et tournent les pages des livres.
  - Les PDF sont affichés par le lecteur intégré à Android, qui ménage la mémoire de la TV.

## 📥 Télécharger

Rendez-vous sur la page **[Releases](https://github.com/sormick94/RFLIX-MEDIA-SORMICK/releases/latest)** et choisissez le fichier qui correspond à votre appareil :

| Appareil | Fichier |
|---|---|
| Windows 10 / 11 (installateur) | `RFLIX media Sormick Setup x.y.z.exe` |
| Windows 10 / 11 (sans installation) | `RFLIX-media-Sormick-Portable-x.y.z.exe` |
| Windows 10 / 11 (paquet MSIX, x64 + ARM64) | `RFLIX-media-Sormick-x.y.z.msixbundle` + `msix-cert.cer` + `INSTALLER-CERTIFICAT-MSIX.bat` |
| Téléphone ou tablette Android 7+ | `RFLIX-media-Sormick-Android-x.y.z.apk` |
| Google TV / Android TV | `RFLIX-media-Sormick-GoogleTV-x.y.z.apk` |

Les nouveautés de chaque version sont décrites dans le **[CHANGELOG](CHANGELOG.md)**.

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
3. RFLIX Media apparaît dans la rangée des applications. Ajoutez votre `rclone.conf`, ou importez un export fait sur un autre appareil (**Exporter / Importer**).

> 💡 **Le plus simple sur TV : 📲 Importer depuis mon téléphone ou mon ordinateur.** La TV affiche une adresse et un code. Ouvrez cette adresse dans le navigateur de votre téléphone ou de votre ordinateur (même Wi-Fi), puis choisissez le `rclone.conf` : il arrive directement dans l'application et il est chiffré aussitôt, sans rien copier sur la TV.

### Premiers pas

1. **Connexion** : vos clouds apparaissent automatiquement.
2. **Musique**, **Films & Séries**, **Photos** ou **Livres** : cliquez sur **＋ Importer**, puis choisissez un ou plusieurs dossiers de vos clouds.
3. Patientez pendant l'analyse : les éléments apparaissent au fur et à mesure. Si vous êtes en train de parcourir la liste, un bouton **🔄 Afficher les nouveautés** vous permet de recharger quand vous voulez.
4. **Radios** et **TV / IPTV** fonctionnent tout de suite, sans rien importer.

> 🔐 **Sécurité :** après l'import de votre `rclone.conf`, **supprimez toujours le fichier d'origine** de l'appareil d'où il vient, et videz la corbeille. Il contient les accès à tous vos clouds.

## 🔑 Clés facultatives (gratuites)

L'application fonctionne sans aucune clé. Pour aller plus loin, ajoutez-les dans **Réglages** :

| Service | Pour quoi faire | Où l'obtenir |
|---|---|---|
| TMDB | Affiches et titres dans votre langue | [themoviedb.org](https://www.themoviedb.org/settings/api) |
| OMDb | Notes IMDb, réalisateur, acteurs | [omdbapi.com](https://www.omdbapi.com/apikey.aspx) |
| OpenSubtitles | Recherche de sous-titres | [opensubtitles.com](https://www.opensubtitles.com/consumers) |

## ❓ Questions fréquentes

**Mes fichiers sont-ils envoyés quelque part ?**
Non. L'application lit vos clouds directement depuis votre appareil. Seules les recherches d'affiches, de paroles, de sous-titres, de photos d'artistes et de noms de lieux interrogent les services publics cités sur cette page. Voir la [politique de confidentialité](PUBLICATION-STORE/politique-de-confidentialite.html).

**Que contient un fichier d'export `.rmhx` ?**
Seulement ce que vous cochez : la liste de vos fichiers déjà analysés et leurs informations (titres, pochettes, affiches…), vos radios, vos listes TV, vos jeux, vos réglages et, si vous le choisissez, vos comptes cloud. Le fichier est chiffré par le mot de passe que vous choisissez. Vos films, musiques et photos n'y sont jamais copiés.

**Puis-je regarder sans Internet ?**
Oui, sur Windows et sur téléphone : utilisez **Garder sur l'appareil** sur un film, une musique ou un livre. Retrouvez-les ensuite dans **Sur cet appareil**.

**Un nouveau fournisseur de cloud est sorti, est-il pris en charge ?**
Oui, dès que rclone le prend en charge. Sur Windows, cliquez sur **Mettre à jour rclone** dans l'écran Connexion. Sur Android et Google TV, installez la dernière version de l'application.

**Où vont les téléchargements et les enregistrements ?**
Sur Windows, ils vont dans le dossier que vous choisissez. Sur Android, ils vont dans `Android/media/com.sormick.rflix/`, visible dans l'application *Fichiers*. Vous pouvez aussi enregistrer directement sur l'un de vos clouds.

**Certains formats vidéo ne se lisent pas sur Android.**
Les formats WMV et RealVideo ne sont pas pris en charge par le lecteur Android. Utilisez le bouton **Ouvrir avec** pour les lire dans une autre application, VLC par exemple.

**Comment naviguer sur Google TV ?**
Avec les flèches de la télécommande, déplacez le pointeur ; **OK** clique. Poussez le pointeur contre le bord d'une liste pour la faire défiler, ou utilisez **CH+ / CH-** pour sauter d'un écran.

## 🧑‍💻 Compiler depuis les sources

Tout est expliqué dans **[docs/COMPILER.md](docs/COMPILER.md)**. En bref, sur Windows :

| Je veux… | Double-cliquez |
|---|---|
| Essayer sans compiler | `TESTER-SANS-COMPILER.bat` |
| L'installateur et la version portable `.exe` | `COMPILER-EN-EXE.bat` |
| Le paquet MSIX | `COMPILER-MSIX.bat` |
| Les APK Android et Google TV | `COMPILER-ANDROID.bat` |

Les actions GitHub (onglet **[Actions](https://github.com/sormick94/RFLIX-MEDIA-SORMICK/actions)**) fabriquent aussi l'`.exe`, le MSIX et les APK sans rien installer.

```bash
npm install
npm test
npm start
```

<details>
<summary>Organisation du code</summary>

| Dossier | Contenu |
|---|---|
| `src/main/` | Le cœur de l'application : rclone, bibliothèques, métadonnées, radios, TV, exports. Le même code tourne sur Windows (Electron) et sur Android (nodejs-mobile). |
| `src/renderer/` | L'interface, commune aux trois plateformes. |
| `mobile/` | La version Android et Google TV (Capacitor), avec le code natif Java : lecteur vidéo Media3, miniatures, lecteur PDF. |
| `test/` | Les tests automatiques (`npm test`). |
| `tools/` | Outils de version et de traduction. |

</details>

## 🤝 Contribuer

Les signalements de bugs et les idées sont les bienvenus dans l'onglet **[Issues](https://github.com/sormick94/RFLIX-MEDIA-SORMICK/issues)**. Merci de préciser :

- l'appareil (Windows, téléphone ou Google TV) et sa version ;
- ce que vous avez fait et ce qui s'est passé ;
- une capture d'écran si possible.

⚠️ Ne publiez jamais votre `rclone.conf` ni un fichier d'export : ils contiennent vos accès.

## 📜 Licence et remerciements

RFLIX media Sormick est distribué sous licence **MIT** (voir [LICENSE](LICENSE)).

Ce projet repose sur d'excellents logiciels libres, notamment [rclone](https://rclone.org), [FFmpeg](https://ffmpeg.org), [Electron](https://www.electronjs.org), [Capacitor](https://capacitorjs.com), [Media3 / ExoPlayer](https://github.com/androidx/media), [epub.js](https://github.com/futurepress/epub.js), [pdf.js](https://mozilla.github.io/pdf.js/) et [hls.js](https://github.com/video-dev/hls.js). Il utilise aussi les données de [Radio Browser](https://www.radio-browser.info), [iptv-org](https://github.com/iptv-org/iptv), [OpenSubtitles](https://www.opensubtitles.com), [TMDB](https://www.themoviedb.org), [Wikipédia et Wikidata](https://www.wikidata.org), [OpenStreetMap](https://www.openstreetmap.org) et [Deezer](https://www.deezer.com). La liste complète et les licences sont dans [TIERS-LICENCES.txt](TIERS-LICENCES.txt).

RFLIX media Sormick n'est affilié à aucun de ces projets ni services. Les chaînes TV et radios proviennent de listes publiques : l'application n'héberge aucun contenu.
