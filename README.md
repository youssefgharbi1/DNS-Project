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

## 6. Déploiement

Depuis ansible-controller :

```bash
ansible-playbook playbook.yml --syntax-check
ansible-playbook playbook.yml --ask-become-pass
```

## 7. Vérification DNS

```bash
dig @192.168.60.10 www.ccdad.test A
dig @192.168.60.11 www.ccdad.test A
dig @192.168.60.10 -x 192.168.60.10
```

## 8. Sécurité

Les transferts de zones sont protégés par TSIG. DNSSEC permet de vérifier l'authenticité et l'intégrité des données DNS.

Les secrets TSIG ne doivent jamais être enregistrés dans le dépôt Git.

## 9. État du projet

L'infrastructure DNS primaire/secondaire, les vues interne/externe, les validations DNSSEC et les premiers déploiements Ansible ont été testés.

La rotation automatique des clés DNSSEC reste à suivre et à documenter.
