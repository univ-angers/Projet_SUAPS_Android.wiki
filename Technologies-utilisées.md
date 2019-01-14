
# Android
Il s'agit d'un projet Android, il s'agit donc de la technologie principale. Elle a été développé pour fonctionner de l'API 21 (Lollipop 5.0) à l'API 26 (Oréo 8.0).

# [NFC](https://developer.android.com/guide/topics/connectivity/nfc/)
Pour pouvoir alimenter le flux d'étudiant la technologie NFC est indispensable. Cette dernière est exploitable via le SDK de Android qui dispose des méthodes de base afin d'exploiter les informations présentent sur une carte.<br/>
Dans le cadre de ce projet l'information qui est intéressante est le numéro MIFARE inverse.

# [Retrofit](https://github.com/square/retrofit)
Comme il l'a été dit dans la [présentation](https://github.com/jderamaix/Projet_SUAPS_Android/wiki/Home#pr%C3%A9sentation) cette application ne sauvegarde aucune donnée. Il est donc nécessaire de communiquer avec un serveuree que ce soit pour l'envoi ou la récupération d'informations. Ce procédé se faire via une API REST. Retrofit permet de faire des appels à une API REST. Retrofit permet une utilisation standardisé et simplifié. Square propose des tutoriels afin de prendre en main Retrofit (En cliquant [ici](https://github.com/square/retrofit/wiki/Retrofit-Tutorials))

# Réseau 
Afin de se connecter au serveur l'application envoie un message broadcast sur le réseau. Ce message à pour but d’interroger l'ensemble du réseau et d'obtenir l'adresse IP d'un serveur répondant positivement à la requête. 

# Documentation concernant le code
Afin d'obtenir des détails plus précis sur le fonctionnement du code une javadoc est disponible [ici](https://github.com/jderamaix/Projet_SUAPS_Android/tree/develop/javadoc). Le code est également commenté afin d'expliquer au mieux le fonctionnement de l'application.