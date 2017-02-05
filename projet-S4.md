# Point à améliorer

La continuité du projet sera principalement l'amélioration des fonctionnalité existante ainsi que l'ajout de quelque fonctionnalité pour le confort de l'utilisateur. On va lister les améliorations que nous allons nous efforcé de réaliser durant ce semestre.

## Format des données
A la fin du semestre 3 : notre programme permettais d'afficher des valeur contenue dans la mémoire unique en tant qu'entier.  
Nous allons travailler a améliorer cela en demandant aussi le format dans lequel l'utilisateur souhaite pouvoirs visualiser, rechercher ou modifier des données (chaine de caractère, entier positif, entier signer, nombre décimaux ... )

`ajouts du format lors de search, list et alter (peut être aussi à l'initialisation)`

## Étendre la zone de recherche
Pour l'instant nous recherchions que dans le tas et la pile, nous allons essayer de l’étendre au variable globale

## Structure du programme
A la fin du semestre 3 : nous avions réaliser `Nixwen` dans un premier temps pour pouvoir faire une démo qui fonctionne avec une interface console uniquement.  
Mais dans la suite du projet nous aimerions faire plusieurs interface utilisateur. De ce fais nous allons essayer de au minimum réorganiser le code pour qui soit plus simple de d'implémenter de nouvelle interface utilisateur pour `Nixwen`.

## `Nixwen` dans le terminal
A la fin du semestre 3 : Nous avions réaliser notre programme avec une interface texte sommaire qui utilisait des commandes, dans un soucis de temps nous nous etions pas trop occuper de cela au profit des fonctionnalités qui etais derrière.  
Nous allons travailler à l'améliorer en demandant directement à l'utilisateur de passez en paramètre les données que la commande à besoins, au lieu de les demander explicitement à l'intérieur de la  commande. De plus nous allons essayer d'ajouter quelle fonctionnalité utilitaire principalement des indications tel que le status du programme suivi.

## `Nixwen`avec une interface graphique
Nous allons réaliser pour notre programme en plus de l'interface texte dans un terminal une version graphique 
(`qt`, `gtk` ...) et/ou en semi-graphique avec `ncurses`.


## En vue d'une hypothétique présentation durant les portes ouvertes
Si nous présentons notre projet lors des portes ouvertes nous devrons tester sur d'autre programme que le notre. Avec notre programme nous pouvons déjà modifier quelque petite chose sur le démineur installer par défaut (le nombres de drapeaux  😄  ). Nous devrons aussi amélioré notre petit programme de teste pour avoir des éléments autre que des valeur entière à rechercher.

## Améliorer la documentation du projet
Améliorer la documentation du projet sois en faisant figurer sur le wiki des page pour détailler les différentes fonctionnalités du programmes (description + exemple d'utilisation ...) et peut être faire générer de la documentation de notre code avec `doxygen`.

## Modification de fonction
Nous ne pensons pas avoir le temps d'implémenter une fonctionnalité permettant de modifier des fonctions du programme qui est suivi.

# Ordre de priorité
1. Format des données
1. Étendre la zone de recherche
2. Structure du programme
3. `Nixwen` dans le terminal
3. `Nixwen`avec une interface graphique
4. Améliorer la documentation du projet
5. (Modification de fonction)


