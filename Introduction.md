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


Le réseau est divisé en 3 zones:

Une DMZ, dans laquelle se trouvent tout les servies devant être en interaction directe avec internet

Une zone serveur, dans laquelle se trouvent tout les serveurs accessibles par l'intranet

Un intranet, divisé en deux Vlans:
   - Une vlan pour les secrétaires
   - Une vlan pour les médecins

Les deux DB sont isolées des réseau qui les utilisent:
   - La DB publique possède son propre firewall, étant plus exposée au danger. Idéalement ce firewall devrait être d'un autre type que le FW-01, afin de rendre l'accès plus difficile si le FW-01 est compromis
   - La DB interne, moins à risques, est sur une autre interface du firewall interne

Il y a donc trois firewalls:
   - Un firewall externe, chargé de défendre contre les menaces venant d'internet

   - Un firewall interne, assurant que seuls les trafics autorises peuvent circuler en interne

   - Un firewall pour la DB externe, agissant comme seconde protection

# Roles de chacun

Lucas: Schéma, diagramme de flux et configuration globale des firewalls

Simon: Sous-réseaux Médecins et Acceuil

Carlos: DMZ (Serveur web Externe, DB Externe, SFTP Externe, SOA)

Mounir: Zone serveur

Antoine: Wifi et SFTP interne