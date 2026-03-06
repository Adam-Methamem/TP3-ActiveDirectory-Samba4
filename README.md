# 🖥️ TP3 – Active Directory Open Source avec Samba 4

> **Module** : IAM – Identity & Access Management  
> **Niveau** : 4ème Année Génie Informatique – CS2  
> **Enseignante** : Mme Maryem Cherif  
> **Étudiant** : Adem Methamam  
> **Date** : 06 Mars 2026

---

## 📋 Description

Implémentation complète d'un **Contrôleur de Domaine Active Directory** sous Linux en utilisant **Samba 4**, une alternative open source 100% compatible avec les environnements Windows et Linux.

Ce TP reproduit une infrastructure AD réelle dans un environnement virtualisé VMware, couvrant l'ensemble du cycle de vie : provisionnement du domaine, gestion des objets annuaire, contrôle d'accès aux ressources partagées, et intégration de machines clientes Linux.

---

## 🏗️ Architecture mise en place

```
┌──────────────────────────────────┐           ┌──────────────────────────────────┐
│      DC1ADEM – SERVEUR           │           │      KALI – POSTE CLIENT         │
│      Ubuntu Server 22.04 LTS     │◄─────────►│      Kali Linux                  │
│      Samba 4 AD – LAB.LOCAL      │ Kerberos  │      Membre du domaine           │
│      DNS / LDAP / SMB            │   LDAP    │      realm + sssd                │
│      IP : 192.168.32.131         │   DNS     │      IP : 192.168.32.129         │
└──────────────────────────────────┘           └──────────────────────────────────┘
                    │
                    │  VMnet8 (NAT) – 192.168.32.0/24
```

| Machine | Rôle | OS | IP |
|---|---|---|---|
| **DC1ADEM** | Contrôleur de domaine Samba AD | Ubuntu Server 22.04 | 192.168.32.131 |
| **KALI** | Machine cliente membre du domaine | Kali Linux | 192.168.32.129 |

> **Domaine** : `LAB.LOCAL` — **FQDN du DC** : `dc1adem.lab.local`

---

## 🔧 Technologies utilisées

| Technologie | Rôle | Port |
|---|---|---|
| **Samba 4** | Implémentation open source d'Active Directory | — |
| **Kerberos** | Protocole d'authentification centralisée | 88 |
| **LDAP** | Annuaire des utilisateurs, groupes et ressources | 389 |
| **DNS (interne Samba)** | Résolution de noms + enregistrements SRV | 53 |
| **SMB/CIFS** | Protocole de partage de fichiers réseau | 445 |
| **realmd + sssd** | Jonction et authentification du client Linux au domaine | — |
| **Netplan** | Configuration réseau statique Ubuntu | — |

---

## 📁 Contenu du dépôt

```
TP3-ActiveDirectory-Samba4/
│
├── README.md
└── TP3_ActiveDirectory_AdemMethamam.pdf     ← Compte-rendu complet avec screenshots
```

---

## ✅ Exercices réalisés

### Exercice 1 – Configuration du Serveur DC1
- Définition du hostname FQDN : `dc1adem.lab.local`
- Configuration IP statique via Netplan (`192.168.32.131/24`, gateway `192.168.32.2`)
- Installation : Samba 4, Winbind, smbclient, Kerberos, LDAP-utils
- Provisionnement du domaine `LAB.LOCAL` avec `samba-tool domain provision`
- Désactivation de `systemd-resolved` pour libérer le port 53
- Validation DNS : enregistrements SRV `_kerberos._tcp`, `_ldap._tcp`, et A
- Test Kerberos : `kinit administrator@LAB.LOCAL` → ticket TGT obtenu ✅

### Exercice 2 – Gestion des Objets Active Directory

Modélisation de l'entreprise fictive **CyberLab SARL** dans l'annuaire AD :

| Département | Utilisateurs | Groupe |
|---|---|---|
| Informatique | Ahmed Ben Ali (`a.benali`), Sara Khelifi (`s.khelifi`) | GRP-Informatique |
| Ressources Humaines | Mohamed Triki (`m.triki`) | GRP-RH |
| Direction | Leila Mansour (`l.mansour`) | GRP-Direction |

- Création de 4 OUs : `CyberLab`, `Informatique`, `RessourcesHumaines`, `Direction`
- Création des 4 comptes utilisateurs avec département et email AD
- Création des groupes de sécurité et affectation des membres
- Politique de mot de passe renforcée : min. 12 caractères, complexité ON, expiration 90 jours, verrouillage après 5 tentatives

### Exercice 3 – Partages de Fichiers avec Contrôle d'Accès AD

| Partage réseau | Chemin serveur | Accès |
|---|---|---|
| `\\dc1adem\Informatique` | `/srv/partage/informatique` | GRP-Informatique uniquement |
| `\\dc1adem\RH` | `/srv/partage/rh` | GRP-RH uniquement |
| `\\dc1adem\Commun` | `/srv/partage/commun` | Tous les utilisateurs du domaine |

- **Test accès autorisé** : `a.benali` → connexion + création de `test_ahmed` ✅
- **Test accès refusé** : `m.triki` → `NT_STATUS_ACCESS_DENIED` ✅

### Exercice 4 – Jonction du Client Kali au Domaine
- Configuration DNS client vers DC1 (`nameserver 192.168.32.131`)
- Découverte du domaine : `realm discover lab.local` → `type: kerberos` ✅
- Jonction : `sudo realm join --user=administrator lab.local` ✅
- Confirmation : `realm list` → `configured: kerberos-member` ✅
- Vérification depuis DC1 : `samba-tool computer list` → `KALI$` visible ✅

---

## 🔑 Commandes clés

```bash
# Provisionnement du domaine AD
sudo samba-tool domain provision \
  --use-rfc2307 --realm=LAB.LOCAL --domain=LAB \
  --server-role=dc --dns-backend=SAMBA_INTERNAL \
  --adminpass='P@ssw0rd123!'

# Création d'une OU
sudo samba-tool ou create "OU=Informatique,OU=CyberLab,DC=lab,DC=local"

# Création d'un utilisateur AD
sudo samba-tool user create a.benali 'P@ssword2024!' \
  --given-name="Ahmed" --surname="Ben Ali" \
  --userou="OU=Informatique,OU=CyberLab" \
  --mail-address="a.benali@lab.local" \
  --department="Informatique"

# Ajout d'un utilisateur à un groupe
sudo samba-tool group addmembers GRP-Informatique a.benali

# Politique de mot de passe
sudo samba-tool domain passwordsettings set \
  --min-pwd-length=12 --complexity=on \
  --max-pwd-age=90 --account-lockout-threshold=5

# Test authentification Kerberos
kinit administrator@LAB.LOCAL && klist

# Test partage réseau
smbclient //dc1adem.lab.local/Informatique -U a.benali

# Jonction du client au domaine
sudo realm join --user=administrator lab.local

# Vérification des machines membres
sudo samba-tool computer list
```

---

## 🐛 Difficultés rencontrées et solutions

| Problème | Cause | Solution appliquée |
|---|---|---|
| Pas d'accès Internet sur la VM | Mauvaise passerelle NAT (`192.168.32.1` au lieu de `192.168.32.2`) | Correction dans Netplan |
| `/etc/resolv.conf` se réinitialise | Symlink vers `systemd-resolved` | `sudo rm` + recréation fichier statique |
| DNS port 53 refusé | Conflit avec `systemd-resolved` | `systemctl stop systemd-resolved && systemctl disable` |
| `chown` échoue sur groupes AD | Winbind non résolvable sur DC | `chmod 777` + contrôle par `valid users` dans `smb.conf` |
| `NT_STATUS_LOGON_FAILURE` | Politique de mot de passe renforcée | `samba-tool user setpassword a.benali` |

---

## 📸 Résultats obtenus

| Figure | Commande | Résultat |
|---|---|---|
| Fig 1.1 | `hostnamectl` | `dc1adem.lab.local` ✅ |
| Fig 1.2 | `ip a` | IP statique `192.168.32.131/24` ✅ |
| Fig 1.3 | Provisionnement Samba | `DNS Domain: lab.local` — `DOMAIN SID: S-1-5-21-...` ✅ |
| Fig 1.4 | `systemctl status samba-ad-dc` | `active (running)` ✅ |
| Fig 1.5 | Tests DNS | SRV Kerberos port 88, LDAP port 389, A 192.168.32.131 ✅ |
| Fig 1.6 | `klist` | Ticket `administrator@LAB.LOCAL` valide ✅ |
| Fig 2.1 | `samba-tool ou list` | 4 OUs créées ✅ |
| Fig 2.2 | `samba-tool user show a.benali` | DN + tous les attributs LDAP ✅ |
| Fig 2.3 | `samba-tool group listmembers GRP-Informatique` | `a.benali`, `s.khelifi` ✅ |
| Fig 2.4 | `samba-tool domain passwordsettings show` | Politique renforcée confirmée ✅ |
| Fig 3.1 | `smbclient -L //dc1adem.lab.local` | Partages Informatique, RH, Commun ✅ |
| Fig 3.2 | Session `a.benali` + `mkdir test_ahmed` | Accès autorisé confirmé ✅ |
| Fig 3.3 | Tentative `m.triki` | `NT_STATUS_ACCESS_DENIED` ✅ |
| Fig 4.1 | `ping -c 3 dc1adem.lab.local` | 3 réponses, 0% perte ✅ |
| Fig 4.2 | `realm discover lab.local` | `type: kerberos`, `server-software: active-directory` ✅ |
| Fig 4.3 | `realm list` | `configured: kerberos-member` ✅ |
| Fig 4.4 | `samba-tool computer list` | `KALI$` et `DC1ADEM$` présents ✅ |

---

## 📚 Références

- [Samba Wiki – Setting up AD DC](https://wiki.samba.org/index.php/Setting_up_Samba_as_an_Active_Directory_Domain_Controller)
- [Ubuntu Netplan Reference](https://netplan.io/reference)
- [realmd – Joining Active Directory](https://www.freedesktop.org/software/realmd/)
- [MIT Kerberos Documentation](https://web.mit.edu/kerberos/krb5-latest/doc/)
- [SSSD – System Security Services Daemon](https://sssd.io/docs/)

---

*TP réalisé dans le cadre du module IAM – Identity & Access Management*  
*4ème Année Génie Informatique – 2025/2026*
