<div align="center">

<img src="assets/logo.png" alt="Logo Atlas" width="112" />

# Atlas

**L'IDE léger et natif, pensé pour coder avec Claude.**

Tout ce qu'on attend d'un IDE (serveurs de langage, terminal, Git, tests, débogage),
dans une application native rapide, avec Claude intégré au cœur de l'éditeur.

[![Télécharger pour Windows](https://img.shields.io/badge/Télécharger-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/ibrahim-stitou/atlas-releases/releases/latest)
[![Télécharger pour macOS](https://img.shields.io/badge/Télécharger-macOS-000000?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/ibrahim-stitou/atlas-releases/releases/latest)
[![Télécharger pour Linux](https://img.shields.io/badge/Télécharger-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://github.com/ibrahim-stitou/atlas-releases/releases/latest)

![Dernière version](https://img.shields.io/github/v/release/ibrahim-stitou/atlas-releases?label=version)
![Téléchargements](https://img.shields.io/github/downloads/ibrahim-stitou/atlas-releases/total?label=t%C3%A9l%C3%A9chargements)


<a href="assets/demo.mp4"><img src="assets/demo.gif" alt="Démo d'Atlas : ouverture rapide des fichiers, Claude modifie le code, revue du diff Git, palette de commandes, thème clair et terminal" width="900" /></a>

<sub>▶ <a href="assets/demo.mp4">Voir la démo en vidéo (MP4, 52 s)</a></sub>

</div>

---

Ce dépôt contient les **installeurs** et les **mises à jour** d'Atlas. Le code source est libre (licence GPL-3.0) : [ibrahim-stitou/atlas](https://github.com/ibrahim-stitou/atlas).

> [!NOTE]
> **Lumen devient Atlas.** Au premier lancement, Atlas reprend les réglages, l'historique local et les clés API
> de Lumen, sans rien effacer. Vous pouvez ensuite désinstaller Lumen. Les fichiers de la version 0.2.0 portent
> encore le nom `Lumen_*` ; les versions suivantes seront publiées sous le nom Atlas.

## Sommaire

- [En images](#en-images)
- [Télécharger](#télécharger)
- [Installer](#installer) : [Windows](#windows) · [macOS](#macos) · [Linux](#linux)
- [Premiers pas](#premiers-pas)
- [Fonctionnalités](#fonctionnalités)
- [Mises à jour](#mises-à-jour)
- [Confidentialité et identifiants](#confidentialité-et-identifiants)
- [Questions fréquentes](#questions-fréquentes)
- [Signaler un problème](#signaler-un-problème)

## En images

<div align="center">
<img src="assets/screenshot-claude.png" alt="Atlas : l'éditeur et le panneau Claude, qui vient d'ajouter une méthode et son test" width="900" />
<br /><sub><b>Claude travaille dans votre projet</b> : lecture, modifications et tests visibles pas à pas, à côté du code.</sub>
</div>

<table>
<tr>
<td width="50%"><img src="assets/screenshot-git.png" alt="Diff Git côte à côte avec indexation bloc par bloc" /><br /><sub><b>Git intégré</b> : diff côte à côte, indexation bloc par bloc.</sub></td>
<td width="50%"><img src="assets/screenshot-palette.png" alt="Palette de commandes groupée par catégorie" /><br /><sub><b>Palette de commandes</b> : commandes récentes en tête, raccourcis visibles.</sub></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshot-light.png" alt="Thème clair avec le terminal intégré" /><br /><sub><b>Thèmes et terminal</b> : thème clair GitHub, terminal en onglets.</sub></td>
<td width="50%"><img src="assets/screenshot-debug.png" alt="Session de débogage avec points d'arrêt et variables" /><br /><sub><b>Débogage</b> : points d'arrêt, variables, pile d'appels.</sub></td>
</tr>
</table>

## Télécharger

Rendez-vous sur la page de la **[dernière version](https://github.com/ibrahim-stitou/atlas-releases/releases/latest)**
et choisissez le fichier de votre système :

| Système | Fichier | Configuration requise |
|---|---|---|
| **Windows** | `Atlas_x.y.z_x64-setup.exe` (recommandé) ou `Atlas_x.y.z_x64_fr-FR.msi` | Windows 10 ou 11, 64 bits |
| **macOS** | `Atlas_x.y.z_universal.dmg` | macOS 11 Big Sur ou plus récent, Apple Silicon (M1 à M4) ou Intel |
| **Linux** | `.AppImage` (toutes distributions), `.deb` (Ubuntu, Debian), `.rpm` (Fedora, openSUSE) | x86_64, WebKitGTK 4.1 (Ubuntu 22.04 ou plus récent) |

Les fichiers `.sig` et `latest.json` servent aux mises à jour automatiques : inutile de les télécharger.

L'installeur pèse quelques mégaoctets : Atlas utilise le moteur web déjà présent dans votre système
au lieu d'embarquer un navigateur complet.

## Installer

### Windows

1. Lancez `Atlas_x.y.z_x64-setup.exe`. L'installation se fait pour votre compte, sans droits administrateur.
2. Si **Windows a protégé votre ordinateur** (SmartScreen) s'affiche : cliquez sur *Informations complémentaires*,
   puis *Exécuter quand même*. Ce message apparaît parce que l'installeur n'est pas encore signé par un certificat de développeur.
3. Atlas est ensuite dans le menu Démarrer.

Le fichier `.msi` convient aux déploiements gérés (installation pour tous les utilisateurs).

### macOS

1. Ouvrez `Atlas_x.y.z_universal.dmg` et glissez **Atlas** dans **Applications**.
2. Au premier lancement, macOS bloque l'app car elle n'est pas encore notarisée par Apple :
   - faites un **clic droit** (ou Ctrl+clic) sur Atlas dans *Applications*, puis **Ouvrir**, et confirmez ;
   - ou ouvrez *Réglages système → Confidentialité et sécurité* et cliquez sur **Ouvrir quand même**.
3. Si macOS indique que **« Atlas est endommagé »**, ouvrez le Terminal et lancez :

   ```bash
   xattr -cr /Applications/Atlas.app
   ```

   puis rouvrez Atlas. Cette commande retire la marque de quarantaine posée sur les fichiers téléchargés.

### Linux

**AppImage** (toutes distributions) :

```bash
chmod +x Atlas_x.y.z_amd64.AppImage
./Atlas_x.y.z_amd64.AppImage
```

**Debian, Ubuntu** :

```bash
sudo apt install ./Atlas_x.y.z_amd64.deb
```

**Fedora, openSUSE** :

```bash
sudo dnf install ./Atlas-x.y.z-1.x86_64.rpm
```

Les mises à jour automatiques fonctionnent avec l'AppImage ; avec `.deb` et `.rpm`, installez la nouvelle version de la même façon.

## Premiers pas

1. **Installez [Claude Code](https://code.claude.com)**, l'outil en ligne de commande d'Anthropic. Atlas s'appuie dessus pour tout ce qui touche à Claude.
2. **Lancez Atlas et ouvrez un dossier** (*Fichier → Ouvrir un dossier*, ou `Ctrl+O`).
3. **Connectez-vous à Claude** depuis le panneau Claude (bouton **Compte**) : compte Claude Pro, Max ou Team,
   clé API, ou fournisseur cloud (Amazon Bedrock, Google Vertex AI, Microsoft Foundry).
4. **Ouvrez un fichier** : si le serveur de langage manque (Python, PHP, TypeScript, Rust…),
   cliquez sur **Installer** dans la barre d'état. Atlas l'installe pour vous.

Raccourcis à connaître :

| Raccourci | Action |
|---|---|
| `Ctrl+Shift+P` | palette de commandes |
| `Ctrl+P` | ouvrir un fichier |
| `Ctrl+K` | modifier la sélection avec Claude |
| `Ctrl+Shift+A` | afficher ou masquer le panneau Claude |
| `Ctrl+J` | panneau du bas (terminal, problèmes, sortie, console de débogage) |
| `Ctrl+Shift+M` | problèmes |
| `F5` | lancer le débogage |

Sous macOS, remplacez `Ctrl` par `Cmd`.

## Fonctionnalités

### ✨ Claude au cœur de l'éditeur
- **Suggestions en ligne** (texte fantôme) et **modification en ligne** avec `Ctrl+K`
- Conversation avec mentions `@fichier`, `@sélection`, `@problèmes`, `@terminal`, `@changements`
- **Revue des modifications en diff** : accepter ou refuser chaque changement proposé par Claude
- Reprise de vos sessions Claude Code, historique des conversations du projet
- **Consommation visible** : contexte utilisé, tokens et coût, quota de l'abonnement, historique exportable
- Message de commit généré, revue des changements avant commit, « Expliquer » et « Écrire les tests » au-dessus des fonctions
- « Corriger avec Claude » depuis la vue Problèmes

### 🧠 Intelligence du code
- Complétion, snippets, imports automatiques, aide aux paramètres, indications en ligne
- Aller à la définition, références, aperçu intégré, recherche de symboles
- Refactorisations, hiérarchie d'appels et de types, vue Structure
- Installation guidée des serveurs de langage

### 🐞 Débogage
- **Python**, **PHP** (Xdebug, y compris Laravel en Docker), **Node.js / TypeScript** et **Rust**
- `launch.json` compatible VS Code, points d'arrêt conditionnels, logpoints
- Variables, expressions surveillées, valeur au survol, console de débogage

### 🌿 Git et GitHub
- Statut, diff, indexation bloc par bloc, commit, branches, stash, tags, rebase
- Résolution des conflits en trois panneaux, blame en ligne, graphe des commits
- Pull requests GitHub : liste, revue, commentaires

### 🖥️ Terminal, tâches et tests
- Terminaux en onglets et découpés (PowerShell, Git Bash, WSL, cmd, zsh, bash)
- Tâches npm, composer, cargo, artisan et `docker compose` détectées automatiquement
- Explorateur de tests (pytest, PHPUnit/Pest, vitest/jest, cargo test)
- Vue **Problèmes** avec filtres, vue **Sortie** des serveurs de langage

### 🎨 Interface
- Thèmes sombre, clair, contraste élevé, GitHub, Dracula, Nord, Monokai, Solarized
- Interface en **français** ou en **anglais**

<div align="center">
<img src="assets/screenshot-welcome.png" alt="Écran d'accueil d'Atlas" width="900" />
</div>

## Mises à jour

Atlas vérifie les nouvelles versions au démarrage. Quand il y en a une, elle est téléchargée en arrière-plan,
puis une notification propose **Redémarrer pour mettre à jour**.

- Chaque mise à jour est **signée** : Atlas vérifie la signature avant de l'installer et refuse tout fichier non signé par l'éditeur.
- Vérification manuelle : palette de commandes, **Atlas : rechercher des mises à jour**.
- Désactivation : *Paramètres → Fenêtre*.
- Les nouveautés de chaque version sont sur la page [Releases](https://github.com/ibrahim-stitou/atlas-releases/releases).

## Confidentialité et identifiants

- Atlas **ne fait pas l'authentification lui-même** : il pilote Claude Code, installé sur votre machine.
  La connexion à un compte Claude se fait par Claude Code, dans votre navigateur.
- Une clé API ou un jeton saisi dans Atlas est rangé dans le **coffre du système**
  (Gestionnaire d'identifiants Windows, Trousseau macOS, Secret Service sous Linux), jamais dans un fichier ni dans les journaux.
- Atlas n'envoie **aucune télémétrie**. Les seules connexions sont celles de Claude Code, de Git et GitHub que vous utilisez,
  des serveurs de langage que vous installez, et la vérification des mises à jour sur ce dépôt.

## Questions fréquentes

**Faut-il un abonnement Claude ?**
Pour les fonctions Claude, oui : un compte Claude (Pro, Max, Team) ou une clé API. Le reste de l'IDE
(éditeur, Git, terminal, débogage, serveurs de langage) fonctionne sans.

**Pourquoi Windows ou macOS affichent-ils un avertissement ?**
Les installeurs ne sont pas encore signés par un certificat de développeur payant. L'application est la même ;
seule la première ouverture demande une confirmation (voir [Installer](#installer)).

**Atlas remplace-t-il VS Code ?**
Atlas reprend les usages courants (palette, `launch.json`, raccourcis proches) dans une application native plus légère.
Il ne charge pas les extensions VS Code.

**Où sont mes paramètres ?**
*Paramètres* (`Ctrl+,`), ou le fichier `settings.json` dans `%APPDATA%\Atlas` (Windows),
`~/Library/Application Support/Atlas` (macOS), `~/.config/Atlas` (Linux).

**Comment désinstaller ?**
Windows : *Paramètres → Applications → Atlas → Désinstaller*. macOS : glissez Atlas dans la corbeille.
Linux : supprimez l'AppImage, ou `sudo apt remove atlas` / `sudo dnf remove atlas`.

## Signaler un problème

Ouvrez une [issue](https://github.com/ibrahim-stitou/atlas-releases/issues) en indiquant :

- votre système et la version d'Atlas (palette de commandes, **Atlas : à propos**) ;
- ce que vous faisiez, ce que vous attendiez et ce qui s'est passé ;
- si possible, le contenu de la vue **Sortie** (`Ctrl+J`, onglet Sortie).

---

<div align="center">
<sub>Atlas est un projet indépendant, non affilié à Anthropic. « Claude » est une marque d'Anthropic.</sub>
</div>
