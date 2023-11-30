## Cahier des charges du projet 

### Présentation du client 

Mme Isadora Delatour est étudiante en droit. 

### Présentation du contexte 

Notre cliente a pour habitude de réviser ses cours à l'aide de flash cards sur lesquelles elle inscrit des définitions, textes à trous, etc. Cependant, il lui arrive parfois de les mélanger entre différents sujets, ou pire, de les perdre. Elle aimerait donc informatiser ces flash cards. Elle n'a pas de connaissance en informatique, raison pour laquelle elle se tourne vers nous pour réaliser son projet. Elle aimerait par la suite partager l'application avec ses amis. 

### Objectif 

L'objectif est de développer une application lui permettant de créer des flash cards ainsi que de les trier, de manière à ne plus les perdre et gagner du temps dans l'organisation de son apprentissage. Le projet pourra par la suite être partagé à tous les étudiants en droit ou non, désirant utiliser des flash cards pour leurs révisions. 

### Besoins métiers 

Sur cette app, elle a besoin de/d' : 
* Créer des flash cards : le recto comporte la définition, le texte à trou ou choix multiple et la réponse se trouve au verso
* Trier les flash cards : 
  * par cours
  * par thème 
  * selon une logique bien précise pour perfectionner la mémorisation : un premier tas existe, celui de la révision quotidienne, lorsqu'une carte est tirée, si la réponse est juste, on la déplace dans le tas où la révision se fait tous les 2 jours, puis de ce tas, si la réponse est toujours juste, vers la révision hebdomadaire. Par contre, si la réponse est fausse, la carte remonte dans le tas précédent, ou reste dans le même tas si elle se trouvait dans celui de la révision quotidienne. 
* pouvoir utiliser la carte dans les deux sens pour celles contenant une définition : savoir donner le terme depuis la définition et inversement. 
* une fonctionnalité lui permettant de vérifier si tous les concepts liés à une interro sont connus 

### Contraintes techniques 

La cliente ne fait pas de développement informatique et ne nous a donc pas imposé de contraintes techniques. 

### Méthode et planning 

Une réunion avec la cliente est prévue toute les 2 semaines afin de lui présenter l'avancée du projet. Elle aimerait que l'application soit utilisable avant la session d'examens de janvier pour l'aider à l'y préparer. 

### MVP
Le produit minimal fonctionnel est un tas de quelques flash cards, présentant une question ou définition, et révélant la réponse correcte. 

### Cadre budgétaire 

Aucune limite de budget n'est fixée. 

## Diagramme UML
Notre projet est composé de quatre classes : 
* **FlashCardGame** qui est le jeu/ la pile de FlashCards utilisé dans la partie actuelle, il possède 2 paramètres : un `array` de flashCards et un `index` représentant la carte qui va être tirée. Il utilise, pour l'instant, 3 méthodes : ajouter une flashcard, tirer une flashcard et jouer. 
* **FlashCard** qui est une carte mémo, elle possède 2 paramètres : `question` et `réponse` 
* **Thème** qui représente le thème selon lequel sont triées les flashCards : son seul paramètre est un `intitulé`
* **Pile** : une pile se trouve dans un thème et renseigne la récurrence de la révision des cartes : un seul paramètre qui est la `récurrence`

  * Un flashCardGame utilise une pile de flashcard 
  * Un flashCardGame contient au moins une flashCard
  * Une flashCard appartient à un et un seul thème
  * Une flashCard ne peut se trouver que dans une seule pile 
  * Une pile est composée de 0 ou plusieurs flashCards
  * Un Thème est composé de plusieurs piles 

<img width="751" alt="Capture d’écran 2023-11-08 à 22 25 28" src="https://github.com/Ditch04/Dev_II/assets/119525664/fde5c2c5-ace4-48e9-9e13-1ffa61f59890">


## Diagramme d'architecture
L'architecture de notre projet n'est pas très complexe. Elle est composée de l'application en python, d'une interface graphique et d'une base de données en SQLite. La base de données contient toutes les flashcards. L'application vient chercher des flashcards dans la base de donnée lors du chargement d'une partie. La GUI va afficher la carte qui a été tirée. 

![archi](https://github.com/Ditch04/Dev_II/assets/42241901/8b9e474d-debe-4154-bfa9-fe6745c493d6)


## Planification et organisation 

Le projet avance bien dans son ensemble, de nouvelles fonctionnalités sont ajoutées petit à petit. Le groupe travaille en harmonie et implémente les fonctionnalités ensemble de manière à ce que tout le monde comprenne le code. 
Le projet est utilisable en lignes de commandes pour l'instant mais apporte clairement une valeur au client. 
Il nous reste les tâches suivantes à réaliser : 
- construire l'interface graphique 
- séparer le jeu en plusieurs tas, donc améliorer la partie DB, le fichier lu en entrée
- créer plusieurs types de flashcards (définition, choix multiples,...) 

Echéances : 
- 9/11 : présentation de l'implémentation du MVP 
- 30/11 : présentation d'un incrément fonctionnel du projet 
- 7/11 : présentation de l'interface graphique + implémenterons fonctionnel 
- 14/11 : présentation du produit final 


## Implémentation fonctionnelle 30/11
Les fonctionnalités suivantes ont été ajoutées : 
- Sélectionner le fichier de flashcards à ouvrir avec argparse
- créer une nouvelle flashcard (entrer la question et la réponse)
- consignes des commandes du jeu sont données à chaque étape 