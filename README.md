# Projet : DNS autoritaire redondant et sécurisé

## 1. Présentation

Ce projet consiste à déployer une infrastructure DNS redondante et sécurisée avec BIND9 et Ansible.

L'infrastructure comprend un serveur DNS primaire, un serveur DNS secondaire et une machine de contrôle Ansible.

## 2. Architecture

| Machine | Adresse IP LAN | Fonction |
|---|---|---|
| dns-primary | 192.168.60.10 | DNS primaire |
| dns-secondary | 192.168.60.11 | DNS secondaire |
| ansible-controller | 192.168.60.12 | Automatisation Ansible |
| www.ccdad.test | 192.168.60.20 | Serveur Web de test |
| test-sync.ccdad.test | 192.168.60.30 | Test de synchronisation |

Réseau Host-Only : 192.168.60.0/24.

## 3. Technologies utilisées

- Debian 13
- BIND9
- DNSSEC
- TSIG
- Ansible
- Git
- VirtualBox

## 4. Fonctionnalités

- Résolution DNS directe et inverse.
- Architecture primaire/secondaire.
- Transferts de zones sécurisés par TSIG.
- Vues DNS interne et externe (split-horizon).
- Signature DNSSEC avec dnssec-policy.
- Résolution récursive réservée au réseau interne.
- Déploiement automatisé avec Ansible.

## 5. Organisation du dépôt

```text
dns-ansible/
├── ansible.cfg
├── inventory.ini
├── playbook.yml
├── host_vars/
│   ├── dns-primary.yml
│   └── dns-secondary.yml
└── roles/
    └── bind9/
        ├── tasks/
        │   └── main.yml
        ├── handlers/
        │   └── main.yml
        └── templates/
```

## 6. Prérequis avant déploiement

### 6.1 Machines et réseau

- Deux VM Debian avec les adresses `192.168.60.10` (primaire) et `192.168.60.11` (secondaire).
- Réseau Host-Only `192.168.60.0/24` et interface bridgée sur les deux serveurs DNS.
- Accès SSH par clé depuis `ansible-controller` vers les deux serveurs (utilisateur `debian`).

Ajouter les clés d'hôte dans `~/.ssh/known_hosts` du contrôleur, car
`host_key_checking = True` est activé :

```bash
ssh-keyscan -H 192.168.60.10 192.168.60.11 >> ~/.ssh/known_hosts
```

### 6.2 Clés TSIG

Le rôle crée les répertoires `/etc/bind/keys` et
`/var/cache/bind/keys-external`, mais les secrets TSIG ne sont pas
versionnés. Les deux fichiers suivants doivent exister avant le premier
lancement :

- `/etc/bind/keys/ccdad-internal.conf`
- `/etc/bind/keys/ccdad-external.conf`

Les générer **une seule fois** sur le primaire, puis copier les mêmes
fichiers vers le secondaire :

```bash
# 1. Générer les clés sur le primaire
sudo mkdir -p /etc/bind/keys
sudo chown root:bind /etc/bind/keys
sudo chmod 2750 /etc/bind/keys

sudo tsig-keygen -a hmac-sha256 ccdad-internal | sudo tee /etc/bind/keys/ccdad-internal.conf
sudo tsig-keygen -a hmac-sha256 ccdad-external | sudo tee /etc/bind/keys/ccdad-external.conf

sudo chown root:bind /etc/bind/keys/*.conf
sudo chmod 0640 /etc/bind/keys/*.conf

# 2. Copier les mêmes fichiers vers le secondaire
sudo tar czf - -C /etc/bind keys | \
  ssh debian@192.168.60.11 'sudo tar xzf - -C /etc/bind'
```

Ne pas relancer `tsig-keygen` sur le secondaire : cela créerait des
secrets différents et les transferts de zone seraient refusés.

### 6.3 Trust anchor DNSSEC

Le domaine `.test` n'a pas de délégation parente. La KSK publique du
primaire doit être exportée puis installée manuellement sur le poste de
validation :

```bash
delv -a /home/debian/ccdad-trust-anchor.key +root=ccdad.test \
     @192.168.60.10 www.ccdad.test A
```

### 6.4 Séries de zones

Après chaque modification d'une zone, incrémenter la série correspondante
dans `host_vars/dns-primary.yml` :

```yaml
bind_internal_serial: "2026113304"
bind_reverse_serial: "2026112204"
bind_external_serial: "2026112202"
```

## 7. Déploiement

Depuis ansible-controller :

```bash
ansible-playbook playbook.yml --syntax-check
ansible-playbook playbook.yml --ask-become-pass
```

## 8. Vérification DNS

```bash
dig @192.168.60.10 www.ccdad.test A
dig @192.168.60.11 www.ccdad.test A
dig @192.168.60.10 -x 192.168.60.10
```

## 9. Sécurité

Les transferts de zones sont protégés par TSIG. DNSSEC permet de vérifier l'authenticité et l'intégrité des données DNS.

Les secrets TSIG ne doivent jamais être enregistrés dans le dépôt Git.

## 10. État du projet

L'infrastructure DNS primaire/secondaire, les vues interne/externe, les validations DNSSEC et les premiers déploiements Ansible ont été testés.

La rotation automatique des clés DNSSEC reste à suivre et à documenter.
