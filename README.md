# 📡 Déploiement d'un cœur de réseau 5G — Open5GS + UERANSIM

> Projet pratique réalisé en laboratoire (VMware) dans le cadre du **Master 2 Télécommunications et Multimédia — ESMT Dakar**.
> Mise en place d'un **cœur de réseau 5G (5G Core / 5GC)** complet avec un **RAN simulé** (gNB + UE), de l'enregistrement de l'abonné jusqu'à l'établissement de la session de données.

---

## 🎯 Objectif

Reproduire en labo le fonctionnement d'un **réseau mobile 5G autonome (5G SA — Standalone)** :

1. Déployer un **cœur 5G** open source (Open5GS) avec toutes ses fonctions réseau (NF).
2. Simuler une **antenne (gNB)** et un **téléphone (UE)** avec UERANSIM.
3. Enregistrer une **carte SIM** et observer le **cycle complet d'attachement 5G** :
   authentification → enregistrement → établissement de session PDU → attribution d'IP → **plan de données**.

---

## 🧩 Les composants

### Open5GS — le cœur 5G (5G Core)
Implémentation open source du cœur de réseau 5G. Il regroupe les **fonctions réseau (Network Functions)** définies par le 3GPP :

| NF | Rôle |
|----|------|
| **AMF** (Access & Mobility Management) | Gère l'enregistrement et la mobilité des UE |
| **SMF** (Session Management) | Gère les sessions de données (PDU) |
| **UPF** (User Plane Function) | Achemine le trafic utilisateur (plan de données) |
| **NRF** (NF Repository) | Annuaire des fonctions réseau |
| **AUSF / UDM / UDR** | Authentification et base des abonnés |
| **PCF / NSSF / BSF / SCP** | Politiques, slicing, support |

### UERANSIM — le RAN simulé
Simule la partie radio sans matériel :
- **gNB** : la station de base 5G (antenne).
- **UE** : l'équipement usager (le téléphone).

### MongoDB
Base de données stockant les **abonnés** (les cartes SIM : IMSI, clés de sécurité).

---

## 🏗️ Architecture

```
          UERANSIM                             OPEN5GS (5G Core)
 ┌───────────────────────┐   N2 (NGAP)   ┌──────────────────────────────┐
 │   UE  (nr-ue)          │──────────────►│  AMF   SMF   UPF   NRF        │
 │   10.45.0.2            │   N3 (GTP-U)  │  AUSF  UDM   UDR   PCF        │ ──► Internet
 │   gNB (nr-gnb)         │──────────────►│  NSSF  BSF   SCP              │
 └───────────────────────┘               └──────────────────────────────┘
                                                      │
                                              MongoDB (abonnés)
```

- **Labo** : VMware Workstation, VM **Ubuntu Server 24.04**.
- **PLMN** : MCC `999` / MNC `70` (réseau de test).
- **Sous-réseau UE** : `10.45.0.0/16` (interface `ogstun` côté UPF).

---

## ⚙️ Installation (Ubuntu Server 24.04)

### 1. MongoDB (base des abonnés)
```bash
sudo apt install -y gnupg curl
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | \
  sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | \
  sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
sudo apt update && sudo apt install -y mongodb-org
sudo systemctl enable --now mongod
```

### 2. Open5GS (le cœur 5G)
```bash
sudo add-apt-repository ppa:open5gs/latest -y
sudo apt update && sudo apt install -y open5gs
```
> Toutes les fonctions réseau démarrent automatiquement (vérif : `systemctl status open5gs-amfd`).

### 3. WebUI (gestion des abonnés)
```bash
curl -fsSL https://open5gs.org/open5gs/assets/webui/install | sudo -E bash -
```
> Pour y accéder depuis l'extérieur de la VM, faire écouter le WebUI sur toutes les interfaces :
> ```bash
> sudo mkdir -p /etc/systemd/system/open5gs-webui.service.d
> echo -e "[Service]\nEnvironment=HOSTNAME=0.0.0.0" | sudo tee /etc/systemd/system/open5gs-webui.service.d/override.conf
> sudo systemctl daemon-reload && sudo systemctl restart open5gs-webui
> ```
> Interface accessible sur `http://<IP_VM>:9999` — compte par défaut **admin / 1423**.

### 4. UERANSIM (gNB + UE)
```bash
sudo apt install -y make gcc g++ libsctp-dev lksctp-tools iproute2 git cmake
cd ~ && git clone https://github.com/aligungr/UERANSIM
cd UERANSIM && make      # compilation ~10-15 min
ls build/                # -> nr-gnb  nr-ue  nr-cli
```

---

## 👤 Enregistrement de l'abonné (carte SIM)

Dans le WebUI (`http://<IP_VM>:9999`), **Add Subscriber** avec les valeurs par défaut d'UERANSIM :

| Champ | Valeur |
|-------|--------|
| **IMSI** | `999700000000001` |
| **Subscriber Key (K)** | `465B5CE8B199B49FAA5F0A2EE238A6BC` |
| **USIM Type / OPc** | `E8ED289DEBA952E4283B54E88E6183CA` |
| **APN / DNN** | `internet` |
| **SST** | `1` |

---

## ▶️ Démarrage et test

Comme UE et UPF sont sur la **même VM**, les configs par défaut d'UERANSIM pointent déjà vers le cœur (`127.0.0.5`, PLMN `999/70`) — **aucune modification nécessaire**.

**Terminal 1 — l'antenne :**
```bash
cd ~/UERANSIM && sudo ./build/nr-gnb -c config/open5gs-gnb.yaml
# -> [ngap] NG Setup procedure is successful
```

**Terminal 2 — le téléphone :**
```bash
cd ~/UERANSIM && sudo ./build/nr-ue -c config/open5gs-ue.yaml
# -> [nas] UE switches to state [MM-REGISTERED/NORMAL-SERVICE]
# -> [app] Connection setup for PDU session[1] is successful, TUN interface[uesimtun0, 10.45.0.2] is up
```

---

## ✅ Résultats obtenus

Le **cycle d'attachement 5G complet** a été reproduit et validé :

| Étape | Preuve observée |
|-------|-----------------|
| Cœur 5G déployé | AMF/SMF/UPF… `active (running)` |
| Antenne connectée au cœur | `NG Setup procedure is successful` |
| Authentification réussie | `Security Mode Command` / `Authentication` |
| **Enregistrement 5G** | `Initial Registration is successful` — `MM-REGISTERED/NORMAL-SERVICE` |
| **Session de données** | `PDU Session establishment is successful PSI[1]` |
| **IP 5G attribuée** | `uesimtun0, 10.45.0.2` |
| **Plan de données fonctionnel** | tcpdump : paquets traversant `uesimtun0 → ogstun` (UE → gNB → UPF) |

➡️ Le **plan de contrôle** (signalisation) **et** le **plan de données** (trafic utilisateur) du réseau 5G sont pleinement opérationnels.

---

## ⚠️ Limite connue : la sortie Internet en mono-VM

Sur une **unique VM** (UE et cœur colocalisés), la sortie du trafic UE vers l'Internet public est bloquée par une **limite structurelle du noyau Linux** :

> L'adresse IP du téléphone (`10.45.0.2`, portée par `uesimtun0`) est aussi une **adresse locale de la VM**. Lorsque l'UPF réinjecte le paquet montant sur `ogstun` avec cette source, le noyau le considère comme **usurpé (martien)** et ne le *route* pas vers l'interface Internet — bien que `ip_forward`, le NAT (`MASQUERADE`) et le forwarding soient correctement configurés.

Le plan de données interne reste prouvé (UE → gNB → UPF). La **solution propre** pour obtenir aussi le breakout Internet est l'**architecture à 2 VM** (cœur et RAN séparés), qui est aussi l'architecture réelle d'un réseau opérateur :

| VM | Rôle |
|----|------|
| VM1 | Cœur 5G Open5GS (AMF/UPF à l'écoute sur l'IP LAN) |
| VM2 | UERANSIM (gNB + UE) pointant vers le cœur |

L'IP de l'UE n'étant alors plus locale au cœur, le conflit martien disparaît. *(Évolution prévue du projet.)*

---

## 🛠️ Outils & technologies

`Open5GS 2.8` · `UERANSIM v3.4` · `MongoDB 8.0` · `Ubuntu Server 24.04` · `VMware Workstation`
Concepts 5G : `5G SA` · `AMF/SMF/UPF` · `NGAP (N2)` · `GTP-U (N3)` · `PDU Session` · `PLMN` · `IMSI/OPc`

## 📸 Captures

Les captures de chaque étape (installation, enregistrement, attachement, plan de données) sont dans le dossier [`captures/`](captures/).

---

## 🧠 Bilan

Ce projet démontre la maîtrise du **fonctionnement interne d'un réseau 5G autonome** : du déploiement des fonctions réseau du cœur à l'attachement d'un terminal, en passant par la gestion des abonnés et l'analyse du plan de données. Le diagnostic réseau approfondi (routage, NAT, `rp_filter`, chemin des paquets via tcpdump) a permis d'identifier précisément une limite d'architecture et la solution adaptée.

---

*Ibrahim YOUSSOUF — Master 2 Télécommunications & Multimédia, ESMT Dakar*
