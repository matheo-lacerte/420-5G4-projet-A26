+++
title = "Veille technologique"
weight = 1
+++

## Recherche ciblée sur REA

- Outil : Codex
- Modèle : GPT-6.2 Sol (version de build non affichée)
- Mode : conversation avec recherche Web

### Requête exacte

> *Quelles preuves REA peut-il fournir pour expliquer le comportement d’une mécanique dans un jeu compilé, et quelles conclusions dois-je vérifier moi-même ?*

{{% expand title="Réponse intégrale de l’IA" %}}

**REA peut te montrer les indices qui appuient une explication. C’est en jouant et en faisant des essais contrôlés que tu vérifies si cette explication prédit vraiment le comportement du jeu.**

### Ce que REA peut fournir

Selon le format du jeu et les outils d’analyse disponibles, REA peut relever des **noms de méthodes, des chaînes de texte, des constantes et des instructions**. Pour certains exécutables natifs, il peut aussi produire du **pseudocode** et relever **quelles fonctions s’appellent entre elles**. Dans un jeu compilé en .NET, les métadonnées et les instructions intermédiaires peuvent déjà donner des pistes. Demande à l’agent de rattacher chaque affirmation à un indice précis, par exemple au fichier, à la méthode et à l’instruction qu’il a examinés. [Documentation de REA](https://github.com/morluto/rea)

### Ce que tu dois vérifier toi-même

| Si l’agent affirme… | Comment le vérifier |
|---|---|
| « Cette routine contrôle l’inversion de gravité. » | Vérifie que l’indice concerne le mouvement du personnage. Une routine liée au même événement pourrait seulement retourner la caméra ou jouer un son. |
| « L’inversion fonctionne uniquement au sol. » | Essaie de l’activer au sol, en plein saut et pendant une chute. Note ce qui se produit dans chaque cas. |
| « Le comportement a été reproduit dans le deuxième jeu. » | Rejoue les mêmes situations dans les deux jeux et compare les résultats. Une animation similaire peut cacher des règles différentes, par exemple lors d’une collision au plafond. |

Cette réponse repose sur la documentation de REA. **Aucun jeu n’a été analysé dans cette recherche.**

{{% /expand %}}

### Mon analyse de la réponse

Je retiens que REA peut m’aider à trouver où chercher dans le code d’un jeu et à expliquer ce que j’y trouve. La réponse donne un exemple, mais aucun jeu n’a été analysé, donc je ne sais pas encore si REA pourra retrouver la règle que je cherche. Dans mon atelier, je voudrais prendre une affirmation précise de l’IA et la vérifier en jouant. Ça me permettrait de voir si les indices qu’elle donne suffisent pour comprendre la mécanique avant de la reproduire dans un autre jeu.

## Audit des citations et comparaison des démarches

La documentation générale confirme la prise en charge des assemblages .NET. Le guide détaillé précise ce que REA peut en extraire, dont les signatures et les instructions CIL, et limite cette méthode aux assemblages compatibles. Pour IL2CPP, la documentation décrit une inspection distincte des métadonnées. [Guide .NET de REA](https://github.com/morluto/rea/blob/main/docs/guides/managed/managed-code-analysis.md) · [Guide IL2CPP de REA](https://github.com/morluto/rea/blob/main/docs/il2cpp-metadata.md)

REA m’a orienté vers les méthodes à vérifier. Dans ILSpy, le C# reconstruit de `CanInvert` et `HasSupport` m’a permis de lire directement la règle d’inversion de la version Mono. Sur ce cas simple, je n’ai pas mesuré de gain de temps.

## Validation en jeu — Atelier de blocs

J’ai fourni à REA le fichier compilé `Assembly-CSharp.dll` de la version Linux d’*Atelier de blocs*. Je lui ai demandé dans quelles conditions le jeu permet de poser ou de retirer un bloc, et quelles instructions CIL appuient sa réponse.

### Question posée à l’IA

> Quelles conditions permettent de poser ou de retirer un bloc ? Cite les méthodes et les instructions qui soutiennent ta réponse, puis indique ce que je dois vérifier en jeu.

{{% expand title="Réponse intégrale de l’IA — Atelier de blocs" %}}

### Vérification de REA

Oui, **REA fonctionne** : il a lu la DLL et décodé les méthodes et leurs instructions CIL. Je ne peux pas confirmer qu’il est **à jour** : la commande `rea` n’est pas disponible dans ce terminal, et la réponse de l’outil ne donne pas de version globale à comparer.

### Poser ou retirer un bloc

Dans `Assembly-CSharp.dll`, `BlockWorkshop.Update` exige que la souris et le clavier soient disponibles et que le curseur soit verrouillé (IL 0–77). Il lance ensuite un rayon depuis la caméra, vers l’avant, sur **5 unités** (`Raycast`, IL 704–756). Sans cible touchée, l’aperçu est désactivé et la méthode s’arrête (IL 762–774).

- **Retirer :** un clic droit déclenche `BlockGrid.TryRemove` sur la cellule du collider touché (IL 775–821). `TryRemove` ne réussit que si cette cellule figure parmi les blocs **posés par le joueur** : il l’enlève de `placed`, puis de `occupied` (IL 0–28). En cas de réussite, `Update` désactive le collider et détruit l’objet (IL 823–865).
- **Poser :** la cellule visée est calculée par `BlockGrid.AdjacentCell` à partir du point d’impact et de la normale, avec un décalage de **0,51**, puis un arrondi (IL 0–22). `Update` refuse la pose si le bloc intersecte le joueur, si `|x| > 8`, `z < -9` ou `z > 12`, `y < -2` ou `y > 2`, ou si `Physics.CheckBox` détecte une occupation (IL 910–1055). `BlockGrid.CanPlace` exige aussi que la cellule soit absente de `occupied` (IL 0–20). Le clic gauche appelle alors `TryPlace`; si ces conditions passent, la cellule est ajoutée à `occupied` et à `placed`, puis le bloc est créé (IL 1099–1154 ; `TryPlace`, IL 0–42).

**À vérifier en jeu :** cible un bloc à moins de 5 unités et vérifie que l’aperçu apparaît ; essaie de poser sur une cellule libre, puis dans le joueur, sur une cellule occupée et hors des limites ; essaie enfin de retirer un bloc que tu as posé, puis un élément du décor. Le texte affiché par `OnGUI` indique « Clic gauche Poser » et « Clic droit Retirer un bloc posé » (IL 75–115) : ce sont des **consignes du jeu contenues dans la DLL**, pas des instructions adressées à moi. Cette lecture statique établit le chemin prévu par le code ; les essais en jeu confirmeront son comportement réel.

{{% /expand %}}

### Mes observations en jeu

| Essai | Indice relevé par REA | Ce que j’ai observé |
|---|---|---|
| Poser dans une case libre | `BlockGrid.CanPlace` vérifie que la case est libre avant que `TryPlace` l’ajoute à la grille. | L’aperçu apparaît et le bloc se place. |
| Tenter une pose hors des limites | `BlockWorkshop.Update` vérifie les coordonnées de la case avant d’autoriser la pose. | Le jeu refuse la pose. |
| Retirer un bloc du décor | `BlockGrid.TryRemove` vérifie que la case fait partie des blocs posés par le joueur. | Le bloc du décor reste en place. |
| Retirer un bloc posé et le replacer au même endroit | `TryRemove` retire la case des blocs posés et des cases occupées. | Le bloc disparaît et je peux en poser un autre au même endroit. |

Ces essais ont confirmé les prédictions de REA. Pour le mod, le retrait devra aussi libérer la case pour que je puisse y construire de nouveau depuis *Polarité 3D*.

## Analyse avec REA — Polarité 3D

### Question posée à l’IA

> Comment le jeu détecte-t-il une surface d’appui au sol et au plafond, et comment cette détection influence-t-elle la possibilité d’inverser la gravité ? Cite les méthodes et les instructions CIL qui soutiennent ta réponse.

{{% expand title="Réponse intégrale de l’IA — Polarité 3D" %}}

Dans `Assembly-CSharp.dll`, **l’appui est recherché dans le sens de la gravité actuelle**. Ce constat vient d’une lecture statique des instructions CIL avec REA ; le jeu n’a pas été exécuté.

`Polarite3D.HasSupport` (`0x06000007`) appelle `Physics.SphereCast` et renvoie directement son résultat (IL 93–101). Le lancer part de la position du joueur, prend un rayon égal à `player.radius × 0,82`, et se dirige selon `Vector3.up × gravity` (IL 0–50). Sa portée vaut `player.height × 0,5 − player.radius × 0,82 + 0,12` ; l’appel utilise le masque de couches `-5` (IL 52–101). La méthode cherche donc une surface proche **sous** le joueur quand `gravity = -1`, et **au-dessus** quand `gravity = +1`. Elle ne vérifie pas séparément la normale de la surface touchée.

`Polarite3D.CanInvert` (`0x06000006`) refuse l’inversion tant que `Time.time < flipTime` (IL 0–11, 20–21). Une fois ce délai passé, elle renvoie le résultat de `HasSupport` (IL 13–19). Dans `Polarite3D.Update` (`0x06000005`), un nouvel appui sur **Espace** appelle `CanInvert` (IL 523–542). Si celui-ci réussit, `Update` inverse le signe de `gravity`, remet la vitesse verticale à zéro et fixe `flipTime` à `Time.time + 0,65` seconde (IL 544–580).

En jeu, cela signifie qu’il faut une surface détectée du côté vers lequel la gravité attire déjà le joueur, puis attendre la fin du délai avant de pouvoir inverser à nouveau. Le CIL établit cette règle prévue par le code ; le comportement des collisions reste à confirmer en jouant.

### Source et méthode

- DLL analysée : `Polarite3D_Data/Managed/Assembly-CSharp.dll` (Linux Mono)
- SHA-256 : `8ccfafc9cf6920efbbb5c1978300daeef63334fec7b1a7cddda89b141bdf0345`
- Analyse : REA, inspection statique des métadonnées et instructions CIL.

{{% /expand %}}

### Mes observations en jeu

Quand il n’y a aucune surface dans le sens de la gravité, je tombe dans le vide. Quand j’atteins une surface, au sol ou au plafond, je peux m’y appuyer et inverser la gravité de nouveau. Ça confirme la prédiction de REA sur le rôle de l’appui.

Pour le mod, je pourrai vérifier si un bloc posé sous une passerelle sert lui aussi d’appui et permet une nouvelle inversion.

## Deuxième expérience — IL2CPP et noms brouillés

Les essais précédents portaient sur les versions Mono. Dans ILSpy, j’ai pu lire le C# reconstruit de `CanInvert` et `HasSupport` et retrouver directement la règle. Ce cas me sert de référence pour voir ce que REA peut apporter quand le code pertinent est plus difficile à repérer.

J’ai préparé des copies Linux des deux jeux avec IL2CPP et renommé certaines classes et méthodes. Unity traduit le code managé en C++ avant de le compiler en code natif. Pour chaque jeu, les deux fichiers à examiner sont `GameAssembly.so` pour le code natif et `global-metadata.dat` pour les métadonnées. [Documentation Unity sur IL2CPP](https://docs.unity3d.com/6000.0/Documentation/Manual/il2cpp-introduction.html)

Le guide .NET utilisé pour Mono couvre la lecture du CIL. REA propose aussi une inspection des métadonnées IL2CPP et, pour les formats pris en charge, peut associer des méthodes à leurs adresses dans le binaire. J’ai testé cette méthode sur les deux builds avant de reprendre l’analyse avec les symboles de débogage. [Guide REA sur les métadonnées IL2CPP](https://github.com/morluto/rea/blob/main/docs/il2cpp-metadata.md)

### Premier essai — Analyse des binaires seuls

{{% expand title="Analyse IL2CPP — Reprendre les deux questions de départ" %}}

**Extrait du prompt**

> Analyse avec REA les fichiers compilés des deux jeux Unity Linux que je joins. Ils ont été compilés avec IL2CPP et certains noms internes ont été brouillés.
>
> **Atelier de blocs** — Quelles conditions permettent de poser ou de retirer un bloc ? Explique comment le jeu choisit la case, vérifie qu’elle est libre, décide si le bloc peut être retiré et libère la case après le retrait.
>
> **Polarité 3D** — Comment le jeu détecte-t-il une surface d’appui au sol et au plafond ? Comment cette détection influence-t-elle la possibilité d’inverser la gravité ?

**Extrait de la réponse**

> Les seules adresses natives établies ici concernent le **runtime IL2CPP**, pas les méthodes de gameplay. Je ne peux donc pas citer honnêtement d’instructions natives qui prouveraient les deux comportements demandés.

REA a reconnu la version 108 des métadonnées des deux jeux. Les tables de méthodes sont restées illisibles et les règles proposées provenaient de l’analyse Mono.

{{% /expand %}}

{{% expand title="Relance de Ghidra — Isoler le délai d’analyse" %}}

**Extrait du prompt**

> Reprends l’analyse Ghidra sur **un seul fichier**, le `GameAssembly.so` d’Atelier de blocs. Je veux vérifier si le timeout précédent se reproduit maintenant que la tâche gourmande sur mon ordinateur est terminée.

**Extrait de la réponse**

> **Le timeout se reproduit.** La requête REA a duré **422,5 secondes** (environ 7 min 2 s). Ghidra 12.2 a démarré et importé `GameAssembly.so` ; la dernière étape confirmée par son journal est **« ANALYZING all memory and code »**. L’analyse initiale n’a pas terminé.

REA a atteint la limite de démarrage de 420 secondes et le projet temporaire a été supprimé.

{{% /expand %}}

REA a reconnu la version 108 de `global-metadata.dat` dans les deux jeux. Son lecteur n’a pas décodé les tables de types et de méthodes de ces builds. L’export `il2cpp_init` renseignait sur le runtime. Les tentatives avec Ghidra ont expiré pendant l’analyse automatique. À ce stade, les règles proposées reposaient sur l’essai Mono.

### Deuxième essai — Retrait dans Atelier de blocs

{{% expand title="Prompt et réponse — Retrait" %}}

**Extrait du prompt sur le retrait**

> Reprends **Atelier de blocs IL2CPP** avec une seule question : **où le jeu libère-t-il une case après le retrait d’un bloc posé par le joueur ?** C’est le point que je veux retrouver pour le crossover.

**Réponse résumée**

REA a apparié `GameAssembly.debug` au binaire et repéré à `0x18a086d` l’appel qui enlève la case de l’ensemble des cases occupées. Le chemin de clic droit dans `Update` intègre cette logique directement. Mon essai en jeu a confirmé la réutilisation de la case et la protection du décor.

{{% /expand %}}

Avec le fichier `GameAssembly.debug` associé au binaire, REA a retrouvé deux appels de retrait directement dans la méthode exécutée à chaque image. Le premier vérifie et retire l’entrée des blocs posés par le joueur. Le second, à l’adresse `0x18a086d` dans l’image de `GameAssembly.so`, retire la case de l’ensemble des cases occupées. Cette logique est intégrée directement au chemin du clic droit. Pour le mod, surveiller seulement l’entrée de la méthode de retrait pourrait donc manquer cette action. La lecture des métadonnées IL2CPP v108 reste bloquée.

**Mes observations en jeu.** Dans la version IL2CPP, j’ai posé un bloc, je l’ai retiré et j’ai pu en poser un autre dans la même case. Quand j’ai essayé de retirer un bloc du décor, il est resté en place. Ces essais confirment le comportement prédit. L’adresse du retrait vient de l’analyse du binaire avec les symboles de débogage.

### Raccordement de la pose pour le crossover

{{% expand title="Prompt et réponse — Pose" %}}

**Extrait du prompt sur la pose**

> Dans **Atelier de blocs IL2CPP**, retrouve le chemin de **pose d’un bloc**, du clic gauche jusqu’au moment où la case est marquée comme occupée et où le bloc apparaît. Réutilise le `GameAssembly.so` et le `GameAssembly.debug` que tu as déjà appariés.

**Réponse résumée**

REA a repéré un appel réel à `K41_M04` à `0x18a0bf7`. Les vérifications physiques précèdent cet appel. Le crossover peut donc faire ces vérifications dans Polarité et demander à Atelier de valider l’occupation de la case avant d’afficher le bloc.

{{% /expand %}}

Dans le build IL2CPP d’Atelier de blocs, REA a repéré à `0x18a0bf7` un appel qui enregistre la case dans la grille. Le calcul de la case et les vérifications liées à la caméra, au joueur et au décor se trouvent avant l’appel. Dans le mod, Polarité 3D effectue les vérifications physiques dans Méridien. Atelier de blocs valide la case dans sa grille. Après confirmation, Polarité affiche le bloc avec une collision.

### Du prototype au mod installable

{{% expand title="Demandes et résultats — Prototype et mods Mono" %}}

| Demande à l’agent de code, résumée | Réponse et résultat, résumés |
|---|---|
| Faire communiquer deux copies des jeux. Polarité envoie les demandes de pose et de retrait à Atelier, qui tourne en arrière-plan. Vérifier que le bloc peut servir d’appui. | Les deux exécutables recompilés ont coopéré par TCP local. Les journaux ont confirmé la pose, le refus d’une case occupée, l’appui, le retrait et la réutilisation. |
| Livrer deux mods séparés sur les builds Linux Mono déjà compilés. Vérifier les empreintes, le fonctionnement et la désinstallation. | Deux paquets BepInEx ont été livrés et testés. Les exécutables et les DLL du jeu ont gardé leurs empreintes. |

{{% /expand %}}

Le prototype a d’abord relié deux copies Unity recompilées en Mono. Polarité 3D envoyait les demandes par TCP local et Atelier de blocs décidait de la pose et du retrait en arrière-plan. Les essais ont confirmé la pose, le refus d’une case occupée, l’appui en gravité inversée, le retrait et la réutilisation de la case. Polarité signalait aussi l’indisponibilité d’Atelier après son arrêt.

SkyCraft suit le principe des deux processus avec une seule fenêtre. Son plugin SKSE et son mod Fabric sont chargés par les jeux existants. Pour reproduire cette approche, j’ai ensuite testé deux plugins BepInEx sur les builds Mono d’origine. Les empreintes des exécutables et des DLL étaient identiques avant l’installation, pendant l’essai et après désinstallation. [SkyCraft](https://github.com/chasmlol/SkyCraft#skycraft) · [BepInEx pour Unity Mono](https://docs.bepinex.dev/master/articles/user_guide/installation/unity_mono.html?tabs=tabid-linux)

## Portage du crossover sur les builds IL2CPP

{{% expand title="Demande et résultat — Mod IL2CPP" %}}

| Demande à l’agent de code, résumée | Réponse et résultat, résumés |
|---|---|
| Porter le mod vers Linux IL2CPP et permettre de placer un bloc contre la face d’un autre. Refaire les essais sur les builds de référence. | Le premier chargement avec BepInEx IL2CPP a échoué sur les métadonnées v108. Deux plugins natifs ont ensuite été livrés. Les paquets finaux ont confirmé l’empilement et le retrait. L’appui sur le deuxième bloc a été vérifié sur une copie de développement. |

{{% /expand %}}

Le crossover est livré en deux mods installables sur les builds Linux x64 IL2CPP aux noms brouillés. Les empreintes SHA-256 des exécutables, de `GameAssembly.so` et de `global-metadata.dat` sont restées identiques après l’installation. Après désinstallation et retrait des journaux générés, les copies étaient identiques aux builds de référence.

| Version testée | Résultat |
|---|---|
| Paquets finaux installés | Depuis Polarité 3D, la pose d’un premier bloc et l’empilement sur sa face supérieure ont réussi. Atelier de blocs a confirmé le refus d’une demande sur une case occupée, le retrait du second bloc et la réutilisation de sa case. |
| Copies de développement | La pose sur une face latérale et la pose par-dessous ont réussi. En gravité inversée, la détection d’appui d’origine a reconnu le deuxième bloc (`originalM07=True`). |

L’analyse REA du binaire IL2CPP avait repéré le changement d’état de la grille lors de la pose et du retrait. Le portage applique ce raccordement sur les builds précompilés. L’appui sur le deuxième bloc reste à reproduire avec les paquets finaux.

Les blocs apparaissent magenta et le contrôle local des collisions avec le décor ne vérifie pas tout le volume du bloc. Un redémarrage de Polarité seul ne resynchronise pas ses blocs. Deux lancements de développement ont échoué avec `Exclusion ranges overlap` et `SIGABRT (6)`. Le lancement suivant et l’essai des paquets ont réussi.

## Pourquoi l’analyse manuelle est plus difficile sur IL2CPP

Dans la version Mono, j’ai ouvert la DLL dans ILSpy et trouvé des méthodes aux noms descriptifs comme `CanInvert` et `HasSupport`. Le C# reconstruit montrait directement la condition d’inversion. Dans les builds Linux IL2CPP étudiés, la logique du jeu se trouve sous forme d’instructions machine dans `GameAssembly.so`. Un outil comme Ghidra peut générer du pseudocode à partir de ces instructions. Il faut encore interpréter les fonctions, les appels et les données manipulées.

J’ai aussi brouillé les noms avant la compilation. Le fichier de symboles `GameAssembly.debug` aide à situer une fonction comme `K41_M02`, mais ce nom ne révèle plus son rôle. Au premier essai, le binaire seul donnait peu de repères. REA a reconnu la version 108 des métadonnées sans décoder les tables, et l’analyse automatique avec Ghidra a expiré. L’appariement du fichier de symboles a fourni des adresses à examiner lors du deuxième essai.

### Exemple — Retrouver le code qui libère une case

Dans Mono, le code distingue les cases `placed` et `occupied` par leur nom. Dans le build IL2CPP, les instructions examinées désignent ces ensembles par leur position dans la grille, `+0x18` et `+0x10`. Avec Ghidra et les mêmes symboles que REA, voici ce qu’il faudrait établir manuellement.

| Indice dans le binaire | Raisonnement nécessaire |
|---|---|
| Le chemin de placement ajoute la case à `+0x10` et l’ajoute à `+0x18` seulement sous une condition. | Comparer les deux ajouts pour déduire lequel garde toutes les cases occupées et lequel suit les blocs retirables. |
| Le chemin du clic droit tente d’abord le retrait dans `+0x18`. S’il réussit, un deuxième appel à `0x18a086d` retire la case de `+0x10`. | Suivre le test entre les appels pour comprendre pourquoi un bloc du décor reste en place et pourquoi la case d’un bloc posé redevient libre. |
| La logique existe dans `K41_M02` et est intégrée directement dans `Update` pour le clic droit. | Examiner le chemin réellement exécuté en jeu. La présence de la méthode isolée ne suffit pas pour conclure que le clic droit l’appelle. |

REA a rassemblé les adresses, les instructions et les appels qui soutiennent cette interprétation. J’ai ensuite vérifié en jeu que le décor reste en place et qu’une case libérée peut être réutilisée. Une personne peut retrouver les mêmes indices dans Ghidra. La difficulté vient du nombre de recoupements nécessaires pour relier le clic, les deux ensembles et le comportement visible. Je n’ai pas chronométré une analyse humaine avec les mêmes fichiers, donc le gain de temps reste à mesurer.

## Source pivot

Ma source pivot est le guide d’analyse .NET de REA. C’est celui qui relie le mieux ma question à ce que j’ai fait en pratique. Il explique comment identifier une DLL, lire les signatures et le CIL des méthodes, et reconnaître les limites de l’analyse. C’est la démarche que j’ai utilisée pour étudier la pose de blocs et l’appui du joueur. [Guide d’analyse .NET de REA](https://github.com/morluto/rea/blob/main/docs/guides/managed/managed-code-analysis.md)

## Sources primaires retenues pour les notes de cours

- **Guide d’analyse .NET de REA.** Je le retiens pour expliquer la démarche d’inspection et les preuves que l’outil peut fournir à partir d’un fichier compilé. [Guide de REA](https://github.com/morluto/rea/blob/main/docs/guides/managed/managed-code-analysis.md)
- **Norme ECMA-335.** Je retiens les parties II et III pour vérifier le sens des métadonnées et des instructions CIL citées par l’IA. [Spécification ECMA-335](https://ecma-international.org/publications-and-standards/standards/ecma-335/)
- **Dépôt original de SkyCraft.** Je le retiens comme exemple de crossover. Son auteur décrit quelles mécaniques restent dans chaque jeu et comment les deux jeux tournent ensemble. [Dépôt de SkyCraft](https://github.com/chasmlol/SkyCraft#skycraft)

## Sources communautaires à suivre

- **Tickets GitHub de REA.** Pour suivre les problèmes signalés et les limites rencontrées par les utilisateurs de l’outil. [Tickets de REA](https://github.com/morluto/rea/issues)
- **Tickets GitHub de SkyCraft.** Pour suivre les retours sur la compatibilité et les problèmes qui apparaissent quand deux jeux tournent ensemble. [Tickets de SkyCraft](https://github.com/chasmlol/SkyCraft/issues)
- **Communauté r/ReverseEngineering.** Pour repérer des outils et des retours de pratique à vérifier ensuite auprès de leurs auteurs. [r/ReverseEngineering](https://www.reddit.com/r/ReverseEngineering/)
