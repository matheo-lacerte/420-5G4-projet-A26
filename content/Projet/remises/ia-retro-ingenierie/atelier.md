+++
title = "Atelier"
weight = 3
+++

## Analyser et tester le crossover Méridien

### Objectif de l’atelier

À la fin de l’atelier, tu devrais pouvoir :

- retrouver une règle de gameplay manuellement dans une DLL Mono avec ILSpy, puis comparer avec REA
- retrouver la pose et le retrait dans un binaire IL2CPP aux noms brouillés à l’aide de REA
- distinguer les vérifications du monde de jeu et la modification de la grille
- installer deux composants sur des jeux précompilés et vérifier leur communication avec les journaux

**Durée visée** — Environ **2 h 30**, installation comprise. Prévois 20 min pour la préparation, 30 min pour ILSpy et REA sur Mono, 30 min pour le retrait IL2CPP, 25 min pour la pose, 35 min pour le crossover et 10 min pour le bilan. Le corrigé se trouve à la fin.

### Scénario pédagogique

Tu joues dans Polarité 3D et tu veux empiler des blocs sous une passerelle. Atelier de blocs tourne en arrière-plan et décide si les cases sont libres. Tu vas chercher la règle de retrait dans une DLL Mono avec ILSpy, puis retrouver cette règle et celle de la pose dans le binaire natif d’Atelier. Tu utiliseras ces indices pour expliquer le rôle de chaque jeu, puis tu vérifieras que le retrait depuis Polarité libère bien la case chez Atelier.

## Étape 1 — Récupération des fichiers

Utilise un poste Linux x86-64 avec une session X11 pour la partie jouable. Il te faut un terminal, `unzip`, ILSpy, Ghidra et un agent de codage qui a accès aux outils REA et aux fichiers locaux.

Ouvre la section **Releases** sur GitHub et télécharge `Polarite3D-Linux-IL2CPP.zip`, `AtelierBlocs-Linux-IL2CPP.zip` et `AtelierBlocs-Linux-Mono.zip`. Dans la même publication, récupère les deux ZIP de mods IL2CPP et les fichiers d’analyse indiqués ci-dessous. Décompresse les archives des jeux dans un dossier de travail et garde chaque dossier Unity au complet. L’étape 2 explique quand décompresser les ZIP de mods. [Téléchargements de l’atelier sur GitHub](https://github.com/matheo-lacerte/420-5G4-projet-A26/releases)

| Fichiers | Utilisation |
|---|---|
| Build Linux Mono d’Atelier de blocs | Ouvrir `AtelierBlocs_Data/Managed/Assembly-CSharp.dll` dans ILSpy et vérifier le retrait en jeu. |
| Builds Linux IL2CPP des deux jeux | Analyse de `GameAssembly.so` et du `global-metadata.dat` dans chaque dossier `_Data/il2cpp_data/Metadata`, puis installation du crossover. |
| `GameAssembly.debug` d’Atelier de blocs et relevés REA de sa pose et de son retrait | Analyse ciblée du code natif et solution de repli si le lecteur IL2CPP ou Ghidra bloque. |
| Les deux archives `Meridian-…-Linux-IL2CPP.zip` | Installation des composants du crossover. |

Pour chaque constat, garde une ligne de notes avec **le build, la question posée, l’indice trouvé, la prédiction et le résultat observé**. Indique quand tu t’appuies sur un relevé fourni.

## Étape 2 — Installation des composants IL2CPP

Tu peux préparer les deux installations dès maintenant. Lance les jeux modifiés à l’étape 3 quand tu arrives à l’exercice 4.

Prépare un dossier contenant des **copies neuves des deux builds IL2CPP d’origine**. Dans les commandes suivantes, le dossier courant contient ces copies, nommées `AtelierBlocs` et `Polarite3D`, ainsi que les deux ZIP. L’installateur vérifie que le build correspond à la version attendue. Si les fichiers du mod sont déjà présents, passe directement au lancement quand l’installation a déjà réussi. Utilise une copie neuve si l’installation précédente est incomplète.

```bash
unzip Meridian-AtelierBlocs-Linux-IL2CPP.zip
unzip Meridian-Polarite3D-Linux-IL2CPP.zip
./Meridian-AtelierBlocs-Linux-IL2CPP/install.sh "$PWD/AtelierBlocs"
./Meridian-Polarite3D-Linux-IL2CPP/install.sh "$PWD/Polarite3D"
```

## Étape 3 — Lancement et vérification

Dans un premier terminal qui se trouve dans ce dossier de travail, lance Atelier de blocs et garde le terminal ouvert. Le jeu tourne sans fenêtre et son journal doit indiquer que le serveur écoute sur le port 47831. Ferme un éventuel autre crossover Méridien qui utilise déjà ce port.

```bash
cd AtelierBlocs
./run_meridian.sh -batchmode -nographics
```

Dans un deuxième terminal ouvert dans le dossier de travail, lance Polarité 3D.

```bash
cd Polarite3D
./run_meridian.sh
```

Si Polarité indique qu’Atelier est indisponible, vérifie le terminal d’Atelier puis utilise `ss -ltn 'sport = :47831'` pour voir si le port est ouvert.

## Exercices

### Exercice 1 — Chercher la règle de retrait dans ILSpy

**Objectif** — Trouver l’indice à la main, puis comparer la démarche avec REA sur la même DLL.

**Fichier à utiliser** — `AtelierBlocs_Data/Managed/Assembly-CSharp.dll` du build Linux Mono.

{{% expand title="Procédurier ILSpy — Ouvrir la DLL et lire une méthode" %}}

1. Lance **ILSpy** depuis le menu des applications. Dans **File → Open**, sélectionne `Assembly-CSharp.dll` dans le dossier `AtelierBlocs_Data/Managed` du **build Mono**.
2. Dans l’arbre à gauche, déplie l’assemblage puis les espaces de noms et les classes. Clique sur une méthode pour afficher son code. Choisis **C#** dans le sélecteur de langage pour lire la version reconstruite.
3. Pour suivre un appel, sélectionne le nom de la méthode appelée dans le code. Si la navigation ne s’ouvre pas, cherche ce nom dans l’assemblage. Utilise l’outil de recherche d’ILSpy si tu bloques, puis note le terme utilisé.
4. Une fois une méthode candidate trouvée, passe de **C#** à **IL** dans le sélecteur de langage. Relève un appel ou un branchement et son repère `IL_…`. Reviens ensuite au C# pour vérifier que tu interprètes bien la condition.

Si ILSpy refuse le fichier, vérifie que tu as ouvert la DLL du dossier **Mono**. `GameAssembly.so` est le fichier natif à examiner dans Ghidra.

{{% /expand %}}

#### Tâches à réaliser

1. Ouvre la DLL dans ILSpy avec **File → Open**. Pars de cette question : « Pourquoi puis-je retirer un bloc que j’ai posé, mais pas un bloc du décor ? » Note l’heure de départ et cherche la méthode à partir des classes et des appels affichés. Garde le corrigé et la réponse de REA fermés pendant cette recherche.
2. Note la méthode trouvée et les deux opérations qui expliquent la réutilisation d’une case. Note le temps écoulé et le premier indice qui t’a orienté. Si tu bloques après 10 minutes, cherche un terme comme `Remove` et indique que tu as utilisé cet indice.
3. Sur la même DLL, pose la même question à REA et demande une preuve tirée du CIL. Compare les méthodes et les opérations trouvées. Comme tu connais déjà la réponse, ce deuxième essai ne suffit pas pour établir un classement de vitesse.
4. Lance le jeu Mono d’origine. Essaie de retirer un bloc du décor, puis retire un bloc que tu as posé et repose-le dans la même case.

**À remettre** — Le chemin suivi dans ILSpy, l’indice donné par REA, la durée de ta recherche manuelle et tes deux observations en jeu.

### Exercice 2 — Refaire la recherche manuellement sur IL2CPP

**Objectif** — Répondre à la même question qu’à l’exercice 1 et comparer le travail nécessaire pour trouver une preuve.

**Fichiers à utiliser** — `GameAssembly.so` d’Atelier de blocs, le fichier de symboles associé `GameAssembly.debug` et les relevés REA fournis. Garde les relevés fermés pour la première recherche.

{{% expand title="Procédurier Ghidra — Importer le binaire et suivre un appel" %}}

1. Lance **Ghidra**. Si un projet d’analyse est fourni, ouvre-le avec **File → Open Project**. Sinon, choisis **File → New Project**, puis **Non-Shared Project**, et enregistre-le dans ton dossier de travail.
2. Dans un nouveau projet, utilise **File → Import File** et choisis `GameAssembly.so` d’Atelier de blocs IL2CPP. Confirme le format **ELF** détecté. Si tu as le fichier `GameAssembly.debug` apparié, place-le à côté du binaire avant l’import et note si les symboles sont visibles après l’analyse.
3. Double-clique sur le programme importé pour ouvrir **CodeBrowser**. Si Ghidra propose l’analyse automatique, accepte-la. La durée de cette étape se note à part. Si elle dépasse le temps prévu, garde le projet et poursuis l’exercice avec le relevé REA fourni.
4. Dans **Symbol Tree → Functions**, cherche un nom pertinent. Sélectionne une fonction pour la lire dans **Listing** et **Decompiler**. **Listing** affiche les instructions et leurs adresses. **Decompiler** propose du pseudocode pour aider à suivre les conditions.
5. Pour savoir d’où vient un appel, utilise les références `XREF` dans **Listing** ou l’option **Show References To** sur la fonction. Si REA donne une adresse par la suite, utilise **Navigation → Go To** pour retrouver l’instruction dans le même binaire. Note ce que tu as réellement retrouvé avant d’ouvrir le corrigé.

{{% /expand %}}

#### Tâches à réaliser

1. Ouvre `GameAssembly.so` dans Ghidra. Utilise le projet déjà analysé s’il est fourni. Sinon, importe le binaire Linux dans un projet local et démarre l’analyse automatique. Note le temps de préparation séparément. Si l’analyse ne termine pas dans le temps alloué, relève la dernière étape affichée et passe au relevé fourni.
2. Avec Ghidra, essaie de répondre à la même question que dans ILSpy : « Pourquoi puis-je retirer un bloc que j’ai posé, mais pas un bloc du décor ? » Donne-toi **10 minutes de recherche manuelle**. Cherche d’abord un appel lié à la souris ou au retrait d’un élément d’un ensemble. Suis ses références et relève ce que tu parviens à établir sur le chemin du clic droit. Note les symboles dont tu disposais et ton point d’arrêt si tu ne peux pas confirmer la règle.
3. Pose la même question à REA avec le même binaire et, si tu l’avais pour l’essai manuel, le même fichier de symboles. Demande une adresse et les instructions qui appuient chaque étape. Si le lecteur de métadonnées ou Ghidra bloque, ouvre le relevé fourni. Repère les deux retraits et le test entre eux. Explique lequel autorise le retrait et lequel libère la case.
4. Lance Atelier de blocs IL2CPP sans mod. Refais les deux essais de l’exercice 1 : retirer un bloc du décor, puis retirer un bloc posé et réutiliser la même case. Note ton résultat pour ce build.

**À remettre** — Pour Mono et IL2CPP, indique l’outil, le premier indice, le temps de recherche manuelle et la dernière conclusion établie. Explique une difficulté propre au binaire IL2CPP que tu as rencontrée. Précise si l’analyse a été interrompue ou si tu as utilisé le relevé. La durée d’un essai interrompu ne permet pas de calculer un gain de temps.

### Exercice 3 — Trouver où raccorder une demande de pose

**Objectif** — Séparer les contrôles liés au décor du changement d’état de la grille.

**Fichiers ou version à utiliser** — Build IL2CPP d’Atelier, symboles et relevé REA de la pose.

#### Tâches à réaliser

1. À partir du relevé de pose fourni, demande à REA de relier le clic gauche à l’ajout de la case.
2. Repère un contrôle physique et l’appel qui modifie la grille. Donne une adresse ou une instruction pour justifier chacun.
3. Imagine que le joueur vise le dessous d’une passerelle dans Polarité. Propose quelles vérifications doivent se faire dans Polarité avant l’envoi de la demande, et quelle décision doit revenir à Atelier.

**À remettre** — Un court schéma ou une liste qui suit la demande de pose, depuis le clic dans Polarité jusqu’à l’apparition du bloc après la réponse d’Atelier.

### Exercice 4 — Essayer le crossover sur les jeux précompilés

**Objectif** — Vérifier quelle action se déroule dans chaque processus.

**Fichiers ou version à utiliser** — Builds IL2CPP avec les deux mods installés. Relance les deux jeux avec les commandes de l’étape 3.

#### Tâches à réaliser

1. Dans Polarité, vise le sol ou le dessous d’une passerelle et pose un bloc avec le clic gauche. Vise ensuite une face de ce bloc pour poser un deuxième bloc dans la case adjacente.
2. Retire le deuxième bloc avec le clic droit. Repose-le au même endroit. Compare les demandes de pose et de retrait dans `meridian-atelier.log` et `meridian-polarite.log`.
3. Sous une passerelle, construis vers le bas en visant la face inférieure. Place-toi sous le deuxième bloc, inverse la gravité avec **Espace** et note si le bloc arrête le personnage. Garde le résultat réel si la pose ou l’appui échoue.
4. **Si tu as le temps**, arrête Atelier avec **Ctrl+C** dans son terminal. Tente une nouvelle pose depuis Polarité. Note le message obtenu et explique ce qu’il montre sur le rôle du deuxième processus.

![Une pose acceptée dans Polarité 3D avec le mod IL2CPP](../../../../images/meridien/pose-il2cpp.png)

*Résultat attendu après une pose. Le message « Atelier a accepté la pose » apparaît dans Polarité.*

**Piste pour les journaux** — Depuis le dossier de travail, complète le filtre ci-dessous pour retrouver les décisions d’Atelier, puis compare les coordonnées de deux lignes successives.

```bash
grep -E 'À_COMPLÉTER' AtelierBlocs/meridian-atelier.log
```

#### Désinstallation

Après l’exercice, ferme les deux jeux. Depuis le dossier de travail, lance les scripts de désinstallation avec les mêmes chemins qu’à l’installation.

```bash
./Meridian-AtelierBlocs-Linux-IL2CPP/uninstall.sh "$PWD/AtelierBlocs"
./Meridian-Polarite3D-Linux-IL2CPP/uninstall.sh "$PWD/Polarite3D"
```

**À remettre** — Deux lignes de journal, une pour la pose et une pour le retrait, ainsi qu’une phrase expliquant quel processus accepte ou refuse la pose. Ajoute une capture de l’empilement ou de l’appui en gravité inversée.

## Récapitulatif des commandes

| Action | Commande |
|---|---|
| Lancer Atelier en arrière-plan sans fenêtre | `./run_meridian.sh -batchmode -nographics` dans le dossier d’Atelier |
| Ouvrir Polarité | `./run_meridian.sh` dans le dossier de Polarité |
| Vérifier si Atelier écoute | `ss -ltn 'sport = :47831'` |
| Suivre les décisions du serveur | `tail -f AtelierBlocs/meridian-atelier.log` depuis le dossier de travail |

## Corrigé

{{% expand title="Exercice 1 — Vérifier la règle Mono" %}}

Le traitement du clic droit rejoint `BlockGrid.TryRemove`. Dans ILSpy, on peut suivre les appels de `BlockWorkshop.Update` jusqu’à cette méthode. `TryRemove` retire d’abord la case de `placed` et retire ensuite la case de `occupied` seulement si la première opération réussit. Le décor reste en place, tandis qu’un bloc posé peut disparaître et libérer sa case.

{{% /expand %}}

{{% expand title="Exercice 2 — Lire le chemin natif" %}}

Lors des essais du projet, REA a reconnu la version 108 des métadonnées sans décoder les tables de types et de méthodes. Les symboles appariés ont aidé à localiser les fonctions. La pose ajoute la case à l’ensemble situé à `+0x10` et l’ajoute sous condition à celui de `+0x18`. Lors du clic droit, un retrait de `+0x18` doit réussir avant le retrait de `+0x10`. Ce deuxième appel, à `0x18a086d` dans ce build, libère la case occupée. La séquence est intégrée à `Update` sur ce chemin, même si une méthode de retrait isolée existe aussi.

{{% /expand %}}

{{% expand title="Exercice 3 — Répartir la validation de la pose" %}}

Dans le build étudié, `Update` appelle `K41_M04` à `0x18a0bf7` pour enregistrer la case. Le rayon, le chevauchement avec le joueur et les collisions avec le décor dépendent du monde où le joueur agit. Dans le crossover, Polarité choisit la case à partir de la face visée et vérifie son propre monde. Atelier vérifie que la case est libre dans la grille commune et accepte ou refuse la demande. Après une réponse positive, Polarité crée le bloc et son collider.

{{% /expand %}}

{{% expand title="Exercice 4 — Vérifier la communication" %}}

Un filtre possible pour relever les décisions est `grep -E 'OK PLACE|OK REMOVE|ERR OCCUPIED' AtelierBlocs/meridian-atelier.log`.

Polarité fait le ciblage et les vérifications physiques locales. Atelier décide si la case peut être occupée ou libérée. Pour une pose et un retrait réussis, son journal indique respectivement `OK PLACE` et `OK REMOVE`. Une nouvelle pose à la même coordonnée après le retrait montre que la case a été libérée. La normale de la face visée explique le décalage d’une case lors de l’empilement. Si Atelier est arrêté, Polarité ne reçoit plus d’accord et signale son indisponibilité. Pour l’essai d’appui, compare ce que tu as observé avec le journal de détection d’appui. Les essais de développement ont confirmé l’appui sur le deuxième bloc en gravité inversée.

{{% /expand %}}
