---
name: anti-ai-slop-design
description: Repérer et corriger le « look IA » d'un site ou d'une UI, puis écrire ses choix de design une seule fois dans un DESIGN.md pour que l'agent les respecte sur chaque nouvel écran — d'après le talk de Chip Dong Lim (ex-lead designer Grab) « Why All AI-Generated Websites Look the Same ». À utiliser dès qu'on dit qu'un site « fait IA », « fait générique », « ressemble à tous les autres », qu'on demande un audit visuel, une refonte de marque, de la cohérence entre pages, un design system, un DESIGN.md, ou qu'on colle une capture d'écran ou une URL à améliorer — même sans prononcer le mot « slop ».
---

# Sortir un site du look IA

La thèse : **tout le monde peut construire, presque personne ne ressemble à soi.** Le problème n'est pas la qualité du code, c'est l'absence de règles de marque : sans elles, un modèle reproduit la moyenne de ce qu'il a vu — eyebrow title, dégradé violet, emoji en icône.

Deux conséquences qui dirigent tout le travail :

1. **L'UI *est* la marque.** On reconnaît Netflix, Grab et DBS sans logo, à la disposition et aux composants. Donc juger une page sur sa structure, pas sur son logo.
2. **Le goût se code.** Un design system écrit une fois (un `DESIGN.md`) transforme des décisions esthétiques en contraintes qu'un agent suit sur chaque nouvel écran. C'est ça qui empêche le slop de revenir à la page suivante.

## Deux modes

| Demande | Mode | Livrable |
|---|---|---|
| « ça fait IA », audit, avis, capture collée | **Audit** | verdict + liste de ce qui trahit, avec le correctif de chacun |
| refonte, nouvelle page, design system, cohérence | **Construire** | `DESIGN.md` puis les pages qui le suivent |
| les deux à la fois | **Construire après audit** | audit court, puis `DESIGN.md`, puis la page |

Si l'utilisateur ne fournit ni URL ni capture, demander l'un des deux avant de commencer : un audit de slop sur une description est une devinette.

## Procédure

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

## Le format de livraison

**Calibrer sur la demande** — c'est ce qui se rate le plus :

- « ça fait IA ? », « un avis », capture collée seule → **15 à 25 lignes** : verdict en une phrase, les signatures trouvées avec leur emplacement et leur correctif (3 à 6 max), rien d'autre. Pas de `DESIGN.md`, pas de section « stratégie de marque ».
- « refais-le », « refonte », « nouvelle page » → `DESIGN.md` + la page, plus un résumé de 5 lignes de ce qui change.
- « design system » seul → `DESIGN.md`, et proposer la page de démonstration plutôt que de la produire.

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
- `references/design-md.md` — gabarit `DESIGN.md`, extraction depuis un site, démarrage à partir de zéro, ressources. À lire à l'étape 4.
- `references/source-video.md` — déroulé minuté du talk, ce que ce skill ajoute, ce qui a été écarté.

## Fini quand

La page passe le test du logo, aucune des neuf signatures ne subsiste, et chaque valeur de style vient du `DESIGN.md`.
