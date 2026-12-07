<p align="center">
  <img src="docs/banniere.svg" alt="Packet Tracer sous KDE Plasma, avec distrobox" width="100%">
</p>

<p align="center">
  <a href="https://kde.org/plasma-desktop/"><img src="https://img.shields.io/badge/KDE_Plasma-Wayland-1D99F3?logo=kde&logoColor=white" alt="KDE Plasma"></a>
  <a href="https://ubuntu.com/"><img src="https://img.shields.io/badge/Ubuntu-26.04-E95420?logo=ubuntu&logoColor=white" alt="Ubuntu 26.04"></a>
  <a href="https://distrobox.it/"><img src="https://img.shields.io/badge/distrobox-podman_%7C_docker-892CA0?logo=podman&logoColor=white" alt="distrobox"></a>
  <a href="https://www.qt.io/"><img src="https://img.shields.io/badge/Qt-6.8_Fusion-41CD52?logo=qt&logoColor=white" alt="Qt 6.8"></a>
  <a href="https://www.netacad.com/cisco-packet-tracer"><img src="https://img.shields.io/badge/Packet_Tracer-9-0B4F8A" alt="Packet Tracer 9"></a>
</p>

<p align="center">
  <b>Cisco Packet Tracer 9 dans un conteneur Ubuntu, net, à la bonne taille et en clair,<br>sur n’importe quelle distribution qui fait tourner KDE Plasma en session Wayland.</b>
</p>

<p align="center">
  <img src="docs/apercu.png" alt="Packet Tracer sous KDE Plasma" width="90%">
</p>

| | Ce que vous obtenez |
| --- | --- |
| **Affichage** | net, à une taille qui suit l’échelle de l’écran, en direct |
| **Thème** | clair, même sur un bureau sombre |
| **Bureau** | entrée de menu, icône dans la barre des tâches, fichiers `.pkt` et `.pka` ouverts par double-clic |
| **Connexion** | page Cisco dans le navigateur habituel, évaluations NetAcad ouvertes depuis le navigateur |
| **Isolation** | dossier personnel propre au conteneur : rien de Packet Tracer ne se mélange au vôtre |

## Prérequis

- [KDE Plasma](https://kde.org/plasma-desktop/) en session [Wayland](https://wayland.freedesktop.org/) ;
- [distrobox](https://distrobox.it/), avec [podman](https://podman.io/) ou [Docker](https://www.docker.com/) ;
- [git](https://git-scm.com/) ;
- un compte [Cisco Networking Academy](https://www.netacad.com/).

## Installation

### 1. Télécharger Packet Tracer

Sur la page [Lab downloads](https://www.netacad.com/resources/lab-downloads?courseLang=fr-FR) de NetAcad, télécharger la version **Ubuntu 64 bits**, par exemple `CiscoPacketTracer_901_Ubuntu_64bit.deb`.

### 2. Régler KDE

*Configuration du système* › *Configuration de l’affichage* › *Anciennes applications (X11)* : **Appliquer la mise à l’échelle par elles-mêmes**.

### 3. Créer le conteneur

```bash
distrobox create --name packettracer --image docker.io/library/ubuntu:26.04 \
  --home ~/.local/share/distrobox/packettracer --no-entry \
  --additional-packages "fuse3 libnss3 libopengl0 libpulse0 libxkbcommon-x11-0 libxkbfile1 libsm6 libice6 libglib2.0-bin wtmpdb fonts-noto-core fonts-liberation"
distrobox enter packettracer -- true
```

Le premier démarrage prépare le conteneur et installe les paquets, ce qui prend quelques minutes.

### 4. Récupérer ce dépôt

```bash
git clone https://github.com/tbringuier/kde-packettracer-distrobox.git
cd kde-packettracer-distrobox
```

Les commandes suivantes se lancent depuis ce dossier.

### 5. Installer Packet Tracer

```bash
distrobox enter packettracer -- sudo apt-get install -y --no-install-recommends \
  chemin/vers/CiscoPacketTracer_901_Ubuntu_64bit.deb
```

En remplaçant `chemin/vers` par le dossier du paquet téléchargé.

> [!IMPORTANT]
> Le contrat de licence de Cisco s’affiche : `q` pour quitter la lecture, puis `2` et Entrée pour l’accepter. La commande se lance telle quelle dans un terminal, sans redirection, sinon la question reste bloquée.

### 6. Installer le lanceur

```bash
distrobox enter packettracer -- sh -c '
  sudo install -m 755 packettracer xdg-open /usr/local/bin/
  sudo install -m 644 fonts.conf /etc/fonts/local.conf
  sudo install -m 644 packettracer.desktop packettracer-pttp.desktop /usr/share/applications/
  sudo wtmpdb boot >/dev/null 2>&1
  sudo chown -R "$(id -u):$(id -g)" "$HOME"
  t=$(mktemp -d) && cd "$t" && /opt/pt/packettracer.AppImage --appimage-extract opt/pt/art/app.png >/dev/null &&
  sudo install -D -m 644 squashfs-root/opt/pt/art/app.png /usr/share/icons/hicolor/48x48/apps/packettracer.png &&
  cd / && rm -rf "$t"
  distrobox-export --app /usr/share/applications/packettracer.desktop --export-label none
  distrobox-export --app /usr/share/applications/packettracer-pttp.desktop --export-label none'
```

### 7. Associer les fichiers

Sur l’hôte :

```bash
xdg-mime install --novendor packettracer-mime.xml
xdg-mime default packettracer-packettracer.desktop \
  application/x-pkt application/x-pka application/x-pkz application/x-pks application/x-pksz
xdg-mime default packettracer-packettracer-pttp.desktop x-scheme-handler/pttp
```

> [!NOTE]
> Sous Plasma 6, `xdg-mime` peut afficher `qtpaths: commande introuvable` : c’est sans conséquence.

## Utilisation

Packet Tracer se lance depuis le menu des applications, par double-clic sur un fichier `.pkt` ou `.pka`, ou depuis un terminal :

```bash
distrobox enter packettracer -- packettracer
```

À la première ouverture, il demande s’il faut activer le mode multi-utilisateur (« No » convient), puis de se connecter : **LOGIN** ouvre la page de connexion de Cisco dans le navigateur par défaut, qui rend ensuite la main à Packet Tracer. Les évaluations NetAcad (PTSA) s’ouvrent de la même façon, depuis le navigateur.

> [!TIP]
> *Keep me logged in* évite de se reconnecter pendant trois mois. Les polices de Packet Tracer restent à leurs valeurs par défaut (*Options* › *Preferences* › *Font* › *Reset*) : leur taille agrandit le texte sans les icônes, alors que `PT_AGRANDISSEMENT` agrandit tout.

## Vérification

Lancé depuis un terminal, Packet Tracer n’affiche qu’une ligne, sa signature :

```console
$ distrobox enter packettracer -- packettracer
Cisco_Packet_Tracer_9.0.1:1221181b5089fa2bae075f01a99d67b3:/opt/pt/packettracer.AppImage
```

Aucune bibliothèque ne manque : la commande suivante n’affiche rien.

```bash
distrobox enter packettracer -- sh -c '
  t=$(mktemp -d) && cd "$t" && /opt/pt/packettracer.AppImage --appimage-extract >/dev/null
  b=squashfs-root/opt/pt/bin
  LD_LIBRARY_PATH=$b:squashfs-root/usr/lib ldd $b/PacketTracer $b/QtWebEngineProcess \
    $b/platforms/libqxcb.so $b/xcbglintegrations/*.so $b/tls/*.so | grep "not found"
  cd / && rm -rf "$t"'
```

Le navigateur de l’hôte s’ouvre, y compris depuis un dossier propre au conteneur :

```bash
distrobox enter packettracer -- sh -c 'cd /opt && xdg-open https://www.netacad.com/'
```

## Réglages

| Variable | Défaut | Effet |
| --- | --- | --- |
| `PT_AGRANDISSEMENT` | 4/3 | facteur appliqué à l’échelle de l’écran ; `1` donne la taille des autres applications |

Pour la changer durablement, modifier sa valeur par défaut dans `packettracer`, puis réinstaller le lanceur.

## Fonctionnement

<details>
<summary><b>Paquets</b></summary>

| Paquet | Rôle |
| --- | --- |
| `fuse3` | `fusermount`, pour monter l’[AppImage](https://appimage.org/) de Packet Tracer avec [FUSE](https://github.com/libfuse/libfuse) |
| `libnss3` | [NSS](https://firefox-source-docs.mozilla.org/security/nss/index.html), pour le moteur web intégré ([Qt WebEngine](https://doc.qt.io/qt-6/qtwebengine-index.html)) : connexion, consignes des activités |
| `libopengl0` | rendu [OpenGL](https://www.khronos.org/opengl/) de Qt |
| `libpulse0` | son, par [PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/) ou PipeWire |
| `libxkbcommon-x11-0`, `libxkbfile1` | clavier sous X11, avec [xkbcommon](https://xkbcommon.org/) |
| `libsm6`, `libice6` | greffon X11 de Qt, sans lequel Packet Tracer ne démarre pas |
| `libglib2.0-bin` | `gsettings` de [GLib](https://docs.gtk.org/glib/), appelé par le script d’installation de Cisco |
| `wtmpdb` | commande `last` de [wtmpdb](https://github.com/thkukuk/wtmpdb), appelée par Packet Tracer au démarrage |
| `fonts-noto-core` | [Noto Sans](https://fonts.google.com/noto/specimen/Noto+Sans), police de l’interface |
| `fonts-liberation` | [Liberation](https://github.com/liberationfonts/liberation-fonts) : Liberation Mono à la place de Courier New dans les consoles, Liberation Sans à la place d’Arial dans les consignes |

Le reste vient du paquet de Cisco ou de l’image Ubuntu.

</details>

<details>
<summary><b>Fichiers</b></summary>

| Fichier | Installé dans | Rôle |
| --- | --- | --- |
| `packettracer` | `/usr/local/bin/` | lanceur, à la place du lien posé par le paquet de Cisco |
| `xdg-open` | `/usr/local/bin/` | ouverture des liens par les applications de l’hôte |
| `fonts.conf` | `/etc/fonts/local.conf` | Noto Sans comme police d’interface, par [fontconfig](https://www.freedesktop.org/wiki/Software/fontconfig/) |
| `packettracer.desktop` | `/usr/share/applications/`, exporté | entrée de menu, fichiers `.pkt` et `.pka` |
| `packettracer-pttp.desktop` | `/usr/share/applications/`, exporté | liens `pttp://` des évaluations NetAcad |
| `packettracer-mime.xml` | `~/.local/share/mime/` de l’hôte | types de fichiers Packet Tracer |

</details>

<details>
<summary><b>Affichage</b></summary>

Packet Tracer ne fournit que le greffon X11 de Qt et passe donc par [Xwayland](https://gitlab.freedesktop.org/xorg/xserver/-/tree/master/hw/xwayland). Le réglage de KDE évite que [KWin](https://invent.kde.org/plasma/kwin) agrandisse lui-même sa fenêtre, ce qui rendrait le texte flou.

Qt lit `Xft.dpi`, que KWin fixe d’après l’échelle de l’écran (144 ppp à 150 %) et modifie quand elle change, en branchant un écran par exemple : la fenêtre suit sans redémarrage. Le lanceur multiplie cette échelle par 4/3, écrit avec toute la précision d’un nombre à virgule flottante : à 150 %, l’échelle vaut exactement 2, et Qt affiche les images en double résolution de Cisco pixel pour pixel. Packet Tracer dessine lui-même certaines images à 100 % avant que Qt ne les agrandisse : les icônes de la barre des appareils et les photos de la vue physique restent un peu douces, quel que soit le réglage.

Le thème est [Fusion](https://doc.qt.io/qt-6/gallery.html), en clair. Le lanceur retire les variables Qt et KDE de la session et impose le thème générique de Qt ; le dossier personnel du conteneur ne contient aucun réglage de l’hôte. Fusion est le seul style moderne du Qt 6.8 de Cisco, qui n’embarque aucun greffon de style : [Breeze](https://invent.kde.org/plasma/breeze), [Kvantum](https://github.com/tsujan/Kvantum) ou [qt6ct](https://github.com/trialuser02/qt6ct), compilés pour le Qt d’Ubuntu, ne s’y chargent pas.

Le lanceur reprend aussi les curseurs et le bus système [D-Bus](https://www.freedesktop.org/wiki/Software/dbus/) de l’hôte, et transmet les liens `pttp://` sous la forme `-uri=lien` qu’attend Packet Tracer.

</details>

<details>
<summary><b>Connexion</b></summary>

Le `xdg-open` de distrobox passe la main à l’hôte par [host-spawn](https://github.com/1player/host-spawn), mais y lance la commande dans le dossier courant. Celui de Packet Tracer est le point de montage de son AppImage, qui n’existe que dans le conteneur : l’appel échoue et la page de connexion ne s’ouvre jamais. Le `xdg-open` de ce dépôt se place dans le dossier personnel quand le dossier courant n’existe pas sur l’hôte. La page de connexion ([OAuth 2.0](https://oauth.net/2/)) revient ensuite vers Packet Tracer sur `127.0.0.1:8001`, le conteneur partageant le réseau de l’hôte.

</details>

<details>
<summary><b>Conteneur</b></summary>

`--no-entry` évite l’entrée de menu « Packettracer » que distrobox crée pour le conteneur : sa classe de fenêtre ressemble à celle de Packet Tracer, et la barre des tâches afficherait son icône à la place. Le `chown` rend au compte utilisateur les fichiers que le script d’installation de Cisco écrit en root dans le dossier personnel du conteneur, qu’on ne pourrait sinon plus supprimer depuis l’hôte. Les liens `.desktop` et les types de fichiers passent par [xdg-utils](https://www.freedesktop.org/wiki/Software/xdg-utils/).

</details>

## Désinstallation

```bash
distrobox enter packettracer -- sh -c '
  distrobox-export --app /usr/share/applications/packettracer.desktop --delete
  distrobox-export --app /usr/share/applications/packettracer-pttp.desktop --delete'
distrobox rm --force packettracer
rm -rf ~/.local/share/distrobox/packettracer
xdg-mime uninstall packettracer-mime.xml
sed -i '/packettracer-packettracer/d' ~/.config/mimeapps.list
```

---

<sub>Packet Tracer est une marque de Cisco Systems, Inc. Ce dépôt n’est ni affilié à Cisco ni approuvé par Cisco ; il ne contient aucun fichier de Packet Tracer.</sub>
