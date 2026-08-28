# Petites Cuillères

Un calendrier de diversification alimentaire pour bébé, daté au jour près, calé sur les
saisons du marché français — avec les listes de courses mensuelles qui vont avec.

Une seule page HTML, sans dépendance, sans build, sans serveur.

## Ce que ça fait

- **210 jours détaillés**, en 12 étapes, de la première cuillère au premier anniversaire.
  Chaque journée est écrite repas par repas (matin, déjeuner, goûter, dîner) avec les
  quantités en grammes et la nouveauté du jour mise en avant.
- **Les saisons pilotent le menu.** Courgettes et prunes en septembre, courges et coings
  en octobre, poireaux et clémentines en hiver, asperges et fraises au printemps.
- **Les allergènes majeurs sont placés tôt** (gluten, œuf, arachide, fruits à coque,
  poisson, laitages), conformément aux recommandations actuelles, avec le rappel qu'il
  faut ensuite les représenter environ deux fois par semaine.
- **Les légumes riches en nitrates sont décalés** : épinard, blette et fenouil après
  6 mois ; betterave, navet et topinambour vers 9 mois.
- **Listes de courses par mois**, calculées à partir du calendrier réel (quantité mangée,
  perte à l'épluchage, arrondi au conditionnement), avec le nombre de portions de 40 g à
  congeler et un plan de batch cooking en deux sessions mensuelles.
- **Suivi des aliments testés** : à tester → toléré → coup de cœur → réaction, rangés
  automatiquement en trois listes. Stocké en `localStorage`, rien n'est envoyé nulle part.
- **Impression sélective** : une semaine du calendrier, ou un mois de courses, sur une
  page A4 — ou le document entier.

## Utilisation

Ouvrez `index.html` dans un navigateur. C'est tout.

## Adapter à votre bébé

Le calendrier part d'une date de démarrage unique. Dans `index.html`, cherchez :

```js
const START = new Date(2026, 8, 14); // lundi 14 septembre 2026
```

Changez-la (les mois sont indexés à partir de 0 : `8` = septembre) et tout se recalcule —
dates, âges, découpage mensuel, listes de courses. Choisissez de préférence un lundi pour
que les semaines restent alignées.

Les bandeaux « de saison » de chaque étape, eux, sont du texte écrit à la main pour un
démarrage en septembre : si vous décalez de plusieurs mois, ils seront à relire.

## Avertissement

Ce document est une aide à l'organisation, **pas un avis médical**. Chaque bébé avance à
son rythme et les dates ne sont qu'un fil conducteur. Le démarrage de la diversification,
et surtout l'introduction des allergènes en cas de terrain allergique familial, se
discutent avec un pédiatre, un médecin ou la PMI.

En cas de réaction (plaques, gonflement, vomissements, gêne respiratoire) : arrêter
l'aliment et consulter. Signes respiratoires : appeler le 15.

## Sources

- [1000 premiers jours](https://www.1000-premiers-jours.fr/fr/lalimentation-de-4-6-mois-le-debut-de-la-diversification) — recommandations officielles françaises
- [mpedia.fr](https://www.mpedia.fr/art-diversification-alimentaire/) — Association Française de Pédiatrie Ambulatoire
- [ameli.fr](https://www.ameli.fr/assure/sante/themes/alimentation-0-3-ans/debut-diversification-alimentaire)
- [Projet FEES](https://www.projetfees.fr/nitrates-dans-les-legumes-est-ce-que-ca-pose-probleme-pour-mon-bebe/) — nitrates et nourrissons
