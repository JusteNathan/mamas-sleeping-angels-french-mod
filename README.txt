Mama's Sleeping Angels - traduction francaise
=============================================

Contenu :
  mod/Blaster_French_P.pak
  mod/Blaster_French_P.utoc
  mod/Blaster_French_P.ucas      <- les 3 fichiers du mod (a copier dans Windows/Blaster/Content/Paks)
  Traduction-Francaise.sh        <- lanceur Linux / Steam Deck (menu : installer, desinstaller, etat)
  Traduction-Francaise.bat       <- lanceur Windows (menu : installer, desinstaller, etat)
  Traduction-Francaise.ps1       <- script appele par le .bat
  GUIDE-STEAM.md                 <- guide complet a copier dans un guide Steam

Le lanceur trouve le dossier du jeu tout seul, copie les 3 fichiers du mod
dans MamasSleepingAngels/Windows/Blaster/Content/Paks, et sait aussi les retirer.
Le mod ajoute des fichiers : aucun fichier d'origine du jeu n'est modifie ni remplace.

Le jeu reste regle sur la langue "English" (c'est la langue par defaut) : a cet
emplacement, tous les textes anglais sont remplaces par leur traduction francaise.
Ne change pas la langue dans les options du jeu : "Espanol", "Portugues (Brasil)"
et "Russkij" affichent toujours les textes d'origine dans ces langues.

Traductions :
  - 490 textes de l'interface : menus, options, commandes, tutoriel, sous-titres,
    objectifs, messages, encyclopedie, noms des mondes et des personnages.
  - 164 messages de telephone (MSA_Texts_V2).
  - 74 fiches d'encyclopedie (MSA_EncyclopediaWithCosmetics) : nom, description,
    recompense et condition de deblocage de chaque entite.
  - 11 effets de fleurs (MSA_FlowerEffects).
  Les noms des creatures et les textes des autres langues (es, pt-BR, ru) ne changent pas.

LINUX / STEAM DECK
  Dans un terminal, depuis ce dossier :
    bash Traduction-Francaise.sh
  Menu : 1 Installer, 2 Desinstaller, 3 Etat. Le script s'arrete apres l'action.

  Sans menu (ligne de commande) :
    bash Traduction-Francaise.sh install
    bash Traduction-Francaise.sh uninstall
    bash Traduction-Francaise.sh status
  Si le jeu n'est pas detecte, ajoute le dossier Paks :
    bash Traduction-Francaise.sh install --path "/chemin/.../MamasSleepingAngels/Windows/Blaster/Content/Paks"

  Steam Deck : mode Bureau, ouvrir un terminal dans le dossier decompresse.

WINDOWS
  Double-clic sur Traduction-Francaise.bat -> menu (1 Installer, 2 Desinstaller, 3 Etat).
  En ligne de commande :
    Traduction-Francaise.bat install
    Traduction-Francaise.bat uninstall
    Traduction-Francaise.bat status
    Traduction-Francaise.bat install --path "D:\SteamLibrary\steamapps\common\MamasSleepingAngels\Windows\Blaster\Content\Paks"

Guide complet (a copier dans un guide Steam) : GUIDE-STEAM.md

REGLES
  - Fermer le jeu avant d'installer ou de desinstaller.
  - Desinstaller = supprimer les 3 fichiers Blaster_French_P.* du dossier Paks.
    Le jeu revient a l'anglais ; aucun fichier original du jeu n'est modifie.
  - Apres une mise a jour Steam du jeu, relancer "Etat" : s'il indique
    "different du mod", la traduction peut etre partielle et le mod doit etre reconstruit.
  - Le dossier "mod" peut etre copie tel quel sur Windows (memes fichiers).
