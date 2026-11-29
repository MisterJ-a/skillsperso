---
name: anti-ai-slop-design
description: Repérer et corriger le « look IA » d'un site ou d'une UI, et écrire ses choix de design une seule fois dans un DESIGN.md pour que l'agent les respecte sur chaque nouvel écran — d'après le talk de Chip Dong Lim (ex-lead designer Grab) « Why All AI-Generated Websites Look the Same ». À utiliser dès qu'on dit qu'un site « fait IA », « fait générique », « ressemble à tous les autres », qu'on demande un audit visuel, une refonte de marque, de la cohérence entre pages, un design system, un DESIGN.md, ou qu'on colle une capture d'écran ou une URL à améliorer — et aussi pour un site neuf ou une marque neuve (« je pars de zéro », « je n'ai pas encore de charte »), où le skill pose la promesse, le repère de marque et le système avant la première page.
---

# Sortir un site du look IA

La thèse : **tout le monde peut construire, presque personne ne ressemble à soi.** Le problème n'est pas la qualité du code, c'est l'absence de règles de marque : sans elles, un modèle reproduit la moyenne de ce qu'il a vu — eyebrow title, dégradé violet, emoji en icône.

Deux conséquences qui dirigent tout le travail :

1. **L'UI *est* la marque.** On reconnaît Netflix, Grab et DBS sans logo, à la disposition et aux composants. Donc juger une page sur sa structure, pas sur son logo.
2. **Le goût se code.** Un design system écrit une fois (un `DESIGN.md`) transforme des décisions esthétiques en contraintes qu'un agent suit sur chaque nouvel écran. C'est ça qui empêche le slop de revenir à la page suivante.

## Trois modes

| Demande | Mode | Livrable |
|---|---|---|
| « ça fait IA », audit, avis, capture collée | **Audit** | verdict + liste de ce qui trahit, avec le correctif de chacun |
| refonte d'un site existant, cohérence entre pages | **Construire sur l'existant** | `DESIGN.md` extrait du site, puis les pages qui le suivent |
| site neuf, marque neuve, « je pars de zéro » | **Construire de zéro** | promesse + repère + `DESIGN.md`, puis **une** page |
| les deux à la fois | **Construire après audit** | audit court, puis `DESIGN.md`, puis la page |

Trois situations, trois points d'entrée. La distinction qui compte : **sur un site existant on extrait puis on retire ; sur un site neuf tout est décision, et l'ordre des décisions est le travail.**

Si l'utilisateur ne fournit ni URL ni capture, demander l'un des deux — sauf s'il n'y a pas encore de site : dans ce cas le chemin est `references/site-neuf.md` et il n'y a rien à auditer.

## Procédure — sur un site existant

### 1. Lire la page comme un inconnu — le test du logo

Masquer mentalement le logo et le nom. Si on ne peut pas dire de quelle marque il s'agit, ou ce que l'entreprise vend, le diagnostic est déjà posé : la page ne porte aucune identité, elle occupe une page.

Le cas d'école du talk : un restaurant de barbecue coréen à volonté dont le site est indiscernable d'un site de startup tech. La page ne dit pas ce qu'elle vend.

### 2. Chercher les neuf signatures

Passer la page au crible de `references/signes-ai-slop.md`, qui donne pour chaque signature ce qu'on voit et le correctif. Les neuf : eyebrow title décoratif, dégradé de titre sans raison de marque, monospace en décoration, rangée de pill badges, mur de liens sans hiérarchie, actions concurrentes, emoji en icône, mascotte générique, layout répété.

Nommer l'élément et son emplacement (« l'eyebrow au-dessus du H1 du hero »), jamais « le design est générique ». Une critique qu'on ne peut pas pointer du doigt ne se corrige pas.

### 3. Chercher ce qui manque, pas seulement ce qui dépasse

Les signatures sont des ajouts. Le slop a aussi des absences, et ce sont souvent elles qui coûtent le plus :

- **Un seul registre** : six sections bâties sur la même grille gauche/droite, une seule ambiance du haut en bas.
- **Aucune présence humaine ni atmosphère** : pas de photo, pas de lieu, pas de texture — rien à quoi se raccrocher.
- **Rien de spécifique** : les chiffres, les clients, la ville, le métier sont absents ou remplaçables par ceux de n'importe quel concurrent.

### 4. Écrire les règles — `DESIGN.md`

C'est le cœur du travail, et ce qui distingue une refonte d'un simple nettoyage. Gabarit complet, procédure d'extraction depuis un site existant et checklist de démarrage à zéro : `references/design-md.md`.

Le principe qui gouverne le fichier : chaque ligne doit être **une contrainte vérifiable**, pas une intention (« titres en serif, corps en sans, corps 17 px, chasse 62 signes » ; pas « typographie élégante »). Une règle qu'un agent ne peut pas enfreindre par accident n'est pas une règle.

Extraire d'abord, inventer ensuite : les couleurs, polices et rayons d'un site existant se lisent dans sa feuille de style, ils ne se devinent pas. Citer la source de chaque valeur dans `DESIGN.md` quand elle vient du site.

### 5. Construire en référençant le fichier, jamais en le récitant

Quand une page est demandée, la demande indique le fichier et le contenu, pas les styles : « en suivant `DESIGN.md`, crée l'écran X qui fait Y ». Si les couleurs et les polices sont recopiées dans le prompt, elles divergent en trois écrans.

Pour une page qui n'existe pas encore, la preuve que le système tient est qu'elle sorte cohérente **sans nouvelle décision de design**. C'est le test du talk : le dashboard puis le centre d'aide générés à partir du seul fichier de design system.

### 6. Varier le rythme

Une page de slop est une page qui répète. Prévoir deux ou trois gabarits de section (pleine largeur éditoriale, grille, bloc illustré) et alterner. Une illustration ou une couleur de fond par famille de contenu — c'est ce que fait la refonte de My News Brief, un fond distinct par rubrique — suffit à créer un rythme sans nouveau composant.

### 7. Auditer sa propre sortie avant de livrer

Repasser la page produite à l'étape 1 et 2, comme si elle venait d'ailleurs. Trois vérifications suffisent :

- **Test du logo** : logo masqué, la marque est-elle encore identifiable ?
- **Test de répétition** : deux sections consécutives partagent-elles la même structure ?
- **Test du remplaçable** : si on remplace le nom par celui d'un concurrent, la page tient-elle encore ? Si oui, elle n'a pas d'identité.

Corriger ce qui échoue avant de montrer, et le dire une ligne dans la livraison.

## Procédure — site neuf

Ici on ne peut rien extraire : ni CSS à lire, ni repère déjà là. Les étapes 1 à 3 ne s'appliquent pas ; les étapes 4 et 5 (écrire le fichier, construire en le référençant) restent, précédées de deux décisions qui n'existent pas sur un site existant. Détail complet : `references/site-neuf.md`.

**1. Trois phrases avant la moindre couleur.** Ce que c'est (le format, pas la catégorie), pour qui et à quel moment, ce que ça remplace. Test : remplacer le nom par celui d'un concurrent — si les phrases tiennent encore, c'est une catégorie, pas une promesse.

**2. Le repère de marque, comme une recherche.** Une image du nom, un geste du métier, un moment d'usage, une unité de valeur — jamais le logo épuisé de la catégorie (onde pour l'audio, étincelle pour l'IA, courbe pour la data, carte pour la finance). Trois tests : lisible à 96 px, dessinable en dix lignes de SVG, vrai pour ce produit seul. Et chaque apparition doit faire un travail — fermer un total, porter une mesure, compter une section. Un motif posé pour décorer se supprime.

**3. Le `DESIGN.md`, puis une page et une seule.** Le premier écran répond à cinq questions dans l'ordre : ce que c'est, pour qui et quand, quoi faire maintenant, est-ce pour moi, et comment sortir sans compte. Les pages suivantes attendent qu'on ait vu quelqu'un s'en servir.

**4. Les trous, assumés.** Pas de client grisé, pas de « +2 000 utilisateurs », pas de nom propre inventé, pas de résultat chiffré. Ce qui manque va dans une section « À remplir » du `DESIGN.md`, avec son futur emplacement — et **ne s'avoue pas sur la page**. Sans preuve, c'est **l'objet montré** qui sert de preuve : un devis rempli, une sortie en cours, avec des valeurs plausibles et une seule mention « exemple ». 

**Fini quand**, pour un site neuf : le test du logo ne s'applique pas (pas encore de marque). À la place — la page tient à côté de deux captures de concurrents en niveaux de gris, et nom masqué, on devine ce que le produit *fait*.

## Le format de livraison

**Calibrer sur la demande** — c'est ce qui se rate le plus :

- « ça fait IA ? », « un avis », capture collée seule → **15 à 25 lignes** : verdict en une phrase, les signatures trouvées avec leur emplacement et leur correctif (3 à 6 max), rien d'autre. Pas de `DESIGN.md`, pas de section « stratégie de marque ».
- « refais-le », « refonte », « nouvelle page » → `DESIGN.md` + la page, plus un résumé de 5 lignes de ce qui change.
- « design system » seul → `DESIGN.md`, et proposer la page de démonstration plutôt que de la produire.
- site neuf, « je pars de zéro » → les trois phrases de promesse, le repère, le `DESIGN.md`, **une** page, et la liste « À remplir » des preuves manquantes. Signaler dans la livraison les décisions qui restent au goût de l'utilisateur (familles de polices, température de la palette).

Pour un audit :

```
# <site> — audit
Verdict : <une phrase, avec le test du logo>
## Ce qui trahit
| Emplacement | Signature | Correctif |
## Ce qui manque
<2 à 4 lignes : registre unique, aucune présence, rien de spécifique>
## À faire en premier
<3 actions max, de la plus rentable à la moins>
```

## Règles

- **Ne jamais inventer un fait de marque.** Client, chiffre, prix, témoignage, ville : en gabarit (`<nombre> clients`) ou omis. Une page qui ment n'est pas une page qui a du caractère.
- **Ne pas copier un design system existant** (getdesign.md, un concurrent) : s'en inspirer pour les rapports de taille et de couleur, puis décider.
- **Une seule action primaire par écran.** Le reste en secondaire, ou derrière une divulgation progressive.
- **Les emoji ne sont pas des icônes.** Un pack, une graisse, une taille optique.
- **Chaque couleur et chaque police vient du `DESIGN.md`** ou y entre avant d'être utilisée.
- **Signaler** ce qui reste du goût personnel de l'utilisateur (le sien ou celui du fichier), sans le présenter comme un fait.

## Fichiers

- `references/signes-ai-slop.md` — les neuf signatures, le test des 60 secondes, la refonte My News Brief avant/après. À lire à l'étape 2.
- `references/site-neuf.md` — le chemin sans rien à extraire : la promesse en trois phrases, le repère de marque comme une recherche, les repères déjà pris par catégorie, les cinq questions du premier écran, les preuves manquantes. À lire dès qu'il n'y a pas encore de site.
- `references/design-md.md` — gabarit `DESIGN.md`, extraction depuis un site, démarrage à partir de zéro, ressources. À lire à l'étape 4.
- `references/source-video.md` — déroulé minuté du talk, ce que ce skill ajoute, ce qui a été écarté.

## Fini quand

**Site existant** : la page passe le test du logo, aucune des neuf signatures ne subsiste, et chaque valeur de style vient du `DESIGN.md`.

**Site neuf** : le `DESIGN.md` existe et chaque valeur y est chiffrée ; une page est livrée ; le même écran tient à côté de deux concurrents en niveaux de gris ; et aucune preuve n'est inventée — ce qui manque est listé dans « À remplir ».
