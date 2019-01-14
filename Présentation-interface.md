# Interface de Gestion

* [Interface principale](https://github.com/jderamaix/Projet_SUAPS_Android/wiki/Pr%C3%A9sentation-interface/_edit#interface-principale)
* [Configuration d'une séance](https://github.com/jderamaix/Projet_SUAPS_Android/wiki/Pr%C3%A9sentation-interface/_edit#configuration-dune-s%C3%A9ance)
* [Séance en cours](https://github.com/jderamaix/Projet_SUAPS_Android/wiki/Pr%C3%A9sentation-interface/_edit#s%C3%A9ance-en-cours)
* [Ajout manuel d'un utilisateur](https://github.com/jderamaix/Projet_SUAPS_Android/wiki/Pr%C3%A9sentation-interface/_edit#ajout-manuel-dun-utilisateur)
* [Interface de badgeage](https://github.com/jderamaix/Projet_SUAPS_Android/wiki/Pr%C3%A9sentation-interface/_edit#interface-de-badgeage)

## Interface principale
[[images/images_interface/interface_vide.png | width=320px]] <br/>
Cette première image montre comment l'application se présente à son lancement. Il y a plusieurs informations qui sont présentent. En commençant par le haut le bouton "Configurer" permet de régler les paramètres d'une séance de sport.
Les trois informations donnent des précisions sur la séance actuelle. Il est possible de voir la capacité d’accueil, le temps minimal d'une séance ainsi que l'occupation actuelle de la séance. Enfin en dernier il y a deux bouton. Le bouton "Badge" permet d'accéder à l'interface de badgeage. Le bouton "Ajouter" ouvre une fenêtre permettant d'ajouter manuellement un étudiant.

## Configuration d'une séance
[[images/images_interface/Screenshot_20181207-112115.png| width=320px]] <br/>
Cette pop-up s'affiche lorsque une personne appuie sur "Configurer". Lorsque les réglages sont effectués le téléphone envoie les données aux serveurs puis fait un appel au serveur pour récupérer les nouvelles données.

## Séance en cours
[[images/images_interface/interface_avec_presence.png| width=320px]] <br/>
Il est possible d'avoir ce genre d'affichage lorsque une séance est en cours. La liste des personnes présentent est indiqué. Leur nom et prénom sont visible (ici les noms sont censurés pour des soucis de confidentialité), le temps qu'ils ont passés pendant la séance ainsi qu'un code couleur. Ce code couleur peut être décrit comme ceci : 
* Vert : Le pratiquant n'a pas atteint le délai de la séance
* Orange : Il reste 15 minute ou moins avant d'atteindre le temps de la séance
* Rouge : Le temps de la séance est dépassé

## Ajout manuel d'un utilisateur
[[images/images_interface/Screenshot_20181207-112045.png| width=320px]] <br/>
Cette parti permet d'ajouter manuellement une personne à une séance de sport. Lorsque l'enseignant valide, l'application envoi l'information au serveur. Une fois ceci fait l'application récupère la nouvelle liste au prêt du serveur.

## Interface de badgeage
[[images/images_interface/Screenshot_20190114-135104_SUAPS.jpg| width=320px]] <br/>
Pour signaler leur entrée/Sortie les étudiants seront confronté à cette interface. Ainsi il sera nécessaire de présenter une carte universitaire. Lorsqu'une carte est reconnu un texte est affiché accompagné d'un son. Dans le cas où une carte n'est pas reconnu un texte sera affiché avec un son différent du premier. L'application affichera également un refus si un étudiant veut rentrer alors que la séance est remplie.