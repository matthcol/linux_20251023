Je suppose que vous parlez d'**Active Directory (AD)** sous Linux. Voici comment intégrer un système Linux à un domaine Active Directory :

## Méthodes principales

### 1. **Avec SSSD (recommandé - moderne)**

**Installation des paquets (RHEL/Rocky/AlmaLinux) :**
```bash
sudo dnf install sssd realmd oddjob oddjob-mkhomedir adcli samba-common-tools krb5-workstation
```

**Pour Debian/Ubuntu :**
```bash
sudo apt install sssd realmd adcli krb5-user packagekit samba-common-tools
```

**Rejoindre le domaine :**
```bash
# Découvrir le domaine
sudo realm discover MONDOMAINE.LOCAL

# Rejoindre le domaine
sudo realm join -U administrateur MONDOMAINE.LOCAL

# Vérifier
sudo realm list
```

**Configuration automatique des home directories :**
```bash
sudo authconfig --enablemkhomedir --update  # RHEL 7
# Ou
sudo authselect select sssd with-mkhomedir --force  # RHEL 8/9
```

### 2. **Avec Winbind (plus ancien)**

```bash
# Installation
sudo dnf install samba-winbind samba-winbind-clients

# Éditer /etc/samba/smb.conf
sudo vi /etc/samba/smb.conf
```

Configuration basique dans `smb.conf` :
```ini
[global]
   workgroup = MONDOMAINE
   realm = MONDOMAINE.LOCAL
   security = ads
   idmap config * : range = 10000-20000
   template shell = /bin/bash
```

```bash
# Rejoindre le domaine
sudo net ads join -U administrateur

# Démarrer les services
sudo systemctl enable --now winbind
```

## Tester la connexion

```bash
# Vérifier l'authentification Kerberos
kinit administrateur@MONDOMAINE.LOCAL
klist

# Lister les utilisateurs AD
getent passwd utilisateur@mondomaine.local

# Tester la connexion SSH
ssh utilisateur@mondomaine.local@serveur-linux
```

## Configuration SSH pour AD

Éditer `/etc/ssh/sshd_config` :
```bash
PasswordAuthentication yes
KerberosAuthentication yes
GSSAPIAuthentication yes
```

Redémarrer SSH :
```bash
sudo systemctl restart sshd
```

## Gestion des permissions sudo

Créer `/etc/sudoers.d/domaine_admins` :
```bash
%domaine\\admins.du.domaine ALL=(ALL) ALL
```

Ou avec SSSD, éditer `/etc/sssd/sssd.conf` :
```ini
[domain/mondomaine.local]
ad_domain = mondomaine.local
krb5_realm = MONDOMAINE.LOCAL
realmd_tags = manages-system joined-with-samba
cache_credentials = True
id_provider = ad
access_provider = ad
```

## Commandes utiles

```bash
# Quitter le domaine
sudo realm leave MONDOMAINE.LOCAL

# Rafraîchir le cache SSSD
sudo sss_cache -E

# Voir les informations d'un utilisateur AD
id utilisateur@mondomaine.local

# Logs SSSD
sudo tail -f /var/log/sssd/sssd_MONDOMAINE.LOCAL.log
```

## Prérequis réseau

- DNS correctement configuré (pointer vers les DC)
- Ports ouverts : 88 (Kerberos), 389 (LDAP), 445 (SMB), 464 (Kerberos password)
- Synchronisation de l'heure (NTP vers les DC)

```bash
# Vérifier la résolution DNS
nslookup mondomaine.local
nslookup _ldap._tcp.mondomaine.local

# Synchroniser l'heure
sudo chronyc sources
```

Vous êtes sur quel type de distribution Linux ? RHEL/Rocky ou Debian/Ubuntu ? Je peux affiner les commandes selon votre environnement.