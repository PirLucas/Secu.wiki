## schéma global 

(incompréhensible en lui-même, mais ça donne un aperçu du nombre d'ouvertures en fonction des zones)

![image](https://github.com/PirLucas/Secu/assets/93054207/c0319c3d-7f0c-45d5-8501-3b79ff779dc5)





## Flux autorisés:

Des images de meilleures qualité seront faites quand le schéma sera définitif.

Le firewall Pfsense étant un firewall stateful, il n'est pas nécessaire (et même à éviter) d'ouvrir un port dans les deux sens pour qu'un requête puisse faire l'aller-retour. Par conséquent les règles sont configurées uniquement pour autoriser les flux venant des machines qui initient l'échange.  

<details>
<summary>Port 443</summary>
<img src="https://github.com/PirLucas/Secu/assets/93054207/ed81edd5-89f8-4f25-9b4a-76f588db183f">
</details>


<details>
<summary>Port 80</summary>
<img src="https://github.com/PirLucas/Secu/assets/93054207/25b5b46e-c4ba-4c2e-87e0-15641c2265bf">
</details>

<details>
<summary>Port 53</summary>
<img src="https://github.com/PirLucas/Secu/assets/93054207/6f5d076d-b648-4ef8-bc31-b38bc62a7ae1">
<figcaption>Les flux en direction de l'extérieur ne sont autorisé que vers 1.1.1.1 et 8.8.8.8</figcaption>
</details>

<details>
<summary>Port 67</summary>
<img src="https://github.com/PirLucas/Secu/assets/93054207/2d95aad2-66d2-4649-81d1-9e0efa33e0aa">
</details>

<details>
<summary>Port 22</summary>
<img src="https://github.com/PirLucas/Secu/assets/93054207/2f6ae853-b0c3-43f3-b658-a6cec63c0a8c">
</details>

<details>
<summary>Port 3306</summary>
<img src="https://github.com/PirLucas/Secu/assets/93054207/0e69c549-3e5d-4470-912e-d046de259e13">
</details>

<details>
<summary>Port 1196 (Open VPN)</summary>
<img src="https://github.com/PirLucas/Secu/assets/93054207/22632537-986e-44bd-b4a4-c23ece62d89a">
</details>

<details>
<summary>ICMP request</summary>
<img src="https://github.com/PirLucas/Secu/assets/93054207/3ccc2192-65dd-4e8a-998e-d6f18db01033">
</details>


## Flux bloqués :

<details>
<summary>Les adresses IP privées, utilisées dans le cadre d'une attaque par IP spoofing, sont bloquées</summary>
<img src="https://github.com/PirLucas/Secu/assets/93054207/0ae7cf60-6d29-448a-af6c-b47b732a9773">
</details>


<details>
<summary>Les requêtes ping de l'extérieur, utilisées pour une attaque de type smurf ou DoS, sont bloquées</summary>
<img src="https://github.com/PirLucas/Secu/assets/93054207/0ae7cf60-6d29-448a-af6c-b47b732a9773">
</details>

<details>
<summary>Les "gratuitous ARP", càd des requêtes ARP qui ne sont pas le résultat d'une demande, utilisées pour l'ARP spoofing, sont bloquées.</summary>
<img src="https://github.com/PirLucas/Secu/assets/93054207/0ae7cf60-6d29-448a-af6c-b47b732a9773">
</details>