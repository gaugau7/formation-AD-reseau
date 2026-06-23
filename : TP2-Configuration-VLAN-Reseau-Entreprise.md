TP2 — Configuration VLAN et Routage Inter-VLANs
Contexte
Travail pratique personnel réalisé sur Cisco Packet Tracer pour consolider mes connaissances en configuration réseau : VLANs, routage inter-VLANs et isolation du trafic par service.
Environnement utilisé

Outil : Cisco Packet Tracer 9.0.0
Équipements simulés : 1 Switch Cisco 2960, 1 Routeur Cisco 2901, 2 PCs

Plan d'adressage
ÉquipementAdresse IPVLANPC-Marketing192.168.10.1/24VLAN 10PC-Compta192.168.20.1/24VLAN 20Routeur VLAN 10192.168.10.254/24VLAN 10Routeur VLAN 20192.168.20.254/24VLAN 20
Configuration Switch — VLANs
bashenable
configure terminal
vlan 10
name Marketing
exit
vlan 20
name Compta
exit
interface FastEthernet0/1
switchport mode access
switchport access vlan 10
exit
interface FastEthernet0/2
switchport mode access
switchport access vlan 20
exit
interface FastEthernet0/3
switchport mode trunk
exit
end
write memory
Configuration Routeur — Inter-VLANs + DHCP
bashenable
configure terminal
interface GigabitEthernet0/0
no shutdown
exit
interface GigabitEthernet0/0.10
encapsulation dot1Q 10
ip address 192.168.10.254 255.255.255.0
exit
interface GigabitEthernet0/0.20
encapsulation dot1Q 20
ip address 192.168.20.254 255.255.255.0
exit
ip dhcp pool VLAN10-Marketing
network 192.168.10.0 255.255.255.0
default-router 192.168.10.254
dns-server 8.8.8.8
exit
ip dhcp pool VLAN20-Compta
network 192.168.20.0 255.255.255.0
default-router 192.168.20.254
dns-server 8.8.8.8
exit
end
write memory
Résultats des tests
TestCommandeRésultatIsolation VLANs (sans routeur)ping 192.168.20.1100% loss ✅Inter-VLANs (avec routeur)ping 192.168.20.1Reply reçu ✅DHCP MarketingIP Configuration → DHCP192.168.10.x reçu ✅DHCP ComptaIP Configuration → DHCP192.168.20.x reçu ✅
Concepts clés pratiqués

VLAN : segmentation logique d'un réseau physique
Port Access vs Port Trunk
Router-on-a-stick : routage inter-VLANs via sous-interfaces
DHCP par VLAN : distribution automatique des adresses IP par service
