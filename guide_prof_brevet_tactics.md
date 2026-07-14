# BREVET TACTICS — Guide de l'enseignant

*Le Siège des Savoirs · Professeur AGOSTINI · Sciences de l'ingénieur · ESTIC*

Un seul fichier `brevet_tactics.html`, aucun serveur, aucun compte élève. Fonctionne hors ligne pour les modes locaux ; les modes en ligne (duel, raid, défi, tableau de bord) utilisent la Firebase ESTIC habituelle.

---

## Les 5 modes

| Mode | Usage en classe | Réseau |
|---|---|---|
| ⚔️ **1 vs 1 écran partagé** | Deux élèves sur un poste (clavier : A/Z/E/R contre U/I/O/P) | Non |
| 🤖 **Contre l'IA** | Travail individuel, 3 niveaux (Apprenti / Sorcier / Nécromancien) | Non |
| 🌐 **Duel en ligne** | Deux postes de la salle, code à 4 caractères | Oui |
| 🏰 **Raid de classe** | Classe entière contre la Forteresse, écran maître au vidéoprojecteur | Oui |
| 🎲 **Défi du jour** | Mêmes questions pour tous, classement quotidien | Oui |

## Déroulé d'une séance « Raid de classe » (~20 min)

1. Sur le poste prof (vidéoprojecteur) : **Raid de classe** → choisir les PV de la forteresse (3 000 demi-groupe / 6 000 classe / 10 000 épique) et la durée (8/12/15 min) → **Lancer le raid**.
2. Le **code à 4 caractères reste affiché en permanence** en haut de l'écran maître.
3. Les élèves ouvrent le même fichier → **Raid de classe** → code + prénom → **À l'assaut !**
4. Chaque élève choisit la difficulté de ses questions (facile/moyen/difficile) ; chaque bonne réponse envoie un monstre contre la forteresse — plus c'est difficile, plus ça frappe fort.
5. L'écran maître affiche PV restants, incendies, classement 🥇 en direct et fil de bataille : à commenter à voix haute, c'est le moteur de la séance.
   *Garde-fous intégrés : un élève ne peut pas marquer plus d'une réponse toutes les 3 secondes (anti-triche console), et les questions BOSS 👑 tombent aussi sur les postes élèves.*
6. Forteresse détruite avant la fin du chrono = victoire de la classe (feux d'artifice) ; sinon elle tient et on prend rendez-vous pour la revanche.

Toutes les réponses alimentent aussi le **tableau de bord 📊** (bouton du menu, mot de passe habituel) : taux de réussite anonyme par notion, pour cibler la remédiation.

## Le versant pédagogique caché

- **Adaptatif** : chaque poste mémorise localement les notions ratées et les repropose plus souvent ; les réussir efface la dette. L'artefact 🎯 Revanche récompense les notions rattrapées.
- **Récap quotidien** : chaque matin de jeu, un bandeau « 📖 À revoir » liste les notions ratées la nuit précédente.
- **Bilan exportable** : en fin de partie, « 📥 Mon bilan » télécharge un .txt (précision, notions ratées, priorités de révision) à coller dans le cahier.

## Ajouter vos propres questions

**Option A — dans le fichier** : bloc `CUSTOM_QUESTIONS` tout en haut du script, format :

```js
{ t:"Techno — quelle liaison autorise une rotation autour d'un seul axe ?",
  good:"la liaison pivot",
  bads:["la liaison glissière","la liaison rotule","l'encastrement"],
  d:2,                      // difficulté 1, 2 ou 3
  s:"Techno · liaisons",    // matière · notion (sert au tableau de bord et à l'adaptatif)
  ex:"Pivot = 1 rotation ; glissière = 1 translation." }
```

**Option B — sans toucher au fichier** : déposer un tableau JSON du même format dans Firebase sous `td_duel/bank`. Le jeu le charge silencieusement au démarrage — pratique pour enrichir la banque (collègues de français, HG…) sans redéployer sur GitHub Pages.

## Règles Firebase à prévoir

Le jeu écrit sous `td_duel/` uniquement. À fusionner dans les règles existantes :

```json
{
  "rules": {
    "td_duel": {
      "rooms":  { ".read": true, ".write": true },
      "raids":  { ".read": true, ".write": true },
      "daily":  { ".read": true, ".write": true },
      "stats":  { ".read": true, ".write": true },
      "bank":   { ".read": true, ".write": false }
    }
  }
}
```

(`bank` en lecture seule : vous l'alimentez depuis la console Firebase.)

## Entretien automatique

Rien à faire : à chaque création de salle, le jeu supprime silencieusement les salles de duel et de raid de plus de 24 h et les classements de défi de plus de 14 jours. Le classement du défi n'affiche que le **meilleur score par prénom**.

## Mémo des commandes

- **En jeu** : ⏸ Pause (chronos gelés, modes locaux) · 🔊/🔇 muet.
- **Jour** : clic sur un emplacement = construire · clic sur ta tour = **choisir sa spécialisation** · clic droit = revendre 60 % de l'investissement · **tablette : appui long = revendre**.
- **Spécialisations (façon Bloons TD)** : chaque tour a 2 voies exclusives à 2 paliers (60 % puis 110 % du prix). Archer : 🌪️ Vent perçant (portée/dégâts) ou 💨 Rafale (cadence) · Canon : 💣 Obus lourd ou 🧨 Grande poudre (zone) · Givre : 🥶 Morsure (ralenti 75 %) ou 🧊 Éclats (dégâts ×4) · Baliste : 🛡️ Perce-muraille ou ⚙️ Affût rapide. La voie du palier ⭐ se poursuit au palier ⭐⭐ — étoiles or (voie A) ou cyan (voie B).
- **Chemins sinueux** : les monstres suivent des parcours en S à 10 virages ; les tours placées dans les angles couvrent deux segments — c'est là que se joue la stratégie.
- **Nuit** : choisir la difficulté puis répondre — souris ou clavier (J1 : A/Z/E puis A/Z/E/R ; J2 : U/I/O puis U/I/O/P). Question BOSS 👑 à la 6ᵉ réponse dès le jour 2. Série de 3 = monstre bonus, jauge ⚡ pleine = horde.
- **Météo** (dès le jour 2) : pluie −15 % de portée · brume −25 % mais monstres ralentis · neige : monstres −15 %, cadence −10 %.

## Personnalisation

L'emplacement du logo ESTIC (base64) est balisé en commentaire en haut du `<body>` — remplacer le monogramme provisoire par le logo habituel des autres outils.

---

© ESTIC — Tous droits réservés.
