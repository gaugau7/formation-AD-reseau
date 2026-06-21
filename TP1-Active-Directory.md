# TP — Déploiement d'un contrôleur de domaine Active Directory

## Contexte

Travail pratique personnel réalisé pour consolider mes connaissances en administration Windows Server et Active Directory, dans le cadre de ma préparation à un poste d'alternance en administration systèmes et réseaux.

## Environnement utilisé

- **Virtualisation** : Oracle VirtualBox
- **Système** : Windows Server 2022 Standard (Desktop Experience)
- **RAM allouée** : 4096 Mo
- **Mode réseau** : Accès par pont (Bridged)

## Objectifs pédagogiques

- Déployer un contrôleur de domaine Active Directory
- Structurer un annuaire avec OU, groupes et comptes utilisateurs
- Gérer les droits d'accès (partage réseau + NTFS) selon le principe du moindre privilège
- Créer et appliquer une stratégie de groupe (GPO)

---

## 1. Déploiement de l'infrastructure

### 1.1 Installation du serveur

- Création d'une VM (4096 Mo RAM, 50 Go disque)
- Installation de Windows Server 2022 Standard, édition **Desktop Experience**

### 1.2 Configuration réseau

| Paramètre | Valeur |
|---|---|
| Adresse IP | 192.168.1.10 |
| Masque de sous-réseau | 255.255.255.0 |
| Passerelle par défaut | 192.168.1.254 |
| DNS préféré | 127.0.0.1 |

> **Pourquoi une IP fixe ?** Un contrôleur de domaine doit rester joignable en permanence à la même adresse : tous les postes clients pointent vers lui comme serveur DNS, et les enregistrements AD/DNS internes y sont directement liés. Une IP attribuée par DHCP pourrait changer et casser toute la résolution de noms du domaine.

Configuration appliquée via PowerShell :

```powershell
Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Disabled
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.1.10 -PrefixLength 24 -DefaultGateway 192.168.1.254
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 127.0.0.1
```

### 1.3 Installation du rôle AD DS

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

### 1.4 Promotion en contrôleur de domaine

Création de la forêt et du domaine `test.local` :

```powershell
Install-ADDSForest -DomainName "test.local" -DomainNetbiosName "TEST" -InstallDns -Force
```

Après redémarrage automatique, les rôles **AD DS** et **DNS** sont actifs et opérationnels.

---

## 2. Structuration de l'annuaire

### 2.1 Unités d'organisation (OU)

- `Marketing`
- `Comptabilité`

### 2.2 Groupes de sécurité

- `GRP_Marketing` (dans l'OU Marketing)
- `GRP_Compta` (dans l'OU Comptabilité)

### 2.3 Comptes utilisateurs

| Utilisateur | OU | Groupe |
|---|---|---|
| Sophie Martin | Marketing | GRP_Marketing |
| Marc Dubois | Comptabilité | GRP_Compta |
| Julie Bernard | Marketing | GRP_Marketing |

---

## 3. Gestion des droits d'accès

- Dossier créé : `C:\Partages\Marketing_Docs`
- **Partage réseau** : accès restreint au groupe `GRP_Marketing` (droit Modifier)
- **Permissions NTFS** : héritage désactivé et converti en autorisations explicites ; le groupe `Utilisateurs` (tous les comptes du domaine) a été retiré, remplacé par `GRP_Marketing` (droit Modification)

**Principe appliqué** : moindre privilège — seuls les membres du service Marketing ont accès au dossier, pas l'ensemble des utilisateurs du domaine.

> À noter : les permissions de partage réseau et les permissions NTFS se cumulent — c'est toujours la **plus restrictive des deux** qui s'applique en pratique.

---

## 4. Stratégie de groupe (GPO)

- GPO créée : `GPO_Ecran_Veille_Marketing`, liée à l'OU **Marketing**
- Chemin : `Configuration utilisateur → Modèles d'administration → Panneau de configuration → Personnalisation`

| Paramètre | Valeur |
|---|---|
| Activer l'écran de veille | Activé |
| Dépassement du délai d'expiration de l'écran de veille | 600 secondes (10 min) |

---

## Concepts clés pratiqués

- Différence **OU** (un compte = une seule OU) vs **Groupes** (cumulables)
- Différence **permissions de partage** vs **permissions NTFS**
- Désactivation et conversion de l'héritage des permissions NTFS
- Application d'une **GPO** ciblée sur une OU spécifique
- Bonnes pratiques réseau pour un serveur (IP fixe, DNS auto-référencé)
- Principe du **moindre privilège** appliqué à la gestion des accès

---

## Conclusion

Ce TP m'a permis de mettre en pratique, sur un environnement réel et pas seulement en théorie, les fondamentaux d'Active Directory : structuration de l'annuaire, gestion des droits selon le principe du moindre privilège, et automatisation des règles via GPO — des compétences directement mobilisables en administration systèmes et réseaux.
