# Analyse comparative de consommation de données musicales

Projet de visualisation interactive de données.

## Problème abordé

Notre but est de créer une visualisation sur les impacts carbone de nos consommations de données musicales. Pour cela, nous allons utiliser les données spotify de plusieurs utilisateurs, et comparer les émissions en équivalent CO2 de cette consommation par rapport à d'autres supports (CD, CD dématérialisé).

## A qui s'adresse cette visualisation

Cette visualisation se veut assez grand public. Notre objectif est simplement de quantifier ces émissions, et donc de permettre à tout le monde de prendre conscience de ces enjeux. Dans l'idée, nous aimerions que n'importe qui puisse upload son jeu de données afin de voir les données par rapport à sa propre consommation.

## Sources de données

Notre source de données principale est spotify, et nous récupérons nos données sur cette plateforme grâce à Last FM. A noter que nous pouvons donc utiliser d'autres plateformes comme deezer, il suffit juste que la personne synchronise ses écoutes avec Last FM.

## Travaux importants liés au projet

**Carbonaliser :** Cette extension de navigateur permet de calculer son émissions carbone lorsque l'on est sur notre navigateur. En plus de nous permettre de calculer ce que génère l'écoute d'un titre sur spotify, cela donne une visualisation globale qui ne se cantonne pas qu'au streaming de musique.  
 
**Energy implication of music delivery [lien](https://eds-b-ebscohost-com.docelec.univ-lyon1.fr/eds/detail/detail?vid=8&sid=d5c4b591-2296-4bb1-a508-76b00c6711fc%40pdc-v-sessmgr01&bdata=Jmxhbmc9ZnImc2l0ZT1lZHMtbGl2ZQ%3d%3d#AN=54860838&db=edb):** Cet article de recherche traite de notre sujet en s'intéressant à l'emprunte écologique de la musique à travers ses différents supports. L'étude apporte des analyses globales là où nous allons apporter des analyses personnelles, les deux sont donc complémentaires.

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

![Visualisation Histogramme](https://github.com/RoiPancakes//spotiviz/blob/master/autre/histogramme.jpg)

Visualisation globale de notre consommation, tout album confondu.