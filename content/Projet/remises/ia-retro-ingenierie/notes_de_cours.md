+++
title = "Notes de cours"
weight = 2
+++

## Rétro-ingénierie de jeux vidéo avec REA

Imagine que tu joues à un jeu où tu peux marcher au plafond. Tu veux y ajouter une mécanique provenant d’un deuxième jeu, par exemple la pose de blocs. Pour savoir comment faire fonctionner les deux ensemble, tu dois comprendre ce que chaque jeu fait déjà. Comment le deuxième jeu décide-t-il qu’un bloc peut être posé? Comment le premier reconnaît-il une surface sur laquelle le joueur peut prendre appui? Avec les fichiers compilés en main, ces questions deviennent un problème de rétro-ingénierie.

La rétro-ingénierie consiste à partir d’un système existant pour comprendre sa structure et son comportement. En programmation, on part souvent d’un besoin pour écrire une solution. Ici, on part de la solution compilée et on remonte vers les règles qui expliquent ce qu’on observe. Ça peut servir à comprendre un ancien logiciel, à vérifier un format de fichier ou à trouver un point d’intégration entre deux programmes.

SkyCraft a inspiré l’exercice. Ce projet fait coopérer Skyrim et Minecraft. Skyrim affiche son monde, tandis que Minecraft tourne en arrière-plan et fournit entre autres la logique des blocs et du déplacement. Un plugin SKSE et un mod Fabric échangent des données entre les deux processus. Le joueur reste dans la fenêtre de Skyrim. [Dépôt original de SkyCraft](https://github.com/chasmlol/SkyCraft#skycraft)

{{< figure src="../../../../images/meridien/skycraft-retouche.png" alt="Personnage et interface Minecraft dans le décor enneigé de Skyrim" width="520" link="../../../../images/meridien/skycraft-zoom.html" >}}

*SkyCraft en jeu. Capture agrandie et retouchée par IA.* [Capture originale](../../../../images/meridien/skycraft.png)

Le projet Méridien reprend ce principe avec deux petits jeux Unity. *Polarité 3D* fournit le monde, la caméra et la gravité inversée. *Atelier de blocs* gère une grille de construction. Pour comprendre ce qui peut passer d’un jeu à l’autre, on va commencer par regarder ce que Unity produit quand il compile leur code.

## De C# au jeu compilé

### Mono, les métadonnées et le CIL

Dans les builds Unity Mono utilisés ici, une grande partie du code des deux jeux se trouve dans un assemblage nommé `Assembly-CSharp.dll`. Cet assemblage contient des métadonnées et du CIL. Les métadonnées décrivent notamment les types, les champs et les méthodes. La signature d’une méthode permet de voir les types de ses paramètres et le type de la valeur qu’elle renvoie. Le CIL, ou *Common Intermediate Language*, représente les instructions de son corps.

Imaginons qu’une condition C# retourne `false` si un délai est encore actif, puis appelle une méthode de détection d’appui une fois le délai écoulé. Pour suivre la même logique dans le CIL, il faut repérer les instructions qui chargent les valeurs, la comparaison, le branchement et l’appel. Une instruction comme `call` indique qu’une méthode est appelée. Le branchement permet de voir si cet appel se produit dans tous les cas ou seulement après une certaine vérification. La norme ECMA-335 décrit le format des métadonnées et le sens des instructions. [Norme ECMA-335, parties II et III](https://ecma-international.org/publications-and-standards/standards/ecma-335/)

Un décompilateur comme ILSpy peut lire l’assemblage et présenter du C# reconstruit. Cette présentation rend le code beaucoup plus facile à parcourir. Les commentaires et certains noms de variables locales du projet d’origine peuvent manquer. Avec les métadonnées et les instructions de l’assemblage, l’outil peut quand même reconstruire une structure qui explique le comportement de la méthode.

### IL2CPP et le code natif

Avec IL2CPP, Unity passe par du C++ et produit du code machine pour la plateforme ciblée. Dans les versions Linux étudiées, le code natif est dans `GameAssembly.so`, et les métadonnées IL2CPP sont dans `global-metadata.dat`. Pour examiner cette version, on peut utiliser un outil d’analyse de code natif comme Ghidra. Il montre les instructions machine et peut générer un pseudocode qui aide à suivre les traitements. [Documentation Unity sur IL2CPP](https://docs.unity3d.com/6000.0/Documentation/Manual/il2cpp-introduction.html)

Dans notre expérience, certains noms ont aussi été brouillés avant la compilation. Un nom descriptif comme `TryRemove` donne immédiatement une piste. Un nom comme `K41_M02` identifie une fonction, mais il faut chercher ailleurs pour comprendre son rôle. Les symboles de débogage associés au build ont aidé à localiser des fonctions. Pour déterminer ce qu’elles faisaient, il restait à examiner les appels, les conditions et les données manipulées.

La compilation native peut aussi modifier la structure des appels. Le compilateur peut intégrer le corps d’une fonction directement dans le code de la fonction qui devait l’appeler. Cette optimisation, appelée *inlining*, est importante pour le modding. Si tu veux observer un événement en surveillant une fonction précise, il faut vérifier que le chemin qui t’intéresse passe encore par un appel à cette fonction.

## Utiliser REA pour établir une preuve

REA, ou *Reverse Engineer Anything*, donne à un agent de codage accès à des outils d’inspection de logiciels. Dans ce projet, on s’en est servi pour examiner des assemblages .NET et des binaires natifs. L’intérêt pour l’analyse vient des éléments qu’on peut vérifier soi-même, comme les noms de méthodes, les offsets, les appels et les instructions. [Guide d’analyse .NET de REA](https://github.com/morluto/rea/blob/main/docs/guides/managed/managed-code-analysis.md)

Une bonne question porte sur un comportement assez précis pour qu’on puisse chercher sa trace. « Est-ce que le jeu est facile à modifier? » donne peu de direction. « Où la case redevient-elle libre après un clic droit sur un bloc posé? » donne un événement à retrouver, un état à vérifier et une façon de tester la réponse.

L’analyse statique consiste à examiner les fichiers sans exécuter le programme analysé. Prenons l’exemple de *Polarité 3D*. Dans la version Mono, REA a relié `CanInvert` à `HasSupport`. La première méthode vérifie le délai et appelle la seconde quand ce délai est écoulé. La détection d’appui utilise un `Physics.SphereCast` dirigé selon la gravité courante. Le jeu cherche donc une surface en dessous quand la gravité attire vers le sol et au-dessus quand elle attire vers le plafond. En ouvrant les mêmes méthodes dans ILSpy, on peut retrouver cette règle directement dans le C# reconstruit.

Ce cas montre aussi quand l’IA apporte peu. Avec deux noms clairs et une condition courte dans ILSpy, la vérification manuelle prend peu d’effort. REA devient surtout intéressant quand il faut partir d’un événement et retrouver plusieurs morceaux de code qui, ensemble, expliquent le résultat. L’exemple du retrait en IL2CPP permet de voir cette différence.

## Pourquoi l’analyse manuelle est plus difficile sur IL2CPP

Dans la version Mono, j’ai ouvert la DLL dans ILSpy et trouvé des méthodes aux noms descriptifs comme `CanInvert` et `HasSupport`. Le C# reconstruit montrait directement la condition d’inversion. Dans les builds Linux IL2CPP étudiés, la logique du jeu se trouve sous forme d’instructions machine dans `GameAssembly.so`. Un outil comme Ghidra peut générer du pseudocode à partir de ces instructions. Il faut encore interpréter les fonctions, les appels et les données manipulées.

J’ai aussi brouillé les noms avant la compilation. Le fichier de symboles `GameAssembly.debug` aide à situer une fonction comme `K41_M02`, mais ce nom ne révèle plus son rôle. Au premier essai, le binaire seul donnait peu de repères. REA a reconnu la version 108 des métadonnées sans décoder les tables, et l’analyse automatique avec Ghidra a expiré. L’appariement du fichier de symboles a fourni des adresses à examiner lors du deuxième essai.

[![Ghidra ouvert sur GameAssembly.so, avec l’arbre des fonctions à gauche, les instructions natives au centre et le pseudocode à droite](../../../../images/meridien/ghidra-il2cpp.png)](../../../../images/meridien/ghidra-il2cpp.png)

*Dans cette capture, Ghidra affiche un nom généré à partir de l’adresse, `FUN_0194cb29`, et des paramètres génériques comme `param_1`. Pour déterminer si une fonction intervient dans le gameplay, il faut suivre ses références et interpréter ce qu’elle lit ou modifie. Clique sur l’image pour la voir en pleine résolution.*

### Exemple — Retrouver le code qui libère une case

Dans Mono, le code distingue les cases `placed` et `occupied` par leur nom. Dans le build IL2CPP, les instructions examinées désignent ces ensembles par leur position dans la grille, `+0x18` et `+0x10`. Avec Ghidra et les mêmes symboles que REA, voici ce qu’il faudrait établir manuellement.

| Indice dans le binaire | Raisonnement nécessaire |
|---|---|
| Le chemin de placement ajoute la case à `+0x10` et l’ajoute à `+0x18` seulement sous une condition. | Comparer les deux ajouts pour déduire lequel garde toutes les cases occupées et lequel suit les blocs retirables. |
| Le chemin du clic droit tente d’abord le retrait dans `+0x18`. S’il réussit, un deuxième appel à `0x18a086d` retire la case de `+0x10`. | Suivre le test entre les appels pour comprendre pourquoi un bloc du décor reste en place et pourquoi la case d’un bloc posé redevient libre. |
| La logique existe dans `K41_M02` et est intégrée directement dans `Update` pour le clic droit. | Examiner le chemin réellement exécuté en jeu. La présence de la méthode isolée ne suffit pas pour conclure que le clic droit l’appelle. |

REA a rassemblé les adresses, les instructions et les appels qui soutiennent cette interprétation. J’ai ensuite vérifié en jeu que le décor reste en place et qu’une case libérée peut être réutilisée. Une personne peut retrouver les mêmes indices dans Ghidra. La difficulté vient du nombre de recoupements nécessaires pour relier le clic, les deux ensembles et le comportement visible. Je n’ai pas chronométré une analyse humaine avec les mêmes fichiers, donc le gain de temps reste à mesurer.

## Vérifier une prédiction en jeu

L’analyse donne une règle qu’on peut transformer en prédiction. Pour le retrait, la prédiction est simple : un bloc posé par le joueur disparaît et sa case peut être réutilisée, tandis qu’un bloc du décor reste en place. On pose un bloc, on le retire, puis on vise de nouveau le sol de la même case et on essaie de l’occuper. On tente ensuite le même retrait sur un élément du décor. Ces essais ont confirmé la prédiction sur la version IL2CPP d’*Atelier de blocs*.

Dans *Polarité 3D*, l’essai consiste à inverser au sol, à essayer de nouveau pendant la traversée, puis à recommencer une fois en appui au plafond. Si le joueur ne rencontre aucune surface dans le sens de la gravité, il tombe. Une fois revenu sur une surface d’appui, il peut inverser à nouveau après le délai prévu. L’observation confirme le comportement attendu. L’adresse et la structure des appels proviennent, elles, de l’analyse des fichiers.

Il faut noter la version utilisée avec chaque observation. Un résultat de jeu sur Mono permet de tester le comportement de ce build. Un offset trouvé dans un binaire IL2CPP dépend du binaire analysé. Une recompilation peut produire des adresses différentes. Pour reproduire une analyse, il est donc utile de conserver l’empreinte du fichier et de préciser si des symboles de débogage ont été utilisés.

## Relier les deux jeux

La pose dépend de deux catégories d’information. Pour calculer une case, il faut la surface visée, la direction de la face et les collisions avec le joueur ou le décor. Toutes ces informations viennent de *Polarité 3D*, puisque c’est dans ce monde que le joueur se déplace. Pour savoir si une case est libre ou si le bloc appartient à la grille de construction, c’est *Atelier de blocs* qui répond.

### Comment la pose passe d’un jeu à l’autre

Atelier de blocs écoute sur `127.0.0.1:47831`. L’adresse `127.0.0.1` désigne le même ordinateur et le port `47831` identifie le service d’Atelier. À chaque demande, Polarité ouvre une connexion TCP vers ce service. TCP fournit un flux d’octets ordonné. Le protocole de Méridien donne un sens à ces octets en utilisant des lignes de texte terminées par un saut de ligne.

1. **Choisir la case.** Tu vises le dessous d’une passerelle et tu cliques. Polarité lance un rayon et récupère le point touché et la normale, qui indique la direction perpendiculaire à la face. Le mod calcule `point touché + normale × 0,51`, puis arrondit chaque coordonnée à un entier. Sur un dessous, la normale pointe vers le bas. Le décalage place donc la cible sous la surface. Supposons qu’on obtienne la case `(0, 3, 13)`.
2. **Envoyer la demande.** Après ses vérifications locales de collision, Polarité écrit la ligne `PLACE 0 3 13` dans la connexion. Cette ligne contient une action et trois coordonnées. Chaque jeu connaît déjà la taille des blocs et le repère de la grille utilisée pour Méridien.
3. **Obtenir la décision.** Atelier lit la ligne dans son propre processus et soumet la case à sa grille. Si la pose réussit, il enregistre la case et répond `OK PLACE 0 3 13`. Si la case est déjà occupée, il répond `ERR OCCUPIED 0 3 13`.
4. **Appliquer le résultat à l’écran.** Quand Polarité reçoit `OK PLACE`, il crée son propre cube et son collider aux coordonnées confirmées. Un refus laisse la scène comme elle était. Au clic droit, `REMOVE 0 3 13` demande à Atelier de libérer cette case. Après `OK REMOVE 0 3 13`, Polarité désactive son cube local.

### Pourquoi le bloc apparaît magenta

Dans cet échange, la ligne TCP contient uniquement la commande et les coordonnées. Le cube, le collider et son apparence sont créés dans Polarité. Le transport ne joue donc aucun rôle dans la couleur du bloc. Le mod Mono assigne un matériau URP turquoise au cube créé. Le mod IL2CPP ne configure aucun matériau explicite pour ce cube et, dans l’essai, il apparaît magenta. Un shader par défaut absent ou incompatible avec le rendu URP est une explication probable. La cause précise reste à confirmer. Il faudrait essayer d’assigner un matériau compatible au moment de la création du cube dans Polarité, puis vérifier le rendu en jeu.

L’utilité de cette séparation se voit quand la demande échoue. Une case occupée reçoit un refus d’Atelier. Aucun nouveau bloc ne doit apparaître dans Polarité. Si Atelier est arrêté, Polarité signale que l’autre jeu est indisponible. On peut ainsi vérifier qui prend la décision, au lieu de conclure que les deux jeux communiquent simplement parce qu’un cube apparaît à l’écran.

Le premier prototype a vérifié cette communication avec des copies recompilées des projets Unity. Le jalon suivant consistait à distribuer les deux composants séparément et à les charger avec les builds déjà compilés. Après l’installation, les fichiers de référence contrôlés avaient les mêmes empreintes SHA-256. Au lancement, les mods ajoutent le comportement du crossover pendant que les deux jeux tournent. La vérification des empreintes établit que les fichiers contrôlés sur disque ont gardé le même contenu. Les journaux et les essais en jeu montrent ce que les mods ont ajouté pendant l’exécution.

Sur les paquets IL2CPP finaux, les essais ont confirmé la pose, l’empilement, le refus d’une case occupée, le retrait et la réutilisation. L’appui sur le deuxième bloc en gravité inversée a été confirmé sur une copie de développement. La grille reste en mémoire et une relance partielle peut désynchroniser les deux jeux. Ces limites font partie du résultat. Elles donnent des cas concrets à couvrir avant une réutilisation plus large du mod.

## Bilan

Pour une DLL Mono avec des noms clairs, ouvrir deux méthodes avec ILSpy peut suffire à expliquer la règle. Dans l’essai natif, il fallait recouper le chemin du clic, les champs de la grille et les appels intégrés par le compilateur. REA a aidé à établir ces liens à partir des symboles et des instructions disponibles. Les essais ont ensuite permis de vérifier ce que ces indices prédisaient. Le crossover montre l’étape suivante : utiliser ce qu’on a compris pour laisser les deux jeux coopérer tout en gardant la logique de chaque côté.

## Sources

- [Guide d’analyse .NET de REA](https://github.com/morluto/rea/blob/main/docs/guides/managed/managed-code-analysis.md)
- [Guide REA sur les métadonnées IL2CPP](https://github.com/morluto/rea/blob/main/docs/il2cpp-metadata.md)
- [Norme ECMA-335](https://ecma-international.org/publications-and-standards/standards/ecma-335/)
- [Documentation Unity sur IL2CPP](https://docs.unity3d.com/6000.0/Documentation/Manual/il2cpp-introduction.html)
- [Dépôt original de SkyCraft](https://github.com/chasmlol/SkyCraft#skycraft)
- [Veille technologique et résultats des essais](./../veille_techno/)
