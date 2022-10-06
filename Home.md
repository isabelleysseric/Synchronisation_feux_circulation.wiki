# Système de contrôle de lumières
## Programmation Java de la Spécification en FSP : Synchronisation de feux de circulation
<br/>

<p align='center'>
  <a href="https://github.com/isabelleysseric">Isabelle Eysseric</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://github.com/ElidaGMelo">Elida MELO</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://github.com/sbenyahia">Slim BEN YAHIA</a> (GitHub)<br/>
  <a href="https://github.com/isabelleysseric/Synchronisation_feux_circulation">Synchronisation_feux_circulation</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://github.com/isabelleysseric/Synchronisation_feux_circulation/wiki">Synchronisation_feux_circulation</a> (Wiki)
  &nbsp; • &nbsp;<a href="https://github.com/isabelleysseric">Isabelle Eysseric</a><br/>
</p>
<br/>
<br/>

[Isabelle Eysseric](https://github.com/isabelleysseric) (GitHub)
&nbsp; • &nbsp;[Elida MELO](https://github.com/ElidaGMelo) (GitHub)
&nbsp; • &nbsp;[Slim BEN YAHIA](https://github.com/sbenyahia) (GitHub)<br/>
[Synchronisation_feux_circulation](https://github.com/isabelleysseric/Synchronisation_feux_circulation) (GitHub)
&nbsp; • &nbsp;[Synchronisation_feux_circulation](https://github.com/isabelleysseric/Synchronisation_feux_circulation/wiki) (Wiki)<br/>
</p>
<br/>
<br/>


**Auteurs**: *Isabelle Eysseric, Elida MELO, Ermine WANKPO et Slim BEN YAHIA*.
<br/>
<br/>
<br/>



## DESCRIPTION:

Ce système contrôle les lumières soit:
•	d'une intersection en T, 
•	d'une intersection en croix, 
•	sur les deux en même temps. 

Il permet aux voitures et aux piétons de circuler en toute sécurité.
<br/>
<br/>


## MISE EN PLACE:

Suivre les étapes:

1.	Télécharger le fichier Synchronisation_feux_circulation puis en extraire les fichiers. 

2.	Ouvrez votre IDE pour Java et importer le dossier JAVA qui se trouve dans Synchronisation_feux_circulation. 

3.	Exécuter le programme principal nommé Main.java qui se trouve dans les répertoires :  TrafficManager\src\... 

4.	Une fenêtre devrait apparaître. Il faut y rentrer les paramètres du système qui sont sur la droite : 
–	Le choix de l’intersection
–	Le nombre de voitures 
–	Le nombre de pétons 
–	La fréquence de chacune des lumières (Est, Ouest, Nord et Sud)

5.	Un fois les paramètres rentrés, appuyer sur le bouton Start pour démarrer le système.
<br/>
<br/>	 


## UTILISATION:

Le programme propose à l’utilisateur de contrôler:

1.	Haut de la fenêtre, les boutons du système: START, PAUSE, QUIT 

2.	À droite de la fenêtre, les paramètres du système avec le menu pour le choix de l'intersection, le nombre de voitures et de piétons, ainsi que la fréquence des différentes lumières. 
<br/>
<br/>

Plus en détails, le programme offre à l’utilisateur de :


1.	Choisir le type d'intersection qu'il veut avec 
•	L'intersection en T :  THREE_WAY 
•	L'intersection en croix : CROSS 
•	Les deux intersections synchronisées SYNCHRO   


2.	Choisir avec un entier entre 0 et 1 000 
•	Le nombre de voitures 
•	Le nombre de piétons   


3.	Choisir avec un intervalle entre 500 et 10 000 
•	La fréquence de la lumière Est 
•	La fréquence de la lumière Ouest 
•	La fréquence de la lumière Nord 
•	La fréquence de la lumière Sud 


4.	Contrôler le programme avec :
•	Le bouton START pour démarrer le système 
•	Le bouton RESTART qui apparaît après un START pour recommencer le système 
•	Le bouton PAUSE pour mettre sur pause le système 
•	Le bouton RESUME qui apparaît après un PAUSE pour continuer le système 
<br/>
<br/>	


## RESSOURCES, DOCUMENTATION:

**Livrable 1** : Conception à partir de la spécification FSP 
Fichier: *Livrable1Equipe33.docx*<br/>

<p align='justify'>Vous y trouverez les principaux événements, actions et interactions, les entités passives, l'environnement interactif d'affichage et la structure des classes pour chacune des intersections et pour les deux synchronisées.</p><br/>
<br/>


**Livrable 2** : Implémentation de la spécification FSP en Java 
Dossier : *JAVA/TrafficManager*<br/>

<p align='justify'>Vous y trouverez le fichier *Main.java* qui est le programme principal, *ExecutionParameters.java* et les sept dossiers *car*, *controller*, *intersection*, *light*, *road*, *runnable* et *view*.</p><br/>
<br/>


**Livrable 3** : Fichier README présentation, instructions du programme 
Fichier: *README.txt*<br/>

<p align='justify'>Vous y trouverez les informations nécessaires pour bien utiliser le programme avec sa DESCRIPTION, sa MISE EN PLACE, son UTILISATION et RESSOURCES, DOCUMENTATION pour compléter l'information. Le tout accompagné de ses AUTEURS et l'ÉTAT DU PROJET pour connaître la version du programme.</p><br/>
<br/>


<p align='justify'>Pour plus d'informations sur les feux de circulation, visitez le site web de <a href="https://fr.wikipedia.org/wiki/Feu_de_circulation" target="_blank">Wikipedia</a> ou bien celui de <a href="https://www.ontario.ca/fr/document/guide-officiel-de-lautomobiliste/feux-de-circulation" target="_blank">Ontario</a>.</p><br/>



