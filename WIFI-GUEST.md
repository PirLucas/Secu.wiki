# Access Point publique 
## Services choisis

Nous mettons on place des access points(AP) sans services d'authentification (via Radius par exemple) car le besoin est juste de donner un accès internet 
aux patients et personnels de l'hopital.

Les personnes utilisant le wifi n'ont aucun accès au réseau privé, les machines du personnel dans le réseau interne peuvent joindre internet seulement via cable pour ne pas créer de failles potentielles avec un wifi pour l'intranet.



## Protocole utilisé 

Nous choisissons le protocole de sécurité WPA3-SAE domestique avec passphrase forte.
Cette passphrase serrait donnée à tous les patients et employés de l'hopital et serrait aussi disponible à l'acceuil. 

Nous choisissons WPA3 car les bénéfices en sécurité par rapport à WPA2 sont conséquent, un point très important surtout dans le domaine de la santé qui contient des informations sensibles et fonctionne avec des systèmes vitaux pour les patients.

Les améliorations par rapport à WP2 dans notre cas d'utilisation sont : 
  - **Processus d'authentification** : WPA3 introduit le protocole **« Simultaneous Authentication of Equals » (SAE) ou Dragonfly**, qui offre une protection renforcée contre les attaques 
    par dictionnaire hors ligne et par password-guessing. 
    Alors que WPA2 utilise PSK « Password Shared Key » où les utilisateurs saisissent un mot de passe partagé pour s'authentifier et accéder au réseau.
  - **Cryptage individualisé des données** : WPA3 offre un cryptage individualisé des données pour chaque appareil connecté au réseau, même dans les réseaux 
    Wi-Fi ouverts. Cela signifie que chaque appareil possède sa propre clé de cryptage, améliorant ainsi la confidentialité et la sécurité. En WPA2, tous 
    les appareils connectés au même réseau partagent la même clé de cryptage.
  - **Protection contre les attaques** : WPA3 corrige certaines vulnérabilités et faiblesses de sécurité trouvées dans WPA2, notamment la vulnérabilité 
    KRACK (Key Reinstallation Attack). 
    L'attaque KRACK utilise une vulnérabilité dans la réinstallation forcée des clés de négociation pour le chiffrement des communications entre 
    terminaux et access point wifi en WPA2. Permettant à l'attaquant de faire du man in the middle en interceptant le trafic.
## Chiffrement

**AES « Advanced Encryption Standard »**  pour le chiffrement entre périphérique client et les AP. Vu que l'on utilise WPA3, AES est intégrer dans le protocole GCMP « Galois/Counter Mode Protocol ».

## Explication config

Deux règles sont crées dans le firewall 1 pour gérer le traffic du wifi guest : 

  1. Une règle sur l'interface du firewall connectée au sous-réseau du wifi guest qui laisse passer tous ce qui ne concerne pas notre réseau utilisant 
    des addresses privées dans le 10.0.0.0/16 . Ce qui permet de laisser que les requêtes avec une destination hors de notre réseau ou en d'autre termes, 
    Internet.
    ![image](https://github.com/PirLucas/Secu/assets/93075494/3e615730-8661-41af-acd8-8ca700591f55)
  2. Une règle NAT pour nater les addresses ip des machines du sous-réseau Wifi guest pour que le trafic sortant semble provenir de l'adresse IP de notre 
    pare-feu.
    ![image](https://github.com/PirLucas/Secu/assets/93075494/6629f5ef-cbbd-4db3-a55b-60f930f7fc4d)


