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

## Audit des citations

J’ai vérifié que la documentation de REA mentionne la prise en charge des assemblages .NET. Le passage que j’ai consulté ne précise pas quels détails REA fournit sur ces assemblages. Je dois encore vérifier ce que l’outil peut extraire et si ces indices m’aident à expliquer une mécanique dans le jeu. [Documentation de REA](https://github.com/morluto/rea)

Dans le guide d’analyse .NET, j’ai confirmé que REA peut lire les métadonnées et les instructions CIL d’un assemblage .NET au format PE/CLI sans l’exécuter. Les résultats peuvent inclure les signatures et le corps des méthodes. Le guide précise que cette inspection ne décode pas IL2CPP. Avant de choisir un jeu, je dois donc vérifier son format de compilation. Il faudra ensuite tester en jeu si les indices relevés expliquent la mécanique observée. [Guide d’analyse .NET de REA](https://github.com/morluto/rea/blob/main/docs/guides/managed/managed-code-analysis.md)

## Comparaison des démarches

La réponse de l’IA m’a donné une piste pour savoir quoi chercher dans la documentation. En lisant le guide de REA, j’ai confirmé que l’outil peut lire les métadonnées et les instructions CIL d’un assemblage .NET compatible sans exécuter son code. J’ai aussi relevé une limite que la réponse ne détaillait pas : cette méthode ne décode pas IL2CPP. Cette précision m’aide à choisir le jeu source, puisque son format détermine quels indices je pourrai examiner. [Guide d’analyse .NET de REA](https://github.com/morluto/rea/blob/main/docs/guides/managed/managed-code-analysis.md)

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

Dans [Assembly-CSharp.dll](/home/matheo/Documents/Codex/2026-11-25/v/outputs/Builds/Linux/Polarite3D/Polarite3D_Data/Managed/Assembly-CSharp.dll), **l’appui est recherché dans le sens de la gravité actuelle**. Ce constat vient d’une lecture statique des instructions CIL avec REA ; le jeu n’a pas été exécuté.

`Polarite3D.HasSupport` (`0x06000007`) appelle `Physics.SphereCast` et renvoie directement son résultat (IL 93–101). Le lancer part de la position du joueur, prend un rayon égal à `player.radius × 0,82`, et se dirige selon `Vector3.up × gravity` (IL 0–50). Sa portée vaut `player.height × 0,5 − player.radius × 0,82 + 0,12` ; l’appel utilise le masque de couches `-5` (IL 52–101). La méthode cherche donc une surface proche **sous** le joueur quand `gravity = -1`, et **au-dessus** quand `gravity = +1`. Elle ne vérifie pas séparément la normale de la surface touchée.

`Polarite3D.CanInvert` (`0x06000006`) refuse l’inversion tant que `Time.time < flipTime` (IL 0–11, 20–21). Une fois ce délai passé, elle renvoie le résultat de `HasSupport` (IL 13–19). Dans `Polarite3D.Update` (`0x06000005`), un nouvel appui sur **Espace** appelle `CanInvert` (IL 523–542). Si celui-ci réussit, `Update` inverse le signe de `gravity`, remet la vitesse verticale à zéro et fixe `flipTime` à `Time.time + 0,65` seconde (IL 544–580).

En jeu, cela signifie qu’il faut une surface détectée du côté vers lequel la gravité attire déjà le joueur, puis attendre la fin du délai avant de pouvoir inverser à nouveau. Le CIL établit cette règle prévue par le code ; le comportement des collisions reste à confirmer en jouant.

### Source et méthode

- DLL : `/home/matheo/Documents/Codex/2026-11-25/v/outputs/Builds/Linux/Polarite3D/Polarite3D_Data/Managed/Assembly-CSharp.dll`
- SHA-256 : `8ccfafc9cf6920efbbb5c1978300daeef63334fec7b1a7cddda89b141bdf0345`
- Analyse : REA, inspection statique des métadonnées et instructions CIL.

{{% /expand %}}

### Mes observations en jeu

Quand il n’y a aucune surface dans le sens de la gravité, je tombe dans le vide. Quand j’atteins une surface, au sol ou au plafond, je peux m’y appuyer et inverser la gravité de nouveau. Ça confirme la prédiction de REA sur le rôle de l’appui.

Pour le mod, je pourrai vérifier si un bloc posé sous une passerelle sert lui aussi d’appui et permet une nouvelle inversion.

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
