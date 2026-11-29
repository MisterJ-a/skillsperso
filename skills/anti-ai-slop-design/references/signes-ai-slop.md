# Les neuf signatures du slop

Chaque signature suit le même format : **ce qu'on voit** → **pourquoi ça trahit** → **le correctif**. Le talk de Chip Dong Lim les montre sur deux sites vibe-codés anonymes, puis sur la refonte de My News Brief.

## 1. L'eyebrow title décoratif

**Ce qu'on voit.** Une ligne courte en petites capitales juste au-dessus du H1 : « POUR LES ÉQUIPES MODERNES », « NOUVEAU », « BUILT FOR SPEED ».

**Pourquoi ça trahit.** Les modèles l'ont vu sur des sites SaaS qui l'utilisaient pour porter une information réelle (une catégorie, une nouveauté datée). Recopié sans le contenu, il devient un ornement qui occupe une ligne de hiérarchie pour ne rien dire.

**Le correctif.** Trois issues, dans l'ordre : le supprimer ; le remplacer par un fait vérifiable (« à partir de 9 €/mois », « utilisé par <nombre> équipes ») ; ou le garder comme vrai label de section et l'appliquer à toutes les sections, ce qui en fait un système et non une décoration.

## 2. Le dégradé sur le titre, sans raison de marque

**Ce qu'on voit.** Un H1 en dégradé violet-bleu, souvent avec un mot en italique ou en couleur. Le logo, lui, est noir et blanc.

**Pourquoi ça trahit.** Le dégradé vient de la culture « AI product » (les visuels de modèles, les interfaces de chat). Il ne vient pas de la marque : il n'y a aucune relation entre le logo, la palette et le titre. C'est une signature d'époque, pas une signature de marque.

**Le correctif.** Une seule couleur pleine, tirée de la palette réelle. Si un dégradé doit exister, il vient d'une couleur de marque documentée, il est réservé au décor (fond, visuel produit) et jamais au texte.

## 3. Le monospace en décoration

**Ce qu'on voit.** Un paragraphe, un label ou un chiffre en police à chasse fixe, sans que ce soit du code, une donnée technique ou un identifiant.

**Pourquoi ça trahit.** Le monospace vient des sites de développeurs et des IDE. Utilisé hors de ce contexte, il dit « tech » sans le dire, et se repère immédiatement — c'est le tic le plus reconnaissable du lot.

**Le correctif.** Monospace réservé à ce qui est réellement du code, une commande, un identifiant ou une donnée à aligner en colonne. Partout ailleurs, la police de corps du système.

## 4. La rangée de pill badges

**Ce qu'on voit.** Quatre à quatorze pastilles arrondies alignées sous le hero : « Instant results », « AI visibility test », « #1 in G2 », « Free forever ».

**Pourquoi ça trahit.** C'est une liste d'arguments de vente déguisée en navigation. Rien n'est cliquable, rien n'est hiérarchisé : l'œil ne sait pas où aller. Le nombre élevé est le signe — un modèle qui n'a pas d'argument fort en empile.

**Le correctif.** Garder les deux ou trois arguments qui pèsent, les écrire en phrases avec une preuve, et supprimer le reste. Si les pastilles portent des catégories réelles, en faire une navigation qui va quelque part.

## 5. Le mur de liens en petits caractères

**Ce qu'on voit.** Une grille de liens serrés, sans titre de groupe, sans hiérarchie, en 12 px gris.

**Pourquoi ça trahit.** Le pied de page dense est un motif d'application mature, copié sans la structure qui le rend lisible. Le résultat mélange deux intentions : chercher quelque chose et cliquer pour agir.

**Le correctif.** Trois à cinq groupes nommés, une colonne par groupe, une taille de texte lisible (14 px minimum), et les liens secondaires (mentions, confidentialité) séparés visuellement des liens de navigation.

## 6. Les actions concurrentes

**Ce qu'on voit.** Sur le même écran : un bouton primaire, un secondaire, une rangée de cartes cliquables, un champ de recherche, une pastille « essayer gratuitement » et un lien « se connecter » — tous de poids visuel comparable.

**Pourquoi ça trahit.** Personne n'a décidé ce que la page demande. L'utilisateur doit arbitrer entre chercher, s'inscrire, essayer et se connecter.

**Le correctif.** Nommer l'action unique de l'écran, lui donner le seul bouton plein, et descendre toutes les autres d'un cran (contour, lien texte, ou derrière une divulgation progressive). Une page = une décision.

## 7. L'emoji en icône

**Ce qu'on voit.** 🚀 ⚡ 🔒 🎯 en tête de chaque carte de fonctionnalité.

**Pourquoi ça trahit.** L'emoji est la solution par défaut quand aucune icône n'existe dans le système. Il change de dessin selon la plateforme, ne s'aligne pas sur la graisse du texte et n'a aucune cohérence entre eux.

**Le correctif.** Un pack d'icônes unique (une famille, une graisse, une taille optique), ou pas d'icône du tout si la carte n'en a pas besoin. C'est souvent la suppression qui gagne.

## 8. La mascotte générique

**Ce qu'on voit.** Un personnage rond et souriant, en 3D ou en flat, sans lien avec l'histoire de la marque — souvent un robot, un blob ou un animal.

**Pourquoi ça trahit.** Une mascotte fonctionne quand elle incarne quelque chose (un métier, un territoire, un nom). Générée, elle décore un espace vide et rend le site interchangeable.

**Le correctif.** Pas de mascotte sans histoire. À la place : une photographie réelle, une illustration de la main de quelqu'un, ou un visuel produit. Si une mascotte existe déjà dans la marque, la documenter dans le `DESIGN.md` avec son usage et ses interdits.

## 9. Le layout répété

**Ce qu'on voit.** La même grille gauche/droite répétée section après section, avec la même densité et la même ambiance du haut en bas. Le cas My News Brief : six répétitions du même duo de colonnes.

**Pourquoi ça trahit.** Un seul gabarit appliqué partout ne se lit pas comme de la cohérence, mais comme de l'absence de contenu à hiérarchiser. La cohérence vient du système (couleurs, type, espacement), pas de la répétition de la mise en page.

**Le correctif.** Deux ou trois gabarits de section et une alternance : pleine largeur éditoriale, grille, bloc illustré. Un fond ou une illustration par famille de contenu suffit à créer le rythme.

---

## Le test des 60 secondes

Dans l'ordre, sans réfléchir plus de dix secondes par question :

1. **Masquer le logo.** Sait-on quelle marque c'est ? Sinon → slop.
2. **Compter les eyebrows.** Plus d'un par page → décoration.
3. **Regarder la couleur du H1.** En dégradé sans lien avec le logo → slop.
4. **Chercher du monospace.** Hors code → slop.
5. **Compter les pastilles.** Plus de trois → arguments empilés.
6. **Compter les actions de poids égal.** Plus d'une → aucune décision.
7. **Chercher un emoji hors texte.** → pas d'icônes.
8. **Chercher une mascotte.** Sans histoire → décoration.
9. **Faire défiler en regardant les bords.** Même structure à chaque section → rythme plat.

Trois réponses « slop » suffisent à justifier une reprise. Une seule, sur un site par ailleurs fort, est un détail à corriger sans refonte.

## My News Brief : avant / après

La démonstration du talk, sur le site d'un ancien collègue — un service qui résume l'actualité en un brief audio de 5, 10 ou 30 minutes pour le trajet du matin.

**Avant** — les manques, plus que les excès :

| Ce qui ne va pas | Effet |
|---|---|
| Six sections identiques, deux colonnes gauche/droite | aucune hiérarchie, aucune envie de descendre |
| Un seul fond vert sombre du haut en bas | plat, aucune atmosphère |
| Aucune personne, aucun lieu | rien à quoi se raccrocher |
| Eyebrow en monospace | signature IA immédiate |
| Logo « soleil levant » | motif déjà vu partout |
| CTA « sign up for free » qui mène à une page séparée | un formulaire de plus entre l'envie et l'usage |

**Après** — les décisions, dans l'ordre où elles ont été prises :

- **Le logo** devient une onde audio : plusieurs sources qui convergent vers une seule source curatée. Le nom du produit devient l'idée du logo.
- **Deux familles typographiques** : serif pour les titres (« A smarter way to start your day »), sans pour le corps. Le contraste porte l'éditorial, sans dégradé.
- **Un fond par rubrique** : business, arts et musique, sport, tech, monde. Chacune a son illustration et sa couleur — le rythme vient du contenu.
- **L'inscription fondue dans le réglage** : « continue with Google / Apple » connecte directement, puis l'utilisateur choisit la durée du brief (5, 10, 15 min) et voit la notification de 6 h se régler devant lui. La valeur est montrée avant d'être demandée.
- **La preuve sociale en micro-animation** : les sources d'actualité convergent vers la carte du brief, ce qui rend visible le travail de curation.
- **Un rythme de sections** : « listen while you do other things », l'illustration du journal du matin, puis les rubriques — trois gabarits différents.

Le résultat tient sur mobile sans rien perdre : c'est le système qui est responsive, pas une page rattrapée après coup.
