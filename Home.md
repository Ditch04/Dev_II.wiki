# DEV II

<details> <summary>## Cahier des charges fictif </summary>

### Présentation du client 

Mme Géraldine Durant, développeuse web full stack, fait du développement à la demande dans diverses technologies : NodeJS, Javascript (Angular, Vue, React) et Jango en python, ainsi que de la mise en production sur serveurs dédiés, VPS et Cloud et participe également à la maintenance. Travaille principalement avec de (très) petites entreprises. 

### Présentation du contexte

La maintenance est la partie du travail qui lui prend le plus de temps car chaque site se trouve sur un hébergeur différent. Elle manque donc de temps pour travailler sur le développement, ce qui limite sa base de clients potentiels. Elle a donc imaginé un outil à développer lui permettant de gérer la maintenance de tous ces sites, mais n’y a pas le temps à consacrer. 

### Objectif

L’objectif final est de développer un outil de monitoring permettant à Mme Durant de gagner du temps sur la maintenance des sites webs à sa charge, à savoir un outil qui lui permette de gérer tous ces sites en lui indiquant le bon fonctionnement ou non de ces derniers mais également l’origine de la panne et lui permettant de réagir rapidement.

### Besoins métiers 

Sur cet outil elle a besoin :

* d’un dashboard qui lui donne des informations sur le bon fonctionnement ou non des différents sites webs à savoir :
  * le site est fonctionnel ou non
  * le type de problème qui doit être assez précis (code, serveur, connectivité IP,…)
  * un monitoring des performances (temps de chargement, délais,..)

* d’une interface en ligne de commandes lui permettant d’aller vérifier l’état d’un site (voir les ports ouverts sur le serveur, temps de chargement page accueil)

* d’un système de notification en cas de problème (à discuter en profondeur)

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

</details>