# Points à améliorer

La continuité du projet sera principalement l'amélioration des fonctionnalités existantes ainsi que l'ajout de quelque fonctionnalités pour le confort de l'utilisateur. Voici une liste des améliorations que nous allons nous efforcer de réaliser durant ce semestre.

## Format des données
A la fin du semestre 3 : notre programme permettait d'afficher des valeurs contenues dans la mémoire en tant qu'entiers.
Nous allons travailler à améliorer cela en demandant aussi le format dans lequel l'utilisateur souhaite pouvoir visualiser, rechercher ou modifier la donnée (chaîne de caractère, entier positif, entier signé, nombres décimaux...)

`ajout du format lors d'un search, list, alter (peut-être aussi à l'initialisation)`

## Étendre la zone de recherche
Pour l'instant nous recherchions uniquement dans le tas et la pile, nous allons essayer de l’étendre aux variable s globales

## Structure du programme
A la fin du semestre 3 : nous avions réalisé `Nixwen` dans un premier temps pour pouvoir faire une démo fonctionelle avec une interface console uniquement.  
Dans la suite du projet nous aimerions faire plusieurs interfaces utilisateur. De ce fait nous allons essayer de réorganiser le code pour qu'il soit plus simple d'implémenter de nouvelles interfaces utilisateur pour `Nixwen`.

## `Nixwen` dans le terminal
A la fin du semestre 3 : Nous avions réalisé notre programme avec une interface texte sommaire qui utilisait des commandes, dans un soucis de temps nous nous étions pas trop occupés de cela au profit des fonctionnalités qui étaient derrière.  
Nous allons travailler à l'améliorer en demandant directement à l'utilisateur de passer en paramètre les données dont la commande à besoin, plutôt que de les demander explicitement à l'intérieur de la commande. De plus nous allons essayer d'ajouter quelques fonctionnalités utilitaires, principalement des indications telles que le statut du programme suivi.

## `Nixwen`avec une interface graphique
En plus de l'interface texte (terminal), nous allons réaliser une version graphique (`qt`, `gtk` ...) et/ou en semi-graphique avec `ncurses`.


## En vue d'une hypothétique présentation durant les portes ouvertes
Si nous présentons notre projet lors des portes ouvertes nous devrons tester sur d'autres programmes que le nôtre. Avec Nixwen nous pouvons déjà modifier quelques valeurs sur le démineur gnome-mines (le nombres de drapeaux  😄). Nous devrons aussi améliorer notre petit programme de test pour avoir des éléments autres que des valeurs entières à rechercher.

## Améliorer la documentation du projet
Améliorer la documentation du projet soit en faisant figurer sur le wiki des pages pour détailler les différentes fonctionnalités du programmes (description + exemple d'utilisation) et peut-être faire générer de la documentation de notre code avec `doxygen`.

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


