# TP — Déploiement du routage statique (3 routeurs)

Réseaux — Routage statique, simulé sous **GNS3** (routeurs Cisco + PC VPCS) et analysé avec **Wireshark**.
Auteur : **[Nom Prénom à compléter]** · Date : 8 décembre 2026

Ce dépôt contient la configuration complète, les captures d'écran et le compte rendu d'un TP où trois LAN (DSTI, DGAE, DGO) sont reliés par trois routeurs en triangle, **uniquement avec des routes statiques**.

## Topologie

```mermaid
flowchart LR
  subgraph L1["LAN DSTI 196.1.95.0/25"]
    PC1["PC1 .2"]
    PC2["PC2 .126"]
  end
  subgraph L2["LAN DGAE 196.1.95.128/26"]
    PC3["PC3 .130"]
    PC4["PC4 .190"]
  end
  subgraph L3["LAN DGO 196.1.95.192/27"]
    PC5["PC5 .194"]
    PC6["PC6 .222"]
  end
  L1 --- A["R-DSTI"]
  L2 --- B["R-DGAE"]
  L3 --- C["R-DGO"]
  A ---|"196.1.95.224/30"| B
  B ---|"196.1.95.228/30"| C
  A ---|"196.1.95.232/30"| C
```

<p align="center"><img src="captures/fig01_topologie.png" width="640" alt="Figure 1"><br><em>Figure 1 — Topologie GNS3 : trois routeurs en triangle, trois commutateurs, six PC.</em></p>

### Plan d'adressage

| Réseau | Adresse | Masque | Passerelle / routeur |
|---|---|---|---|
| LAN DSTI | 196.1.95.0/25 | 255.255.255.128 | R-DSTI f0/0 : .1 |
| LAN DGAE | 196.1.95.128/26 | 255.255.255.192 | R-DGAE f0/0 : .129 |
| LAN DGO | 196.1.95.192/27 | 255.255.255.224 | R-DGO f0/0 : .193 |
| WAN DSTI–DGAE | 196.1.95.224/30 | 255.255.255.252 | R-DSTI s2/0 : .225 · R-DGAE s2/0 : .226 |
| WAN DGO–DGAE | 196.1.95.228/30 | 255.255.255.252 | R-DGAE s2/1 : .229 · R-DGO s2/0 : .230 |
| WAN DSTI–DGO | 196.1.95.232/30 | 255.255.255.252 | R-DSTI s2/1 : .233 · R-DGO s2/1 : .234 |


Les configurations complètes (interfaces + routes) sont dans [`configs/`](configs/) : `R-DSTI.cfg`, `R-DGAE.cfg`, `R-DGO.cfg` et `PC-VPCS.txt`. Elles se collent directement dans la console de chaque équipement.

## Contenu du dépôt

```
.
├── README.md
├── captures/       10 captures d'écran (fig01 à fig10)
└── configs/        Configurations des 3 routeurs et des 6 PC
```

## Résultats

- **Ping entre LAN différents** : PC1 → PC3 et PC5 → PC2 aboutissent.
- **Tables de routage** : chaque routeur a 3 routes, sans route par défaut.
- **Wireshark** : l'ARP vise la **passerelle** (et non la machine distante) ; l'adresse IP de destination reste la même de bout en bout alors que l'adresse MAC de destination est celle du routeur; aucun paquet de protocole de routage n'est échangé.

## Captures d'écran

### Ping entre réseaux différents
<p align="center"><img src="captures/fig02_ping-PC1-PC3.png" width="640" alt=><br><em>Figure 2 — PC1 (LAN DSTI) vers PC3 (LAN DGAE) : TTL = 62.</em></p>
<p align="center"><img src="captures/fig03_ping-PC5-PC2.png" width="640" alt=><br><em>Figure 3 — PC5 (LAN DGO) vers PC2 (LAN DSTI) : TTL = 62.</em></p>

### Tables de routage
<p align="center"><img src="captures/fig04_show-ip-route-R-DSTI.png" width="640" alt=><br><em>Figure 4 — `show ip route` sur R-DSTI : 3 routes C + 3 routes S.</em></p>
<p align="center"><img src="captures/fig05_show-ip-route-R-DGAE.png" width="640" alt=><br><em>Figure 5 — `show ip route` sur R-DGAE.</em></p>
<p align="center"><img src="captures/fig06_show-ip-route-R-DGO.png" width="640" alt=><br><em>Figure 6 — `show ip route` sur R-DGO.</em></p>

### Analyse avec Wireshark
<p align="center"><img src="captures/fig07_wireshark-arp-LAN-DSTI.png" width="640" alt=><br><em>Figure 7 — Wireshark (filtre arp), lien PC1 — Switch1 : le PC demande la MAC de sa passerelle 196.1.95.1.</em></p>
<p align="center"><img src="captures/fig08_wireshark-icmp-LAN-DSTI.png" width="640" alt=><br><em>Figure 8 — Wireshark (filtre icmp), lien PC1 — Switch1 : TTL 64 à l'aller, 62 au retour.</em></p>
<p align="center"><img src="captures/fig09_wireshark-arp-LAN-DGO.png" width="640" alt=><br><em>Figure 9 — Wireshark (filtre arp), lien Switch3 — R-DGO : demande de la MAC de 196.1.95.193.</em></p>
<p align="center"><img src="captures/fig10_wireshark-icmp-LAN-DGO.png" width="640" alt=><br><em>Figure 10 — Wireshark (filtre icmp), lien Switch3 — R-DGO : paquets 196.1.95.222 vers 196.1.95.126.</em></p>

## Compte rendu

Le compte rendu (configuration, vérifications, analyse des trames, types de routage statique, cas d'usage, avantages et inconvénients) est dans [`compte-rendu/CR_TP_Routage_statique.pdf`](compte-rendu/CR_TP_Routage_statique.pdf).

## Reproduire

1. Dans GNS3, monter la topologie (3 routeurs Cisco avec une interface FastEthernet et deux interfaces série, 3 commutateurs, 6 VPCS) et câbler comme sur la figure 1.
2. Coller le contenu de `configs/R-DSTI.cfg`, `R-DGAE.cfg` et `R-DGO.cfg` dans la console de chaque routeur, puis `PC-VPCS.txt` sur les PC.
3. Vérifier : `show ip route`, puis `ping` entre PC de LAN différents.
