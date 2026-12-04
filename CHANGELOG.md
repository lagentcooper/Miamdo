# Journal des versions

Le numéro affiché dans **Réglages** (et dans la colonne latérale sur grand écran)
correspond à celui de `js/version.js`. Le cache hors ligne (`sw.js`) porte le même
numéro : le changer suffit à faire récupérer la nouvelle version à l'app installée.

## 1.11.0 — 46 recettes de plus, et le batch cooking déclaré

Le catalogue passe de **114 à 160 recettes**, et chacune dit maintenant explicitement si
elle se réchauffe ou non.

### Les nouvelles recettes

Quarante-six, réparties pour nourrir les deux usages de l'assistant de menu :

- **Mijotés et plats qui tiennent la semaine** — poulet chasseur, curry de bœuf au lait de
  coco, chili de dinde aux haricots noirs, soupe de pois cassés, lentilles aux saucisses
  fumées, mijoté de porc au cidre, keftas d'agneau, haricots blancs au chorizo, pot-au-feu,
  paella express, blanquette de poulet, chou farci…
- **Gratins et plats au four** — gratin de poireaux au jambon, gratin de patates douces,
  parmentier de poisson, lasagnes épinards-feta, tian provençal, gratin de brocolis, riz au
  four, pain de viande, boulettes de dinde…
- **Plats de poêle, à manger sur le moment** — gnocchis poêlés aux épinards, escalopes
  panées, omelette aux champignons, pâtes aux brocolis, crevettes au gingembre, nouilles
  sautées, burrata-tomates, galettes de thon, tofu croustillant…

**Fromages** : les nouvelles recettes s'en tiennent au parmesan, à l'emmental, à la feta, à
la burrata et à la mozzarella. Aucun autre. Les recettes plus anciennes qui en contiennent
restent au catalogue — pour les écarter, **Réglages → Préférences alimentaires → ingrédients
bannis** suffit : le carnet les signale et l'assistant ne les propose plus.

### Le batch cooking n'est plus deviné

Chaque recette du catalogue porte désormais un drapeau **`garde`** explicite : le plat se
réchauffe-t-il sur plusieurs jours, oui ou non. **Les 160 recettes sont étiquetées**, y
compris les 114 anciennes, dont 36 tombaient jusqu'ici dans un « entre deux » tranché par un
vocabulaire approximatif.

L'assistant lit ce drapeau en premier, et ne retombe sur son vocabulaire que pour les
recettes collées par l'utilisateur, qui n'en ont pas.

Sur 128 plats, **81 se réchauffent** et 47 se mangent sur le moment. Au-delà de trois repas
par cuisson, les seconds restent écartés — vérifié sur quarante compositions.

### Ce que ça change pour les propositions

| Diversité sur 60 compositions | 1.10.1 | 1.11.0 |
|---|---|---|
| 1 cuisson (bloc de 6 repas) | 15 | **18** |
| 2 cuissons (blocs de 3) | 22 | **29** |
| 6 cuissons (blocs de 1) | 55 | **69** |

Patates douces, panais, pois cassés, haricots noirs et estragon rejoignent le barème de prix
et la table nutritionnelle. Les 160 recettes sont chiffrées de bout en bout, sans un seul
ingrédient hors barème.

Un fichier **`TODO.md`** tient désormais le suivi entre deux sessions : règles permanentes
(fromages, batch cooking), chantiers ouverts et rappels de procédure.

### Le barème de prix était 20 % trop bas

Deuxième ticket de caisse confronté au barème — Intermarché Toulouse Minimes, 25 articles,
51,41 €. Le panier reconstitué dans l'app donnait **40,90 € pour 51,00 € réellement payés,
soit −20 %**.

La cause est structurelle : le barème était calé sur des premiers prix, alors que les
courses sont faites en marques (Garofalo, Mutti, Polli, Florette, Tipiak, Fiorini).

Relevés au **prix au kilo imprimé** ou au **poids figurant sur le libellé**, donc certains :

| | avant | après |
|---|---|---|
| Bœuf haché *(300 g à 5,90 €)* | 16,25 €/kg | **19,65 €/kg** |
| Gingembre *(prix/kg imprimé)* | 6,90 €/kg | **5,99 €/kg** |
| Œufs *(6 à 1,58 €)* | 0,38 €/pièce | **0,27 €/pièce** |

Relevés au **format usuel de la marque** :

| | avant | après |
|---|---|---|
| Pâtes | 1,75 €/kg | **3,60 €/kg** |
| Épinards frais | 8,50 €/kg | **15,50 €/kg** |
| Tomates pelées | 1,75 €/kg | **3,30 €/kg** |
| Pâtes fraîches farcies | 5,95 €/kg | **8,55 €/kg** |
| Haricots rouges | 2,60 €/kg | **3,60 €/kg** |
| Jus de fruits | 1,60 €/l | **2,50 €/l** |
| Champignons | 5,50 €/kg | **6,35 €/kg** |
| Chapelure | 3,20 €/kg | **2,50 €/kg** |
| Brioche | 6,50 €/kg | **4,20 €/kg** |
| Vin | 6,50 €/l | **5,30 €/l** |

Après correction, le même panier tombe à **−3 %**.

Deux appariements faux trouvés en chemin, tous deux silencieux :

- **« Jus d'orange » était chiffré au prix des oranges au kilo.** La correspondance retient
  la clé la plus longue : `orange` l'emportait sur `jus`. Trois clés explicites — jus
  d'orange, de pomme, de raisin — règlent le cas
- **« Ail semoule » tombait sur `semoule`**, c'est-à-dire du couscous à 1,90 €/kg, pour un
  pot d'épice à 27 €/kg

Les **oignons** passent de 1,85 à **3,98 €/kg** : le libellé « OIGNON JAUNE TUBE 50 » se lit
500 g — confirmé par l'utilisateur — soit 1,99 € le filet.

Médiane du catalogue : 1,92 → **2,05 €/portion**. Les 160 recettes restent chiffrées de bout
en bout.

## 1.10.1 — l'assistant de menu varie enfin

Trois reproches, tous fondés.

### « Proposer autre chose » ne proposait rien d'autre

Le moteur prenait systématiquement la recette la mieux notée. Il était donc parfaitement
prévisible : cinq recompositions d'affilée rendaient **cinq fois le même menu**, et le bouton
avait l'air cassé alors qu'il refaisait exactement son travail.

Le choix se fait maintenant par **tirage au sort pondéré** parmi la tête du classement —
au moins huit prétendants, au plus un quart du vivier — avec un poids qui reste très favorable
aux mieux notées. Cinq recompositions donnent cinq menus différents.

### Le remplacement d'un plat faisait l'aller-retour entre deux recettes

Le remplaçant était, là aussi, le mieux noté parmi ceux qui ne figuraient pas déjà au menu.
En remplaçant A par B, A redevenait disponible et repassait devant : A → B → A → B,
indéfiniment. D'où l'impression de n'avoir que deux ou trois recettes.

Chaque emplacement garde désormais la **mémoire des plats déjà montrés** et ne repart d'un
tour neuf qu'une fois le vivier épuisé. Huit remplacements donnent huit recettes différentes.

- Les recettes mangées dans les **trois semaines précédentes** sont défavorisées : c'est ce
  qui évite de retomber sur le même plat d'une semaine sur l'autre
- Les écouteurs de la feuille sont posés une fois à l'ouverture, et non à chaque rendu : ils
  s'empilaient à chaque clic

### Une pizza n'est pas un plat de batch cooking

Trois pizzas au réfrigérateur ne font pas trois dîners. L'aptitude au batch se lisait sur la
catégorie **« Batch cooking » du carnet**, qui dit seulement qu'une recette se fait en grande
quantité : elle contient aussi bien un bourguignon qu'une pizza, un brownie ou une compote.

Elle se lit désormais sur ce que le plat devient au réfrigérateur :

- **se garde et se réchauffe** : mijotés, curries, chili, dahl, soupes, gratins, lasagnes,
  hachis, tajines, couscous, boulettes, farcis…
- **se mange sur le moment** : pizzas, salades, omelettes, croques, wraps, burgers, papillotes,
  poêlées, gaufres, œufs, fritures…
- un plat qui se garde bien mais se fait en un quart d'heure — une soupe express — reste
  éligible sans être un premier choix

Au-delà de trois repas par cuisson, un plat qui se garde mal est **purement écarté**. Vérifié
sur trente compositions : aucun n'est passé.

Les gros blocs sont servis en premier, parce que ce sont eux qui ont le moins de candidats
acceptables.

## 1.10.0 — les recettes en plusieurs parties

Une recette collée qui détaille une marinade, une salade et une sauce était jusqu'ici
**entièrement perdue** : zéro ingrédient reconnu, trente-trois lignes empilées en étapes, pas
de titre. Trois défauts se cumulaient.

### Ce qui n'allait pas

- **Un titre de six mots était pris pour une instruction.** « Wrap shawarma poulet fromage à
  l'ail » déclenchait la règle « six mots ou plus = une étape », écrite pour les lignes du
  corps. Le titre a maintenant son propre critère : on ne l'écarte que s'il commence comme une
  instruction, ou s'il dépasse 70 caractères
- **Une étape reconnue par erreur condamnait tout le reste.** Le drapeau interne passait à
  « on est dans les étapes » et ne redescendait jamais, même après un en-tête
  « Ingrédients : ». Cet en-tête fait désormais autorité : tant que « Préparation » n'est pas
  vu, les lignes qui suivent sont des ingrédients, et seule une ligne qui ressemble franchement
  à une instruction fait basculer
- **Les parenthèses faussaient les prix.** `Sel (poulet)` était chiffré **au prix du poulet**,
  et `Poivre (salade)` à celui de la salade. Un ingrédient à deux euros les cent grammes au
  lieu de quelques centimes

### Les composantes

La parenthèse finale est désormais lue comme la **partie de la recette** à laquelle
l'ingrédient appartient : marinade, salade, sauce, pâte, garniture…

- Elle n'est retenue comme composante que si elle **revient au moins deux fois**, ou si c'est
  un mot de composante usuel. `(400 g)`, `(râpé)` ou `(ou feuilletée)`, qui n'apparaissent
  qu'une fois, restent dans le nom de l'ingrédient
- Les ingrédients d'une même partie sont **rassemblés** : le texte source les entrelace
  parfois, et chaque composante doit apparaître d'un seul tenant. Ceux sans composante passent
  devant, ce sont les éléments de base
- La fiche les affiche en **sous-titres**, et le partage les transporte — par lien comme par
  texte, de sorte qu'une recette envoyée par Messages se recolle à l'identique

Le sumac rejoint le barème de prix et la table nutritionnelle.

## 1.9.0 — « Compose ma semaine »

Un assistant qui propose un menu complet à partir de quelques critères, et le pose sur les
jours libres du planning. Bouton **Composer ma semaine** dans l'onglet Semaine.

### Les critères

- **Repas à couvrir** et surtout **combien de fois on cuisine**. Mis à 1, l'assistant choisit
  un plat qui tient la semaine et le répartit en restes — le batch cooking devient le réglage
  par défaut de quelqu'un qui vit seul, et non une option à activer plat par plat
- **Temps par cuisson** : 15, 30, 45 min ou peu importe
- **Budget pour la période** : si le menu dépasse, l'assistant remplace le plat le plus cher
  par le meilleur candidat qui rentre, et recommence jusqu'à tenir l'enveloppe
- **Vider le placard d'abord** : le moteur du placard fait remonter les plats qui écoulent ce
  qu'on a déjà, et la liste de courses s'en trouve raccourcie d'autant
- **Varier** : évite deux fois le même ingrédient principal, et deux fois la même humeur

### Les envies

Six pastilles — **Réconfort · Léger · Asiatique · Italien · Épicé · Au four**. Elles ne sont
pas saisies recette par recette mais **déduites** du nom, des ingrédients et des étapes : les
recettes que tu ajoutes toi-même entrent dans le jeu sans rien avoir à étiqueter.

« Sans cuisson » a été écartée : une fois les sauces, l'apéro et les desserts sortis du vivier,
elle ne retenait qu'un seul plat.

### Ce qu'il ne fait pas

Il **ne touche jamais à un repas déjà planifié**. Il ne remplit que les créneaux vides, et il
évite aussi de reproposer un plat déjà prévu ailleurs dans la période. Chaque plat se remplace
d'un tap, et « Annuler » défait le menu entier d'un coup — les recettes venues des idées
comprises.

### Au passage

- Les **sauces, apéritifs et desserts** sont exclus des propositions de repas : ils restent au
  carnet, mais un menu se compose de plats
- `resolveCategories` quitte la vue pour le module `library.js` : l'assistant en a besoin pour
  ranger les recettes qu'il fait entrer au carnet
- Nouveau `store.applyMenu` : tout le menu est posé dans **un seul commit**, pour qu'« Annuler »
  défasse le menu et non le dernier repas

## 1.8.0 — 114 idées de recettes, des étapes qui expliquent, et des prix relevés sur ticket

La bibliothèque d'idées passe de **49 à 114 recettes**, et toutes les étapes de préparation
ont été réécrites.

- **65 nouvelles idées**, dont les **fajitas de poulet** : mijotés (osso-buco, daube, goulash, navarin, bœuf aux carottes,
  cassoulet, couscous), gratins et plats au four (hachis parmentier, moussaka, lasagnes de
  légumes, endives au jambon, quiche saumon-épinards), plats de semaine (pad thaï, teriyaki,
  one pot pasta, quesadillas, rösti, wraps), salades et soupes, sauces (beurre blanc,
  chimichurri, barbecue maison), apéro (tapenade, caviar d'aubergine, falafels) et desserts
  (crumble, tarte aux pommes, brownie, panna cotta, crème caramel, gaufres, quatre-quarts)
- **Les étapes passent de 2,5 à 7 par recette**, et de 8 à 20 mots en moyenne. Chacune donne
  le feu, la durée, et le repère qui dit qu'on peut passer à la suite : « les grains doivent
  devenir translucides sur les bords », « la sauce doit napper le dos d'une cuillère »
- Elles disent aussi **pourquoi** : pourquoi ne pas rincer les pommes de terre du gratin,
  pourquoi saler les champignons en fin de cuisson, pourquoi le miso ne doit jamais bouillir

Trois corrections trouvées en vérifiant les prix des nouvelles recettes :

- **Les pluriels en `-eaux` perdaient leur radical** : « poireaux » devenait « poir » et ne
  retrouvait plus « poireau » dans le barème. Vérifié sur les 215 ingrédients du carnet et de
  la bibliothèque : une seule correspondance change, celle des poireaux
- **Poids des pièces** : à défaut, une pièce valait 150 g — soit 18 € de gélatine pour une
  panna cotta et 6,75 € de piment pour un plat de pâtes. Feuille de gélatine, piment, merguez,
  saucisse, chorizo, bûche de chèvre, endive, navet et figue ont désormais leur poids réel
- **Gâteau au yaourt** : les quantités « en pots » étaient lues comme des conserves de 400 g,
  d'où un gâteau à 1 895 kcal la part. Elles sont écrites en grammes, et l'astuce du pot reste
  expliquée dans la première étape

Anchois et câpres rejoignent le barème de prix et la table nutritionnelle. Les 114 idées sont
chiffrées et analysées de bout en bout, sans un seul ingrédient hors barème.

### Prix recalés sur un ticket de caisse

Relevé du 3 octobre 2026, Intermarché Toulouse Minimes. Les lignes dont le ticket imprime le
prix au kilo sont reprises telles quelles ; celles où il faut deviner le poids de l'emballage
ne sont corrigées que lorsque ce poids est certain.

- **Carottes** 1,45 → **1,79 €/kg**, et **oignons rouges** à **3,99 €/kg** — nouvelle entrée,
  ils étaient jusqu'ici comptés au prix des oignons jaunes. Ces deux-là sont pesés sur le
  ticket, le prix au kilo y figure en toutes lettres.
- **Café moulu** 18,00 → **15,10 €/kg** (250 g marqués sur le ticket).
- **Lasagnes** 3,20 → **4,04 €/kg** (étui Barilla de 500 g).
- **Lait** 1,15 → **1,08 €/l** (bouteille d'un litre).
- **Bœuf haché** : nouvelle entrée à **16,25 €/kg**, distincte du bœuf à braiser resté à
  14,90 €/kg. Le poids de la barquette vrac est déduit du libellé tronqué du ticket.
- Nouvelles entrées pour des produits du ticket qui manquaient au barème : **sauce sriracha**,
  **pâtes fraîches farcies**, **céréales du petit-déjeuner**.

Quatre lignes du ticket n'ont pas été reprises faute de connaître le poids de l'emballage —
jambon Herta, emmental râpé Président, sauce soja Kikkoman et purée de tomates. Les valeurs
calculées à partir des formats courants tombent de toute façon tout près de celles du barème.
**Réglages → Mes prix** permet de les corriger en un tap.

## 1.7.1 — la barre d'onglets revient dans l'écran

La correction de la 1.6.3 allait dans le mauvais sens. Mesuré sur la capture : la barre
était poussée **51 pt sous le bas de l'écran** — les libellés et la moitié basse des icônes
hors champ, le reste sous l'indicateur d'accueil. D'où des onglets difficiles à toucher.

- `--vp-fix` retiré, du CSS comme du JS. La correction mesurée à l'exécution partait de
  l'idée que `bottom: 0` s'ancrait trop haut ; c'est l'autre moitié du correctif 1.6.3
  (fond sur `<html>`, `min-height`, hauteurs en `dvh`) qui réglait déjà le problème, et le
  décalage ne faisait plus que sortir la barre de l'écran
- Les cinq onglets retrouvent leur libellé, à 40 pt du bas — au-dessus de l'indicateur

Et tant qu'on parle d'atteindre les boutons :

- Le **« + » passe en bouton flottant** en bas à droite sur téléphone, juste au-dessus des
  onglets : il était en haut à droite, à 737 pt du bas sur un iPhone de 852 pt, donc hors
  de portée du pouce. Sur grand écran, où la colonne latérale remplace les onglets, il
  reste dans l'en-tête
- Les **boutons ronds de l'en-tête passent de 38 à 44 pt**, le minimum confortable au doigt
- La liste garde de la place sous la dernière carte : le bouton flottant ne la masque pas

## 1.7.0 — batch cooking

Cuisiner une fois, manger plusieurs jours. Quand on ajoute une recette pour plus de
portions qu'on n'en mange en un repas, l'app propose de répartir le plat sur les jours
suivants plutôt que de le servir en une seule fois.

- **Interrupteur « Batch cooking »** dans la feuille d'ajout (depuis une recette comme
  depuis le planning), actif d'emblée dès que le nombre de portions dépasse les portions
  par repas des réglages
- Un pas-à-pas **« portions par repas »** calcule le nombre de repas (`⌈total ÷ portions⌉`)
  et annonce les jours couverts avant de valider
- Le jour de cuisson porte **toutes les portions** : c'est lui qui fait les courses. Les
  jours suivants reçoivent des **restes**, marqués comme tels dans le planning
- Les restes ne sont **ni rachetés ni recomptés dans le budget** — ils restent en revanche
  comptés dans les apports nutritionnels du jour où on les mange
- Retirer la cuisson retire aussi ses restes, et la feuille du repas le dit avant

## 1.6.3 — barre d'onglets collée au bas de l'écran

Sur iPhone en app installée, la barre d'onglets flottait au-dessus du bas de l'écran sur
les pages qui ne défilent pas (liste de courses vide), laissant une bande de fond en
dessous. Mesuré sur la capture : exactement la hauteur de l'encoche.

- `height: 100%` sur `html`/`body` remplacé par `min-height`, et hauteur de coque en `dvh` :
  `100%` se résout sur le bloc conteneur initial, qu'iOS raccourcit en plein écran
- fond posé sur `<html>` : la zone hors page ne peut plus rester nue
- compensation mesurée à l'exécution (`--vp-fix`) pour les éléments ancrés en bas — barre
  d'onglets, feuilles modales, notifications, bouton flottant. Elle ne s'applique qu'en app
  installée, et reste bornée : dans un navigateur elle vaut zéro et ne change rien

## 1.6.2 — la liste couvre tout le planning

- La liste de courses se génère sur **tout le planning à venir**, et non plus sur la seule
  semaine affichée : une semaine à cheval n'oblige plus à générer deux fois, et des repas
  planifiés plus loin ne sont plus oubliés
- Le menu de la liste propose les trois périmètres, avec le nombre de repas de chacun :
  tout le planning à venir · la semaine affichée · tout, jours passés compris
- **Bandeau « ton planning a changé »** sur la liste quand des repas ont été ajoutés ou
  retirés depuis la dernière génération, avec un bouton pour régénérer
- Le bandeau du planning annonce le périmètre couvert et le nombre de repas

Les quantités, elles, étaient bien additionnées : trois croque-monsieur donnent bien
douze tranches de pain. Le manque venait du périmètre — seuls les repas de la semaine
affichée étaient comptés.

## 1.6.1 — le planning s'ouvre sur aujourd'hui

- Le planning se positionne sur le **jour courant** à l'ouverture de l'onglet ; les jours
  déjà passés restent au-dessus, il suffit de remonter pour les revoir
- Ils sont légèrement estompés, pour qu'on comprenne pourquoi la vue démarre au milieu
- Un espace est ajouté en bas de la semaine quand il en manque, afin que le jour courant
  puisse atteindre le haut de l'écran même le dimanche
- Le positionnement ne rejoue qu'à l'entrée dans l'onglet : cocher un repas ou ouvrir une
  fiche ne fait plus sauter le défilement
- Le sélecteur de jour (depuis une recette) **démarre au jour courant** au lieu du lundi ;
  un bouton déplie les jours passés, et les autres semaines restent affichées en entier
- En-tête de jour resserré : nom, date, calories et bouton tiennent sur deux lignes

## 1.6.0 — préférences alimentaires, import en lot, réglages de base

Les quatre chantiers notés dans `TODO.md`.

**Préférences alimentaires**
- Régime (omnivore, sans porc, pescétarien, végétarien, végétalien), allergènes à écarter
  (gluten, lactose, œuf, fruits à coque, arachide, soja, poisson, crustacés, porc, alcool)
  et ingrédients bannis à la main
- Les recettes non conformes sont **signalées** partout (carnet, bibliothèque, placard,
  fiche) avec le motif, pas supprimées ; option pour les masquer
- Filtre « Compatible » dans le carnet et dans la bibliothèque
- Avertissement au moment d'ajouter un repas non conforme au planning
- Étiquetage de 11 catégories sur les clés du barème existant

**Import en lot**
- Un collage contenant plusieurs recettes est découpé automatiquement : séparateurs
  explicites (`---`), sinon détection des titres suivis d'une liste d'ingrédients
- Aperçu en liste avec cases à cocher, détail dépliable, recettes déjà présentes
  décochées d'office
- Un texte ambigu reste une seule recette : mieux vaut une recette à corriger que
  trois charcutées

**Réglages de base**
- Thème clair / sombre / auto
- Premier jour de la semaine (lundi ou dimanche)
- Créneaux de repas planifiés (petit-déjeuner, midi, goûter, dîner)
- Enseigne et ville du barème de prix
- Repère calorique ajustable

**Cette installation**
- Adresse de l'app affichée, copiable et partageable, pour l'ouvrir sur un autre appareil
- Pas de QR code : aucun moyen de vérifier ici qu'il se scanne réellement

**Corrections**
- Changer le premier jour de la semaine ne décalait pas la semaine affichée (ancre figée)
- « Lait de coco » était donné pour du lactose par repli sur la clé « lait »

## 1.5.0 — le placard

- Nouvel onglet **Placard** : lister ce qu'on a sous la main
- Les **condiments et basiques** (sel, huile, épices, bouillon…) sont supposés présents et
  ne comptent jamais comme manquants ; la liste est modifiable, et l'hypothèse désactivable
- **Suggestions** classées par ce qui manque, puis par ce qu'elles écoulent du placard,
  piochées dans le carnet **et** dans la bibliothèque d'idées
- **Affinage en un tap** : « il te manque des lardons » → *j'en ai* → la recette remonte
  aussitôt dans « tu peux le faire maintenant »
- Curseur de tolérance : 0 à 3 ingrédients manquants
- Familles d'ingrédients interchangeables (pâtes ↔ spaghettis, crème ↔ crème liquide…)
- Signalement des ingrédients du placard qu'aucune suggestion n'utilise
- Correction : le rapprochement des ingrédients se fait par **mots entiers** —
  « cuisses de volaille » tombait sur la clé « ail » (donc facturé et compté comme de l'ail)
- Correction : les champs d'ajout rapide (placard et courses) ne se vidaient pas, la saisie
  revenait après le rendu
- Correction : `.grow` n'était appliqué que dans certaines listes ; ailleurs les lignes
  ne prenaient pas toute la largeur (courses, feuilles modales)

## 1.4.0 — mise en page adaptative

- Colonne latérale de navigation à partir de 900 px, à la place de la barre d'onglets
- Contenu élargi à 1120 px, en-tête aligné sur la même largeur
- Feuilles modales glissables au doigt sur mobile, boîtes de dialogue centrées sur grand écran
- Grilles dépliées : jusqu'à 4 recettes par ligne, 3 jours de planning et 3 rayons côte à côte
- Bouton d'ajout déplié en pastille « Nouvelle recette » sur grand écran
- États de survol réservés aux appareils à souris
- Vérifié de 320 px à 1920 px, sans débordement horizontal

## 1.3.0 — partage et apports nutritionnels

- Partage d'une recette en texte, au format que l'import sait relire
- Partage par lien : la recette est encodée dans l'URL, rien ne transite par un serveur
- Table de composition de 225 aliments : calories et macros par portion, répartition de
  l'énergie, fibres, part d'un repère de 2 000 kcal
- Calories par personne et par jour sur le planning
- Interrupteur d'affichage des apports dans les Réglages
- Extraction de `measure.js` : conversions partagées par les moteurs prix et nutrition

## 1.2.0 — import et bibliothèque

- « Coller depuis une note » : lecture d'une recette en texte libre (titre, portions, temps,
  sections, tirets, numérotation, `2 c. à s. d'huile`, `½ citron`, `200g farine`)
- « Parcourir des idées » : 49 recettes filtrables par catégorie, temps et budget
- Le bouton « + » propose désormais trois chemins d'ajout
- Corrections du barème : poids net par type de conserve, boissons préparées,
  bouillon reconstitué, rapprochement au singulier des deux côtés

## 1.1.0 — estimation des prix

- Barème indicatif Intermarché · Toulouse (221 produits)
- Coût par recette et par portion, budget de la semaine, panier estimé et « reste à prendre »
- `Réglages → Mes prix` : correction d'un prix, ajout d'un produit, retour au barème d'origine
- Interrupteur d'affichage des prix

## 1.0.0 — première version

- Recettes avec catégories personnalisables, recherche par nom ou par ingrédient, favoris
- Planning de la semaine midi/dîner avec nombre de convives par repas
- Liste de courses générée depuis le planning : quantités mises à l'échelle, agrégées
  et rangées par rayon
- Ajout rapide en langage naturel, partage de la liste, export/import JSON
- PWA installable, fonctionnement hors ligne, thème clair/sombre
