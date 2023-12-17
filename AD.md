# Configuration du Serveur Windows Server 2022

1. **Nom du Serveur :** `WinSrvGrp8`
2. **Fuseau Horaire :** Bruxelles
3. **Adresse IPv4 :** `10.0.90.2/24`
   - **Serveur DNS :** Lui-même
   - **DNS Alternatif :** `8.8.8.8`

4. **Rôles attribués :**
   - Active Directory Domain Service
   - DHCP Server
   - DNS Server

5. **Promotion en tant que Domain Controller :**
   - Nouvelle forêt créée avec le nom de domaine racine : `MediTechBelgicaGrp8.lab`

6. **Configuration DHCP :**
   - Deux pools créés :
      - `Pool_vlan20_(ACCUEIL)` pour les secrétaires
      - `Pool_vlan30_(MEDECINS)` pour les médecins

7. **Serveur NTP :**
   - Configuration du serveur Windows Server 2022 comme serveur NTP.

8. **Configuration DNS :**
   - Création d'une zone `meditechbelgica.lab`
   - Création d'une zone inverse `90.0.10.in-addr.arpa`

9. **Restriction d'adresses IP pour le serveur DNS :**
   - Le serveur DNS est configuré pour allouer une plage limitée à 10 adresses IP pour les secrétaires et les médecins, dans un souci de sécurité.
