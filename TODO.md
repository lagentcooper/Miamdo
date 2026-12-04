# À faire — suivi de travail

Liste de travail entre deux sessions. Chaque entrée note *ce qu'on veut*, *où ça se
branche* dans le code, et *ce qui reste à trancher*. Les chantiers livrés sortent d'ici
et vivent dans `CHANGELOG.md`.

**Version en ligne : 1.10.1.**

---

## Règles permanentes

Des contraintes posées par l'utilisateur, à respecter dans tout ajout futur.

### Fromages

Dans les **nouvelles recettes du catalogue** (`js/data/library.js`), n'utiliser que des
fromages doux et de râpé :

| Autorisés | Refusés |
|---|---|
| parmesan, emmental, feta, burrata, mozzarella | comté, gruyère, cheddar, chèvre, reblochon, raclette, bleu, roquefort, mascarpone, ricotta, brie, camembert, et tous les autres |

Les recettes **déjà présentes** qui en contiennent n'ont pas été retirées — elles sont
utiles à quelqu'un d'autre. Pour les écarter côté app : **Réglages → Préférences
alimentaires → ingrédients bannis**, y ajouter les fromages non voulus. Le carnet les
signale alors, et l'assistant de menu ne les propose plus (le filtre `regime` de
`js/menu.js` passe par `checkRecipe`).

Recettes existantes concernées : Tartiflette (reblochon), Gratin de butternut au comté,
Parmentier de canard (comté), Salade de chèvre chaud, Quesadillas poulet-cheddar,
Œufs cocotte (comté), Pommes de terre farcies (comté), Tiramisu (mascarpone),
Lasagnes aux légumes (ricotta), Pâtes courgettes et ricotta.

### Batch cooking

Toute recette ajoutée au catalogue porte un drapeau **`garde`** explicite : le plat
se réchauffe-t-il sur plusieurs jours, oui ou non. C'est ce drapeau que lit
`tientLaSemaine()` dans `js/menu.js`, avant de retomber sur le vocabulaire de
`data/moods.js` pour les recettes collées par l'utilisateur, qui n'en ont pas.

Ne jamais se fier à la catégorie « Batch cooking » du carnet pour ça : elle dit
seulement qu'une recette se fait en grande quantité, et contient des pizzas et des
gâteaux.

---

## 1. Le bouton « Proposer autre chose » — à reconfirmer

Corrigé en 1.10.1 : le moteur prenait toujours la mieux notée, donc le bouton rendait
le même menu. Mesuré depuis : 6 menus distincts sur 6.

**Reste à faire** — l'utilisateur a confirmé qu'il parlait bien de ce bouton-là et non
de « Changer les critères ». À revérifier sur son iPhone une fois la 1.10.1 installée,
et rouvrir le sujet si le comportement ne correspond toujours pas.

## 2. Oignons : format du conditionnement à confirmer

Le ticket de décembre porte « OIGNON JAUNE TUBE 50 » à 1,99 €. Sur le même ticket, « 50 »
vaut 500 g deux fois ailleurs (« SAUTE S/OS 50 », « HACHE PB 15% 300 »), d'où un prix retenu
de **3,98 €/kg**. Si le tube faisait en réalité 1 kg, c'est 1,99 €/kg et le barème est deux
fois trop haut.

**À faire** — demander à l'utilisateur le poids du filet, et corriger le cas échéant.
L'oignon entre dans une grande partie des recettes : l'erreur, si erreur il y a, se voit
partout.

## 2. QR code de l'installation *(reporté, pas abandonné)*

Afficher un QR dans Réglages → Cette installation, pour ouvrir l'app sur un autre
téléphone sans retaper l'URL.

**Pourquoi ce n'est pas fait** — un QR doit être généré localement (pas d'API externe :
l'app reste utilisable hors ligne et n'envoie rien dehors), soit ~200 lignes d'encodeur
maison. Et rien ici ne permet de vérifier qu'il se scanne vraiment : `BarcodeDetector`
n'existe pas dans le navigateur de test.

**Pour le faire** — écrire l'encodeur (mode octet, correction M, version automatique),
le rendre en SVG, le valider avec un vrai téléphone avant de pousser.

## 3bis. Substitutions pour les préférences alimentaires

L'app *signale* qu'une recette ne colle pas. L'étape suivante : proposer l'échange —
beurre → margarine, crème → crème de soja, lardons → tofu fumé. Utile aussi pour la
règle sur les fromages ci-dessus : « remplacer le comté par de l'emmental ».

**Où ça se branche** — `js/diet.js` (`checkRecipe` renvoie déjà l'ingrédient fautif et
son étiquette), plus une table `data/substitutions.js`.

**À trancher** — modifier la recette en place, ou créer une variante ? Une copie évite
de casser l'originale mais encombre le carnet.

## 4. Étiquetage des allergènes à compléter

`data/allergens.js` couvre les clés du barème de prix. Un ingrédient inconnu du barème
n'est pas étiqueté et ne déclenche aucun avertissement.

**Piste** — étiqueter un ingrédient à la main depuis la fiche, comme on corrige un prix
dans « Mes prix ».

## 5. Réglages écartés à la première passe

À reprendre si le besoin se fait sentir :

- **Jour de courses** : générer la liste la veille (demande un rappel, or l'app n'a pas
  de notifications)
- **Arrondi aux quantités d'achat** : « 500 g » plutôt que « 480 g ». Il faut une table
  des conditionnements courants, sinon l'arrondi tombe à côté
- **Prénoms du foyer** : utile seulement pour des portions par personne

---

## Rappels de procédure

- Incrémenter `APP_VERSION` dans `js/version.js`, reporter le même numéro dans `VERSION`
  (`sw.js`) et dans le `<meta name="version">` d'`index.html`, ajouter une entrée au
  `CHANGELOG.md`
- Ajouter tout nouveau fichier à la liste `ASSETS` de `sw.js`, sinon il manquera hors ligne
- Après tout ajout au catalogue : vérifier que **chaque ingrédient est couvert** par
  `data/prices.js` et `data/nutrition.js`, sinon le coût et les calories sont faux en
  silence
- Vérifier au navigateur à plusieurs largeurs avant de pousser
