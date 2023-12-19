# Config

```xml
<?xml version="1.0"?>
<pfsense>
	<version>23.3</version>
	<lastchange></lastchange>
	<system>
		<optimization>normal</optimization>
		<hostname>FW-02</hostname>
		<domain>meditechbelgica.lab</domain>
		<group>
			<name>all</name>
			<description><![CDATA[All Users]]></description>
			<scope>system</scope>
			<gid>1998</gid>
		</group>
		<group>
			<name>admins</name>
			<description><![CDATA[System Administrators]]></description>
			<scope>system</scope>
			<gid>1999</gid>
			<member>0</member>
			<priv>page-all</priv>
		</group>
		<user>
			<name>admin</name>
			<descr><![CDATA[System Administrator]]></descr>
			<scope>system</scope>
			<groupname>admins</groupname>
			<bcrypt-hash>$2b$10$13u6qwCOwODv34GyCMgdWub6oQF3RX0rG7c3d3X4JvzuEmAXLYDd2</bcrypt-hash>
			<uid>0</uid>
			<priv>user-shell-access</priv>
		</user>
		<user>
			<scope>user</scope>
			<bcrypt-hash>$2y$10$0r2JMbMT6pQlicl8CNGvc.H2EhBGB4X3GcVn53U5ZFLol7DO3NWOy</bcrypt-hash>
			<descr></descr>
			<name>openvpn_user1</name>
			<expires></expires>
			<dashboardcolumns>2</dashboardcolumns>
			<authorizedkeys></authorizedkeys>
			<ipsecpsk></ipsecpsk>
			<webguicss>pfSense.css</webguicss>
			<uid>2000</uid>
			<cert>657ce0f769e4a</cert>
		</user>
		<nextuid>2001</nextuid>
		<nextgid>2000</nextgid>
		<timeservers>2.pfsense.pool.ntp.org</timeservers>
		<webgui>
			<protocol>http</protocol>
			<loginautocomplete></loginautocomplete>
			<ssl-certref>657cd49424827</ssl-certref>
			<dashboardcolumns>2</dashboardcolumns>
			<webguicss>pfSense.css</webguicss>
			<logincss>1e3f75;</logincss>
		</webgui>
		<disablenatreflection>yes</disablenatreflection>
		<disablesegmentationoffloading></disablesegmentationoffloading>
		<disablelargereceiveoffloading></disablelargereceiveoffloading>
		<ipv6allow></ipv6allow>
		<maximumtableentries>400000</maximumtableentries>
		<powerd_ac_mode>hadp</powerd_ac_mode>
		<powerd_battery_mode>hadp</powerd_battery_mode>
		<powerd_normal_mode>hadp</powerd_normal_mode>
		<bogons>
			<interval>monthly</interval>
		</bogons>
		<hn_altq_enable></hn_altq_enable>
		<already_run_config_upgrade></already_run_config_upgrade>
		<ssh></ssh>
		<language>en_US</language>
		<timezone>Etc/UTC</timezone>
		<dnsallowoverride></dnsallowoverride>
		<dns1host></dns1host>
	</system>
	<interfaces>
		<wan>
			<enable></enable>
			<if>em0</if>
			<descr><![CDATA[WAN]]></descr>
			<spoofmac></spoofmac>
			<ipaddr>10.0.11.253</ipaddr>
			<subnet>30</subnet>
		</wan>
		<lan>
			<enable></enable>
			<if>em1</if>
			<ipaddr>10.0.10.2</ipaddr>
			<subnet>24</subnet>
			<ipaddrv6></ipaddrv6>
			<subnetv6></subnetv6>
			<media></media>
			<mediaopt></mediaopt>
			<track6-interface>wan</track6-interface>
			<track6-prefix-id>0</track6-prefix-id>
			<gateway></gateway>
			<gatewayv6></gatewayv6>
		</lan>
		<opt1>
			<descr><![CDATA[medecin]]></descr>
			<if>em4.30</if>
			<enable></enable>
			<spoofmac></spoofmac>
			<ipaddr>10.0.30.254</ipaddr>
			<subnet>24</subnet>
		</opt1>
		<opt2>
			<descr><![CDATA[em3_TOSERVERS]]></descr>
			<if>em3</if>
			<enable></enable>
			<spoofmac></spoofmac>
			<ipaddr>10.0.90.254</ipaddr>
			<subnet>24</subnet>
		</opt2>
		<opt3>
			<descr><![CDATA[em2_TODB]]></descr>
			<if>em2</if>
			<enable></enable>
			<ipaddr>10.0.12.254</ipaddr>
			<subnet>24</subnet>
			<spoofmac></spoofmac>
		</opt3>
		<opt4>
			<descr><![CDATA[accueil]]></descr>
			<if>em4.20</if>
			<spoofmac></spoofmac>
			<enable></enable>
			<ipaddr>10.0.20.254</ipaddr>
			<subnet>24</subnet>
		</opt4>
		<opt5>
			<descr><![CDATA[em4_vlan_medecin_accueil]]></descr>
			<if>em4</if>
			<spoofmac></spoofmac>
			<enable></enable>
		</opt5>
	</interfaces>
	<staticroutes>
	</staticroutes>
	<dhcpd>
		<lan>
			<range>
				<from>192.168.1.100</from>
				<to>192.168.1.199</to>
			</range>
		</lan>
	</dhcpd>
	<dhcpdv6>
		<lan>
			<range>
				<from>::1000</from>
				<to>::2000</to>
			</range>
			<ramode>disabled</ramode>
			<rapriority>medium</rapriority>
		</lan>
	</dhcpdv6>
	<snmpd>
		<syslocation></syslocation>
		<syscontact></syscontact>
		<rocommunity>public</rocommunity>
	</snmpd>
	<diag>
		<ipv6nat>
			<ipaddr></ipaddr>
		</ipv6nat>
	</diag>
	<syslog>
		<filterdescriptions>1</filterdescriptions>
	</syslog>
	<nat>
		<outbound>
			<mode>automatic</mode>
		</outbound>
		<separator></separator>
	</nat>
	<filter>
		<rule>
			<id></id>
			<tracker>1702684090</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<any></any>
			</source>
			<destination>
				<network>wanip</network>
				<port>1194</port>
			</destination>
			<descr><![CDATA[Allow OpenVPN]]></descr>
			<created>
				<time>1702684090</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702834367</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<type>pass</type>
			<ipprotocol>inet</ipprotocol>
			<descr><![CDATA[Default allow LAN to any rule]]></descr>
			<interface>lan</interface>
			<tracker>0100000101</tracker>
			<source>
				<network>lan</network>
			</source>
			<destination>
				<any></any>
			</destination>
		</rule>
		<rule>
			<type>pass</type>
			<ipprotocol>inet6</ipprotocol>
			<descr><![CDATA[Default allow LAN IPv6 to any rule]]></descr>
			<interface>lan</interface>
			<tracker>0100000102</tracker>
			<source>
				<network>lan</network>
			</source>
			<destination>
				<any></any>
			</destination>
		</rule>
		<rule>
			<id></id>
			<tracker>1702921234</tracker>
			<type>pass</type>
			<interface>openvpn</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>10.0.58.0/24</address>
			</source>
			<destination>
				<address>10.0.90.3</address>
				<port>22</port>
			</destination>
			<descr><![CDATA[vpn to sftp]]></descr>
			<updated>
				<time>1702921234</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702921234</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702921303</tracker>
			<type>pass</type>
			<interface>openvpn</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>10.0.58.0/24</address>
			</source>
			<destination>
				<address>10.0.90.2</address>
				<port>67</port>
			</destination>
			<descr><![CDATA[vpn to ad]]></descr>
			<updated>
				<time>1702921303</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702921303</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702921350</tracker>
			<type>pass</type>
			<interface>openvpn</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>10.0.58.0/24</address>
			</source>
			<destination>
				<address>10.0.90.1</address>
				<port>80</port>
			</destination>
			<descr><![CDATA[vpn to web]]></descr>
			<updated>
				<time>1702921350</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702921350</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702921383</tracker>
			<type>pass</type>
			<interface>openvpn</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>10.0.58.0/24</address>
			</source>
			<destination>
				<any></any>
				<port>443</port>
			</destination>
			<descr><![CDATA[vpn to web internet]]></descr>
			<created>
				<time>1702921383</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702937351</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702921418</tracker>
			<type>pass</type>
			<interface>openvpn</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>icmp</protocol>
			<icmptype>echoreq</icmptype>
			<source>
				<address>10.0.58.0/24</address>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr><![CDATA[vpn to internet web]]></descr>
			<updated>
				<time>1702921418</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702921418</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702935054</tracker>
			<type>pass</type>
			<interface>openvpn</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>10.0.58.0/24</address>
			</source>
			<destination>
				<address>10.0.90.2</address>
				<port>53</port>
			</destination>
			<descr><![CDATA[vpn to AD DNS]]></descr>
			<updated>
				<time>1702935054</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702935054</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702852695</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt1</network>
			</source>
			<destination>
				<address>10.0.90.3</address>
				<port>22</port>
			</destination>
			<descr><![CDATA[medecin to sftp intern]]></descr>
			<created>
				<time>1702852695</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702937364</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702852786</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt1</network>
			</source>
			<destination>
				<address>10.0.90.2</address>
				<port>67</port>
			</destination>
			<descr><![CDATA[dhcp medecin]]></descr>
			<created>
				<time>1702852786</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702937374</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702852854</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<network>opt1</network>
			</source>
			<destination>
				<address>10.0.90.2</address>
				<port>53</port>
			</destination>
			<descr><![CDATA[dns medecin]]></descr>
			<created>
				<time>1702852854</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702937384</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702852903</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt1</network>
			</source>
			<destination>
				<address>10.0.90.1</address>
				<port>80</port>
			</destination>
			<descr><![CDATA[medecin to web intern]]></descr>
			<created>
				<time>1702852903</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702937398</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702852928</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt1</network>
			</source>
			<destination>
				<any></any>
				<port>443</port>
			</destination>
			<descr><![CDATA[medecin to web internet]]></descr>
			<created>
				<time>1702852928</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702937411</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702852957</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>icmp</protocol>
			<icmptype>echoreq</icmptype>
			<source>
				<network>opt1</network>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr><![CDATA[ping request to internet]]></descr>
			<created>
				<time>1702852957</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702937427</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702930236</tracker>
			<type>pass</type>
			<interface>opt2</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt2</network>
			</source>
			<destination>
				<network>opt4</network>
				<port>22</port>
			</destination>
			<log></log>
			<descr><![CDATA[RULE DEBUG ACCUEIL TO SFTP]]></descr>
			<created>
				<time>1702930236</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702930394</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702746751</tracker>
			<type>pass</type>
			<interface>opt2</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>10.0.90.2</address>
			</source>
			<destination>
				<any></any>
				<port>53</port>
			</destination>
			<descr><![CDATA[AD dns]]></descr>
			<updated>
				<time>1702746751</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702746751</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702743832</tracker>
			<type>pass</type>
			<interface>opt2</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>10.0.90.1</address>
			</source>
			<destination>
				<address>10.0.12.1</address>
				<port>3306</port>
			</destination>
			<descr><![CDATA[from web-intern to mysql]]></descr>
			<created>
				<time>1702743832</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702936677</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702852079</tracker>
			<type>pass</type>
			<interface>opt4</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt4</network>
			</source>
			<destination>
				<address>10.0.90.3</address>
				<port>22</port>
			</destination>
			<log></log>
			<descr><![CDATA[from medecin to sftp-intern]]></descr>
			<created>
				<time>1702852079</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702936783</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702852124</tracker>
			<type>pass</type>
			<interface>opt4</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt4</network>
			</source>
			<destination>
				<address>10.0.90.2</address>
				<port>67</port>
			</destination>
			<descr><![CDATA[vers AD DHCP]]></descr>
			<created>
				<time>1702852124</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702936908</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702852174</tracker>
			<type>pass</type>
			<interface>opt4</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<network>opt4</network>
			</source>
			<destination>
				<address>10.0.90.2</address>
				<port>53</port>
			</destination>
			<log></log>
			<descr><![CDATA[vers AD DNS]]></descr>
			<created>
				<time>1702852174</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702934448</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702852217</tracker>
			<type>pass</type>
			<interface>opt4</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt4</network>
			</source>
			<destination>
				<address>10.0.90.1</address>
				<port>80</port>
			</destination>
			<descr><![CDATA[accueil to web intern]]></descr>
			<created>
				<time>1702852217</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702937473</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702852292</tracker>
			<type>pass</type>
			<interface>opt4</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt4</network>
			</source>
			<destination>
				<any></any>
				<port>443</port>
			</destination>
			<descr><![CDATA[accueil to web internet]]></descr>
			<created>
				<time>1702852292</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702937492</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702852325</tracker>
			<type>pass</type>
			<interface>opt4</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>icmp</protocol>
			<icmptype>echoreq</icmptype>
			<source>
				<network>opt4</network>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr><![CDATA[ping request to internet]]></descr>
			<created>
				<time>1702852325</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702937503</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
		</rule>
		<separator>
			<openvpn></openvpn>
			<wan></wan>
			<opt1></opt1>
			<opt2></opt2>
			<opt3></opt3>
			<opt4></opt4>
			<opt5></opt5>
		</separator>
	</filter>
	<shaper></shaper>
	<ipsec>
		<client></client>
	</ipsec>
	<aliases></aliases>
	<proxyarp></proxyarp>
	<cron>
		<item>
			<minute>*/1</minute>
			<hour>*</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/sbin/newsyslog</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>3</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/etc/rc.periodic daily</command>
		</item>
		<item>
			<minute>15</minute>
			<hour>4</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>6</wday>
			<who>root</who>
			<command>/etc/rc.periodic weekly</command>
		</item>
		<item>
			<minute>30</minute>
			<hour>5</hour>
			<mday>1</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/etc/rc.periodic monthly</command>
		</item>
		<item>
			<minute>1,31</minute>
			<hour>0-5</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 adjkerntz -a</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>3</hour>
			<mday>1</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_bogons.sh</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>1</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.dyndns.update</command>
		</item>
		<item>
			<minute>*/60</minute>
			<hour>*</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /usr/local/sbin/expiretable -v -t 3600 virusprot</command>
		</item>
		<item>
			<minute>30</minute>
			<hour>12</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_urltables</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>0</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_pkg_metadata</command>
		</item>
	</cron>
	<wol></wol>
	<rrd>
		<enable></enable>
		<category>left=system-processor&amp;right=&amp;resolution=300&amp;timePeriod=-1d&amp;startDate=&amp;endDate=&amp;startTime=0&amp;endTime=0&amp;graphtype=line&amp;invert=true&amp;refresh-interval=0</category>
	</rrd>
	<widgets>
		<sequence>system_information:col1:open:0,disks:col1:open:0,netgate_services_and_support:col2:open:0,interfaces:col2:open:0,log:col2:open:0</sequence>
		<period>10</period>
		<log-0>
			<descr><![CDATA[Firewall Logs]]></descr>
			<filterlogentriesinterval>60</filterlogentriesinterval>
		</log-0>
	</widgets>
	<openvpn>
		<openvpn-server>
			<vpnid>1</vpnid>
			<mode>server_tls_user</mode>
			<authmode>Local Database</authmode>
			<protocol>UDP4</protocol>
			<dev_mode>tun</dev_mode>
			<interface>wan</interface>
			<ipaddr></ipaddr>
			<local_port>1194</local_port>
			<description><![CDATA[Cool_OpenVPN_Server]]></description>
			<custom_options></custom_options>
			<tls>IwojIDIwNDggYml0IE9wZW5WUE4gc3RhdGljIGtleQojCi0tLS0tQkVHSU4gT3BlblZQTiBTdGF0aWMga2V5IFYxLS0tLS0KNTVlOWNkNDIyZDFlOGEwMjU1Mjg1YTRkOTQ4ZTdkYjIKMDBlYTJlNDY4YzA5YWQ5YzQ4ZTAxNGI5MTUxMDc1ZjYKYWNlMmUyNGFhNDQ1Y2I4ZDIxZTFiYzI0YjNiMzdlM2IKYmJlM2JhODI4YjljZmYwZThkYTIwZmY1NWFmNzJkMWMKMGMxMWFkMTZmNTFkODBlODY5NDU3ZDYxNDk3YzE2ZGQKMDIxZGEzYTI2MTVlZmRkYmY0OTMxOWUxNTU5NDAzMzIKOWY2ZGNkZjc5MDQ1NTQ2OWFhZjNjZTFjYjM4OWJiMGYKZTYyNDAwOTc3YzlhZjNmNjllZTYwZTQxZWMxOTI1ODYKZTdkMzdmODA3ZDc1ZTZiNjU1MTZhMzNlMzk4NGQ2MDAKYzkyODA1OTJjZmNjMDUwMzBkZTkwYTIwZDEwYmJjNmYKODU1YWRlNGUzMDIwODA0YTQxY2VhYTk2M2I1NzRjZGEKMDgxODUyM2EyNmM5YzFlYTEzYjEzZDZjNTgxYmYwZWMKZjBiNTIxYWY4ODBiODAyMzQ1M2RlNzJmN2U3ZDVlZjMKZDJlM2QwNmUzNjFkYzAyOTI3ZmJkNWViMDI5YWU3MzkKYWNlNjY5YmMwNzJiNzc1Y2FmYWE2MjdjZjBlMTg3MzgKMDkwYzdjNWZlNzk0OTcyMWQzMWM1MTFkNTYwYjVmZGMKLS0tLS1FTkQgT3BlblZQTiBTdGF0aWMga2V5IFYxLS0tLS0K</tls>
			<tls_type>auth</tls_type>
			<tlsauth_keydir>default</tlsauth_keydir>
			<caref>657cdbfc0b9fa</caref>
			<crlref></crlref>
			<ocspurl></ocspurl>
			<certref>657cdf874ec1c</certref>
			<dh_length>4096</dh_length>
			<ecdh_curve>none</ecdh_curve>
			<cert_depth>1</cert_depth>
			<strictusercn></strictusercn>
			<remote_cert_tls></remote_cert_tls>
			<data_ciphers_fallback>AES-256-CBC</data_ciphers_fallback>
			<digest>SHA512</digest>
			<engine>none</engine>
			<tunnel_network>10.0.58.0/24</tunnel_network>
			<tunnel_networkv6></tunnel_networkv6>
			<remote_network></remote_network>
			<remote_networkv6></remote_networkv6>
			<gwredir>yes</gwredir>
			<gwredir6></gwredir6>
			<local_network></local_network>
			<local_networkv6></local_networkv6>
			<maxclients></maxclients>
			<connlimit></connlimit>
			<allow_compression>no</allow_compression>
			<compression></compression>
			<compression_push></compression_push>
			<passtos></passtos>
			<client2client></client2client>
			<dynamic_ip></dynamic_ip>
			<topology>subnet</topology>
			<serverbridge_dhcp></serverbridge_dhcp>
			<serverbridge_interface>none</serverbridge_interface>
			<serverbridge_routegateway></serverbridge_routegateway>
			<serverbridge_dhcp_start></serverbridge_dhcp_start>
			<serverbridge_dhcp_end></serverbridge_dhcp_end>
			<username_as_common_name><![CDATA[disabled]]></username_as_common_name>
			<udp_fast_io>yes</udp_fast_io>
			<exit_notify>1</exit_notify>
			<sndrcvbuf></sndrcvbuf>
			<netbios_enable></netbios_enable>
			<netbios_ntype>0</netbios_ntype>
			<netbios_scope></netbios_scope>
			<create_gw>v4only</create_gw>
			<verbosity_level>1</verbosity_level>
			<data_ciphers>AES-256-GCM,AES-128-GCM,CHACHA20-POLY1305</data_ciphers>
			<ping_method>keepalive</ping_method>
			<keepalive_interval>10</keepalive_interval>
			<keepalive_timeout>60</keepalive_timeout>
			<ping_seconds>10</ping_seconds>
			<ping_push></ping_push>
			<ping_action>ping_restart</ping_action>
			<ping_action_seconds>60</ping_action_seconds>
			<ping_action_push></ping_action_push>
			<inactive_seconds>300</inactive_seconds>
			<unbound_restart></unbound_restart>
		</openvpn-server>
	</openvpn>
	<dnshaper></dnshaper>
	<unbound>
		<enable></enable>
		<dnssec></dnssec>
		<active_interface></active_interface>
		<outgoing_interface></outgoing_interface>
		<custom_options></custom_options>
		<hideidentity></hideidentity>
		<hideversion></hideversion>
		<dnssecstripped></dnssecstripped>
	</unbound>
	<vlans>
		<vlan>
			<if>em4</if>
			<tag>20</tag>
			<pcp></pcp>
			<descr><![CDATA[ACCUEIL]]></descr>
			<vlanif>em4.20</vlanif>
		</vlan>
		<vlan>
			<if>em4</if>
			<tag>30</tag>
			<pcp></pcp>
			<descr><![CDATA[MEDECIN]]></descr>
			<vlanif>em4.30</vlanif>
		</vlan>
	</vlans>
	<qinqs></qinqs>
	<revision>
		<time>1702937714</time>
		<description><![CDATA[admin@10.0.10.10 (Local Database): System:  hostname: &quot;pfSense&quot; -&gt; &quot;FW-02&quot; domain: &quot;home.arpa&quot; -&gt; &quot;meditechbelgica.lab&quot; timezone: &quot;&quot; -&gt; &quot;Etc/UTC&quot;]]></description>
		<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
	</revision>
	<gateways>
		<gateway_item>
			<interface>wan</interface>
			<gateway>10.0.11.254</gateway>
			<name>FW_01</name>
			<weight>1</weight>
			<ipprotocol>inet</ipprotocol>
			<descr><![CDATA[vers le fw coll&eacute; &agrave; internet]]></descr>
			<gw_down_kill_states></gw_down_kill_states>
		</gateway_item>
	</gateways>
	<captiveportal></captiveportal>
	<dnsmasq></dnsmasq>
	<ntpd>
		<gps></gps>
	</ntpd>
	<cert>
		<refid>657cd49424827</refid>
		<descr><![CDATA[GUI default (657cd49424827)]]></descr>
		<type>server</type>
		<crt>LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUViekNDQTFlZ0F3SUJBZ0lJWWl3Sng0eUE4Wmt3RFFZSktvWklodmNOQVFFTEJRQXdWakUwTURJR0ExVUUKQ2hNcmNHWlRaVzV6WlNCSFZVa2daR1ZtWVhWc2RDQlRaV3htTFZOcFoyNWxaQ0JEWlhKMGFXWnBZMkYwWlRFZQpNQndHQTFVRUF4TVZjR1pUWlc1elpTMDJOVGRqWkRRNU5ESTBPREkzTUI0WERUSXpNVEl4TlRJeU16VXdNRm9YCkRUSTFNREV4TmpJeU16VXdNRm93VmpFME1ESUdBMVVFQ2hNcmNHWlRaVzV6WlNCSFZVa2daR1ZtWVhWc2RDQlQKWld4bUxWTnBaMjVsWkNCRFpYSjBhV1pwWTJGMFpURWVNQndHQTFVRUF4TVZjR1pUWlc1elpTMDJOVGRqWkRRNQpOREkwT0RJM01JSUJJakFOQmdrcWhraUc5dzBCQVFFRkFBT0NBUThBTUlJQkNnS0NBUUVBdUN2VTFqaFVLc0d4CkZjUzhLWllGbDVjL0taQjJGdjRWdU45dTdtUVhIRTJ0Q2hrMWlaQ3NtbTRCUmlkbjNoaGVNMWpvSkorNGp5OWUKQU12aW1HZ0p3OXEvWE5jeWp3cDhnK2tEZ29CWHk4TjFwbmg4U3V0alhYenlNUHNJSnlSSWluSEVTM2d2U0Q4cQp2dzhGejlRZ0FpVVEvTFpOMnhBcnFZQnIveXd5SnJBcUg4VUtjc1RLTTlYbXoyYW51eEw3Ti9JUmlDc2FJNVRaCmJHTmQ0dEo4azZob0FWMmdaNERTUTYwa0VCekh1RUUzUlgyQUR4VDZqSXRPenFidUNIRWdNVXYwYlNsTWR0NG8KSjhRdWNrVTlpaFg3N0pxSXV1MkxDc2ZPMG1MKy93LzhMYkd4eU9HcEZrb2tGNm9nQ1VEeFBReXI4ZzVuWTk3cwpUc0E4ejMvZEx3SURBUUFCbzRJQlB6Q0NBVHN3Q1FZRFZSMFRCQUl3QURBUkJnbGdoa2dCaHZoQ0FRRUVCQU1DCkJrQXdDd1lEVlIwUEJBUURBZ1dnTURNR0NXQ0dTQUdHK0VJQkRRUW1GaVJQY0dWdVUxTk1JRWRsYm1WeVlYUmwKWkNCVFpYSjJaWElnUTJWeWRHbG1hV05oZEdVd0hRWURWUjBPQkJZRUZOQlRVa3ZEeC9nNWdFR0RYa3Z4WGZFTApuQTcvTUc4R0ExVWRJd1JvTUdhaFdxUllNRll4TkRBeUJnTlZCQW9USzNCbVUyVnVjMlVnUjFWSklHUmxabUYxCmJIUWdVMlZzWmkxVGFXZHVaV1FnUTJWeWRHbG1hV05oZEdVeEhqQWNCZ05WQkFNVEZYQm1VMlZ1YzJVdE5qVTMKWTJRME9UUXlORGd5TjRJSVlpd0p4NHlBOFprd0p3WURWUjBsQkNBd0hnWUlLd1lCQlFVSEF3RUdDQ3NHQVFVRgpCd01DQmdnckJnRUZCUWdDQWpBZ0JnTlZIUkVFR1RBWGdoVndabE5sYm5ObExUWTFOMk5rTkRrME1qUTRNamN3CkRRWUpLb1pJaHZjTkFRRUxCUUFEZ2dFQkFEZUo5aE5IUXc4NW0rR1FKOHV6cFhHbjlmUU1zT0JvVzFFNTR4NW8KR0x4WHpEU0RHNGgySUpPRlp4UzZoZ2NTcUNzQTBwcVM1eXhKN25FZGlUbWRFMVloU1NOVzRWQklYTTljT2lkLwpzT2ZrSU9FRUYyYnBFWi9ML0V4WE5acUNqY29zVXl1RWhHS1AzMzBvN01USFRhVXdxbWNpOUxHZVR4MWxSVm5yCm1IeXh5U2xRdG5IK2g1RllDSU9kVCtYLzJlN2pzcDVrYVJNQjA3Z2ZXbm1JZXBMQzVQaXY2K1NGQ1ppUnJ6LzYKb29YNDFqaTRpYmViMEdhdmJ3aitBR29HbzNuc3lwVGRmLzhzTDJPeWtoeGVNTDJhdWNjb0w3d0pWL2oyL2JTRgpzNGZqQWV3bDErSWtuYlp5dS8yMFp2VCs3bnFmT1loY3pSVUhMNm5KSkd5VmloYz0KLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQo=</crt>
		<prv>LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tCk1JSUV2Z0lCQURBTkJna3Foa2lHOXcwQkFRRUZBQVNDQktnd2dnU2tBZ0VBQW9JQkFRQzRLOVRXT0ZRcXdiRVYKeEx3cGxnV1hsejhwa0hZVy9oVzQzMjd1WkJjY1RhMEtHVFdKa0t5YWJnRkdKMmZlR0Y0eldPZ2tuN2lQTDE0QQp5K0tZYUFuRDJyOWMxektQQ255RDZRT0NnRmZMdzNXbWVIeEs2Mk5kZlBJdyt3Z25KRWlLY2NSTGVDOUlQeXEvCkR3WFAxQ0FDSlJEOHRrM2JFQ3VwZ0d2L0xESW1zQ29meFFweXhNb3oxZWJQWnFlN0V2czM4aEdJS3hvamxObHMKWTEzaTBueVRxR2dCWGFCbmdOSkRyU1FRSE1lNFFUZEZmWUFQRlBxTWkwN09wdTRJY1NBeFMvUnRLVXgyM2lnbgp4QzV5UlQyS0ZmdnNtb2k2N1lzS3g4N1NZdjcvRC93dHNiSEk0YWtXU2lRWHFpQUpRUEU5REt2eURtZGozdXhPCndEelBmOTB2QWdNQkFBRUNnZ0VBTmNieXRJU3BLdno0MlByajJKN0tUanZuUVJ0Q0tDK1VKekh5NGVCUEVVQXIKTFY0MEVGR3kzTHNQV3kxSmVvUVNDWnRGMmQvYms4L0llcUlPTGVOL0tuWFcxK1NzaWpFTkw3VmNCWUMxWWpYVwpSa0E3UnVNWjFpUVVVaklTN043KzRaSWJ0OC9GdXFwYk1JUFI5aUFpSW80eE9pRi9kVjV3NldNcTVjMUJiYU1XCjhTNW1SSTNhcVBpTEIrSUFaZFkybVBxY0ZoTjNLQVMxdTJNMy9qOWgybk13cmZHQVZJYy9DelRlVnYyUE1TdlYKcG1PVlAvd1Fubmk2bmlPMXVDYzltcXhUbXJtWGpTVldFVUpBb2l1Zi9ScXoyRkdBOXJpTnh2TlZQTnpKVG1MaQo1SFRlRzA1MWxUWmR3bVRldlZ5S1hpR3hZa3U1UWo5Z1dFVEkwVnNERlFLQmdRRG5iWWxQclpWbFZWTmQvTllYCkZSejFZT3lwYVhGTGVJV09SU1NlcnhaSi8xSkZITStlSGU1V0RuMFRadm4zVllyanZDM0IvT25oWmllVmFITnIKV0VpRVNtVVl4aGVYMXh0LzgzQXcxQVRoRXEwdDgzeG1VUm81NFVsUEtLanBWRVBFTE55cDAycVZqaXR3cmRYKwpoVVlkTVZ3RDNHYlIvOXNJOXBOV0RFQ2dkUUtCZ1FETHVjNmhJZnZYTmF6cjJkeWJLa3dXbk9MV2s0RXliTTFpCnRieXRwUHdVc2ppdFdWTStpR3o4bzh0em92YXR6dU8rM2syRkdnWUI3UTRuUWZUOFQrdStoKzI1UTg0TzR0WkoKS1lJT3pYMnBiTEQvVXAyZ0twSEE2Vis2VFEyc0UxNGZ6OStaT1QrWjJOUFkwN1hlZWplVVdrdS8wc0I5NjR4ZApaL3hvRXoyU2t3S0JnUUN0T09IVVQ5dEk4K3JvcUwwZW5lRUZFYjFTdU9maVU1Mno5YkVKVFloamJzYUhrSjhlCmZNek9nUjNCamd4L3d2bW9xRXVmcmN6cHQycmRmRWNZREFhTGJwdnBSU3lYckp5YTB2NGdyakhRdmdmK0l3ZjAKRmJTSnFrVVRDUjRWTjh0WlpUTHRzcDlPdmhGcHo5UWpKR0pzcTJ0eVFHQjl3d0tSM080L05BQ1RtUUtCZ0Z2awpac0Nsckl3SlNRTmxWSzJrcVlkMW9wZjVGc2lnN1E5K1BDbnpCa1Zya2tjV3lJYW5VTW13TkIvbnZPN3ZLQ2s2CjZxcUQ3M3ZFNnFKb2pOR1dWeGF0QjF5T3FnNXE0UTlGS3NYMGlKNzRTT29SNE1tVENnV0Mvc3Z3MzU3amFZeGQKM2xTbHp2dGRJMGxsVFY2WnNDSTVqSHRzMjZpd3E3S2lLZWJqN3QwREFvR0JBTk15RUg1M3FsQkU1YjQ5dDhELwp3NFI1N0ZnU05md0FuanZYYzNnZkdNWnlCRHlwdXo0VXpHdFRPeTExNk5VcklJSlZkclltczRIQlJRZVlvWHA0CkU2KzA0YmQzaldrTWh0YnF0S1Rmb2pXUDlMbC9MV2RQZHJJZWZuZElhRkRlR1ZVdFpXUnJwQUNXTktOS011dkoKTzdiSU9sMnAzcWpGeThodmJpZHo2bE84Ci0tLS0tRU5EIFBSSVZBVEUgS0VZLS0tLS0K</prv>
	</cert>
	<cert>
		<refid>657cdf874ec1c</refid>
		<descr><![CDATA[OpenVPN Server Certificate]]></descr>
		<type>server</type>
		<caref>657cdbfc0b9fa</caref>
		<crt>LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUZ1akNDQTZLZ0F3SUJBZ0lCQWpBTkJna3Foa2lHOXcwQkFRMEZBREFXTVJRd0VnWURWUVFERXd0cGJuUmwKY201aGJDMWpZVEFlRncweU16RXlNVFV5TXpJeE5EUmFGdzB5TkRFeU1UUXlNekl4TkRSYU1Ca3hGekFWQmdOVgpCQU1VRGs5d1pXNVdVRTVmVTJWeWRtVnlNSUlDSWpBTkJna3Foa2lHOXcwQkFRRUZBQU9DQWc4QU1JSUNDZ0tDCkFnRUF2aDJMbUhIMnRQWkxEc3orK0x4a3hNd2tuN1lvNUpTMDJFSkxNVTF2VW5qREUxY3VLbXJWMDlIdGtxNXAKdUtmVUlFUE1WSXpPd3hCQmgyUlkyeXZ4R2lKV1ZNNGcyK0tjeW52eW01T1NFdUtzWXRIN0pseGpmQnBwMXc2eApSSHRmWkFqcUdqc2x4Y3h3NVMzcmtpNUEwb0pIV0xhLzFYdVdqYkJqMWhJVGhVWTV1TnkwdnkwVHFabEY1OEpYCis3bzhUVmszcTV2V2hpN3U3NG1aUGoxMnRIKy9mVGZ4TTZ2ZjU3QURhdGJ0RldjZHN4WUkzUG81ZVFqdUd6cVYKS3ZjUjJGTmEzSTQwV2o5YU9sclVVL09xY09tRGlEeTEyMXlVSTlDSHF6WDZqWVU2c0k5U0hCZE02cW5pRWhCRgpoWDJBNUFuMzl3YTNqZmlrMytyZlpvNnM5cjNzT2thZUp6ektRenBBOC9rZ3MzMEdEOTRhSUZndVdLQUlDWDNQCmh1WmRoTzlJRy9reVRtelFXc0JibUZsMExkRDRDUWI2S2FUVmR1a1JCUDlpMUd1cEtQWWZGQzVOQ0FaZ1NuQS8KajlTK04rUVJIeG80Z2RKckRzTTJtU2RFeW1BU1A5VXJXMllmUStFNmx1ajB4MVFMdEhab1ljREhSQitUMjB0SwpoYkgzb0EzYlZNQ0pMUk5uL1JlQ3JFSGNBeHJUMjJjMmo2L2xuMDFlVXhTMnMyQ3ZzWTRQMUlUMkZqUXMzSkdGCitwVXgwNkJRMUtlYmd3ZU55M0xHSDlxcEZrelduL2M4TG9pcFZIZ2JpS0FXWGUvSnp4bTAydGdiblZTRGhZSkYKYTNkSGwzNEhiR2VhN0U3NGxFTHpkWkQ0L3BxcjlvUmlXWnNyeklBVC9Bb09tQTBDQXdFQUFhT0NBUTR3Z2dFSwpNQWtHQTFVZEV3UUNNQUF3RVFZSllJWklBWWI0UWdFQkJBUURBZ1pBTUFzR0ExVWREd1FFQXdJRm9EQXpCZ2xnCmhrZ0JodmhDQVEwRUpoWWtUM0JsYmxOVFRDQkhaVzVsY21GMFpXUWdVMlZ5ZG1WeUlFTmxjblJwWm1sallYUmwKTUIwR0ExVWREZ1FXQkJSYk95dWFYWFVDclI4UjkxcU52MDZFUE43S3BEQkZCZ05WSFNNRVBqQThnQlNTZ1JzVAozekp2c0lxaGVjbE9aVlJ4QnNQWHFxRWFwQmd3RmpFVU1CSUdBMVVFQXhNTGFXNTBaWEp1WVd3dFkyR0NDRWFTCmx3WGRiZSttTUNjR0ExVWRKUVFnTUI0R0NDc0dBUVVGQndNQkJnZ3JCZ0VGQlFjREFnWUlLd1lCQlFVSUFnSXcKR1FZRFZSMFJCQkl3RUlJT1QzQmxibFpRVGw5VFpYSjJaWEl3RFFZSktvWklodmNOQVFFTkJRQURnZ0lCQUcvVgpFNWdaRDV2SkpxTmxjQzdMZnhJMzY5VWQzUlNZbzNHbVFSb0FrS1pPeitxWHJ1RUYyNHNJNTArNEZpMmg3dGNECmpyMDFwVEdlenBJYUF1eEVSTjEwVXNQWnJvZWRpek9heUo5L1dmYXpUemdXRGZ6TXIvTE51SkNhK1AvM1BTQjMKd2hoYy9KRUg4MlJjVG5sekQ5QU1FUjQ2aWVWcGMvd1ZJWkRXelRtMkZxMjQwZUpNLzBmN1F3d0t0TWl1ODMxVQp6bEFtRCt2OWh2a2R1YlZjeEVpaUwxd1ErbVIwcnUrVjhSaHBnNUx1VUhQUUI4cDBvVTZqeG5SS2NXR3dWd2xmCjVjN3RrQnYwNWY5RWlvWVVGNXNVRjhHMkswN0tXT1JKdUVkbktzRXBsTU1INUpMV25rQXVrSnZZdXlVYmVXeCsKYXd6Y2J1N0dLankvWXVEbDZ4Q2JaQ3E4SGlFOGZOVGVaZFBkL0tBbXo3b01peU9VZ2haWGpoYVpqRHVsamNIbworR3VwQnh1VjZ5QVNBKzVDRlJxNXJ1SDBLcXp5Smh6TjVpUnZoeEc4SE96YmJLVHFzS05MYUZCK2NOVnVoNXFSCjBIckNLT0o3YmE4OGh5SzVtVTFDN2lEeHlSUys3NFFXZC9DQVJUaEpJc2pwK2lWd2RDNnVhZ0JhQXY1SHFTOGUKb0JNTmFBZThaL0RvRVdoelF6OUZtM3BSSVVyNk5ENVJKV2dxc0gxeHB3WTVvU0VCclRmY2lMOVV0ZER6NlFuawpkOWNjVXpFdUVrZ2NUME91MHNiMUdNWGF6UWkxanJHSE5CZWYrSDBXVkllSmhYaDZ2MStkL0cwd2dOdVVsRnhPCjdRZGtyZzNNclJiYWhKOXQ4am5SdTNTSjNzcEt4cmZWSkJaZ3EzZEoKLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQo=</crt>
		<prv>LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tCk1JSUpRZ0lCQURBTkJna3Foa2lHOXcwQkFRRUZBQVNDQ1N3d2dna29BZ0VBQW9JQ0FRQytIWXVZY2ZhMDlrc08KelA3NHZHVEV6Q1NmdGlqa2xMVFlRa3N4VFc5U2VNTVRWeTRxYXRYVDBlMlNybW00cDlRZ1E4eFVqTTdERUVHSApaRmpiSy9FYUlsWlV6aURiNHB6S2UvS2JrNUlTNHF4aTBmc21YR044R21uWERyRkVlMTlrQ09vYU95WEZ6SERsCkxldVNMa0RTZ2tkWXRyL1ZlNWFOc0dQV0VoT0ZSam00M0xTL0xST3BtVVhud2xmN3VqeE5XVGVybTlhR0x1N3YKaVprK1BYYTBmNzk5Ti9FenE5L25zQU5xMXUwVlp4MnpGZ2pjK2psNUNPNGJPcFVxOXhIWVUxcmNqalJhUDFvNgpXdFJUODZwdzZZT0lQTFhiWEpRajBJZXJOZnFOaFRxd2oxSWNGMHpxcWVJU0VFV0ZmWURrQ2ZmM0JyZU4rS1RmCjZ0OW1qcXoydmV3NlJwNG5QTXBET2tEeitTQ3pmUVlQM2hvZ1dDNVlvQWdKZmMrRzVsMkU3MGdiK1RKT2JOQmEKd0Z1WVdYUXQwUGdKQnZvcHBOVjI2UkVFLzJMVWE2a285aDhVTGswSUJtQktjRCtQMUw0MzVCRWZHamlCMG1zTwp3emFaSjBUS1lCSS8xU3RiWmg5RDRUcVc2UFRIVkF1MGRtaGh3TWRFSDVQYlMwcUZzZmVnRGR0VXdJa3RFMmY5CkY0S3NRZHdER3RQYlp6YVByK1dmVFY1VEZMYXpZSyt4amcvVWhQWVdOQ3pja1lYNmxUSFRvRkRVcDV1REI0M0wKY3NZZjJxa1dUTmFmOXp3dWlLbFVlQnVJb0JaZDc4blBHYlRhMkJ1ZFZJT0Zna1ZyZDBlWGZnZHNaNXJzVHZpVQpRdk4xa1BqK21xdjJoR0pabXl2TWdCUDhDZzZZRFFJREFRQUJBb0lDQUFmMlUxQWZaOEowOVRoSnVCMEJRT1FvCkc1bVB4cjhxQmpmdmNOaEFBcnRNd1BqSXBDK1ZHVjc5Y2dwOFlRT2hqY1lMS04zYXB0Y3ZFVnVEQmFDcVFyY0MKUEtUaEhDbXhZRGt2dnoycVRNb2JNYmFTemtheFJGNWdlZEhPdFBobUJWejZiWm1MSkI0WVhac1BsUWZpaFliNwplMUw1Rm1neHZLQ3pCRDlsTXVtWVF4Y2RzVGszZ1ZVUFRRanpqLzFFTTczV2tIa1F0Z2VaSkJzbW8yTWlybHZKClpPTHc2cHBzSnB5OHQ2dnNFL0piUnZobTRoaWxKeTZOUS9HaWZyaFZzQ3JqOU5CN2FUQmxhbGs2MEIweS9ZNnMKalB4eDlIamJNLzRhLysrWSsyVWRjUk9QY1JRcG1xaFNWSnhHajY3VFRvaGViWUxzUmxnOUUyU29ZTkphQTk3ZwpJZ1VXMnNqc0tmUjN0ZlFHMFJONXg4dTlpcGt0NUV4bVJRc1FKd0VBSU9HN3MxVFZxNGRzL2hJYitDTFY1OUtVClhlVHNTSkx0YXNmeENURkltQUF6VWdTUENocEJsUE0wNVNTVGI3eFg5dTVEZmVobkdnK3c2cWRicHZyT3hmRDYKNm04NFFMckpLdndpVHhkVXQwSnd6d3o0bmhiV0tSbFowQ2FGU2tsMFgvSk9CZmxCOTNDRnZvemdjWm5tL1BHNgp5VDlEODErTXhZVExKNXNnMEs3UzZXQjZCM3FqYTI2S3RNcm9kNVIzcGtKblVkZWxINndFYU8wOVNpU2t3K3pyClNYQUtCZHZ2ekc1b3U4ck9tanc4OVBjVXQyTmxrU0lYQkpnOVl0NHhNL1FQTDhFZXJMUlpudFE5ekhET0pYbEUKWXRQUzliK20zcmRZK0d1Nm5OQzVBb0lCQVFEaHQ5U3pSV2s5UTZGbSsvRERsY1ZMUEppNGpHQXFLK0tjdy94eApRUVkrVjluQkNpSzFreUI4cHpZeUhnUjdPcnlKYmgyUXZnVVhXZXZQdUorOWtFRVQ4SDRlb3NpbllVRW5DbzBSCmk0bmVLTmFBRGlHaHcxYXMyQlEwRGg3VXRIMUo0YmpSYmJsb3VBNVkvT1BPWWRuMkw0ejA4aHIzd1l5YXJpTlYKbXplTmlyVEJmOVEycEM2MFhOemhWNHh5L25xajRwd25HZ0daUkUrcVZRTjd6OXd0c2ZlQmlHblF4VldRTzJoWQorVDdxYmFtMlpxNFQxSlBHZ0xiWDcrbVcvekFRMzBETlUvT0xKNkZQL2p3TVNBUG1oSzArVWdCbVpyWU5lcFNvCk9jNjdQTG5uR2RKVnNXc1AvVDV3YnVaWm1UczVKOGFIUjlkWklJVmlPMTNBVUMyRkFvSUJBUURYbnZXTVJSdEYKbXd1M2U1bHd0bGZidUpUd0lDbVRGNGt5VFZMUnZvdU9kRUIvSDZKNkxHMG1MK1V5N2o5SzVDdzRMTlZwRlpSbwpCQUpRVnBILzRORjUrak00RE8xNHJhSC92SkpMcTZ4RU5GQVN2Qzk4TVJuOHdwY2JINU1KM0ZDazdDQVRLSDM1CmFmcWc5YWpjdW1sNldyMm5Md1gyblJGcVVNaVhKcnlVdXdQZ29RMzJtcnF2L24vNTMwT3BZck5xcy9iczJ5WnUKQkVsbEhYb3VrY1F2MHhjR0J4QW1McEIwUUdWQUZSTTVxQSsra1hwL3liZ3h5SlYxaEU0Q2drUWk0K3NHTWRMTApTeW90QS84Q3Z0eFFwZ01KdUdyQ1BkcXlCVUdIKzJCS0piL001cyt1MUlwVkw3ZjUzRDd6UXY5dmwxV3FkZUR3Ck1JUzZCZm1lVzZMcEFvSUJBUURoVFNVNmJDWkh5S0hxc2IvNCtoNGNvemV0dmpDZTUzOGpDMTJIam1nMUFtdVEKakJWcE9KcE0wbnIrTzRndG1NdG9Ra213bUh0c2U0MHRvaE9RbTlUWm1rdkpPS01ncjZyZzFWOUtEQVpwZ2tuWgpPRUhKdmJsZWZiQnM1VXRROVhlNXIxMVRianFMbEd4OTFxOXM2YTh1VlBoVjV2T1VLZFcyNytyRklGR3JMckNPCkZKSTJtRnNtSFNzOG9xN0dlY3pnbU9sVS9saHFMQTE0NzdLeWV5QkRYRWk1T3Zpa010VGRTdTgxSUZUMG10RzAKQjNucXdWMWYza3FqOEEweGN6Yi9JRmtHbXEyV1VOQnJrRkZQMFBKVHZrdE8wWHNrdTVFc2t4YWZkRlF1QU1kdgpMZzhOQ2pMYm11UWdSaElYalNQWVFTT2hGTXlYWWliQmpwQmR6YW9oQW9JQkFCUWZQWU1Obi9IcStqanhTK3g4CjE4NGxkNkRCSDZBZWZpczNsQmNHMVRkQ0doTEMvUUt4eXEzWm9tWVNYYzI3WlhVSW1oSG9kYVVQV3Jmc25FdG8KeTZPNmViVXRYNnYzYURyWmVqMmRrOEg1cjg5UHlJNnFkbVprTW4zUmdJTlhFQitUK1pwUUdSR0JsbVlYQnQ4eQpkazE0MG1JYnZVNjZjYm1lT0ZvQ3YyNlIxVmJOTU9SbXBDMXdicmorNE8yWnpHeVV4dUpyd1RaYktBNUxwZTlhCm94aGpkcTZWVWloK0IvVVJYV0dSbGUyM2hXQ2Zhdk1wL0FxSlVZbGFBMzJ3Y25OZkdidkdRb20rUmYxVmRpTG4KZE9BQjNoNjJHeUJ0YlU5WHRqbmVkNm56dytaM1U4SlpDMS9QeURlRkdrclJZYzBrTGxadUVjUFlnMHBvN0ZhZQo3cUVDZ2dFQU1VM1lQQ1NNc3hmNVlIeVFOS3QyRlhuOU1LSnVqeTcxdWFndi83Rnp4QTdnUVhBSHY0SCtXMTVLCmxicU1QRE5ETEIzaS9EZUFYbjgzOTU3cy9jQXd0U3ROL0M1YXJtUFZybjlUZnR4S1BYbkhPZ2tNdUVQYzFUR1cKR2MyK1ZsN3ZVc2ZtZFR4ejhyenhhRmNPcEFDVnRZeHJZRi9MU21VUFJBY1huYUlCMkdKZUp5M2JDUSt6VkM1UwpodFBRb1F1dklPanRPalB1Z29UZDROcG9wV01GSzN1cS9CeHVhQXdNR1NSNXpSaEtXb1EvYkU5b2VvemFMQW5zCkxLcUcrWnV4VGpJUFllKyswZ3BBN01PZUNTdGhpR1lLR3FsTmZmNkkwY25nRkdDQVhPS1ZXeGFtZmU4Mlo0ajAKNVlMYm9MR1ZjZUsvYnFIOEdnUHBocW9SVDNGWTFnPT0KLS0tLS1FTkQgUFJJVkFURSBLRVktLS0tLQo=</prv>
	</cert>
	<cert>
		<refid>657ce0f769e4a</refid>
		<descr><![CDATA[openvpn_user1_certificate]]></descr>
		<type>user</type>
		<caref>657cdbfc0b9fa</caref>
		<crt>LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUZwVENDQTQyZ0F3SUJBZ0lCQXpBTkJna3Foa2lHOXcwQkFRMEZBREFXTVJRd0VnWURWUVFERXd0cGJuUmwKY201aGJDMWpZVEFlRncweU16RXlNVFV5TXpJM05UTmFGdzB5TkRFeU1UTXlNekkzTlROYU1DUXhJakFnQmdOVgpCQU1VR1c5d1pXNTJjRzVmZFhObGNqRmZZMlZ5ZEdsbWFXTmhkR1V3Z2dJaU1BMEdDU3FHU0liM0RRRUJBUVVBCkE0SUNEd0F3Z2dJS0FvSUNBUURoR3lRQWhtMXNSWEd0SFE3UjRXZzFtdTVnYjBQNTlCOVFFeXRnbkl4STBvanoKeDRTYWJSckhlVVdlSHM3T1B3dEkyZWd0VDFERU5TM2FSZjBwVG8vWXFlVVFQemR6bmxzcmtSZ1NqOTZEREZwTwpYTzhxM1gyTnpySk9PanZGdkx3cmVhODJBNFhYb09GUC9wNFdhUStLMGVVRVRXcWdCaEZza2poSGc4d1BxUE9DCmlqa0t4VXc4bnRJV0F5WWlJcm5SL3B3OXlTa0M3NDRWMW96cHY4d1JBd3JvMlhLL2lBaUJicDBScitUZ1p4UlEKRS9sbG1URTAwMSt0SFBtKzBXUDgxMzZFNFRja2M5S3JGSGhRUWdrTW0rQU5wRkNNVXlDUXVKVXozUDl3ZnRlTgpRUHcxaS9XNXNOYmtlVDdXQnNYL3hROXVldlBvd2N5VlgzbXZFQml5bS9vLzE4dEdiZi95TEFlN0ZjTWw5WXRYCm00ajc1VUFkNVBER1NyaHh6dkFHWDNGczQwODN1UU03eG5qa2ZPaXE2YnI1bndtTFczY1FpdzNpRmZEcVZhNE8KV0VPYkFrako5YmIrell0RmFONFBFYlJUeWxaTERmU3p3RngrcWx4bXJ4Wit5MHJnWU5NaTRpanpJUThlazNGNwo1aGIyK2FRZ1J3VE5GTHVUSEdTTTB5cDdUUzhTMzAreEV5cVYzM01JUzVTT0tWZG5rRDhqZEtTNDNYblFjdlRMCnhFeXplYU1XNFl5b0p5VFhkWi80T1gwSGtwdG9TaUJrcEJTTEttdDVPT2IzNUk3ZFY1OXlsZFg1UTh0TFRFYXAKNlNtOFcvaHRaZXk1K2p3YjE5T3pUeGZrVU9EbHFaOWl2N2JCVFovK3RPN05VTXRxbmRkYWFxeGFRV3dZOHdJRApBUUFCbzRIdk1JSHNNQWtHQTFVZEV3UUNNQUF3Q3dZRFZSMFBCQVFEQWdYZ01ERUdDV0NHU0FHRytFSUJEUVFrCkZpSlBjR1Z1VTFOTUlFZGxibVZ5WVhSbFpDQlZjMlZ5SUVObGNuUnBabWxqWVhSbE1CMEdBMVVkRGdRV0JCUzAKakVrWUlwQmNOdjFLLzVXSktUTTZuLzA3ekRCRkJnTlZIU01FUGpBOGdCU1NnUnNUM3pKdnNJcWhlY2xPWlZSeApCc1BYcXFFYXBCZ3dGakVVTUJJR0ExVUVBeE1MYVc1MFpYSnVZV3d0WTJHQ0NFYVNsd1hkYmUrbU1CTUdBMVVkCkpRUU1NQW9HQ0NzR0FRVUZCd01DTUNRR0ExVWRFUVFkTUJ1Q0dXOXdaVzUyY0c1ZmRYTmxjakZmWTJWeWRHbG0KYVdOaGRHVXdEUVlKS29aSWh2Y05BUUVOQlFBRGdnSUJBQWZ6RUhBNVJVdFpwb0dQMi82b2RyejJ1ZTNodHEwcgpaYlBTT3dSZHdralkwY0xEbjF1STF0bDBGR3RXUWU5c1IvcnJtSGZZcENFNThMN3kyTmZad0VlWUtyWHBaNzRtClNiVkdLYXRCTHhQeHp6TGF1V2Yxb3pSc3dDUEJ4VmQwV2hIZTZZOTllc1F0T2VtUzRSNWN3VTZqVEhnNDh6UnkKOWNac2ZVTmR5ait6OWUvTG4wRDR4Z2EyU3pTRXZnOVFGbERJUTF6S1ExTndtWVhzc3Z2TW1HeWRCdVlPMmhWWQprOUdhcHZaYk5OVTQ1cThTcGI2Lyt5TWZ6azB2RXRhSm5SbmRBSHd3YlFTSVpWdzlhNFBUN1g4YWRKRUp5cVdKCmtrVmtlUEZld2lwSFdsZW9QWDN4YVI2YzUxejV5K0pkRjd2U1F4Yy9kRUxIWGVxcGo2c3NuMmNFZ1lycktKVUUKQm1ZTWltMHlhRTlFN0kxSUR2L0svTzNuVzNqeEl1R3RDY2VKM24zL3RzWjVBdjI5WTl0eWs5OU5zVkZ5RXR3cwpoMDlRUGhWVk9ZT1FZVWZqTHRCU2N1YkZURFhBS293TWtlVlZhQ2RiWWJSam5ZOXhUVlMzMXFKRnpqQ3J5NHprClVtdXNGaWlzNzl5blExdWRCNjJVK1dzVmFvckQwVVU0U2R6bGNMTExUckFxMWt4MWVaWDdNZmxBNHNmYkx0OE4Ka1drc3d1MVdlQnFDMTJiV1o5VHNZM2l6Qk5wVXpOVGNNNG1LZzNOenlSdE9WNXo5UmFiWEsraTluQ2pHWk00Ugo4WjZOOEhmYVA5bXFrVE54VWJ1WjRscUp1bVVMbnlFU21zSFVBVUZWNEFwQ2lmaE5lNmlBekFnNGV3QUxmL0pWCjF2Z3lZYmUrSjJzcAotLS0tLUVORCBDRVJUSUZJQ0FURS0tLS0tCg==</crt>
		<prv>LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tCk1JSUpSQUlCQURBTkJna3Foa2lHOXcwQkFRRUZBQVNDQ1M0d2dna3FBZ0VBQW9JQ0FRRGhHeVFBaG0xc1JYR3QKSFE3UjRXZzFtdTVnYjBQNTlCOVFFeXRnbkl4STBvanp4NFNhYlJySGVVV2VIczdPUHd0STJlZ3RUMURFTlMzYQpSZjBwVG8vWXFlVVFQemR6bmxzcmtSZ1NqOTZEREZwT1hPOHEzWDJOenJKT09qdkZ2THdyZWE4MkE0WFhvT0ZQCi9wNFdhUStLMGVVRVRXcWdCaEZza2poSGc4d1BxUE9DaWprS3hVdzhudElXQXlZaUlyblIvcHc5eVNrQzc0NFYKMW96cHY4d1JBd3JvMlhLL2lBaUJicDBScitUZ1p4UlFFL2xsbVRFMDAxK3RIUG0rMFdQODEzNkU0VGNrYzlLcgpGSGhRUWdrTW0rQU5wRkNNVXlDUXVKVXozUDl3ZnRlTlFQdzFpL1c1c05ia2VUN1dCc1gveFE5dWV2UG93Y3lWClgzbXZFQml5bS9vLzE4dEdiZi95TEFlN0ZjTWw5WXRYbTRqNzVVQWQ1UERHU3JoeHp2QUdYM0ZzNDA4M3VRTTcKeG5qa2ZPaXE2YnI1bndtTFczY1FpdzNpRmZEcVZhNE9XRU9iQWtqSjliYit6WXRGYU40UEViUlR5bFpMRGZTegp3RngrcWx4bXJ4Wit5MHJnWU5NaTRpanpJUThlazNGNzVoYjIrYVFnUndUTkZMdVRIR1NNMHlwN1RTOFMzMCt4CkV5cVYzM01JUzVTT0tWZG5rRDhqZEtTNDNYblFjdlRMeEV5emVhTVc0WXlvSnlUWGRaLzRPWDBIa3B0b1NpQmsKcEJTTEttdDVPT2IzNUk3ZFY1OXlsZFg1UTh0TFRFYXA2U204Vy9odFpleTUrandiMTlPelR4ZmtVT0RscVo5aQp2N2JCVFovK3RPN05VTXRxbmRkYWFxeGFRV3dZOHdJREFRQUJBb0lDQUQ2eC9YUDcvTXYwQjNZc3Fxei85N00rClpIZ05aVVJmbnIwQnFjb3RyOUMwZXBwVERuYW9QcFlpQzZhL2M5L3pwU1AwTlBzeHBSQVFzNldnYXFNdmsxYkgKOHRsMGtmQXN3YjIvbXBISTZqTmJwR2RBOFFmaVNvN05hOUhuM0MvMW9mOEYxQ3ZhRFZRQ0pkN096cDcxUWZQcgpBN3NRQ010ckJUMVUrRUhLem5IcUgzQlRLUkg3NDREYXh5NkVVQUdmNUZzOWE2eTFzeXR6SndLa0Qva21oeUtSCjAxOEkrVEdwSkoxUC9vVW5sVHArMnlSMmU3YTFWUVFlZnY1TEhLL3R4OGhyQ0h6ZjhTakE3WUxpbjZQUzBJeG4KZVo2ekRoQVhNdkc3eHlwN3VkVk9McURUNGFyVVFXc25lcUtGdGwrTDRXZWNMZkVhWTRhSE80QzY1N3cvWW5FTwptQlpNUkRzRSt1emhMU2cwcTVlVklFc3JuNDlBekxZQldYK0xoUmFwdkJBd1Z0eERJN0IyUjhkWWh1NHBGcGpNCkt5Ny9la3N4Z0haVlgxRFpsWGllNE1ybDVYZUU3czJHVWF4YzR0UXJIcEJ1YlFLQnlkR3c1eGJKWnNpckwwRncKa2FBY2c1alNxQXE5dE1SWENPUEZsbVJOSnNlQ2w3cjVQMWhKRGo1ZkFYaHRUZkJNSlAvZjYzVlJmQlRVaFRYZQo4NktGNjJDUk1aeWlBMXkzWW4wNExWWVNJejFjVVZyWWx5U1QyMTBlc21FN2g0aGVUVGxxNXBwN2xPWjJ2MEJ6CnFiOFpZSzFmMGdBQ0Nhd09DeE80RXZ0QnhiZXJUekRUc0QzeUxadDMwbjhNQ2R6cWhZdmVHTzA2ZThJZXFxZ08KUjM5OEU0TEhpNzhxYXNmblhBOEpBb0lCQVFEK2FQQ0VsbUU5ejQ3T0QwSWRWUjJXVXA5QTJhZU0ydUgvZHhRYwpxaUExeXhlWUU2RnRQWnZUckhsNThyNmxJVGR4REtQeDNPeHFrVUVTelV4VVJpNG1TWVhsOWdreEdhMnUvR2xmCnd5TzRVd2lDSys3MVVrSVRqMEoxZDNmTGV0ZThGU1pMNEh4UE5iS2dFWHhPZ3JHVUc5Y1UwUVdselNvN3hBQXEKd29pc3BXTGRoR0haaUZ0NFRCMlBsVVBrMmhsQWd4bnBhcTd0ejFqczBkeXdSQXROMG5MeVhrUjc3L1BSTmxiLwpEcXhyeTBiRk12UXlyOGRBNkdvSndCRE0rb1JDQ1Rsc0MxV2NBclZnYUIycmJWT1lhUlJGU0pxTmFTWSswSFMvCkJadWhHMGdQaDRKM0FDek82NWprbGVlcDdsRzNxTFhxbFo4ZXNaK1ZGWlB6dENndEFvSUJBUURpZzFCNFdnZWEKVk9sVlZLUGNrSlpFakMzbVVvNGpQYWhyOUhXSS8vREI1NitzbXhjSzNKWHZoSXJJaDY1U0g1WWFSME1PVHRqQgpXNExsSWswNzhud091UFFDWUs0U2M4anYvckdxNHVzejd4S3FHcW1abGoxci9SSjUzdVdhZ29QL2c4VCtibEF0CmZCaGsvalJONGNrQ1k4VEY1ZEhIcERseTZIb2FySzZqaDVPT3dYQ2QxYVRqOGQrTGVVc3VyQWZMbFdHb241Y20KQzY2MXhScnhRNC96MnpHMklSbG03eHNnV3A3UVF5V2NIcHM5WW1rZ1hVcldCdHVRRHVtemZUbmU3QzNlelVxcApIemVJOTVHaGZ0d1pYbzM4WkdMK3dIbmVnLzI1dWJsOGQ3a1lGYW5POWJaU0hXU1ROVFRFdllSTnI1ZHBpTDNICmdtejZqMUtpL2RtZkFvSUJBUUNjYlJtMTdHRE9DSmpkeWpQMHBTa1VES2t1enFWZXpoYTNaUmhRcDZvMmFUR1EKcUVGUlVkaEdSbjVLcFI3am1aRGxTY2hrSmxxWEM4amZMcXdJQlQ3Sys5b0FrMDhEaWE1cE1YbjVENXNlOHE4QQptdExLdEZFOGhaRnZlSTJINTNoT2hSS1BCUEJxSTdJNUNZZE5IcjdoT2x6OHg2aVpVWlR1T28xL3ZTMGNPblNYCmo1WTZrc1RyS3FIaWJ2elg4ZUlrOEhjMk5ncG8zbHpuQUFLWnZyelVsTmxvZk4zTzlyTUxxRVhGZmRnMlR6NnMKY2JBRW1tQUJZT1lTS0s0cjJyMEhmWFI1SWw3NUZoRS92Y1RBYXZCRGZoaWdvUXVtZDBpMHhxZUI3SWpNZm1ISQphcUdsV2M0elRGa3Q4NTRGdGlzNHFkdHc2WjUwMlBJdVVKNHY4azNoQW9JQkFRQ081VWhlcEcwbmIybkQ2eUYwCmc4SklmQ1o0cHB3RW4yRWd1WmRzVmdvTVNaMEp4czFDak9ZSnRCUFpiYjhMRCtJaHNkTWJzNklLV1RDNlhHbGMKNkJ4YkxWTENMVHVqYUdmYS8xSVYvQkZsTWUwVVlyMmJwcXdZOUE0ejArb0ZEMUUyWUdwbUdERjhnRXpqYVhxVgpwMXFucDBqN2o0Qkg4ZEpNSzF6Y2R4TzFGbEtBUEloUENmaDcxSnF4NGxNTG5udE1jM0NvY0FWcWV2UTh0NXZICm1GZTMvdy9kVmdRd2E2Y3hRZm51YUczUmozMWZ2RFdWdFVVQXdGTEREcVZnRmgvc0FoTHQrNVNlSEpOc1ZNSUsKbjMwNmcrd096VVdtY01aeEdkTjIxek9zMGRweTF6ZkkyRG1zazk1ZS83SEthOFNMUGJySFdQeGdZR2RmcWdyMwp5QzBCQW9JQkFRRFVXekd6cnQ4TGVJcXBUNjlaVkZSNWFKQVcrNGlvVTFpdkY5MVZqQk5xMVlaK2FkRjVBa0NjCmJDdE1UMVlJK2h2Y1M4VlBka2pQeU80TVNOWjNyV3BsaE83NjlPOEdrcVIxSVd4ZFJjdmljMWRmakFjTWVRZHoKWWxPanlBL3NMN2xiSWJDRjlWK2J0NTZzL3NiSDBmU0JYSVQ0YUVBOHlJMjNXYmNubGY1eEtkbzFIbkJ6RTJNcQpCWG5yemZ2ZkJNSEcvbFErdFdFQW05RE1qeWM3cVhBaGZ6d2kwSFI4SjF6MHp1RDMrNGQ5TThJcnF5UFg1TnpOCld2dWZQeUdsQitQdE1SUGVFaWFmWXJHQmx5VTVnQlUydVJONmplenY5ajFVTHlIQ0FHeDRvTkM3TkFFblllbFYKWDY5TDFVNkhFbU02d3h3Sk5UeE5wQU82SGZOZkprajkKLS0tLS1FTkQgUFJJVkFURSBLRVktLS0tLQo=</prv>
	</cert>
	<ca>
		<refid>657cdbfc0b9fa</refid>
		<descr><![CDATA[OpenVPN CA]]></descr>
		<trust>disabled</trust>
		<randomserial>disabled</randomserial>
		<crt>LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUZNekNDQXh1Z0F3SUJBZ0lJUnBLWEJkMXQ3Nll3RFFZSktvWklodmNOQVFFTkJRQXdGakVVTUJJR0ExVUUKQXhNTGFXNTBaWEp1WVd3dFkyRXdIaGNOTWpNeE1qRTFNak13TmpNM1doY05Nek14TWpFeU1qTXdOak0zV2pBVwpNUlF3RWdZRFZRUURFd3RwYm5SbGNtNWhiQzFqWVRDQ0FpSXdEUVlKS29aSWh2Y05BUUVCQlFBRGdnSVBBRENDCkFnb0NnZ0lCQUxsRU54Nlo0VVk3cm9UaU1uS3BqemN2THV3Sk54bkhjdHluRmwxZVM2ZzhjQkRqbVNtSW5TVFAKWWpXb1B3ZmNsYTN2WngvVUd6VmFLTjU0MXQvaEFPYVY0bEs1K3BxTmMxZTZOQm1IQjUyMTVaT2hiS2swVVJPSgorOGsveHBzeEs3QlpkYlJ1cnFHNE5BYnNPbUNtbk9BdzdLWDd6T2hDcnp5b3lORXVucFAzUHNieGZZYVFkaXlYCkpRNlA2Um5zekJaVzdidG9OUW5xRmY3S2lRNFJhZ0FpZjFkc1BjT1JxYUozV1JCMHRDRGF1d1ZHbW9DV3ZBdlAKd2lRa2wwTjJsYkY5Rlc0d3k5TTdWclloUWlPcW4vTVlyM293UXYyRnRIOGNSMzc3UXpqaEx5eXE0U05KWEs1dgpGcDhYVDd2cmhmMHMyQngyb2ZvRW5ZRzdtR0VXL3dOVjNLdCtXOUwvc3pNOE8rWnZrZFV3QTQyUXhueUZ5Qjk5CkZ3K3FrNjU5NWg4LzMySHRjQXQrLzJsd0dGRE13M1ZLTkl5dDVpZndZdEFIbnFPbUJDOHlzcndhS3JmajdOc2cKU0FWYlZqYlJta2d6Q1dqR3V2Q1BKa2phSlM2UFdVdzJiSHJWMXk3SUJVYnBURUJhRnNDOWpMakEzNnBLdUJhagpIOHQ4a3NEbVNiWjhoMVVRcCtlQmRydjg4SXdQOTgyN1ZlcnlkRzR4cnVFRUVrUUUwYnB3OUpIZloyYlhrQnB3ClJod3FmdHR3WXhQYTdQNTRDOUlTYTcvRGMzaTNYU1VJNk1Yc3VYN2VZNmNCdUJHNGxsbFIwSXJabTRxMVJmU08KeUJab1kzTnE2dmcwSHhnVCtOYmk4TnR5RlFBRndZbWU2S3I1ZnlYRGF6M1RnSTVnVFhJaEFnTUJBQUdqZ1lRdwpnWUV3SFFZRFZSME9CQllFRkpLQkd4UGZNbSt3aXFGNXlVNWxWSEVHdzllcU1FVUdBMVVkSXdRK01EeUFGSktCCkd4UGZNbSt3aXFGNXlVNWxWSEVHdzllcW9ScWtHREFXTVJRd0VnWURWUVFERXd0cGJuUmxjbTVoYkMxallZSUkKUnBLWEJkMXQ3Nll3REFZRFZSMFRCQVV3QXdFQi96QUxCZ05WSFE4RUJBTUNBUVl3RFFZSktvWklodmNOQVFFTgpCUUFEZ2dJQkFMRXh2U1V6Sk5PNW5GR2NWREJQRXVIM0M2ejhBb1B2QVFTZmphRDZiS3BjMlVsT1NiMW1MbENrClVJcUZEMU5iS0RKcW9lYkx1OWxKc2NMR2F3ZGtObDJ6dDVlMTFlT0dSZXpwOWZwZkZkK2tzb0R2aGM4WkZWeUgKVFNQU1ZXbG16bVJqNjdQWWpockx3K084RGhYUDJSM25yMmxCVVZ5MXlTYkJGRmxyTGxtNGU2SmErTkU0UVM5Qwp4VDNZTUNmSFluMk1xbEV0YTZTampJbGpvNFFDVlQvRGtneWoxV2loaEYweFNPSGZKQ1drT3BLK3haZjI3R1g5CnFrTWFyd1ZmNzJRRVhEVEVWR3Q5K0xXeDhoQ2dLc1ZpcVhldlpjbHNBaDhnaWtFWTFvTVY1NXBaWkFzemd4SGIKT21sOXBzT0l0QlhQVi9IaUNXdVhkY3BRSzdzZHJSSVRPa2R5TUhCdHJBdGpDS2h5cC9hc3dIdjlZSGNIK21ySApmWDBkMFZwVEhZaEZHT0xpUzltQUlvRmRQQmdVNCtaWFo2eDN6cmFWWUNpbVhRV2xwK2dMc3E0REtFdDc5Q0lpCjlQRUhhYWFxQXZUMDFkWTMwSjMvcW5wemZ6aEw0VG8yNDByUnlNM2tXZ0ttOWRWZ3FpVHBObVRkSFcySzZtYnYKZzdCUTgwN0tJUElxMkZKbGZjeTl0TXdEU3lKMmFTTVViSlllYlNMamJybWNMK2txcFRlVHVzWnZiTHJlWnoxUAphUEwzamNpUDM4NUJETEJybk8rczQ5Ukl6UG1QQWZrZlZFTkpKUzVQZ09qQ1NDVDJ4U0RLTGwzdy8wYlIrN0dFCmFsR1lIaGpLaGJPQkVzcjlDRlN6QStkb2J6YjFtMkRxeWEwcGJqNWhxY3FyUWJEcVJiVHQKLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQo=</crt>
		<prv>LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tCk1JSUpSQUlCQURBTkJna3Foa2lHOXcwQkFRRUZBQVNDQ1M0d2dna3FBZ0VBQW9JQ0FRQzVSRGNlbWVGR082NkUKNGpKeXFZODNMeTdzQ1RjWngzTGNweFpkWGt1b1BIQVE0NWtwaUowa3oySTFxRDhIM0pXdDcyY2YxQnMxV2lqZQplTmJmNFFEbWxlSlN1ZnFhalhOWHVqUVpod2VkdGVXVG9XeXBORkVUaWZ2SlA4YWJNU3V3V1hXMGJxNmh1RFFHCjdEcGdwcHpnTU95bCs4em9RcTg4cU1qUkxwNlQ5ejdHOFgyR2tIWXNseVVPaitrWjdNd1dWdTI3YURVSjZoWCsKeW9rT0VXb0FJbjlYYkQzRGthbWlkMWtRZExRZzJyc0ZScHFBbHJ3THo4SWtKSmREZHBXeGZSVnVNTXZUTzFhMgpJVUlqcXAvekdLOTZNRUw5aGJSL0hFZCsrME00NFM4c3F1RWpTVnl1YnhhZkYwKzc2NFg5TE5nY2RxSDZCSjJCCnU1aGhGdjhEVmR5cmZsdlMvN016UER2bWI1SFZNQU9Oa01aOGhjZ2ZmUmNQcXBPdWZlWWZQOTloN1hBTGZ2OXAKY0JoUXpNTjFTalNNcmVZbjhHTFFCNTZqcGdRdk1ySzhHaXEzNCt6YklFZ0ZXMVkyMFpwSU13bG94cnJ3anlaSQoyaVV1ajFsTU5teDYxZGN1eUFWRzZVeEFXaGJBdll5NHdOK3FTcmdXb3gvTGZKTEE1a20yZklkVkVLZm5nWGE3Ci9QQ01EL2ZOdTFYcThuUnVNYTdoQkJKRUJORzZjUFNSMzJkbTE1QWFjRVljS243YmNHTVQydXorZUF2U0VtdS8KdzNONHQxMGxDT2pGN0xsKzNtT25BYmdSdUpaWlVkQ0syWnVLdFVYMGpzZ1dhR056YXVyNE5COFlFL2pXNHZEYgpjaFVBQmNHSm51aXErWDhsdzJzOTA0Q09ZRTF5SVFJREFRQUJBb0lDQUZwQVp2R2JXT2pUN2lLQjVyMkE2R21qCnJLSURvem9GdFdqVVpNcTdRdlFEN1R2dEJCSDlvVC9yWHhad2piUVF1MEh1WERoZkpab0ovOXJRMXl4YytnbGEKZnRSNkVTRDFRM2s3Rm1KUksxNmkyK0hkUTRmeUdvVUFOUTVHNlVOMDRxbVlDd1VJM2oyZDlJcGl6ZFdEbE95SwpLTjU3R2NrVG96WlRxdkJzVzRnTmJDR1NSdW9rdWN6akhJUkppdTY4TW5lM2hUeEVlWUlJN1FvZ05FQU1MNjA5CklQZS9uUjhHZUxMU25TcXRENHJwd3kzQXhVZGJKdVJDSTN0ajcrUkhnb2ppUEd4ZmpRdXIzb1AvRTY4NFVZOGwKT1dhMjJBdVU5T2J2S2Mwc0xnVXBmY2V1dnRwbnhLU2RMVkgzRXpxaWM3VndBUjlzazErdW0rUTFOUGduTWJiagpKNkdlMkRjUGFyVWozS2Z5WUd3aS9Tb1lFT1hydGJsd01KVW5Da0xDbFhJY2dQeFhHU04vM0VKQjgwMHFaMmxBCklyY1RQa2trRHRLZWozMEJlTEpNRS9rdUpVUm9PK3hJZHBuRlF5OFJ6VXI1TllsdkZ2TGNMckFOdVR0WDYrYnAKVUV3Z2ZpS0JvcGcwc3B2RjBVZkZZcVBYOHFrbzUxNWNhdFp2VlBaL3ZrM3JUU29vU1JXa3VmUGlqakdJK2hLUwpLQW0yNFZoMEFWNWtvaGhtNkpDMzFOVVZXelVEdys2UzdtYkRXb1VnWm0xdTdUdi8xMnFKS29RNVpZVDZuakhqCjZBai80Uno0aHFSdFVKeDczNzF1TWpUNTZnTWNDbnJPUFM0dWZrNHUrbkJPTnZwUHViNUYxdkl1bnhrMm8xbXUKb1NyN1ROeVRtZ0RGTjBsUEpxQTVBb0lCQVFEdTMxaGdvUkRjVHZDNVJraytEOHRBd3l1OWpnSXArNWttMmxrSApnd2tReHAvTngyL0pwRTdBbHY3a25CUWZhREdTTnBXUHZ6QjNSSnhxMjV2OGVTaTB4RXhDZTcxY2N2NVp1bzNICkR3WUdselJhTmJDcHE5V01nTkxHYzZFNnJFWEFpQWdjbml4dXdRVjYrQkNwWU90NCtHZDg3M0o2aGdOUGU4bk8KblAydStzVUUvUGwyaUsxSE84NDh6T29jNVZnS0ZGZTZsNnlpVjNiUCtTcG9SVHphR3E2Q08vcXhGTmRydFVUbQpTWExMczRZekpRWnhWTXdJTEpNRHJjWkY0SkYzUEtxSVo4UzY0OUJUbW1ZUG5NazBlRHFlNEgvQ09SY0UvOXNMClBTQjhQdlhCNU9CVDdWbEFkaWcvQ2loUTZlZWVMSC9adWVZSHB3aU0xeDl3MUNIckFvSUJBUURHak9ZREU4UFQKT1Y5SEMrZzQvb3Z2bUFnN1o5WG8wTnlScDRhVHJKT04zbjV6cUFoRk5JMEdnemFWUVdOVU02UEFuc3FobU9nNApGbitWd0xWQmk0SWhzeStRbnAzS2JaODQzN2d0ZlI3alFkY29tNEVKZ2JrVUxiSERmM0dUemN4aFowQkgwb1l4CkFUU3Y2ZndreHp5U3poSzdhUnpid1ExUWhSU0pyRVFWbTZhOHYzSGw0eU1XWS9xUFlzVVg2WlczZFNiQWhabVIKa25HMWR4My9aTVVNSGk3STY2UFczYVdHMTk4Z1owLzBjUmNaTUtiS0xmdlIyaGtTZ25keEY2S0wvdXBOaytmRQpYdGU1RDVkekRtN0tRbjVaNGYwWHkyVXNreUUxd2pzbnNkNXI4bFhZblA3STROc210ekhKOFU0OXlBbjgyK2tNCm51czlNeE5QNDYwakFvSUJBUUM4ZXBCaVZsUldjUmN5S1lwYkpOMHNjWk5PMHdGVUhRakFCbU5mTVA1ek5UWWMKaVhQa04vaEhzQnpaUjJuOVNocHJFeFM1d3BLOFdPL094UTkwakNrWlVSWVhFMG5iNjRSVVNvWFovam16ODVURQpaVDdLOGlIaTVqYnBqWTAzSFgxQUtGVzJOdnc2TzZWV1hPdlFxZi9DaU1Zblowdjk3MFluYmpaVEI3NkhWYWtsCmdYSlpIQWtWZnRRQlYzS1djRVFpVitETkF5YWRSY1FpMzZpZGM1eExQK2hZTEhsblJsbWZ5L3pjZERIWEZ3VVoKeitvZ2ZGY3RUL2FFWFpabnhvVWcvMFpUc1FVaXJlVFFRckNyT3Z2cm9iNG5aRjZLWXIrT0cwKzdzM1N4ZElBMwppSitVdVYvR0pEVW5ZSjFsRXRyR0RMaW9sQzB6OXBFaGlCQnYxNElYQW9JQkFRQ0VHS1hIRWxWTXFIVDlQYXpJCmpvSG5hOHkrU1QwRjRqOTlJR25td2dDQmVLL0VudHl4dmw2OUlIc21IaFRKcG5taDQ0T0lzOFI3M0d3UjQ5NHoKdDI5aW9HWmEzMHkzcXVzdDJab2RtWXI5UTRhMFc1RWtGQXhnb200TVZUUHBWQmhRRFhPMDFSbTJiTWp5Nk1kNgphSnVpU0R3cU42cWRnZmtyd3Y2QkFmMWlLdVpwMlMwYjkxd1d2M21wLzlxRktFRVZoM202eUtmOU0rTTNDZ01KCk1hL3ZlZjFDYTVQYmxpZFVhVGJueGhScDJ2dTFKS3N6QkJqdjZ4eVhOZm5sWWdZaEFmNDhrdFMxenl2UzBjNi8KRzdFV0c5c1lUY1FuR29rN2VMKzFsbjNvME92Y0FhU2Zzd1BIL2VHUUJuMjNqeld3NE8vVUxUTUYxSTFKY0R1LwpBUWpsQW9JQkFRRHNkSlFCWWJlaUtLZGFiU1o5aXp2SzU5WXFWdW9QanhxQzFFTlNKdUFQUC8rcHFXb1ZGZlpoCnczQ0x0a2I0VU9TK3hPZ04wZ3R0SVIvQ05qODVqaURlVlpSYUVuL044UksyQ3hVS0RURE1vTk12aU9zaDhOaVYKQld3T3FIVm8rRitPSGJCSm1ZOVoxRGxvcFI3aXBWbjUyakJpM3pYNDJaeGdtWTB6ZnJKU1VIQmpCRVhVSXp4VgpxVmxWYUxaT3EyKzhCYWM4SHhGaThOWldJSWZDbWtnSXVPRWorVm1zeEYvQVllUkJFM1lhQTFmZDFsblV4RklyCmg3Q29DbTFYM3FQVit3OStCTXVoZC83NGYwQkhIK21XWlRrL0h6R0Q4VEU4a2Vqemczc3RIeHdEUEJBTTYvTFQKSHVkZnVlcFN3U21tUWJzbG9GUHBWbXZIMTVNUEVLd2MKLS0tLS1FTkQgUFJJVkFURSBLRVktLS0tLQo=</prv>
		<serial>3</serial>
	</ca>
	<installedpackages>
		<package>
			<name>OpenVPN Client Export Utility</name>
			<internal_name>openvpn-client-export</internal_name>
			<descr><![CDATA[Allows a pre-configured OpenVPN Windows Client or Mac OS X&#039;s Viscosity configuration bundle to be exported directly from pfSense.]]></descr>
			<version>1.9.2</version>
			<configurationfile>openvpn-client-export.xml</configurationfile>
			<tabs>
				<tab>
					<name>Client Export</name>
					<tabgroup>OpenVPN</tabgroup>
					<url>/vpn_openvpn_export.php</url>
				</tab>
			</tabs>
			<include_file>/usr/local/pkg/openvpn-client-export.inc</include_file>
		</package>
		<vpn_openvpn_export></vpn_openvpn_export>
	</installedpackages>
	<ppps></ppps>
	<crl>
		<refid>657cf47e8104d</refid>
		<descr><![CDATA[CRL OpenVPN]]></descr>
		<caref>657cdbfc0b9fa</caref>
		<method>internal</method>
		<serial>0</serial>
		<lifetime>730</lifetime>
	</crl>
	<dhcrelay>
		<enable></enable>
		<interface>opt1,opt4</interface>
		<server>10.0.90.2</server>
		<carpstatusvip>none</carpstatusvip>
	</dhcrelay>
</pfsense>
```

# Regles par interfaces
WAN (em0):
![image](https://github.com/PirLucas/Secu/assets/93054207/a327d664-2792-409e-87e9-a644f186f376)

EM3_TOSERVERS:
![image](https://github.com/PirLucas/Secu/assets/93054207/aa3803dd-d67c-456c-9167-7d46dd16e729)

ACCEUIL (VLan20):
![image](https://github.com/PirLucas/Secu/assets/93054207/b160f802-2c22-4bf0-b656-4b9d1958fead)

MEDECINS (Vlan 30):
![image](https://github.com/PirLucas/Secu/assets/93054207/133be2b8-a1c3-42e4-8dab-ca9108aef8ca)

EM4_VLAN_MEDECINS_ACCEUIL (interface physique)

aucune->default deny any

OPENVPN:
![image](https://github.com/PirLucas/Secu/assets/93054207/4648d736-4d4d-4091-b849-c16e43fdf712)


