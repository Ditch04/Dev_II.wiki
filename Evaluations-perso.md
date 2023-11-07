# DEV II

## Cahier des charges fictif 

### Présentation du client 

Mme Géraldine Durant, développeuse web full stack, fait du développement à la demande dans diverses technologies : NodeJS, Javascript (Angular, Vue, React) et Jango en python, ainsi que de la mise en production sur serveurs dédiés, VPS et Cloud et participe également à la maintenance. Travaille principalement avec de (très) petites entreprises. 

### Présentation du contexte

La maintenance est la partie du travail qui lui prend le plus de temps car chaque site se trouve sur un hébergeur différent. Elle manque donc de temps pour travailler sur le développement, ce qui limite sa base de clients potentiels. Elle a donc imaginé un outil à développer lui permettant de gérer la maintenance de tous ces sites, mais n’y a pas le temps à consacrer. 

### Objectif

L’objectif final est de développer un outil de monitoring permettant à Mme Durant de gagner du temps sur la maintenance des sites web à sa charge, à savoir un outil qui lui permette de gérer tous ces sites en lui indiquant le bon fonctionnement ou non de ces derniers mais également l’origine de la panne et lui permettant de réagir rapidement.

### Profils utilisateurs

L'outil de monitoring est développé spécialement pour Mme Durant mais il pourrait, par la suite, être rendu accessible à tous développeurs web souhaitant un outil regroupant tous ses sites web en un même lieu afin de lui faciliter la tâche de monitoring. 

### Besoins métiers 

Sur cet outil elle a besoin :

* d’un dashboard qui lui donne des informations sur le bon fonctionnement ou non des différents sites webs à savoir :
  * le site est fonctionnel ou non : les pages se chargent correctement (contenu texte/images, pas de problèmes d'affichages, pas de code d'erreur, pas de chargement anormalement long,..), toutes les fonctionnalités sont accessibles (boutons, payements, liens fonctionnels,..)   
  * le type de problème qui doit être assez précis (code source, chargement, serveur, connectivité IP,…)
  * un monitoring des performances (temps de chargement, délais,..)

* d’une interface en ligne de commandes lui permettant d’aller vérifier l’état d’un site (voir les ports ouverts sur le serveur, temps de chargement page accueil)

* d’un système de notification en cas de problème (à discuter en profondeur)

* chaque site doit pouvoir être monitoré individuellement : possibilité de sélectionner les tests à appliquer ainsi que les données à conserver dans l'historique des performances et disponibilité 

### Contraintes techniques

Les sites développés peuvent être différents : statiques, basés sur CMS, sites dynamiques sur mesure,.. 
Les tests et données à sauvegarder dans l’historique peuvent également être différents dans chaque cas : à configurer au cas par cas. 
Elle aimerait que le produit soit développé en python de manière à pouvoir le prendre en main par la suite. 

### Méthode et planning 

Une réunion de feedback est prévue toutes les 2 semaines avec la cliente.  

### MVP

Le produit minimal fonctionnel est un petit programme en lignes de commandes qui lui permette simplement de savoir si oui ou non un de ces site est fonctionnel et si non, lui donne l’origine du problème.

### Cadre budgétaire 

une estimation du nombre d'heures de travail et un tarif horaire sont à renseigner à la cliente. 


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

