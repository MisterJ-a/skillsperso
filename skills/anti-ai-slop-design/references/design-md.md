# DESIGN.md — écrire ses choix une seule fois

Un `DESIGN.md` est le fichier que l'agent lit avant de produire le moindre écran : il transforme des décisions esthétiques en contraintes vérifiables. C'est la réponse au problème du talk — un modèle sans règles produit la moyenne de son entraînement.

Deux façons de le remplir, et une seule règle : **ne rien inventer qui existe déjà**. Pour un site existant, on extrait ; pour un projet neuf, on décide et on documente.

## Le gabarit

À copier tel quel. Les valeurs entre `< >` sont à remplacer ; supprimer une section est préférable à la remplir de vide.

```markdown
# DESIGN.md — <nom du produit>

## L'idée
<2 phrases : ce que le produit fait, pour qui. La phrase que la page d'accueil
doit faire comprendre en 5 secondes.>

## Une marque, un repère
<Le motif visuel que la marque possède en propre : une onde, un trait, une
matière, un cadre. Une seule chose, utilisée partout, jamais deux.>

## Couleurs
| Rôle | Valeur | Usage |
|---|---|---|
| Fond | #<hex> | fond de page |
| Surface | #<hex> | cartes, panneaux |
| Texte | #<hex> | corps de texte, contraste ≥ 4,5:1 sur le fond |
| Texte secondaire | #<hex> | labels, légendes |
| Accent | #<hex> | la seule couleur qui appelle à l'action |
| Accent doux | #<hex> | fonds d'accent, 10 % d'opacité |
| Bordures | #<hex> | séparateurs 1 px |

Interdit : dégradé sur du texte, couleur hors de cette table, accent sur plus
d'un bouton par écran.

## Typographie
| Rôle | Police | Taille | Interligne | Graisse | Chasse |
|---|---|---|---|---|---|
| Display (H1) | <famille> | <px> | <ratio> | <poids> | <em> |
| Titre de section (H2) | <famille> | <px> | <ratio> | <poids> | <em> |
| Corps | <famille> | <px> | <ratio> | <poids> | <em> |
| Label / bouton | <famille> | <px> | <ratio> | <poids> | <em> |
| Chiffre / donnée | <famille> | <px> | <ratio> | <poids> | <em> |

Chargement : <une seule famille variable si possible ; au-delà de deux familles,
justifier ici pourquoi>.

Chasse : max <62> signes pour le corps de texte, max <20> mots par ligne de titre.

## Espacement et grille
- Échelle : <4, 8, 12, 16, 24, 32, 48, 64, 96> px. Aucune valeur hors échelle.
- Largeur de contenu : <1120> px, gouttière <24> px, marges <24> px mobile.
- Rythme vertical entre sections : <96> px desktop, <64> px mobile.

## Rayons et élévation
| Élément | Rayon | Ombre |
|---|---|---|
| Bouton | <px> | <aucune / valeur> |
| Carte | <px> | <valeur> |
| Champ | <px> | <aucune> |

Une seule famille de rayons. Des angles droits partout valent mieux que trois
rayons différents.

## Iconographie
- Pack : <nom, une seule famille>.
- Taille : <16 / 20 / 24> px. Graisse : <...>.
- Interdit : emoji en icône, icônes de packs mélangés, icônes de remplissage
  et de contour sur le même écran.

## Imagerie
- Photographie : <réelle, quel sujet, quel cadrage, quel traitement>.
- Illustration : <une main, une technique, une palette>.
- Interdit : <mascotte sans histoire, visuel 3D générique, motif « blob »>.

## Composants — anatomie
| Composant | Structure | États |
|---|---|---|
| Bouton primaire | <hauteur, padding, rayon, fond accent, texte> | repos, survol, actif, focus visible, désactivé, chargement |
| Bouton secondaire | <contour, fond transparent> | idem |
| Champ | <hauteur, bordure, label au-dessus> | repos, focus, erreur, rempli, désactivé |
| Carte | <padding, bordure, rayon> | repos, survol si cliquable |
| Pill / badge | <usage : catégories uniquement, jamais des arguments> | — |

## Gabarits de section
1. **<Éditorial>** — pleine largeur, un titre, un paragraphe, un visuel.
2. **<Grille>** — 2 ou 3 colonnes égales, cartes.
3. **<Bloc illustré>** — texte d'un côté, illustration de l'autre, alternance du sens.

Une page ne répète jamais deux fois de suite le même gabarit.

## Le test du logo
La marque reste identifiable si on masque le logo : <ce qui le garantit — le
motif, la palette, la typo, la mise en page>.

## Ce qu'on ne fait pas
- <liste courte et concrète : dégradé de titre, eyebrow décoratif, pill badges
  en argumentaire, mur de liens, mascotte, monospace décoratif, seconde action
  primaire>
```

## Extraire depuis un site existant

C'est le chemin du talk pour un site qu'on veut garder mais dont on veut figer l'identité. L'ordre compte : on lit les valeurs réelles avant de décider quoi que ce soit.

1. **Ouvrir le site et lire sa feuille de style.** Les couleurs, familles et rayons sont dans le CSS ; les deviner à l'œil donne des valeurs fausses de quelques pourcents, ce qui suffit à casser la cohérence.
   ```
   # couleurs réellement utilisées, par fréquence
   curl -s <url> | grep -oE '#[0-9a-fA-F]{6}' | sort | uniq -c | sort -rn | head -20
   # familles déclarées
   curl -s <url> | grep -oE 'font-family:[^;}]*' | sort -u
   ```
   Sur un site en JavaScript, le CSS est dans les fichiers liés : les récupérer avec leurs URL absolues.
2. **Nommer la marque en propre.** Chercher ce que le site possède déjà et que personne d'autre n'a : un motif, une façon de cadrer les images, un contraste de familles. S'il n'y en a aucun, c'est la décision à prendre à l'étape suivante — pas une ligne à laisser vide.
3. **Trier ce qui reste contre ce qui part.** Les neuf signatures (`references/signes-ai-slop.md`) partent. Les valeurs extraites à l'étape 1 restent, sauf si l'une d'elles est précisément la signature (le dégradé, le violet par défaut).
4. **Écrire le fichier avec les valeurs réelles**, en citant dans un commentaire la source de chaque valeur non évidente : `<!-- extrait de styles.css, ligne 412 -->`. Un fichier dont on ne sait plus d'où viennent les valeurs ne se maintient pas.
5. **Choisir un repère de marque** si le point 2 n'en a pas trouvé : le nom, le métier ou la promesse du produit doit en suggérer un. Une onde pour un brief audio, un trait de mesure pour un outil de données. Un seul, documenté, utilisé partout.

## Démarrer de zéro

Deux ressources citées dans le talk, à utiliser comme références et non comme modèles à copier :

- **getdesign.md** — les design systems documentés d'entreprises connues (Airbnb, Apple, Binance, Cursor…), avec leurs couleurs et leurs familles. Utile pour voir comment un système se décrit, et pour les rapports de taille entre display, titre et corps.
- **fontpair.co/playground** — les appariements de polices, avec la possibilité de changer le couple. Utile pour trancher un display + corps sans acheter de police.

La règle du talk sur ce point : **s'inspirer, ne pas copier**. Un système recopié d'Apple donne un site qui ressemble à Apple, ce qui est exactement le problème qu'on cherche à résoudre.

Décisions à prendre dans cet ordre, parce que chacune contraint la suivante :

1. **Le repère de marque** (le motif propre). Tout le reste en découle.
2. **Les deux familles** — un display avec du caractère, un corps neutre et lisible. Une seule famille bien réglée bat deux familles mal appariées.
3. **La palette** — une couleur d'accent, un fond, une échelle de gris. Pas de dégradé.
4. **L'échelle d'espacement** et les rayons.
5. **Les composants** — bouton, champ, carte, dans cet ordre : ce sont les trois qui reviennent sur chaque écran.

## Écrire les règles pour qu'un agent les suive

Ce qui fait qu'un `DESIGN.md` tient dans le temps, au-delà de son contenu :

- **Chiffrer.** « Corps 17 px, interligne 1,6 » se vérifie ; « texte confortable » non.
- **Interdire explicitement** les trois ou quatre choses qui reviennent : c'est la section « ce qu'on ne fait pas ». Un agent qui n'a pas d'interdit réintroduit le dégradé.
- **Nommer les valeurs, jamais les intentions.** « Accent #C2410C » et non « orange chaleureux ».
- **Une seule source.** Les couleurs et polices vivent dans le fichier, pas recopiées dans un prompt, un commentaire ou un composant. Une valeur qui existe en deux endroits divergera.
- **Le fichier à la racine du projet**, nommé `DESIGN.md`, lu avant toute génération d'écran.

## Le prompt de référence

Forme à utiliser pour toute nouvelle page, et à ne pas remplacer par la liste des styles :

```
En suivant DESIGN.md, crée <l'écran> qui permet à <l'utilisateur> de <faire
quoi>. Utilise uniquement les composants, couleurs et gabarits de section du
fichier. N'introduis aucun style qui n'y figure pas ; si un besoin n'y est pas
couvert, dis-le au lieu de décider.
```

La dernière phrase est celle qui fait la différence : elle transforme une règle en contrainte, parce qu'elle oblige à signaler le manque au lieu de l'inventer.
