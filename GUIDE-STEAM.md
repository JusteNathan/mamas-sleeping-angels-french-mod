# Traduction française — Mama's Sleeping Angels

[FR] Traduction complète du jeu en français : menus, options, commandes, tutoriel, sous-titres, 164 messages de téléphone, 74 fiches d'encyclopédie et 11 effets de fleurs. Installation en 2 minutes, désinstallation propre, aucun fichier d'origine n'est modifié.

**Téléchargement :** [LIEN DU MOD — à coller ici]

---

## Ce que contient le mod

Trois fichiers, à placer dans le dossier `Windows/Blaster/Content/Paks` du jeu :

- `Blaster_French_P.pak`
- `Blaster_French_P.utoc`
- `Blaster_French_P.ucas`

Le mod ne remplace rien : il ajoute des fichiers. Supprimez-les et le jeu revient en anglais.

Laissez la langue du jeu sur **English** (le réglage par défaut). C'est à cet emplacement que les textes anglais sont remplacés par le français. Les langues Español, Português (Brasil) et Русский du jeu restent inchangées.

---

## Installation — Windows (recommandé)

1. Décompressez l'archive du mod dans un dossier, par exemple `Documents\MSA-FR`.
2. Fermez Mama's Sleeping Angels s'il est ouvert.
3. Double-cliquez sur **`Traduction-Francaise.bat`**.
4. Le script détecte tout seul le dossier du jeu. Tapez **`1`** puis **Entrée** pour installer.
5. Lancez le jeu. Les textes sont en français.

« Traduction francaise installee dans : ... » = c'est bon.

### Installation manuelle (si le script échoue)

1. Dans Steam : clic droit sur **Mama's Sleeping Angels** → **Gérer** → **Parcourir les fichiers locaux**.
2. Ouvrez `Windows`, puis `Blaster`, puis `Content`, puis `Paks`.
3. Copiez-y les trois fichiers `Blaster_French_P.*`.
4. Lancez le jeu.

### Le jeu est sur un autre disque ?

Le script lit les bibliothèques Steam et trouve le jeu où qu'il soit. S'il ne le trouve pas, lancez :

```
Traduction-Francaise.bat install --path "D:\SteamLibrary\steamapps\common\MamasSleepingAngels\Windows\Blaster\Content\Paks"
```

---

## Installation — Linux / Steam Deck

1. Décompressez l'archive du mod.
2. Ouvrez un terminal dans ce dossier.
3. Fermez le jeu, puis lancez :

```
bash Traduction-Francaise.sh
```

4. Tapez **`1`** puis **Entrée** pour installer.
5. Lancez le jeu. Les textes sont en français.

### Sans menu

```
bash Traduction-Francaise.sh install
bash Traduction-Francaise.sh uninstall
bash Traduction-Francaise.sh status
```

Le script détecte Steam (`~/.steam`, `~/.local/share/Steam`, Flatpak, `/media`, `/mnt`). Sinon :

```
bash Traduction-Francaise.sh install --path "/chemin/.../MamasSleepingAngels/Windows/Blaster/Content/Paks"
```

---

## Désinstaller

Relancez le script et choisissez **`2`** (Désinstaller). Il supprime les trois fichiers du mod. Le jeu revient en anglais.

---

## Vérifier l'installation

Choisissez **`3`** (État) dans le menu. Le script affiche pour chaque fichier :

- `installe (identique au mod)` — tout va bien.
- `absent` — le mod n'est pas installé.
- `present mais different du mod` — une mise à jour Steam a changé le jeu. Le mod doit être reconstruit : signalez-le sur la page du mod.

---

## Problèmes fréquents

**Le jeu reste en anglais**
- Le jeu était-il fermé pendant l'installation ? Fermez-le et recommencez.
- Vérifiez que les trois fichiers sont dans `MamasSleepingAngels/Windows/Blaster/Content/Paks`.
- Vérifiez que la langue du jeu est bien **English** dans les options.
- Choisissez **`3`** (État) pour voir ce que le script voit.

**Certains textes sont restés en anglais**
- Les textes de l'interface, les messages de téléphone, l'encyclopédie et les effets de fleurs sont traduits. Les images (panneaux, écrans, textures de texte) et le logo du titre restent tels quels.
- Si une mise à jour Steam a modifié un fichier de texte, choisissez **`3`** (État) : le script le signale.

**« Le jeu est lancé »**
- Fermez complètement le jeu et relancez le script.

**« Jeu introuvable automatiquement »**
- Passez le dossier `Paks` à la main avec `--path "chemin complet"`.

---

## Bon à savoir

- Aucun fichier original du jeu n'est modifié.
- Le mod est en français uniquement dans le jeu ; il ne change rien d'autre.
- Après une grosse mise à jour Steam, vérifiez l'état avec l'option 3.
- Le dossier `mod` peut être copié tel quel de Windows vers Linux et inversement (mêmes fichiers).

---

## Signaler un problème

Indiquez : Windows ou Linux, votre version du jeu (après mise à jour ?), l'écran où la traduction manque, et le texte exact affiché en anglais. Avec ça, la correction est rapide.
