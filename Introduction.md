# Introduction

L'objectif de ce projet est de mettre un place un réseau complet afin qu'il soit fonctionnel et sécurisé selon les connaissances acquises en cours.

Ce réseau devra comprendre:

* Un serveur SFTP interne, accessible aux médecins et secrétaires
* Un serveur SFTP externe, accessible aux éventuels client externes
* Un serveur web interne, accessible aux médecins et secrétaires
* Un serveur web externe, accessible à tous via internet
* Un résolveur public, permettant à internet d'accéder au serveur web via le nom de domaine
* Un résolveur interne, permettant aux médecins et secrétaires d'accéder aux machines internes via nom de domaine
* Une base de donnée interne, utilisée par le serveur web interne
* Une base de donnée externe, utilisée par le serveur web externe
* Un active directory, faisant office de DHCP pour médecins et secrétaires
* Un moyen d'offrir un wifi aux public dans le bâtiment
* Une connexion VPN vers le réseau interne pour médecins et secrétaires


# Schéma final

![image](https://github.com/PirLucas/Secu/assets/93054207/2247b280-d68c-48f4-97fc-0e64081f81ec)


# Roles de chacun

Lucas: Schéma, diagramme de flux et configuration globale des firewalls

Simon: Sous-réseaux Médecins et Acceuil

Carlos: DMZ (Serveur web Externe, DB Externe, SFTP Externe, SOA)

Mounir: Zone serveur

Antoine: Wifi et SFTP interne