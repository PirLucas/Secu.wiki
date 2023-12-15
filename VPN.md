Serveur OpenVPN
- port : 1194
- Subnet VPN : 10.0.58.0/24
- 1 utilisateur :
   - username : openvpn_user1
   - mot de passe : openvpn

Règles firewall (FW-02) :
1. Allow OpenVPN
     - Action : pass
     - Interface : OpenVPN
     - Address Family : Ipv4
     - Protocol : any
     - Source : Network : 10.0.58.0/24
2. Allow OpenVPN :
     - Action : pass
     - Interface : WAN
     - Address Family : Ipv4
     - Protocol : udp
     - Source : any
     - Port range : 1194 -> 1194

     
