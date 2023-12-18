### resolv.conf
```bash
nameserver 10.0.15.254
```

### Fichier named.conf

```bash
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


### meditechbelgica.be.zone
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
soa	IN	A	10.0.15.100 ; IP of DNS/SOA

; Define A record for the web server
www	IN	A	10.0.15.2
```

### named.com-default.zones
```
zone "meditechbelgica.be" IN {
	type master;
		file "/etc/bind/meditechbelgica.be.zone";
		allow-update { none; };
	notify no;
};
```
### named.conf.options
```
options {
	directory "/var/cache/bind";

	// If there is a firewall between you and nameservers you want
	// to talk to, you may need to fix the firewall to allow multiple
	// ports to talk.  See http://www.kb.cert.org/vuls/id/800113

	// If your ISP provided one or more IP addresses for stable 
	// nameservers, you probably want to use them as forwarders.  
	// Uncomment the following block, and insert the addresses replacing 
	// the all-0's placeholder.

	// query-source address * port 53;

	// allow-query { any; };
	//allow-transfer { none; };
	recursion no;
	allow-recursion { none; };

	// THe next two settings HELP with preventing DNS amplification attacks.
	// Disable if these cause issues with legitimate queries.
	//minimal-responses yes;
	//rate-limit {
	//	responses-per-second 10;
	//};

	//========================================================================
	// If BIND logs error messages about the root key being expired,
	// you will need to update your keys.  See https://www.isc.org/bind-keys
	//========================================================================
	// DNSSEC settings - enable if you are using DNSSEC
	dnssec-validation auto;
	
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