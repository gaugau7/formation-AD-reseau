TP3 — Configuration du rôle DHCP sur Windows Server 2022
Contexte
Travail pratique personnel réalisé sur Windows Server 2022 pour configurer un serveur DHCP en environnement Active Directory, avec deux étendues correspondant à deux services d'entreprise.
Environnement utilisé

Système : Windows Server 2022 Standard (VM VirtualBox)
Domaine : test.local
Rôles installés : AD DS, DNS, DHCP

Objectifs pédagogiques

Installer et configurer le rôle DHCP sur Windows Server
Créer des étendues DHCP par service
Autoriser le serveur DHCP dans le domaine Active Directory
Comprendre le lien entre DHCP, DNS et Active Directory


Étapes de configuration
1. Installation du rôle DHCP
Via le Gestionnaire de serveur :

Gérer → Ajouter des rôles et fonctionnalités
Sélection du rôle : Serveur DHCP
Installation puis autorisation dans le domaine AD

2. Création de l'étendue Marketing
ParamètreValeurNomVLAN-MarketingPlage d'adresses192.168.10.10 à 192.168.10.100Masque255.255.255.0Passerelle192.168.10.254DNS192.168.1.10 (serveur local)ÉtatActif
3. Création de l'étendue Comptabilité
ParamètreValeurNomVLAN-ComptaPlage d'adresses192.168.20.10 à 192.168.20.100Masque255.255.255.0Passerelle192.168.20.254DNS192.168.1.10 (serveur local)ÉtatActif

Résultat
Les deux étendues DHCP sont actives et opérationnelles :

Étendue [192.168.10.0] VLAN-Marketing → Actif ✅
Étendue [192.168.20.0] VLAN-Compta → Actif ✅


Concepts clés pratiqués

Installation et autorisation d'un rôle DHCP dans un domaine AD
Création d'étendues DHCP par service/VLAN
Configuration des options DHCP (passerelle, DNS)
Lien entre DHCP et Active Directory (autorisation obligatoire en domaine)


Conclusion
Ce TP complète le TP2 (VLANs sur Packet Tracer) en montrant comment configurer le service DHCP sur un vrai Windows Server en environnement Active Directory — compétence directement applicable en administration systèmes et réseaux.
