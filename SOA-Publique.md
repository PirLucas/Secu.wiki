## Considérations importantes

Ce qu'on a fait pour la configuration c'est d'abord mettre sur le fichier ```/etc/resolv.conf``` l'IP de l'interface connectée sur le firewall.


```bash
nameserver 10.0.15.254
```
On est parti sur cette solution car le DNS Resolver se trouve sur le Firewall. Il est configuré pour écouter les requêtes à partir de n'importe quelle interface. C'est-a-dire, son mode de fonctionnement c'est (Si on connecte un pc et oon envoie une requête vers le site web *srv-web-dmz* dans le sous-réseau)

### Fichier named.conf de base

Le fichier named.conf est modulaire, la configuration et les zones sont dans des fichiers séparés.
```
// This is the primary configuration file for the BIND DNS server named.
//
// Please read /usr/share/doc/bind9/README.Debian.gz for information on the 
// structure of BIND configuration files in Debian, *BEFORE* you customize 
// this configuration file.
//
// If you are just adding zones, please do that in /etc/bind/named.conf.local

include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
include "/etc/bind/named.conf.default-zones";
```

<details>
<summary>
named.conf.options
</summary>

```
options {
	directory "/var/cache/bind";

	// If there is a firewall between you and nameservers you want
	// to talk to, you may need to fix the firewall to allow multiple
	// ports to talk.  See http://www.kb.cert.org/vuls/id/800113

	recursion no;
	allow-recursion { none; };

	// DNSSEC settings - enable if you are using DNSSEC
	//dnssec-validation auto;
	
	// Security settings - hide version and hostname for security reasons
	version "not currently available";
	hostname none;

	auth-nxdomain no;    # conform to RFC1035
	listen-on-v6 { any; };
	listen-on { any; };

	// Specify which networks are allowed to query this server.
	// For a public DNS server; you might set this to any,
	allow-query { any; };
};

```

</details>

<details>
<summary>
meditechbelgica.be.zone
</summary>

```
$TTL 86400
@	IN	SOA	soa.meditechbelgica.be. admin.meditechbelgica.be. (
	2023121601	; Serial
	3600		; Refresh
	1800		; Retry
	604800		; Expire
	86400 )		; Minimim TTL
;

; Define the nameserver
@	IN	NS soa.meditechbelgica.be.

; Define the Ip address for the nameserver
soa	IN	A	10.0.15.100 ; IP of SOA

; Define A record for the web server
@	IN	A	10.0.15.2
www	IN	A	10.0.15.2
```

</details>




<details>
<summary>
named.conf.default-zones:
</summary>

```
// prime the server with knowledge of the root servers
zone "." {
	type hint;
	file "/etc/bind/db.root";
};

// be authoritative for the localhost forward and reverse zones, and for
// broadcast zones as per RFC 1912

zone "localhost" {
	type master;
	file "/etc/bind/db.local";
};

zone "127.in-addr.arpa" {
	type master;
	file "/etc/bind/db.127";
};

zone "0.in-addr.arpa" {
	type master;
	file "/etc/bind/db.0";
};

zone "255.in-addr.arpa" {
	type master;
	file "/etc/bind/db.255";
};


zone "meditechbelgica.be" IN {
	type master;
		file "/etc/bind/meditechbelgica.be.zone";
		allow-update { none; };
	notify no;
};
```
</details>

![Capture d'écran 2023-12-18 093218](https://github.com/PirLucas/Secu/assets/92795126/dd36766f-a24e-4704-8083-82f1c53105b9)
