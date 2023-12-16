# Serveur OpenVPN
## Services utilisé :
MySql


## Chiffrement :



## Configuration :
- Port : 1194
- Sous-réseau VPN : 10.0.58.0/24
> [!NOTE]  
> Avoir un sous-réseau dédié au VPN permet d'avoir des règles ciblées sur le VPN pour le firewall, ce qui permet de pouvoir faire de l'acceptation pour les médecins en locale, mais pas pour ceux en VPN.
- Utilisateurs (1) :
   - Nom d'utilisateur : openvpn_user1
   - Mot de passe : openvpn
<details>
<summary>Config OpenVPN client</summary>
<br>

```

```
</details>


     