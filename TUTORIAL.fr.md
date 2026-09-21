# Tutoriel : préparer un jeu pour Free Launcher Builder

Ce tutoriel explique quel type de projet de jeu le lanceur généré attend, et comment la configuration JSON intégrée est structurée.

## 1. Le projet de jeu attendu

Le lanceur n'installe pas un jeu, il **lance un exécutable existant**. Votre jeu doit donc respecter quelques règles.

### Un dossier de jeu contenant un exécutable

- Votre jeu doit être un **dossier contenant un exécutable** (`.exe`) lançable directement.
- Dans le générateur, vous sélectionnez cet exécutable. Le **dossier entier est copié automatiquement** à côté du lanceur généré.
- L'exécutable doit être **autonome** : tous les fichiers dont le jeu a besoin à l'exécution (DLL, ressources, sauvegardes, dossiers de données) doivent se trouver dans le dossier du jeu.
- Le jeu doit **fonctionner sans installateur et sans configuration supplémentaire** sur la machine cible.

### Cas non pris en charge

- Les jeux distribués uniquement sous forme d'installateur ou d'archive à extraire manuellement ne sont pas gérés automatiquement ; extrayez-les d'abord pour que l'exécutable soit directement accessible.
- Les jeux qui nécessitent des **logiciels supplémentaires installés globalement** (runtimes externes, pilotes, lanceurs) ne fonctionneront pas si ces logiciels ne sont pas déjà présents sur la machine cible.

### Exemple d'un dossier de jeu valide

```
VotreJeu/
  VotreJeu.exe
  VotreJeu.dll
  Data/
    niveaux.bin
  Assets/
    sprites.png
```

Après la génération, le dossier du lanceur ressemble à ceci :

```
Launcher.exe
Assets/
  background.png
  icon.ico
VotreJeu/
  VotreJeu.exe
  VotreJeu.dll
  ...
```

### Chemins relatifs portables

Tous les chemins sont stockés **relatifs à `Launcher.exe`**. Par exemple, `gameExecutable` vaut `VotreJeu/VotreJeu.exe`, et non un chemin absolu. C'est ce qui rend le dossier entier **portable** : compressez-le, déplacez-le, partagez-le, il fonctionne toujours.

## 2. La structure de la configuration JSON

Lorsque vous cliquez sur **Générer le lanceur**, le générateur sérialise un objet `LauncherConfig` en JSON. Les noms de propriétés sont sérialisés en **camelCase**.

### Exemple de JSON

```json
{
  "launcherName": "Mon lanceur",
  "gameName": "Mon jeu",
  "gameNameFontFamily": "Segoe UI",
  "gameExecutable": "VotreJeu/VotreJeu.exe",
  "backgroundPath": "Assets/background.png",
  "iconPath": "Assets/icon.ico",
  "playButtonText": "PLAY",
  "playButtonBackground": "#99000000",
  "playButtonForeground": "#FFFF0000",
  "playButtonBorder": "#FFFF0000",
  "playButtonHoverBackground": "#CCAA0000",
  "playButtonHoverForeground": "#FFFFFFFF",
  "playButtonPressedBackground": "#FFFF0000"
}
```

### Référence des champs

| Champ | Valeur par défaut | Description |
| --- | --- | --- |
| `launcherName` | `Launcher` | Texte affiché dans la barre de titre du lanceur |
| `gameName` | `My Game` | Nom du jeu affiché dans le lanceur |
| `gameNameFontFamily` | `Segoe UI` | Police utilisée pour le nom du jeu |
| `gameExecutable` | *(vide)* | Chemin **relatif** vers l'exécutable du jeu (obligatoire) |
| `backgroundPath` | *(vide)* | Chemin relatif vers l'image de fond |
| `iconPath` | *(vide)* | Chemin relatif vers l'icône du lanceur |
| `playButtonText` | `PLAY` | Texte à l'intérieur du bouton Play |
| `playButtonBackground` | `#99000000` | Couleur de fond normale du bouton |
| `playButtonForeground` | `#FFFF0000` | Couleur de texte normale du bouton |
| `playButtonBorder` | `#FFFF0000` | Couleur de bordure du bouton |
| `playButtonHoverBackground` | `#CCAA0000` | Couleur de fond au survol |
| `playButtonHoverForeground` | `#FFFFFFFF` | Couleur de texte au survol |
| `playButtonPressedBackground` | `#FFFF0000` | Couleur de fond à l'appui |

Les couleurs sont des **valeurs hexadécimales ARGB** au format `#AARRGGBB`.

### Champs obligatoires

Seuls deux champs sont requis pour générer un lanceur :

- `launcherName` (le nom du lanceur ne peut pas être vide) ;
- `gameExecutable` (vous devez sélectionner un exécutable de jeu).

Tous les autres champs ont des valeurs par défaut et peuvent rester vides.

## 3. Comment le JSON est intégré dans l'EXE

La configuration n'est pas stockée dans un fichier séparé. Elle est **ajoutée directement à la fin de l'exécutable généré** :

```
[FreeLauncher.exe] [JSON] [taille du JSON (8 octets)] [marqueur]
```

- `JSON` est la configuration sérialisée, sous forme d'octets UTF-8 ;
- `taille du JSON` est le nombre d'octets du JSON, stocké sous forme d'un `long` (8 octets) ;
- `marqueur` est la chaîne constante `LAUNCHER_CONFIG_V1`, qui permet au lanceur de détecter où se termine la configuration intégrée.

Comme tout se trouve dans l'EXE, le lanceur est un **fichier unique et portable** qui transporte sa propre configuration.

---

Pour les instructions générales d'utilisation, voir le [README](README.fr.md).

🇬🇧 Read the tutorial in English: [TUTORIAL.md](TUTORIAL.md)