# Cubons V17.3 — blindée

Application terrain de cubage forestier consolidée à partir de **Cubons V17.2 industrielle propre**.

## Objectif de la V17.3

Blinder l’existant sans casser le comportement validé sur le terrain, puis préparer proprement les futurs tarifs feuillus complémentaires.

## Version

- `appVersion = 17.3-blindee`
- `schemaVersion = 5`

## Fonctionnalités consolidées

### Feuillus

- Adrian II conservé comme méthode principale.
- Chêne supérieur : Adrian I partiel, sans modification du volume total BO.
- Export feuillus vers `modele-cubage-feuillus.xlsx`.
- Préparation technique des tarifs complémentaires :
  - Adrian I ;
  - Adrian II ;
  - Adrian IV ;
  - Chaudé 8 ;
  - Chaudé 9 ;
  - Chaudé 10 ;
  - Chaudé 11 ;
  - Chaudé 12.

> Les tarifs non validés restent désactivés afin d’éviter toute erreur de cubage.

### Résineux

- Schaeffer rapide conservé.
- Calcul automatique par H45 :

```text
V45 = 0,4 × 0,45² × H
```

- Cubage :

```text
V = (V45 / 1400) × (D - 5) × (D - 10)
```

- Ajout d’une correction manuelle possible du numéro de tarif Schaeffer.
- Export résineux séparé vers `modele-cubage-resineux.xlsx`.

## Améliorations V17.3

- Tests métier intégrés.
- Export Excel sécurisé.
- Sauvegarde JSON de session.
- Import JSON de session.
- Saisie rapide : ajout d’un arbre identique au dernier.
- Prévisualisation du volume courant et du cumul session.
- Résumé terrain par parcelle.
- Analyse peuplement simple, sans surface terrière.
- Préparation des tarifs feuillus complémentaires.
- Aide au choix Schaeffer avec ajustement manuel.

## Architecture logique

```text
UI → STATE → ENGINE → EXPORT
```

## Fichiers nécessaires

```text
index.html
app.js
styles.css
manifest.webmanifest
service-worker.js
jszip.min.js
modele-cubage-feuillus.xlsx
modele-cubage-resineux.xlsx
icon-192.png
icon-512.png
README.md
```

## Tests internes

Dans la console navigateur :

```javascript
window.CUBONS_SELF_TESTS()
```

## Bonnes pratiques

- Télécharger et conserver le ZIP validé.
- Créer un tag GitHub pour cette version.
- Ne pas activer Adrian IV ou Chaudé sans table/formule validée.
- Tester un export feuillus et un export résineux avant toute nouvelle évolution.

## Prochaine étape recommandée

**V18 — activation progressive des tarifs feuillus complémentaires**, uniquement après validation des tables ou formules métier.
