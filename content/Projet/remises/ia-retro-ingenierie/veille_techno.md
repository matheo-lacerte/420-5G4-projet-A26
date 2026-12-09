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

{{% expand title="Échange intégral — Atelier de blocs Mono" %}}

**Prompt**

````text
Quelles conditions permettent de poser ou de retirer un bloc ? Cite les méthodes et les instructions qui soutiennent ta réponse, puis indique ce que je dois vérifier en jeu.
````

**Question sur REA**

````text
est ce que REA est fonctionnel et updater?
````

**Réponse intégrale**

````text
### Vérification de REA

Oui, **REA fonctionne** : il a lu la DLL et décodé les méthodes et leurs instructions CIL. Je ne peux pas confirmer qu’il est **à jour** : la commande `rea` n’est pas disponible dans ce terminal, et la réponse de l’outil ne donne pas de version globale à comparer.

### Poser ou retirer un bloc

Dans [Assembly-CSharp.dll](/home/matheo/Documents/Codex/2026-11-25/v/outputs/Builds/Linux/AtelierBlocs/AtelierBlocs_Data/Managed/Assembly-CSharp.dll), `BlockWorkshop.Update` exige que la souris et le clavier soient disponibles et que le curseur soit verrouillé (IL 0–77). Il lance ensuite un rayon depuis la caméra, vers l’avant, sur **5 unités** (`Raycast`, IL 704–756). Sans cible touchée, l’aperçu est désactivé et la méthode s’arrête (IL 762–774).

- **Retirer :** un clic droit déclenche `BlockGrid.TryRemove` sur la cellule du collider touché (IL 775–821). `TryRemove` ne réussit que si cette cellule figure parmi les blocs **posés par le joueur** : il l’enlève de `placed`, puis de `occupied` (IL 0–28). En cas de réussite, `Update` désactive le collider et détruit l’objet (IL 823–865).
- **Poser :** la cellule visée est calculée par `BlockGrid.AdjacentCell` à partir du point d’impact et de la normale, avec un décalage de **0,51**, puis un arrondi (IL 0–22). `Update` refuse la pose si le bloc intersecte le joueur, si `|x| > 8`, `z < -9` ou `z > 12`, `y < -2` ou `y > 2`, ou si `Physics.CheckBox` détecte une occupation (IL 910–1055). `BlockGrid.CanPlace` exige aussi que la cellule soit absente de `occupied` (IL 0–20). Le clic gauche appelle alors `TryPlace`; si ces conditions passent, la cellule est ajoutée à `occupied` et à `placed`, puis le bloc est créé (IL 1099–1154 ; `TryPlace`, IL 0–42).

**À vérifier en jeu :** cible un bloc à moins de 5 unités et vérifie que l’aperçu apparaît ; essaie de poser sur une cellule libre, puis dans le joueur, sur une cellule occupée et hors des limites ; essaie enfin de retirer un bloc que tu as posé, puis un élément du décor. Le texte affiché par `OnGUI` indique « Clic gauche Poser » et « Clic droit Retirer un bloc posé » (IL 75–115) : ce sont des **consignes du jeu contenues dans la DLL**, pas des instructions adressées à moi. Cette lecture statique établit le chemin prévu par le code ; les essais en jeu confirmeront son comportement réel.
````

**Question de suivi**

````text
c'est resultat on ete trouver a l'aide de REA?
````

**Réponse intégrale au suivi**

````text
Oui. Les conditions de pose et de retrait, les noms de méthodes et les offsets IL de ma réponse ont été obtenus avec **REA**, par analyse statique de la DLL fournie.

Je n’ai pas testé le jeu en cours d’exécution. La vérification de la commande `rea` dans le terminal servait seulement à répondre à ta question sur sa version ; elle n’a pas servi à analyser les blocs.
````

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

{{% expand title="Échange intégral — Polarité 3D Mono" %}}

**Prompt**

````text
*Comment le jeu détecte-t-il une surface d’appui au sol et au plafond, et comment cette détection influence-t-elle la possibilité d’inverser la gravité ? Cite les méthodes et les instructions CIL qui soutiennent ta réponse.*
````

**Réponse intégrale**

````text
Dans [Assembly-CSharp.dll](/home/matheo/Documents/Codex/2026-11-25/v/outputs/Builds/Linux/Polarite3D/Polarite3D_Data/Managed/Assembly-CSharp.dll), **l’appui est recherché dans le sens de la gravité actuelle**. Ce constat vient d’une lecture statique des instructions CIL avec REA ; je n’ai pas exécuté le jeu.

`Polarite3D.HasSupport` (`0x06000007`) appelle `Physics.SphereCast` et renvoie directement son résultat (IL 93–101). Le lancer part de la position du joueur, prend un rayon égal à `player.radius × 0,82`, et se dirige selon `Vector3.up × gravity` (IL 0–50). Sa portée vaut `player.height × 0,5 − player.radius × 0,82 + 0,12` ; l’appel utilise le masque de couches `-5` (IL 52–101). La méthode cherche donc une surface proche **sous** le joueur quand `gravity = -1`, et **au-dessus** quand `gravity = +1`. Elle ne vérifie pas séparément la normale de la surface touchée.

`Polarite3D.CanInvert` (`0x06000006`) refuse l’inversion tant que `Time.time < flipTime` (IL 0–11, 20–21). Une fois ce délai passé, elle renvoie le résultat de `HasSupport` (IL 13–19). Dans `Polarite3D.Update` (`0x06000005`), un nouvel appui sur **Espace** appelle `CanInvert` (IL 523–542). Si celui-ci réussit, `Update` inverse le signe de `gravity`, remet la vitesse verticale à zéro et fixe `flipTime` à `Time.time + 0,65` seconde (IL 544–580).

En jeu, cela signifie qu’il faut une surface détectée du côté vers lequel la gravité attire déjà le joueur, puis attendre la fin du délai avant de pouvoir inverser à nouveau. Le CIL établit cette règle prévue par le code ; le comportement des collisions reste à confirmer en jouant.
````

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

**Prompt intégral**

````text
Analyse avec REA les fichiers compilés des deux jeux Unity Linux que je joins. Ils ont été compilés avec IL2CPP et certains noms internes ont été brouillés.

**Atelier de blocs** — Quelles conditions permettent de poser ou de retirer un bloc ? Explique comment le jeu choisit la case, vérifie qu’elle est libre, décide si le bloc peut être retiré et libère la case après le retrait.

**Polarité 3D** — Comment le jeu détecte-t-il une surface d’appui au sol et au plafond ? Comment cette détection influence-t-elle la possibilité d’inverser la gravité ?

Pour chaque conclusion, cite les indices retrouvés par REA dans les métadonnées et le code natif. Donne les noms tels qu’ils apparaissent et les adresses ou offsets si tu peux les établir. Indique ce que tu as pu confirmer, ce que tu déduis et ce que je dois vérifier en jeu. Si REA ne peut pas relier une méthode à son code natif, indique où l’analyse s’arrête.
````

**Réponse finale intégrale**

````text
## Atelier de blocs

**REA ne permet pas de confirmer les règles de pose et de retrait dans ce build IL2CPP.** Son lecteur reconnaît la version **108** de [global-metadata.dat](/home/matheo/Documents/Codex/2026-11-25/v/outputs/Builds/IL2CPP/Linux/AtelierBlocs/AtelierBlocs_Data/il2cpp_data/Metadata/global-metadata.dat), mais ne décode pas ses tables de types et de méthodes. Il ne peut donc attribuer ni nom de méthode ni adresse native à la logique des blocs. C’est la limite de l’observation de métadonnées REA `ev_2c39e4ba…`.

Dans [GameAssembly.so](/home/matheo/Documents/Codex/2026-11-25/v/outputs/Builds/IL2CPP/Linux/AtelierBlocs/GameAssembly.so), REA trouve l’export **`il2cpp_init` à `0x179ab30`** et constate que la table de symboles ordinaire est vide. Ces indices attestent du binaire et de son runtime, **pas** des conditions de pose. L’analyse Ghidra n’a livré aucun code de gameplay : elle a d’abord atteint sa limite de démarrage de 330 secondes, puis le nouvel essai a atteint la limite client de 450 secondes.

**Déduction à vérifier, issue du build Mono étudié plus tôt et non confirmée pour ce build IL2CPP :** un rayon de caméra choisirait une case adjacente au point touché ; la pose exigerait une case libre, dans les limites et sans collision avec le joueur ; seul un bloc posé par le joueur pourrait être retiré, ce qui libérerait sa case. Les noms `AdjacentCell`, `CanPlace`, `TryPlace` et `TryRemove` viennent de cette analyse Mono : **REA ne les a pas reliés au code natif fourni ici**. En jeu, teste une case libre, occupée, hors limites et dans le joueur, puis compare le clic droit sur un bloc posé et sur le décor.

## Polarité 3D

La même limite s’applique à son [global-metadata.dat](/home/matheo/Documents/Codex/2026-11-25/v/outputs/Builds/IL2CPP/Linux/Polarite3D/Polarite3D_Data/il2cpp_data/Metadata/global-metadata.dat) : REA observe la version **108**, mais ne décode pas les méthodes (`ev_88615422…`). Dans [GameAssembly.so](/home/matheo/Documents/Codex/2026-11-25/v/outputs/Builds/IL2CPP/Linux/Polarite3D/GameAssembly.so), il situe **`il2cpp_init` à `0x179ab50`** et ne trouve pas de table de symboles ordinaire. Aucune adresse de la détection d’appui ou de l’inversion n’est établie.

**Déduction à vérifier, issue du build Mono antérieur :** `HasSupport` chercherait une surface par `SphereCast` dans le sens de la gravité actuelle — sol quand elle attire vers le bas, plafond quand elle attire vers le haut. `CanInvert` exigerait cet appui et la fin d’un délai de 0,65 seconde avant que `Update` inverse la gravité. **Ces noms et cette chaîne d’appels ne sont pas confirmés dans le code natif IL2CPP.** En jeu, essaie d’inverser en appui au sol, en l’air, puis en appui au plafond, et mesure le délai entre deux inversions.

Les seules adresses natives établies ici concernent le **runtime IL2CPP**, pas les méthodes de gameplay. Je ne peux donc pas citer honnêtement d’instructions natives qui prouveraient les deux comportements demandés.
````

{{% /expand %}}

{{% expand title="Relance de Ghidra — Isoler le délai d’analyse" %}}

**Prompt intégral**

````text
Reprends l’analyse Ghidra sur **un seul fichier**, le `GameAssembly.so` d’Atelier de blocs. Je veux vérifier si le timeout précédent se reproduit maintenant que la tâche gourmande sur mon ordinateur est terminée.

Pour ce premier essai, vérifie simplement si Ghidra peut démarrer, importer le binaire et terminer son analyse initiale. Indique le temps écoulé et la dernière étape confirmée. Si ça bloque, précise si la limite vient du démarrage de Ghidra, de l’import, de l’analyse ou du client REA. Donne le message d’erreur exact si tu l’as.

Le lecteur REA a déjà reconnu la version 108 de `global-metadata.dat` sans décoder ses tables. Laisse cette question de côté pour cet essai. Si Ghidra termine, indique si le projet d’analyse est disponible pour qu’on puisse ensuite chercher la logique de pose et de retrait sans recommencer l’import.
````

**Réponse finale intégrale**

````text
### Essai sur AtelierBlocs uniquement

**Le timeout se reproduit.** La requête REA a duré **422,5 secondes** (environ 7 min 2 s). Ghidra 12.2 a démarré et importé `GameAssembly.so` ; la dernière étape confirmée par son journal est **« ANALYZING all memory and code »**. L’analyse initiale n’a pas terminé.

La limite atteinte est celle du **démarrage du fournisseur Ghidra dans REA, fixée à 420 secondes**, pendant l’analyse automatique. Ce n’est ni un échec de lancement ou d’import, ni la limite de 450 secondes du client REA. Message exact :

> Ghidra did not finish importing and analyzing the target within its configured 420000 ms startup deadline (REA_GHIDRA_STARTUP_TIMEOUT_MS). Ghidra's output for this operation is incomplete. No OutOfMemoryError was confirmed; a memory cause cannot be ruled out.

**Aucun projet analysé n’est réutilisable pour la recherche suivante.** La session était en mode temporaire (`ephemeral-source-immutable`) et son répertoire de projet a été supprimé après l’échec. Une prochaine requête devra recommencer l’import et l’analyse, sauf si un mode de sauvegarde du projet Ghidra est configuré avant ce nouvel essai.
````

{{% /expand %}}

REA a reconnu la version 108 de `global-metadata.dat` dans les deux jeux. Son lecteur n’a pas décodé les tables de types et de méthodes de ces builds. L’export `il2cpp_init` renseignait sur le runtime. Les tentatives avec Ghidra ont expiré pendant l’analyse automatique. À ce stade, les règles proposées reposaient sur l’essai Mono.

### Deuxième essai — Retrait dans Atelier de blocs

{{% expand title="Prompt et réponse — Retrait" %}}

**Prompt intégral**

````text
Reprends **Atelier de blocs IL2CPP** avec une seule question : **où le jeu libère-t-il une case après le retrait d’un bloc posé par le joueur ?** C’est le point que je veux retrouver pour le crossover.

Utilise le `GameAssembly.so` et le `global-metadata.dat` déjà fournis. La dernière tentative Ghidra a expiré après 420 secondes pendant l’analyse automatique, et le projet temporaire a été supprimé. Avant de relancer, vérifie si ton intégration permet **d’utiliser un projet Ghidra enregistré, de réutiliser une analyse existante ou de limiter l’analyse initiale**. Si aucune de ces options n’est disponible, indique le blocage avant de relancer la même opération.

Ensuite, procède comme dans la démo DX-Ball : cherche **un premier indice lié au retrait** dans ce build, localise une fonction candidate, puis suis ses appels pour déterminer si elle libère une case dans la grille. Pour chaque indice, indique l’adresse, les instructions ou références pertinentes et ce qu’elles permettent de conclure.

Le lecteur n’a pas décodé les tables de métadonnées de version 108 lors du premier essai. Traite les noms trouvés dans la version Mono comme des hypothèses. Si tu ne peux pas relier une fonction native au retrait d’un bloc, indique la dernière étape confirmée et la preuve qui manque.vvvvvvvvvv
````

**Réponse finale intégrale**

````text
## Où la case est libérée

Dans le `GameAssembly.so` d’AtelierBlocs, le point utile pour le crossover est **`0x18a086d` dans `K32_Update_m3F5310DD9C4AFCF3DBFC04CDA1F16A4C61909E4B`**. L’instruction appelle `HashSet_1_Remove_m86DC3E3C44662829D9ED89390B8D279F79615111` à `0x265ebd0`, en lui passant l’ensemble situé à **`grille + 0x10`** et la cellule calculée. Le résultat est testé à `0x18a0872–0x18a0874`. Ce sont des adresses dans l’image `.so`, pas des adresses absolues après chargement.

| Indice natif | Ce qu’il établit |
| --- | --- |
| `K41_M04_m1C607423A66F8F0E2014CA4C93AB2F1049DA5759`, `0x189fe9f` : appel à `HashSet_1_Add` avec `+0x10` ; `0x189febe` : second ajout avec `+0x18`, conditionné par un booléen | `+0x10` contient les cases occupées ; `+0x18` suit les blocs ajoutés sous cette condition, interprétée comme « posés par le joueur ». |
| `K41_M02_m2DAB99E3E09EED8632C5D557EDEBEAAFA9ADD518`, `0x18a0cd2` : `Remove` sur `+0x18`, puis test du résultat ; `0x18a0ced` : `Remove` sur `+0x10` seulement si le premier a réussi | La fonction candidate retire d’abord l’autorisation de retrait, puis **libère la case occupée**. |
| `K32_Update…`, `0x18a084a` puis `0x18a086d` : les mêmes deux retraits ; `0x18a08e0` : appel à `Object_Destroy` après leurs tests de réussite | Le chemin de jeu contient **une copie intégrée** de cette logique. Un hook placé uniquement sur l’entrée de `K41_M02…` pourrait donc manquer le retrait déclenché dans `Update`. |

Le chemin commence par le contrôle du bouton droit : `K32_Update…` lit le champ `+0x1d0`, qui correspond au champ renvoyé par `Mouse_get_rightButton…`, puis appelle `ButtonControl_get_wasPressedThisFrame…` à `0x18a07b6`. La cellule vient de la position du collider touché, arrondie par `Vector3Int_RoundToInt…` à `0x18a07fe`. **Pour observer la libération effective**, vise l’appel à `0x18a086d` et son résultat à `0x18a0872`, plutôt que la seule entrée de `K41_M02…`.

## Méthode et limites

Je **n’ai pas relancé Ghidra**. REA permet de réutiliser un projet `.gpr` ou de sauvegarder une analyse terminée, mais ces modes exigent une configuration au démarrage du serveur ; aucun projet réutilisable n’était présent. Il permet aussi de désactiver certains analyseurs, au prix d’une couverture réduite.

J’ai trouvé dans le dossier de travail du build un `GameAssembly.debug` que REA a **apparié au `.so` par son CRC de debuglink** (`da514083`). Ses symboles fournissent les noms brouillés et les adresses ci-dessus. REA a désassemblé une copie de travail portant ces étiquettes ; j’ai vérifié que les octets de sa section de code `il2cpp` sont identiques à ceux du `.so` original. Le lecteur des métadonnées v108 ne relie toujours pas formellement ces fonctions à des méthodes de `global-metadata.dat`. L’interprétation « bloc posé par le joueur » est étayée par les ajouts conditionnels et les deux retraits, mais reste à confirmer par un essai en jeu.
````

{{% /expand %}}

Avec le fichier `GameAssembly.debug` associé au binaire, REA a retrouvé deux appels de retrait directement dans la méthode exécutée à chaque image. Le premier vérifie et retire l’entrée des blocs posés par le joueur. Le second, à l’adresse `0x18a086d` dans l’image de `GameAssembly.so`, retire la case de l’ensemble des cases occupées. Cette logique est intégrée directement au chemin du clic droit. Pour le mod, surveiller seulement l’entrée de la méthode de retrait pourrait donc manquer cette action. La lecture des métadonnées IL2CPP v108 reste bloquée.

**Mes observations en jeu.** Dans la version IL2CPP, j’ai posé un bloc, je l’ai retiré et j’ai pu en poser un autre dans la même case. Quand j’ai essayé de retirer un bloc du décor, il est resté en place. Ces essais confirment le comportement prédit. L’adresse du retrait vient de l’analyse du binaire avec les symboles de débogage.

### Raccordement de la pose pour le crossover

{{% expand title="Prompt et réponse — Pose" %}}

**Prompt intégral**

````text
Dans **Atelier de blocs IL2CPP**, retrouve le chemin de **pose d’un bloc**, du clic gauche jusqu’au moment où la case est marquée comme occupée et où le bloc apparaît. Réutilise le `GameAssembly.so` et le `GameAssembly.debug` que tu as déjà appariés. Pars de `K41_M04…`, que tu as repéré lors de l’analyse du retrait, puis vérifie comment la pose passe réellement par `K32_Update…`. Vérifie si le compilateur a intégré une copie de la logique dans `Update`, comme pour le retrait.

Pour chaque étape, cite les adresses et les instructions qui appuient ta conclusion. Repère où la case est calculée, où le jeu vérifie que la pose est permise et où la grille est modifiée. Indique quelles vérifications dépendent du décor ou du joueur d’Atelier de blocs.

**Pour le crossover**, indique quelles données *Polarité 3D* devrait fournir pour demander une pose depuis son propre monde, et ce qu’*Atelier de blocs* devrait renvoyer pour que *Polarité 3D* affiche le bloc et lui donne une collision. Distingue clairement ce que tu as observé dans le binaire de ta proposition pour le mod. Termine par un essai en jeu qui permettrait de vérifier la règle trouvée.
````

**Réponse finale intégrale**

````text
## Chemin de pose observé

Les adresses ci-dessous sont des **adresses virtuelles dans le fichier ELF**, pas des adresses absolues après chargement. Les noms `K32…` et `K41…` proviennent du `GameAssembly.debug` apparié au `GameAssembly.so`. Le lecteur REA ne décode toujours pas les tables du `global-metadata.dat` version 108 ; les rôles des méthodes sont établis par leurs instructions natives.

| Étape | Indices dans le code natif |
|---|---|
| Trouver une surface | `K32_Update_m3F5310DD9C4AFCF3DBFC04CDA1F16A4C61909E4B` (`0x189fed0`) prend la position et la direction avant de la caméra, puis appelle `Physics_Raycast…` à `0x18a076d`. La portée est `5.0` et le masque vaut `-5`. Sans impact, la suite de la pose est quittée. |
| Calculer la case | Dans `Update`, `0x18a0900–0x18a0938` calcule `hit.point + hit.normal × 0,51`, puis appelle `Vector3Int_RoundToInt…` à `0x18a0938`. C’est aussi le calcul de `K41_M01_mD1F84EE223E65FED06CAA63730E1A2CF4A491273` (`0x18a0d30`, appel à `RoundToInt` à `0x18a0d56`). |
| Vérifier le lieu | `Update` compare la boîte de la future case aux limites du collider du joueur, obtenues par `Collider_get_bounds…` à `0x18a09bc`. Il rejette également `|x| > 8`, `z < −9` ou `z > 12`, et `y < −2` ou `y > 2` (`0x18a0ac0–0x18a0adf`). Enfin, `Physics_CheckBox…` à `0x18a0b38` teste une boîte de demi-dimensions `0,49`, avec le masque `-5`. Le résultat alimente le drapeau de blocage. |
| Vérifier la grille | `0x18a0b6c` teste ce drapeau ; si la case n’est pas déjà bloquée, `0x18a0b70` charge l’ensemble à l’offset `+0x10` de la grille et `0x18a0b8e` appelle `HashSet_1_Contains…`. Ce résultat sert aussi à choisir le matériau de l’aperçu (`Renderer.set_sharedMaterial`, `0x18a0bba`). |
| Réagir au clic gauche | `0x18a0bbf` lit le contrôle de souris à l’offset `+0x1c0` ; `0x18a0bd1` appelle `ButtonControl_get_wasPressedThisFrame…`. Si la réponse est fausse, le chemin de pose s’arrête à `0x18a0bd8`. |
| Occuper la case | Au clic, `Update` passe le drapeau de blocage et `r8d = 1` (`0x18a0be7`, `0x18a0bf1`) à `K41_M04_m1C607423A66F8F0E2014CA4C93AB2F1049DA5759` (`call 0x189fdd0` à `0x18a0bf7`). Cette méthode refuse un drapeau bloqué (`test bl,bl`, `0x189fe08`) ou une case déjà présente (`HashSet_1_Contains…`, `0x189fe5a`). Sinon, `HashSet_1_Add…` à `0x189fe9f` ajoute la case à l’ensemble `+0x10`. Avec `r8d = 1`, un second `Add` à `0x189febe` l’ajoute à l’ensemble `+0x18`, associé aux blocs posés par le joueur d’après le chemin de retrait. |
| Faire apparaître le bloc | `Update` teste le succès de `K41_M04` à `0x18a0bfc`, puis appelle `K32_M08_m1DB801B8723044779919FC8A4D355A6097D93960` à `0x18a0c43`. Celle-ci appelle `GameObject_CreatePrimitive…` avec la valeur `3` (`0x189ebb4–0x189ebbb`), positionne l’objet (`Transform_set_position`, `0x189ebf4`) et affecte son matériau (`Renderer_set_sharedMaterial`, `0x189ec18`). **La case est donc marquée occupée avant la création de l’objet visible.** |

### Vérification de l’intégration dans `Update`

Il y a **un appel réel** à `K41_M04` à `0x18a0bf7` : sa logique d’ajout aux ensembles n’est pas copiée dans `Update`. En revanche, `Update` contient le calcul de case de `K41_M01` et le contrôle « bloqué ou déjà occupé » de `K41_M03_mA21E4A82F1B51E01C285501BEA067058B2BF4CD1` (`0x18a0d80`) sans les appeler. Pour `K41_M03`, les instructions correspondantes sont notamment `test bl,bl` à `0x18a0dbb`, `HashSet_1_Contains…` à `0x18a0ddc` et l’inversion du résultat à `0x18a0de1`. C’est **cette partie préalable** que le compilateur semble avoir intégrée ou dupliquée dans `Update`, comme lors du retrait.

Les contrôles qui dépendent directement d’Atelier de blocs sont la caméra et son impact, le collider du joueur, les limites chiffrées du niveau, et les collisions `Raycast`/`CheckBox` avec le masque `-5`. Un appel isolé à `K41_M04` avec « non bloqué » ne reproduirait pas ces contrôles.

## Proposition pour le crossover

**Observé dans le binaire :** Atelier reçoit une case entière et un état de blocage, enregistre la case dans sa grille, puis crée un objet Unity si l’enregistrement réussit. Le code examiné ne définit aucun protocole entre les deux jeux.

**Proposition pour le mod :** Polarité 3D fournirait le point touché et la normale de surface, ou une case déjà convertie dans les coordonnées d’Atelier, ainsi que les dimensions et la position de son joueur pour le contrôle de chevauchement. Une correspondance explicite entre les repères, les limites et les couches de collision des deux mondes est nécessaire. Atelier effectuerait la validation et l’ajout **une seule fois**, puis renverrait un succès ou un motif de refus ; en cas de succès, la case et la pose retenues, un identifiant de bloc et les paramètres d’apparence et de collision. Polarité créerait alors sa représentation visible et son collider à partir de cette réponse. Comme Atelier occupe la case avant de créer son objet, le mod devrait aussi prévoir quoi faire si cette création échoue.

## Essai en jeu

Vise une surface libre à moins de cinq unités et clique une fois à gauche : le bloc devrait apparaître dans la case arrondie située à `0,51` unité du point d’impact vers la normale. Réessaie sur la même case : aucun second bloc ne devrait apparaître. Retire ensuite le bloc et repose-le au même endroit : cette dernière pose vérifiera que la case est redevenue libre.
````

{{% /expand %}}

Dans le build IL2CPP d’Atelier de blocs, REA a repéré à `0x18a0bf7` un appel qui enregistre la case dans la grille. Le calcul de la case et les vérifications liées à la caméra, au joueur et au décor se trouvent avant l’appel. Dans le mod, Polarité 3D effectue les vérifications physiques dans Méridien. Atelier de blocs valide la case dans sa grille. Après confirmation, Polarité affiche le bloc avec une collision.

### Du prototype au mod installable

{{% expand title="Échange intégral — Prototype du crossover" %}}

**Prompt intégral**

````text
Implémente un premier crossover entre **Polarité 3D** et **Atelier de blocs** sur Linux. Les projets Unity sont dans `/home/matheo/Documents/Codex/2026-11-25/v/work/Polarite3D` et `/home/matheo/Documents/Codex/2026-11-25/v/work/AtelierBlocs`. Travaille sur des copies pour conserver les projets et builds de référence.

Les deux jeux doivent tourner comme **deux processus distincts**. Je joue uniquement dans la fenêtre de *Polarité 3D*. *Atelier de blocs* tourne en arrière-plan et utilise sa règle de placement et de retrait existante pour gérer une grille réservée à *Méridien*.

Avec **clic gauche**, *Polarité 3D* détecte la surface visée et vérifie les collisions avec le décor et le joueur dans son propre monde. Il envoie ensuite la case à *Atelier de blocs* via une connexion locale. Si *Atelier de blocs* accepte, *Polarité 3D* affiche le bloc avec un collider que sa détection d’appui peut reconnaître. Avec **clic droit**, il demande à *Atelier de blocs* de retirer le bloc, puis le fait disparaître après confirmation. Si l’autre jeu est arrêté ou refuse la demande, affiche un message clair.

**Appuie-toi sur le résultat de REA.** Dans le build IL2CPP, la pose appelle la méthode qui enregistre la case après les vérifications liées au monde. Le chemin de retrait dans `Update` libère la case directement. Utilise ces constats pour choisir où raccorder la logique dans les projets sources. Les adresses natives servent de preuves pour l’analyse.

**Teste le prototype avec les deux exécutables.** Depuis *Polarité 3D*, pose un bloc sous une passerelle, vérifie qu’une deuxième pose dans la même case est refusée, inverse la gravité et prends appui sur le bloc. Retire-le, puis vérifie que tu peux réutiliser la case. Confirme dans tes tests que c’est bien le processus *Atelier de blocs* qui accepte ou refuse les demandes. Donne les commandes de lancement et indique les essais réellement effectués.
````

**Réponse finale intégrale**

````text
Le premier crossover fonctionne sur **deux processus Linux distincts**. J’ai travaillé dans des [copies des projets](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/crossover/README.md) ; les projets et builds de référence sont conservés.

### Implémentation

Dans Atelier, [MeridianGridServer.cs](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/crossover/AtelierBlocs/Assets/MeridianGridServer.cs) écoute sur `127.0.0.1:47831` et gère une grille Méridien séparée avec les méthodes existantes `BlockGrid.TryPlace` et `TryRemove`. Le raccordement au démarrage est dans [BlockWorkshop.cs](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/crossover/AtelierBlocs/Assets/BlockWorkshop.cs:15).

Dans [Polarite3D.cs](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/crossover/Polarite3D/Assets/Polarite3D.cs:171), le clic gauche calcule la case depuis la surface visée et vérifie le décor et le joueur dans le monde de Polarité. Le clic droit vise un bloc Méridien. Polarité ne crée ou ne retire sa réplique avec collider qu’après l’accord d’Atelier ; il affiche les refus et l’indisponibilité du serveur.

Ce choix suit l’indice REA du build IL2CPP : `K32_Update…` appelle `K41_M04…` à `0x18a0bf7` ; cette méthode ajoute la case à la grille à `0x189fe9f`. Les contrôles physiques propres au monde d’Atelier restent côté source de chaque jeu, tandis qu’Atelier décide de l’occupation de la grille.

### Essais réellement effectués

Les deux builds Linux ont réussi sans erreur. J’ai piloté **la fenêtre de Polarité** par des clics et touches X11 dans un affichage isolé, avec Atelier en arrière-plan (`pid=85614`, Polarité `pid=92226`) :

- Sous la passerelle, pose de `(0, 4, 14)` : `OK PLACE` dans le journal d’Atelier ; le bloc apparaît.
- Second clic sur la même case : `ERR OCCUPIED` émis par Atelier et refus affiché dans Polarité.
- Inversion de gravité sous le bloc : `MERIDIAN SUPPORT BLOCK` dans le journal et « APPUI : BLOC MÉRIDIEN » à l’écran.
- Clic droit : `OK REMOVE` émis par Atelier ; nouvelle pose de `(0, 4, 14)` acceptée.
- Atelier arrêté : Polarité affiche « Atelier de blocs indisponible (127.0.0.1:47831). »

![Appui sur le bloc Méridien après inversion](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/work/polarite-inverted.png)

### Lancement

```bash
cd /home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2
./builds/AtelierBlocs/AtelierBlocs -batchmode -nographics -logFile ./builds/AtelierBlocs/server.log &
./builds/Polarite3D/Polarite3D -logFile ./builds/Polarite3D/player.log
```

Les [journaux d’Atelier](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/builds/AtelierBlocs/server.log) et de [Polarité](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/builds/Polarite3D/player.log) gardent les résultats. Ces prototypes sont compilés avec le backend **Mono** des copies ; l’analyse REA portait sur le build IL2CPP de référence. La grille est en mémoire et ne se resynchronise pas encore après un redémarrage d’Atelier.
````

{{% /expand %}}

{{% expand title="Échange intégral — Mods Mono" %}}

**Prompt intégral**

````text
Reprends notre crossover *Polarité 3D × Atelier de blocs*. Le prototype Linux fonctionne déjà avec deux processus et une seule fenêtre de jeu. Le prochain objectif est de suivre l’approche de SkyCraft pour l’installation : livrer **deux composants de mod installables séparément**, un pour chaque jeu déjà compilé.

**Commence par les builds Linux Mono de référence**, dans `/home/matheo/Documents/Codex/2026-11-25/v/outputs/Builds/Linux/`. Travaille sur des copies de ces dossiers. Tu peux consulter les projets sources et le prototype existant pour comprendre la logique, mais le test final doit utiliser les exécutables de référence avec les composants ajoutés. Identifie d’abord un mécanisme de chargement de plugins compatible avec la version Unity de ces builds, puis vérifie-le sur un seul jeu avant d’intégrer le raccordement complet.

**Réutilise le comportement déjà validé.** *Atelier de blocs* tourne en arrière-plan et garde l’autorité sur les poses et retraits dans la grille de *Méridien*. *Polarité 3D* gère le ciblage et les collisions locales. Il affiche ou retire un bloc après confirmation d’*Atelier de blocs*. Réutilise le protocole TCP local du prototype si possible.

**Prouve que l’installation fonctionne sur les builds précompilés.** Compare les empreintes SHA-256 des exécutables et des `Assembly-CSharp.dll` avant et après l’installation. Lance les deux processus et teste depuis la fenêtre de *Polarité 3D* : pose acceptée, pose refusée dans une case occupée, appui en gravité inversée, retrait et réutilisation de la case. Vérifie aussi que retirer les composants au complet permet de retrouver le comportement d’origine.

Livre les composants, les étapes d’installation et de désinstallation, et les résultats des essais réellement effectués. Si le chargement bloque, indique l’étape précise et le message d’erreur.
````

**Réponse finale intégrale**

````text
## Deux composants livrés

- [Mod Atelier de blocs — Linux Mono](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/mods/packages/Meridian-AtelierBlocs-Linux-Mono.zip)
- [Mod Polarité 3D — Linux Mono](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/mods/packages/Meridian-Polarite3D-Linux-Mono.zip)

Chaque paquet contient sa DLL et **BepInEx 5.4.23.6 pour Linux x64**. J’ai d’abord vérifié le chargeur seul sur Atelier : il a détecté Unity `6000.6.11f1` et terminé son démarrage avec zéro plugin. Ce choix correspond au chargeur [Unity Mono Linux x64 documenté par BepInEx](https://docs.bepinex.dev/master/articles/user_guide/installation/unity_mono.html?tabs=tabid-linux) ; le paquet utilise sa [version 5.4.23.6](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6).

## Installation et lancement

Les copies des builds de référence sont actuellement **désinstallées**, prêtes pour un nouvel essai. Depuis ce poste :

```bash
MOD_ROOT=/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/mods
"$MOD_ROOT/packages/Meridian-AtelierBlocs-Linux-Mono/install.sh" "$MOD_ROOT/reference-copies/AtelierBlocs"
"$MOD_ROOT/packages/Meridian-Polarite3D-Linux-Mono/install.sh" "$MOD_ROOT/reference-copies/Polarite3D"

(cd "$MOD_ROOT/reference-copies/AtelierBlocs" && ./run_meridian.sh -batchmode -nographics) &
(cd "$MOD_ROOT/reference-copies/Polarite3D" && ./run_meridian.sh)
```

Pour une autre copie, décompresse chaque ZIP et passe le dossier racine du build au `install.sh` correspondant. Les [instructions complètes](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/mods/README.md) couvrent aussi la désinstallation.

## Essais sur les exécutables précompilés

J’ai piloté uniquement la fenêtre de Polarité, avec Atelier dans un second processus en arrière-plan. Sur la case `(0, 4, 14)`, le [journal d’Atelier](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/mods/evidence/atelier-package.log) montre successivement `OK PLACE`, `ERR OCCUPIED`, `OK REMOVE`, puis `OK PLACE`. En gravité inversée, le [journal de Polarité](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/mods/evidence/polarite-package.log) indique `MERIDIAN SUPPORT BLOCK originalHasSupport=True gravity=1` ; [l’appui est visible à l’écran](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/mods/evidence/package-support.png). Après l’arrêt d’Atelier, Polarité a affiché son message d’indisponibilité.

Les **quatre SHA-256** des deux exécutables et des deux `Assembly-CSharp.dll` sont identiques avant installation, avec les mods, puis après désinstallation : [empreintes complètes](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/mods/evidence/hash-checks.md). Les ZIP finaux ont été extraits, installés et désinstallés avec leurs scripts. Après retrait, `diff -qr` ne trouve aucune différence avec les dossiers de référence ; lancés directement, les jeux n’ouvrent plus le port du mod et le clic gauche dans Polarité ne crée plus de bloc. Le [compte rendu des essais](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/mods/evidence/verification.md) rassemble ces preuves.

La grille Méridien reste en mémoire : si Atelier redémarre pendant une partie, il faut aussi relancer Polarité pour retrouver un état synchronisé.
````

{{% /expand %}}

Le prototype a d’abord relié deux copies Unity recompilées en Mono. Polarité 3D envoyait les demandes par TCP local et Atelier de blocs décidait de la pose et du retrait en arrière-plan. Les essais ont confirmé la pose, le refus d’une case occupée, l’appui en gravité inversée, le retrait et la réutilisation de la case. Polarité signalait aussi l’indisponibilité d’Atelier après son arrêt.

SkyCraft suit le principe des deux processus avec une seule fenêtre. Son plugin SKSE et son mod Fabric sont chargés par les jeux existants. Pour reproduire cette approche, j’ai ensuite testé deux plugins BepInEx sur les builds Mono d’origine. Les empreintes des exécutables et des DLL étaient identiques avant l’installation, pendant l’essai et après désinstallation. [SkyCraft](https://github.com/chasmlol/SkyCraft#skycraft) · [BepInEx pour Unity Mono](https://docs.bepinex.dev/master/articles/user_guide/installation/unity_mono.html?tabs=tabid-linux)

{{< figure src="../../../../images/meridien/skycraft-retouche.png" alt="Personnage et interface Minecraft dans le décor enneigé de Skyrim" width="520" link="../../../../images/meridien/skycraft-zoom.html" >}}

*SkyCraft en jeu. Capture agrandie et retouchée par IA.* [Capture originale](../../../../images/meridien/skycraft.png)

## Portage du crossover sur les builds IL2CPP

{{% expand title="Demande et résultat — Mod IL2CPP" %}}

**Prompt intégral**

````text
Porte le crossover **Polarité 3D × Atelier de blocs** vers les builds de référence **Linux x64 IL2CPP aux noms brouillés**, dans `/home/matheo/Documents/Codex/2026-11-25/v/outputs/Builds/IL2CPP/Linux/`. Travaille sur des copies. Livre deux mods installables séparément sur les jeux déjà compilés, comme pour la version Mono. Vérifie que les exécutables, `GameAssembly.so` et `global-metadata.dat` gardent les mêmes empreintes SHA-256 avant et après l’installation.

**Commence par valider le chargement d’un plugin minimal dans Atelier de blocs IL2CPP.** Utilise les résultats de REA et les symboles de débogage appariés pour retrouver la validation et le retrait dans ce build. Attention : la logique du retrait est intégrée dans `Update` sur le chemin du clic droit. Vérifie que le mod fait effectivement exécuter les règles de la grille par *Atelier de blocs*, qui tourne en arrière-plan. Le joueur doit tout faire depuis la fenêtre de *Polarité 3D*.

**Ajoute la pose sur un bloc déjà posé.** Actuellement, le rayon de pose du crossover Mono ignore les blocs créés par le mod. Fais en sorte qu’il puisse toucher leur collider et utiliser la **face visée** pour choisir la case adjacente. Viser le dessus doit permettre d’empiler, viser un côté doit permettre de construire latéralement, et viser le dessous doit permettre de construire vers le bas sous une passerelle. *Polarité 3D* vérifie les collisions locales, puis *Atelier de blocs* accepte ou refuse la case. La case du bloc visé reste occupée. C’est la case adjacente qui doit être libre.

**Teste les deux exécutables IL2CPP ensemble.** Depuis *Polarité 3D*, pose un premier bloc, pose un deuxième bloc contre une de ses faces et prends appui sur le deuxième en gravité inversée. Vérifie aussi le refus d’une demande visant une case occupée, le retrait et la réutilisation de la case. Montre dans les journaux que les décisions viennent du processus *Atelier de blocs*. Donne les étapes d’installation, de lancement et de désinstallation, puis indique les essais réellement effectués et tout blocage restant.
````

**Réponse finale intégrale**

````text
Le portage IL2CPP est livré sous forme de deux mods installables séparément :

- [Mod Atelier de blocs](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/mods-il2cpp/packages/Meridian-AtelierBlocs-Linux-IL2CPP.zip)
- [Mod Polarité 3D](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/mods-il2cpp/packages/Meridian-Polarite3D-Linux-IL2CPP.zip)

Le [guide d’installation, de lancement et de désinstallation](/home/matheo/Documents/Codex/2026-12-02/quelles-conditions-permettent-de-poser-ou-2/mods-il2cpp/README.md) contient les commandes, les empreintes SHA-256 et les journaux d’essai. Les exécutables, `GameAssembly.so` et `global-metadata.dat` ont conservé leurs empreintes après installation. Après désinstallation et retrait des journaux générés, les copies étaient identiques aux builds de référence.

**Essais effectués.** Avec les deux paquets installés et les deux processus lancés, j’ai posé un bloc depuis Polarité, empilé un second bloc en visant sa face supérieure, retiré ce second bloc, puis réutilisé sa case. Le journal du processus Atelier confirme chaque décision. Il confirme aussi `ERR OCCUPIED` pour une demande sur une case occupée. Sur les copies de développement, j’ai également vérifié une pose latérale, une pose par la face inférieure sous une passerelle et l’appui sur le deuxième bloc en gravité inversée ; la détection originale a rapporté `originalM07=True`.

**Limites restantes.** L’appui en gravité inversée n’a pas été répété avec les archives finales installées. Les blocs sont magenta, la vérification locale du décor n’est pas volumique, et un redémarrage de Polarité seul ne resynchronise pas ses blocs. Deux lancements de développement ont échoué avec `Exclusion ranges overlap` et `SIGABRT (6)` ; le lancement suivant et l’essai des paquets ont réussi.
````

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
