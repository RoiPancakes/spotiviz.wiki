# Analyse comparative de consommation de données musicales

Projet de visualisation interactive de données.

## Problème abordé

Notre but est de créer une visualisation sur les impacts carbone de nos consommations de données musicales. Pour cela, nous allons utiliser les données spotify de plusieurs utilisateurs, et comparer les émissions en équivalent CO2 de cette consommation par rapport à d'autres supports (CD, CD dématérialisé).

## A qui s'adresse cette visualisation

Cette visualisation se veut assez grand public. Notre objectif est simplement de quantifier ces émissions, et donc de permettre à tout le monde de prendre conscience de ces enjeux. Dans l'idée, nous aimerions que n'importe qui puisse upload son jeu de données afin de voir les données par rapport à sa propre consommation.

## Sources de données

Notre source de données principale est spotify, et nous récupérons nos données sur cette plateforme grâce à Last FM. A noter que nous pouvons donc utiliser d'autres plateformes comme deezer, il suffit juste que la personne synchronise ses écoutes avec Last FM.

## Travaux importants liés au projet

**Carbonaliser [lien](https://addons.mozilla.org/fr/firefox/addon/carbonalyser/) :** Cette extension de navigateur permet de calculer son émissions carbone lorsque l'on est sur notre navigateur. En plus de nous permettre de calculer ce que génère l'écoute d'un titre sur spotify, cela donne une visualisation globale qui ne se cantonne pas qu'au streaming de musique.  
 
**Energy implication of music delivery [lien](https://api-istex-fr.docelec.univ-lyon1.fr/ark:/67375/WNG-FL6KC73F-W/fulltext.pdf?auth=ip,fede&sid=ebsco,istex-view):** Cet article de recherche traite de notre sujet en s'intéressant à l'emprunte écologique de la musique à travers ses différents supports. L'étude apporte des analyses globales là où nous allons apporter des analyses personnelles, les deux sont donc complémentaires.

**Etude de Matt Brennan et Kyle Devine [lien](https://www.gla.ac.uk/news/archiveofnews/2019/april/headline_643297_en.html) :** Etude de l'université de Glasgow qui estime les impacts environnementaux de la consommation de données musicales, notamment le streaming, à une échelle plus large. 

## Organisation

En terme d'organisation, nous avons créé un discord afin d'échanger, et le dépot du projet se trouve sur ce github.
Au niveau des rôles : 
- Alban Flandin : Suivi
- Julien Vermorel : Pré-traitement des données
- Valentin Chaffraix : Design
- Lucas Magnana : Developpeur D3

## Scan des esquisses finales

![Visualisation par album](https://github.com/RoiPancakes/spotiviz/blob/master/autre/albums.jpg)

On a ici les stats par album, et la quantité de CO2 causé par les écoutes de cet album, avec un comparatif des 3 supports.

![Visualisation Histogramme](https://github.com/RoiPancakes/spotiviz/blob/master/autre/histogramme.jpg)

Visualisation globale de notre consommation, tout album confondu.

## Cahier d'avancement

- 21/11 : Choix du sujet analyse du box office des films les plus populaires
- 04/12 : Modification du sujet, plus en lien avec le cadre du projet : analyse des émissions de CO2 liées à spotify
- 05/12 : Début de récupération des données via Last FM
- 19/12 : Prise en compte des remarques faites lors du peer review
- 03/01 : Script d'extraction de données terminé et ajout de datasets mineurs
- 07/01 : Ajout datasets de 4 personne terminés (avec maximum de données possibles)
- 08/01 : Finalisation de la visualisation avant soutenance
- 10/01 : Soutenance et prise en compte des remarques faites.
- 17/01 : Version finale du projet

## Notre méthode

Une explication de notre démarche et notre méthode est disponible ici : [lien] (https://github.com/RoiPancakes/spotiviz/blob/master/autre/Methodologie-V2.pdf)