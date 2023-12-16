# Faiblesses :
## 1. Single point of failure :
La plupart de nos firewalls sont des machines à tout faire, c'est-à-dire qu'elles font tourner plusieurs services au lieu d'avoir *une machine = un service*. Par exemple, un des firewalls est à la fois :
- Firewall,
- Routeur,
- Autorité de Certificat,
- Serveur VPN.

Si un jour, ce firewall tombe en panne où est compromis, le temps de remise en état sera beaucoup plus long que s'il y avait un service par machine.
De plus, si l'un des services fait tomber la machine, tous les services sont arrêtés. 

Évidemment, cette faiblesse peut s'expliquer, car le coût pour avoir une telle installation serait démultipliée.