# Somme des éléments distincts

## Présentation

Ce programme permet de calculer la somme des éléments qui sont différents entre deux tableaux.
Un élément est dit **distinct** s’il apparaît dans un seul tableau et pas dans l’autre.

## Principe de fonctionnement

1. On demande à l’utilisateur de saisir les éléments du premier tableau **T1**.
2. On demande ensuite les éléments du deuxième tableau **T2**.
3. Le programme compare chaque élément de **T1** avec ceux de **T2**.
4. Si l’élément n’existe pas dans **T2**, il est ajouté à la somme.
5. Le même traitement est appliqué pour les éléments de **T2** par rapport à **T1**.
6. À la fin, la somme des éléments distincts est affichée.

## Variables utilisées

* **T1, T2** : tableaux d’entiers
* **n1, n2** : tailles des tableaux
* **i, j** : compteurs
* **somme** : contient la somme finale
* **estUnique** : indique si un élément est distinct

## Exemple

### Données

* `T1 = [1, 2, 3]`
* `T2 = [3, 4]`

### Éléments distincts

* Dans **T1** : `1` et `2`
* Dans **T2** : `4`

### Calcul

```
1 + 2 + 4 = 7
```

### Résultat

Le programme affiche :

```
La somme des éléments distincts est : 7
```

## Conclusion

Ce programme permet de mieux comprendre :

* la manipulation des tableaux
* l’utilisation des boucles imbriquées
* la comparaison des éléments entre deux tableaux
