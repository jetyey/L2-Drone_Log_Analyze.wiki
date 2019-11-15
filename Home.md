Welcome to the L2-Drone_Log_Analyze wiki!

h1. Drone Log Analyze

### Membres:
DE JESUS Jethro, GALLEDOU Ahmedou, IDRISSI Zakariae, SOUILAMAS Chakib

## Description du projet en français

### Description du projet

"Le drone":https://fr.wikipedia.org/wiki/Drone ou sans-pilote désigne un aéronef sans humain à bord, souvent télécommandé. Il peut avoir un usage civil ou militaire. Généralement chaque drone enregistre un journal (en anglais "log file":https://fr.wikipedia.org/wiki/Historique_(informatique) ou plus simplement log) qui désigne le fichier contenant ces
enregistrements datés et classés par ordre chronologique, ces derniers permettent d'analyser pas à pas l'activité interne du processus et ses interactions avec son environnement. Ces logs sont utilisés pour détecter les éventuels problèmes survenus durant le vol du drone, tel que les défaillances mécaniques, les mauvais paramétrages, ou encore les vibrations excessives. Les logs qui seront utilisés parviennent d’un "multirotor":https://fr.wikipedia.org/wiki/Quadrirotor drone comme "Ardupilot":http://ardupilot.org/.


### Fonctionnalité

Lecture:  
* L'utilisateur doit choisir le type de log qu'il voudrait analyser, nous proposons Pixhaxk 2 et ArduCopter v3.
* L'utilisateur doit ensuite appuyer le bouton "Choose file" et choisir le log file qu'il voudrait analyser.   

Analyse:  
* Pour l'analyse, nous avons coder le programme en langage C et Python avec les bibliothèques cJSON et Twisted. Drone Log Analyser":https://github.com/projectl2s2/Project_L2S2-Drone_Log_Analyze  

Affichage:  
* Grâce au menu, l'utilisateur peut choisir d'afficher un graph particulier ou tous les graphes. Il peut également télécharger un fichier texte qui contiendra tous les erreurs détectées.

### Objectifs

Un programme informatique dont le but est l’analyse de fichiers contenants l’historiques des paramètres de vols précédents d’un drone, et l’affichage des différentes analyses sous forme de graphiques, pouvant illustrer détecter plus facilement les problèmes rencontrés.

Analyse de fichiers  
* Importation de fichiers log sous format texte.
* Lecture du fichier et tris des différents paramètres lus et nécessaires au calcules de défaillances.
* Calcule des erreurs.
* Tris des différentes erreurs détectées 
 
Visualisation des résultats  
* Afficher les valeurs concernées, en se focalisant sur les données étonnées (défaillances).


-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------


## Project Description in English

### Project Description

"Drones":https://en.wikipedia.org/wiki/Unmanned_aerial_vehicle based on the Pixhawk flight controller record all measurements in "log files":https://en.wikipedia.org/wiki/Logfile called &quot;dataflash&quot; log files. Dataflash log files are recorded in the onboard memory and can be downloaded after the flight. These log files include the drone configuration parameters and several time series corresponding to the Inertial Measurement Unit (IMU), compass, barometer, GPS, and other measurements. These parameters will be used to identify problems that occurred during the flight. The log files that will be used come from a "quadcopter":https://en.wikipedia.org/wiki/Quadcopter drone like "Ardupilot":http://ardupilot.org/. 

### Functionality

Lecture:  
* The user chooses the type of log file he wants to analyze between Pixhaxk 2 and ArduCopter v3
* The user will need to click on the "Choose file" button choose what log file he wants to analyze  

Analysis:  
* We used C language and Python to construct our executable with the libraries cJSON and Twisted. "*Drone Log Analyser*":https://github.com/projectl2s2/Project_L2S2-Drone_Log_Analyze   

Display:  
* The user may choose to display a graph of his choice or display all graphs analyzed. The user also has the possibility to download a text file containing all errors detected by our application.

### Objectives

File analysis  
* Import log files in text format.
* Reading the file and then sorting various parameters which are necessary to calculate errors.
* Calculates errors.
* Sorting different errors detected  

Viewing results  
* Display the relevant values, focusing on astonished data (failures).