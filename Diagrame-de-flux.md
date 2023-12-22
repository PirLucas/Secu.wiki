## schéma global 

(incompréhensible en lui-même, mais ça donne un aperçu du nombre d'ouvertures en fonction des zones)

![image](https://github.com/PirLucas/Secu/assets/93054207/c0319c3d-7f0c-45d5-8501-3b79ff779dc5)





## Flux autorisés:

Des images de meilleures qualité seront faites quand le schéma sera définitif.

Le firewall Pfsense étant un firewall stateful, il n'est pas nécessaire (et même à éviter) d'ouvrir un port dans les deux sens pour qu'un requête puisse faire l'aller-retour. Par conséquent les règles sont configurées uniquement pour autoriser les flux venant des machines qui initient l'échange.  

<details>
<summary>Port 443</summary>
<img src="
https://github.com/PirLucas/Secu/assets/93054207/f53d3843-62bc-4d9b-97ce-5c23fffecbe1
">
</details>


<details>
<summary>Port 80</summary>
<img src="
https://github.com/PirLucas/Secu/assets/93054207/32bbe616-0122-4d13-a33f-92432d4e3936
">
</details>

<details>
<summary>Port 53</summary>
<img src="https://github.com/PirLucas/Secu/assets/93054207/f3172bc8-86f5-4bdc-b0f3-44aa03cf6bcd">
<figcaption>Les flux en direction de l'extérieur ne sont autorisé que vers 1.1.1.1 et 8.8.8.8</figcaption>
</details>

<details>
<summary>Port 67</summary>
<img src="
https://github.com/PirLucas/Secu/assets/93054207/49783817-db0f-47ab-8ad7-2948170abbb7
">
</details>

<details>
<summary>Port 22</summary>
<img src="
https://github.com/PirLucas/Secu/assets/93054207/4c276190-d3b5-435f-83b1-bc0a382fc3ca
">
</details>

<details>
<summary>Port 3306</summary>
<img src="
https://github.com/PirLucas/Secu/assets/93054207/788f9a68-9dc6-4715-95a6-a1cd13435bc3
">
</details>

<details>
<summary>Port 1196 (Open VPN)</summary>
<img src="https://github.com/PirLucas/Secu/assets/93054207/22632537-986e-44bd-b4a4-c23ece62d89a">
</details>

<details>
<summary>ICMP request</summary>
<img src="https://github.com/PirLucas/Secu/assets/93054207/3ccc2192-65dd-4e8a-998e-d6f18db01033">
</details>

<details>
<summary> WIFI </summary>
<img src="https://github.com/PirLucas/Secu/assets/93054207/36f42c29-d15d-4659-a225-02e64f8f5265">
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