## Création du classifieur
* Calcul de tfi et idf pour chaque terme
*      Calcul de idf : omega est calculé sur le set de tous les articles de tous les auteurs.
* Régler le seuil de tf*idf pour obtenir les termes les plus significatifs
* (Tuner avec validation set pour affiner le réglage du seuil)

## Classifier un nouveau texte
* Depuis une extraction des termes pertinents, comparer le vecteur colonne du texte avec la matrice de connaissance --> classification bayésienne naïf.

- [x] :+1: 

## Historique du développement
* Utilisation du term-frequency criterion avec inverse document frequency