# 🔐 Infrastructure IAM — Direction du Numérique de l'État (DNE)

> Déploiement d'une infrastructure IAM complète avec FreeIPA, Active Directory et Kerberos SSO.  
> Projet de Fin de Module — ESTM Dakar | L3 Réseaux & Télécommunications | 2025-2026  
> **Note : 40% de la note finale — Module Service d'Annuaire & Authentification**

---

## 📌 Contexte

Dans le cadre du **Plan Sénégal 2050**, la Direction du Numérique de l'État (DNE) a besoin de fédérer les identités de **400 agents** répartis dans 4 ministères pilotes (Éducation, Santé, Finances, Justice) et leurs antennes régionales.

**Problèmes résolus :**
- 🔴 **P1** — Identités ministérielles cloisonnées, pas de SSO, provisionnement de comptes en 2 semaines
- 🔴 **P2** — Wi-Fi des antennes régionales non sécurisé (WPA2-PSK partagé, pas de VLAN)
- 🔴 **P3** — Télétravail non encadré post-COVID, mise en demeure DPSP

---

## 🏗️ Architecture déployée

```
┌─────────────────────────────────────────────────────┐
│              Domaine : dne.sn / DNE.SN              │
│                                                     │
│  VM1 — FreeIPA Server     VM2 — FreeIPA Replica     │
│  (ipa.dne.sn)             (replica.dne.sn)          │
│  Rocky Linux 9            Rocky Linux 9             │
│                                                     │
│  VM3 — Client Ubuntu      VM4 — Windows Server AD   │
│  (client.dne.sn)          (gouv.sn)                 │
│                                                     │
│         Trust Cross-Realm IPA ↔ AD                  │
└─────────────────────────────────────────────────────┘
```

---

## ⚙️ Stack technique

| Composant | Technologie | Rôle |
|-----------|------------|------|
| Annuaire | FreeIPA (389-DS) | Annuaire LDAP centralisé |
| Authentification | Kerberos 5 (KDC) | SSO sans mot de passe |
| DNS | BIND9 (intégré FreeIPA) | Résolution dne.sn |
| PKI | Dogtag CA | Certificats TLS internes |
| Client Linux | SSSD | Jonction domaine Ubuntu |
| Annuaire Windows | Active Directory | Domaine gouv.sn |
| Interopérabilité | Trust Cross-Realm | Fédération IPA ↔ AD |
| Wi-Fi sécurisé | FreeRADIUS + 802.1X | VLANs dynamiques |
| Télétravail | OpenVPN + FreeRADIUS | VPN authentifié |
| Traçabilité | MySQL (radius_dne) | Journaux de sessions |
| Virtualisation | VMware Workstation | 5 VMs |

---

## 🚀 Réalisations techniques

### ✅ FreeIPA Server (Rocky Linux 9)
- Installation et configuration du serveur FreeIPA (domaine `dne.sn`, realm `DNE.SN`)
- Création de **6+ utilisateurs** et **7 groupes** par ministère
- Mise en place de **5 règles HBAC** par ministère (contrôle d'accès par hôte)
- Politique de mots de passe centralisée et règles Sudo
- Interface web HTTPS : `https://ipa.dne.sn`

### ✅ Réplication FreeIPA (Haute disponibilité)
- Déploiement d'un serveur FreeIPA Replica (`replica.dne.sn`)
- Réplication bidirectionnelle automatique des identités

### ✅ Client Ubuntu + SSO Kerberos
- Jonction du client Ubuntu au domaine FreeIPA via **SSSD**
- **SSO SSH Kerberos** sans mot de passe (`kinit` + `ssh`)
- Validation du blocage HBAC : `Permission denied` pour les comptes non autorisés

### ✅ Trust IPA ↔ Active Directory
- Établissement du trust Cross-Realm entre FreeIPA (`dne.sn`) et AD (`gouv.sn`)
- Visibilité des comptes AD depuis Linux : `getent passwd pierre.martin@gouv.sn`
- Configuration GPO Windows (politique de mot de passe + verrouillage de session)

### ✅ Sécurisation
- LDAPS (port 636) avec TLS — `ldapsearch anonyme : userPassword absent`
- Chiffrement Kerberos **AES-256** confirmé (`klist -e`)
- 10 contrôles de sécurité documentés

---

## 📋 Plan d'adressage IP

| VM | Rôle | OS | IP |
|----|------|----|----|
| VM1 | FreeIPA Server | Rocky Linux 9 | 192.168.x.x |
| VM2 | FreeIPA Replica | Rocky Linux 9 | 192.168.x.x |
| VM3 | Client Ubuntu | Ubuntu 22.04 | 192.168.x.x |
| VM4 | Windows Server AD | Windows Server | 192.168.x.x |

---

## 🔑 Commandes clés

```bash
# Vérifier les services FreeIPA
ipactl status

# Lister les utilisateurs DNE
ipa user-find

# Vérifier le chiffrement Kerberos
klist -e

# SSO SSH sans mot de passe
kinit amadou.diop@DNE.SN
ssh amadou.diop@client.dne.sn

# Vérifier le Trust IPA↔AD
ipa trust-find

# Vérifier SSSD (compte AD visible depuis Linux)
getent passwd pierre.martin@gouv.sn
```

---

## 📁 Documentation

Le rapport complet (50+ pages) couvre :
- Analyse du besoin et contexte DNE
- Architecture proposée et plan d'adressage
- Déploiement pas à pas FreeIPA Server
- Configuration SSO Kerberos et Trust AD
- Mesures de sécurité et tests
- Bilan, difficultés rencontrées et solutions

---

## 👩‍💻 Auteure

**Ndèye Maty Gueye** — Architecte IAM | L3 Réseaux & Télécommunications, ESTM Dakar  
[![Email](https://img.shields.io/badge/Email-ndeyematygueye5%40gmail.com-blue?style=flat&logo=gmail)](mailto:ndeyematygueye5@gmail.com)

---

> Projet réalisé sous la direction du **Dr. Kéba GUEYE** — ESTM Dakar 2025-2026
