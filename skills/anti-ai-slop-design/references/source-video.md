# Vidéo source

- **Titre :** Why All AI-Generated Websites Look the Same (And How to Fix It)
- **Chaîne :** Made By Chip (Chip Dong Lim)
- **URL :** https://youtu.be/7ZUD9H431FE
- **Durée :** 17 min 05 · **Vue :** ~40 000 · **Langue :** anglais
- **Contexte :** talk donné à AI Power Users, Singapour. La transcription a été récupérée via un outil de transcription (les sous-titres YouTube ne sont pas accessibles depuis l'IP du serveur) ; 3 195 mots.

## Qui parle

Chip Dong Lim, ex-lead designer chez Grab (voice AI pour chauffeurs, déployée auprès de millions d'utilisateurs en Asie du Sud-Est). Il aide aujourd'hui des équipes à adopter des workflows de design assistés par IA et à rendre leur design system « agentique ». Tutoriels gratuits sur madebychip.com.

Sa thèse d'ouverture : chaque équipe doit maintenant permettre à des non-designers de vibe coder, donc **la fondation de design devient critique** — sans elle, tout le monde produit la même chose.

## Déroulé

| Temps | Contenu |
|---|---|
| 0:00 | Introduction. L'urgence : le build est devenu bon marché, l'identité non. |
| 0:36 | **Le test du logo** : trois captures sans logo ni couleur (Netflix, Grab, DBS). Le public reconnaît Netflix et Grab à la disposition et aux composants. DBS et Netflix partagent le noir et le rouge — c'est le **layout** qui les distingue. Conclusion : l'usage répété laisse des composants, des layouts et des émotions qui subsistent sans marque visible. |
| 2:37 | **Deux légendes du design.** Walter Landor (Fujifilm, Marlboro, Coca-Cola, Levi's) : « les produits sont faits en usine, les marques se créent dans l'esprit ». Paul Rand (IBM) : « le design est l'ambassadeur silencieux de votre marque ». Paraphrase : une marque forte est **votre avantage compétitif ultime**. |
| 3:55 | **Deux marques cohérentes.** Nike : la police haute et condensée pour honorer l'esprit sportif (case study Porto Rocha sur Nike Run). Ramp : son design system « Solar System », un blanc et un gris clair constants, un vert lime distinctif — reconnaissable de loin ; va plus loin avec des cartes bancaires personnalisables, où le client prend la marque en main. |
| 4:58 | **Comment on en est arrivé au slop.** Le mème Spider-Man : tous les sites vibe-codés se ressemblent. Parce que construire est devenu bon marché et rapide. Contre-exemple de Katie Dill (Stripe) : un site de restaurant de barbecue coréen à volonté (Utah's) indiscernable d'un site de startup tech. |
| 5:40 | **Les signatures, première salve.** (1) L'eyebrow title que les LLM placent au-dessus du H1, décoratif plutôt que fonctionnel. (2) Le dégradé violet-bleu sur le titre, sans rapport avec le logo (Pigeon AI) — pas de la marque, de la décoration. (3) Le monospace en décoration. (4) La rangée de points de vente uniques : « les raisons d'acheter chez moi » empilées sur une ligne. (5) Le mur de liens en petit texte sans hiérarchie, avec deux intentions concurrentes (chercher et cliquer). |
| 7:52 | **Deuxième salve et cheat sheet.** (6) L'emoji qui tient lieu d'icône (le graph emoji). (7) La rangée de pill badges — 14 catégories, « instant result », « AI visibility test » : des arguments, pas une navigation. (8) Trop d'actions de poids égal, à résoudre par **divulgation progressive**. (9) La mascotte IA générique sans histoire de marque. **Le test des 60 secondes** : couvrir le logo ; chercher eyebrow, dégradés, pill badges, emoji, mascottes, layout répété. |
| 8:20 | **My News Brief, avant / après.** Site d'un ancien collègue : un brief audio de 5, 10 ou 30 minutes par thème, à écouter en voiture ou dans le métro. *Avant* : mêmes sections répétées six fois en deux colonnes, un seul fond vert sombre, aucune personne ni atmosphère, eyebrow en monospace. *Après* : logo en onde audio (des sources qui convergent), serif pour les titres et sans pour le corps, style encre, inscription fondue dans le réglage de durée via Google/Apple, notification de 6 h montrée en direct, un fond et une illustration par rubrique, preuve sociale en micro-animation (les sources convergent vers la carte), trois gabarits de section, responsive. |
| 11:18 | **Ce qu'est un design system.** « Un design system transforme le goût en règles que l'IA peut suivre, et on l'écrit une seule fois. » Composants : logo, typographie et tailles, couleur, boutons, icônes, photos et illustrations. |
| 11:42 | **Chemin A, étape 1** : capturer son site existant avec l'extension Chrome Paper Snapshot — sélectionner une section, coller dans l'atelier Paper (HTML/CSS, donc éditable et exportable en code). |
| 12:31 | **Chemin A, étape 2** : convertir le site en design system utilisable, avec un prompt donné à Claude Code ou Codex qui référence le fichier de design system (logo, couleurs, typographie, boutons). Il insiste : **changer les crochets** — nom de marque, nom d'artboard, nom de page. Démo sur le site de Truely, sans accès à leur design system : capture, puis artboard de design system. |
| 13:32 | **Chemin A, étape 3** : vibe coder une nouvelle page sur cette fondation — « en référençant cet artboard, crée un dashboard après connexion » (données restantes, usage, historique, fidélité). Le dashboard sort cohérent : jauge de données, insight « vendredi est le pic », export PDF, points de fidélité. |
| 14:17 | **Démo live** : un centre d'aide client à partir du seul design system — catégories de problèmes, recherche, diagnostic (« ça marche / toujours bloqué ») qui route vers un agent, FAQ, chat en direct. Il n'existait pas de page support : elle sort cohérente parce que le système existe. |
| 15:08 | **Chemin B, de zéro.** Deux ressources : **getdesign.md** (design systems d'entreprises connues — Airbnb, Apple, Binance, Cursor — pour s'inspirer, pas copier) et **fontpair.co/playground** (appariements typographiques), plus des packs d'icônes pour remplacer les emoji. |
| 16:00 | Fin : « à vous de faire ». |

## Ce que ce skill ajoute (non attribué à l'auteur)

- La séparation en **deux modes** (audit / construire) et le choix du mode selon la demande — le talk ne traite que le chemin « construire ».
- **La section des manques** à l'étape 3 : le talk montre les ajouts, pas les absences (registre unique, pas d'atmosphère, rien de spécifique), qui sont pourtant ce qui coûte le plus dans son propre avant/après.
- Le **format de livraison avec budgets de longueur**, la grille d'audit et la section « à faire en premier ».
- Le **gabarit `DESIGN.md` complet** et la procédure d'extraction par lecture du CSS — le talk le fait par capture d'écran dans Paper, ce qui suppose l'outil ; la lecture du CSS marche partout.
- Les **règles d'écriture pour qu'un agent suive** (chiffrer, nommer les valeurs, interdire explicitement) et le prompt de référence avec sa clause « signale le manque au lieu de décider ».
- Le **test de répétition** et le **test du remplaçable** à l'auto-audit, en complément du test du logo.
- L'interdiction d'inventer un fait de marque dans la page produite.

## Écarté volontairement

- **Paper desktop, Paper MCP et l'extension Paper Snapshot** sont des outils de la chaîne de l'auteur, pas une méthode : ils n'apparaissent pas comme obligatoires. Le skill donne l'équivalent sans outil (lecture du CSS) et ne cite Paper que comme une option.
- Les chiffres de la vidéo (millions de chauffeurs, audiences) sont cités comme contexte de l'auteur, jamais comme preuve d'efficacité d'une méthode.
- La démonstration live elle-même (le code produit) n'est pas reproduite : c'est la sortie attendue, pas la procédure.
