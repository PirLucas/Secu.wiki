# Configuration du Serveur Web Apache via Docker

1. **Utilisation d'une image Docker Apache :**
   - Le serveur web repose sur une image Docker d'Apache, offrant une gestion simplifiée des dépendances logicielles.

2. **Accès à la page web :**
   - La page web est accessible via le nom de domaine "www.meditechbelgica.lab" ou directement par l'adresse IP `10.0.90.1`, assurant une flexibilité d'accès.

3. **Redirection permanente vers le protocole HTTPS :**
   - Une redirection permanente est configurée pour diriger toutes les requêtes vers le protocole HTTPS, renforçant ainsi la sécurité des communications.

4. **Certificat SSL généré avec OpenSSL (autosigné) :**
   - En raison de l'utilisation d'un TLD non public, un certificat SSL a été généré localement avec OpenSSL. Bien que ce certificat soit autosigné, il offre une couche de sécurité cryptographique pour les communications HTTPS.

5. **Contrainte liée à l'utilisation d'un TLD non public :**
   - Il est important de noter que l'utilisation d'un TLD non public empêche l'utilisation de services tels que Certbot pour l'obtention de certificats signés par une autorité de certification (CA) publique. 

