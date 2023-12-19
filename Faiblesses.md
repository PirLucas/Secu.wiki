# Faiblesses :
## 1. Single point of failure :
La plupart de nos firewalls sont des machines à tout faire, c'est-à-dire qu'elles font tourner plusieurs services au lieu d'avoir *une machine = un service*. Par exemple, un des firewalls est à la fois :
- Firewall,
- Routeur,
- Autorité de Certificat,
- Serveur VPN.

Si un jour, ce firewall tombe en panne ou est compromis, le temps de remise en état sera beaucoup plus long que s'il y avait un service par machine.
De plus, si l'un des services fait tomber la machine, tous les services sont arrêtés. 

Évidemment, cette faiblesse peut s'expliquer, car le coût pour avoir une telle installation serait démultipliée.

## 2. Intrusions physiques:

Les sous-réseau ayant le plus de droits dans le réseau sont les vlans 20 et 30, le secrétariat et les médecins. Cependant le système n'est pas en mesure de se détecter une utilisation légitime d'une utilisation frauduleuse de ces droits. Si un hacker parvenait à infiltrer physiquement ces réseaux, il serait en mesure d'accéder à un grand nombre de services et donc pourrait causer beaucoup de dégâts. Cette faiblesse ne peut être corrigée que d'un point de vue applicatif.

exemples:

-Un intru pourrait brancher une machine dans le réseau 20 et la faire agir en tant que DHCP, il est alors en mesure d'effectuer du dhcp snooping.
Il faudrait donc idéalement faire en sorte que le réseau n'autorise aucun autre DHCP offer venant d'ailleurs que l'AD

-Il pourrait attaquer les switch en faisant du MAC flooding. Il faudrait donc configurer les switchs pour n'autoriser qu'un certain nombre d'adresse mac par interface

## 3. Facteur humain:

Similaire au point précèdent, si une machine du secrétariat ou des médecins venait à être infectée par un malware, le firewall ne serait pas en mesure de différencier une requête légitime d'une utilisation frauduleuse.

## 4. Compatibilité WPA3:

En utilisant le WPA3 pour notre WIFI guest, on crée un environnement plus sure pour les personnes utilisant ce wifi gratuit.
Mais le WPA3 n'est pas encore majoritairement adopté et les appareils plus anciens ne sont pas tous compatible ce qui peut limiter l'accès internet à certaine personne.

## 5. Identifiants et mots de passes:

Nous n'avons pas eu le temps de modifier les identifiants et mots de passes de tout les services du système.

## 6. SFTP et le port 22

Nous avons réalisé trop tard que l'ouverture du port 22, requise pour les serveurs SFTP, constitue un risque important, car cela facilite la prise de contrôle du serveur. Les serveurs SFTP devraient donc idéalement être isolés des autres serveurs des réseaux qu'ils fréquentent

## 7. Telnet 
Il est possible d'utiliser Telnet sur n'importe quelle machine du réseau de l'entreprise.