# Cahier des charges fictif 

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


# TP 9 : validation de la classe fraction 
 [Classes Fraction et FractionTest](https://github.com/Ditch04/Dev_II/tree/TP)
### Code coverage 
On peut calculer le code coverage en installant le module 'coverage'. 

<img width="465" alt="Capture d’écran 2023-12-11 à 11 36 55" src="https://github.com/Ditch04/Dev_II/assets/119525664/b9ac9e87-49be-4500-b279-0df007427e69">

On peut voir que les tests couvrent 97% de la classe Fraction, ce qui est un bon code coverage. 


# Utilisation de Git dans un projet en dehors du cours 

Ce projet était le cours de Dev III que j'ai validé l'année dernière. Nous avons développé un site d'Ecommerce, ou nous mettions en vente des chaussures. Ce site a été développé en Node JS et Angular. 

[Lien du Repository de ce projet](https://github.com/LoicDero/Ecommerce)
