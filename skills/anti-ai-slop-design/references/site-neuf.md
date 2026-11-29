# Site neuf — le chemin sans rien à extraire

Sur un site existant, le travail consiste à extraire (les couleurs du CSS, le motif déjà là) puis à retirer (les neuf signatures). Sur un site neuf, il n'y a rien à extraire et rien à retirer : **tout est décision**. Le risque change de nature — ce n'est plus « ressembler à tous les autres », c'est « produire huit pages cohérentes et vides ».

L'ordre est contraignant, et l'inverser est l'erreur la plus fréquente : **la promesse, puis le repère, puis le système, puis une page.** Commencer par les couleurs produit un site qui a l'air fini et ne dit rien.

## 1. Trois phrases avant la moindre couleur

Écrire en toutes lettres, avant d'ouvrir un éditeur :

1. **Ce que c'est** — le format, pas la catégorie. « un brief audio de 5, 10 ou 15 minutes », pas « une plateforme d'information ».
2. **Pour qui, à quel moment** — la personne et l'instant. « quelqu'un qui va au travail », pas « les professionnels ».
3. **Ce que ça remplace** — le concurrent réel, celui que la personne utilise déjà. C'est la phrase qui donne le ton de toute la page, et celle qu'on oublie.

**Le test avant de continuer** : remplacer le nom du produit par celui d'un concurrent. Si les trois phrases tiennent encore, ce n'est pas une promesse, c'est une catégorie. Recommencer.

**Le second test, sur la formulation** : la promesse doit contenir **un sujet concret et une contrainte**. « L'essentiel de l'actu tech et business, en 5, 10 ou 15 minutes » — sujet et contrainte. « Réinventez votre façon de vous informer » — rien.

### Les formulations qui trahissent un site neuf

- « La solution tout-en-un pour… » — aucune décision prise.
- « Pour les équipes modernes », « pour les ambitieux » — personne.
- « Boostez / libérez / transformez » — un verbe qui ne dit pas ce que fait le produit.
- Un superlatif sans preuve (« le plus rapide », « le n°1 ») : sur un site neuf il n'y a rien derrière.
- Deux promesses dans la même phrase — signe qu'aucune n'a été choisie.

Écrire la phrase retenue en tête du `DESIGN.md`, section « L'idée ». C'est elle qui tranchera les arbitrages suivants, notamment en cas de désaccord sur une couleur.

## 2. Le repère de marque : une recherche, pas une ligne

C'est la décision la plus lourde d'une marque neuve, et la plus souvent expédiée. Un repère est **un motif que le produit possède en propre et qui subsiste quand le logo disparaît** — c'est la phrase de Paul Rand : le design porte la marque même quand elle n'est pas là.

### Où le chercher, dans cet ordre

1. **Le nom.** S'il contient une image, elle est déjà à moitié trouvée (Cadence → une mesure ; My News Brief → des sources qui convergent).
2. **Le geste du métier.** Ce que la personne fait de ses mains avec ce produit : mesurer, comparer, parcourir, annoter, trier, attendre.
3. **Le moment d'usage.** L'heure, le lieu, la lumière : le trajet du matin et une revue de fin de mois n'ont pas les mêmes couleurs.
4. **L'unité de valeur.** Ce qu'on compte : des minutes, des lignes, des kilomètres, des points, des euros.
5. **Jamais le logo de la catégorie.** Voir la table ci-dessous.

### Les repères déjà pris

Ils sont pris parce que tous les produits de la catégorie les utilisent, pas parce qu'ils sont mauvais. Les reprendre, c'est signer son appartenance à la catégorie.

| Catégorie | Repère épuisé |
|---|---|
| Audio, podcast, musique | l'onde sonore, les barres de fréquence, le casque |
| Photo, vidéo | l'obturateur, le diaphragme, le cadre de visée |
| Données, analytics | la grille, la courbe qui monte, le camembert |
| Argent, finance | la carte bancaire, la pièce, le graphique en bougies |
| Outil de développeur | les chevrons `<>`, le curseur de terminal, l'accolade |
| IA, produit « intelligent » | l'étincelle, le nœud, le cerveau, la sphère |
| Voyage | l'épingle de carte, l'avion, le globe |
| Santé, bien-être | la feuille, le cœur, la goutte |
| Éducation | le chapeau de diplômé, le livre ouvert |
| Ménage, entretien | l'étincelle, la bulle, le plumeau |

Si le seul repère trouvé figure dans cette table, ce n'est pas un repère, c'est la catégorie. Chercher plus loin, ou prendre l'angle voisin : une onde devient une mesure, un obturateur devient un cadre de tirage, une bulle devient une trace qui s'efface.

### Les trois tests du repère

1. **Test de distance** (l'idée de Ramp, reconnaissable de loin) : réduit à 96 px de large, le reconnaît-on ? Un dégradé et une illustration détaillée échouent tous les deux.
2. **Test de la règle unique** : peut-on le dessiner avec une forme, un trait ou une trame — quelque chose qu'un SVG de dix lignes produit ? Sinon ce n'est pas un repère, c'est une illustration.
3. **Test de propriété** : dit-il quelque chose que seul ce produit peut dire ? « Des sources qui convergent vers une écoute » ne vaut que pour un agrégateur audio.

### Chaque apparition doit faire un travail

Le repère est une forme qui **accompagne un fait**, pas un ornement posé à côté. C'est la règle qui manque le plus souvent : un motif juste au départ devient du décor à sa troisième apparition gratuite, et retombe dans le slop qu'on voulait éviter.

Pour chaque emplacement, écrire dans le `DESIGN.md` ce que le repère **mesure, ferme ou compte** à cet endroit :

| Emplacement | Travail du repère |
|---|---|
| le logo | il est le nom — le trait ferme le mot |
| un total, un montant | il ferme le chiffre (le double trait d'un total) |
| une donnée, une jauge | il porte la mesure (un cran = une unité) |
| un séparateur de section | il compte les sections, ou il n'existe pas |
| l'image de partage | il est le seul élément lisible en vignette |

Un emplacement où le repère ne fait rien de cette liste se supprime. Test : retirer le motif. Si rien ne manque, il décorait. C'est vrai du trait, du filet, de la trame comme du point.

Le repère s'écrit dans le `DESIGN.md` (« Une marque, un repère ») avec **trois à cinq emplacements**, chacun avec son travail. Au-delà de cinq, ce n'est plus un repère, c'est un décor.

### L'artefact

Ramp va un cran plus loin que la cohérence : la carte bancaire elle-même se personnalise, donc le client emporte la marque dans sa poche. Pour un site neuf, nommer **un artefact** que le système doit atteindre hors du site : l'e-mail de confirmation, l'image de partage, la facture, la notification. C'est souvent le seul contact que la personne aura avec la marque, et le seul endroit où la cohérence se vérifie vraiment.

## 3. Le système, puis une page — pas huit

Le `DESIGN.md` se remplit avec `references/design-md.md`, dans l'ordre de sa section « Démarrer de zéro » : repère, familles, palette, échelle, composants.

Puis **une page, et une seule** à la première passe. Sur un site neuf, la tentation est de produire l'accueil, les tarifs, la page produit, le blog et la FAQ d'un coup : cinq pages cohérentes, aucune convaincante, et une promesse jamais éprouvée.

### Ce que le premier écran doit répondre, dans l'ordre

1. **Qu'est-ce que c'est ?** — la phrase de l'étape 1, au-dessus de la ligne de flottaison, sans métaphore.
2. **Pour qui, à quel moment ?** — la deuxième phrase, ou une image qui la rend évidente.
3. **Qu'est-ce que je fais maintenant ?** — une seule action, nommée par ce qu'elle donne (« écouter le brief de 10 min », pas « Découvrir »).
4. **Est-ce que c'est pour moi ?** — la preuve : un prix, un exemple réel, une capture du produit, un nom d'utilisateur. Sur un site neuf sans preuve, **c'est la démonstration qui sert de preuve** : l'objet lui-même, montré et manipulable.
5. **Et si je ne veux pas m'inscrire ?** — une sortie sans compte : lire, écouter, voir un exemple. Elle évite le mur qui fait partir.

Si l'une des cinq manque, la page n'est pas finie, quelle que soit sa beauté.

### La deuxième page

Une seule, choisie par la décision que la personne doit prendre : pour un produit payant, les tarifs ; pour un produit qui se juge à l'usage, un exemple complet et réel. Rien avant d'avoir vu quelqu'un s'en servir.

## 4. Les trous, assumés

Un site neuf n'a ni clients, ni chiffres, ni témoignages. Le réflexe d'un modèle est de les inventer : un logo de client grisé, « +2 000 utilisateurs », une citation attribuée à un prénom. C'est le seul défaut qui ne se corrige pas après publication.

Règle : **la page se lance avec ce qui existe.** Ce qui manque ne s'écrit pas, il se liste à la fin du `DESIGN.md`, dans une section « À remplir » — pour chaque trou, l'endroit exact où il ira et sa forme attendue :

| Manque | Où il ira | Forme attendue |
|---|---|---|
| preuve sociale | sous le premier écran | trois utilisateurs réels, avec leur métier |
| chiffre d'usage | section preuve | un nombre mesuré, avec sa date |
| prix | premier écran ou tarifs | le prix réel, ou rien |

Une page sans preuve tient très bien si elle montre l'objet. Une page avec une fausse preuve ne se rattrape pas.

### L'objet de démonstration

Sans client réel, c'est l'objet qui sert de preuve : un devis rempli, un brief en cours, une sortie du dimanche. Cet objet contient forcément des valeurs — des montants, des noms, des dates. Trois règles, dans cet ordre :

1. **Faire l'objet avec des valeurs plausibles, et le dire une fois.** Un devis de démonstration a besoin de montants ; les laisser vides en fait un gabarit illisible qui ne prouve rien. Écrire « exemple » à un seul endroit visible, jamais répété sur chaque ligne.
2. **Jamais de nom propre inventé.** « Client : exemple », ou rien — pas « Karim B., plombier à Lyon ». Un nom crédible est la seule chose que le lecteur prendra pour un vrai client, et c'est justement celle qu'on ne peut pas fabriquer.
3. **L'objet ne s'invente pas de performance.** Des montants de devis, oui. « 2 % par devis », « 3 h économisées par semaine », « 1 240 artisans », non : ce ne sont plus des exemples, ce sont des résultats.

### Ne pas avouer les trous sur la page

Ce qui manque va dans le `DESIGN.md`, pas à l'écran. Une section « ce qui manque encore », un badge « à venir » ou une mention « site en construction » transforme une page neuve en brouillon public : elle attire l'œil sur l'absence au lieu de le laisser sur l'objet. La page se tait sur ce qu'elle n'a pas ; le fichier, lui, garde la liste.

## 5. Le critère de fin, pour un site neuf

Le test du logo ne s'applique pas : il n'y a pas encore de marque à reconnaître. Le remplacer par deux tests qui, eux, ont une prise :

- **Le test des trois captures.** Produire la page, puis deux captures de concurrents réels, en niveaux de gris, à la même taille. Les montrer à quelqu'un qui ne connaît pas le produit : s'il ne peut pas désigner la nouvelle, ce n'est pas fini — elle ressemble à la catégorie.
- **Le test de l'objet.** Cacher le nom et le titre, garder le repère et la mise en page : devine-t-on ce que le produit **fait** ? Pas son secteur : ce qu'il fait.

Puis la vérification de cohérence : aucune des neuf signatures (`references/signes-ai-slop.md`) ne doit subsister. Sur un site neuf, elles arrivent par défaut, avant même qu'on les remarque.
