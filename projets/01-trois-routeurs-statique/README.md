# Projet 1 · Trois routeurs en routage statique redondant

[← Retour au README](../../README.md) · Projet suivant : [Projet 2 · Madagascar en OSPF multi-area →](../02-madagascar-ospf-multiarea/README.md)

Fiche de cours associée : [02 · Routage statique](../../docs/02-routage-statique.md)

## Sommaire

1. [Contexte et objectif](#1-contexte-et-objectif)
2. [Topologie](#2-topologie)
3. [Plan d'adressage](#3-plan-dadressage)
4. [Configuration pas à pas](#4-configuration-pas-à-pas)
5. [Vérification (10 captures)](#5-vérification)
6. [Analyse : les limites du routage statique](#6-analyse--les-limites-du-routage-statique)
7. [Fichiers du projet](#7-fichiers-du-projet)
8. [Références Huawei](#8-références-huawei)

## 1. Contexte et objectif

Trois routeurs Huawei sont reliés en **triangle**. Chaque routeur dessert un réseau local avec un PC. L'objectif est que les trois PC se joignent **uniquement avec des routes statiques**, et que le réseau **survive à la panne d'un lien**.

Ce que le projet démontre :

- un plan d'adressage cohérent de 6 réseaux /24 ;
- des routes statiques avec next-hop, sans oublier les **routes retour** ;
- un **partage de charge (ECMP)** : deux routes de même préférence vers la même destination ;
- des **routes flottantes** (préférence 100) qui prennent le relais quand le lien principal tombe ;
- un test de panne et de rétablissement, vérifié avec `display ip routing-table` et `tracert`.

## 2. Topologie

![Topologie eNSP du projet 1](captures/P1-01-topologie.png)

```mermaid
flowchart TB
    PC2["PC2<br/>192.168.0.2/24<br/>passerelle 192.168.0.1"]
    PC1["PC1<br/>192.168.1.2/24<br/>passerelle 192.168.1.1"]
    PC3["PC3<br/>192.168.2.2/24<br/>passerelle 192.168.2.1"]
    R1["R1"]
    R2["R2"]
    R3["R3"]
    PC2 ---|"LAN 192.168.0.0/24<br/>R1 GE0/0/0 = .1"| R1
    R1 ---|"192.168.3.0/24<br/>R1 Eth0/0/0 = .1 / R3 Eth0/0/0 = .2"| R3
    R1 ---|"192.168.5.0/24<br/>R1 Eth0/0/1 = .1 / R2 Eth0/0/0 = .2"| R2
    R3 ---|"192.168.4.0/24<br/>R3 Eth0/0/1 = .1 / R2 Eth0/0/1 = .2"| R2
    R3 ---|"LAN 192.168.1.0/24<br/>R3 GE0/0/0 = .1"| PC1
    R2 ---|"LAN 192.168.2.0/24<br/>R2 GE0/0/0 = .1"| PC3
```

Équipements (lus dans [`lab/threerouteur.topo`](lab/threerouteur.topo)) : 3 routeurs de modèle eNSP `Router` (2 ports Ethernet, 4 ports GE, 4 ports série) et 3 PC simulés.

## 3. Plan d'adressage

| Équipement | Interface | Adresse | Réseau | Relié à |
| --- | --- | --- | --- | --- |
| R1 | Ethernet0/0/0 | 192.168.3.1/24 | 192.168.3.0/24 | R3 Ethernet0/0/0 |
| R1 | Ethernet0/0/1 | 192.168.5.1/24 | 192.168.5.0/24 | R2 Ethernet0/0/0 |
| R1 | GigabitEthernet0/0/0 | 192.168.0.1/24 | 192.168.0.0/24 | PC2 |
| R2 | Ethernet0/0/0 | 192.168.5.2/24 | 192.168.5.0/24 | R1 Ethernet0/0/1 |
| R2 | Ethernet0/0/1 | 192.168.4.2/24 | 192.168.4.0/24 | R3 Ethernet0/0/1 |
| R2 | GigabitEthernet0/0/0 | 192.168.2.1/24 | 192.168.2.0/24 | PC3 |
| R3 | Ethernet0/0/0 | 192.168.3.2/24 | 192.168.3.0/24 | R1 Ethernet0/0/0 |
| R3 | Ethernet0/0/1 | 192.168.4.1/24 | 192.168.4.0/24 | R2 Ethernet0/0/1 |
| R3 | GigabitEthernet0/0/0 | 192.168.1.1/24 | 192.168.1.0/24 | PC1 |
| PC1 | Ethernet0/0/1 | 192.168.1.2/24 | 192.168.1.0/24 | passerelle 192.168.1.1 (R3) |
| PC2 | Ethernet0/0/1 | 192.168.0.2/24 | 192.168.0.0/24 | passerelle 192.168.0.1 (R1) |
| PC3 | Ethernet0/0/1 | 192.168.2.2/24 | 192.168.2.0/24 | passerelle 192.168.2.1 (R2) |

Règle : chaque LAN a sa passerelle en `.1` ; sur chaque lien entre routeurs, les deux extrémités sont en `.1` et `.2`.

## 4. Configuration pas à pas

Les configurations complètes, extraites des routeurs (fichier `vrpcfg.cfg` de chaque équipement), sont dans [`configs/`](configs/). Les lignes de mot de passe ont été retirées.

### Étape 1 · Les PC

Double-clic sur chaque PC → onglet **Basic Config** → IPv4 **Static** → adresse, masque `255.255.255.0`, **Gateway** = `.1` du LAN → **Apply**.

### Étape 2 · Adresses des routeurs

```text
# R1
<Huawei> system-view
[Huawei] sysname R1
[R1] interface Ethernet0/0/0
[R1-Ethernet0/0/0] ip address 192.168.3.1 24
[R1-Ethernet0/0/0] interface Ethernet0/0/1
[R1-Ethernet0/0/1] ip address 192.168.5.1 24
[R1-Ethernet0/0/1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] ip address 192.168.0.1 24
[R1-GigabitEthernet0/0/0] quit

# R2
[R2] interface Ethernet0/0/0
[R2-Ethernet0/0/0] ip address 192.168.5.2 24
[R2-Ethernet0/0/0] interface Ethernet0/0/1
[R2-Ethernet0/0/1] ip address 192.168.4.2 24
[R2-Ethernet0/0/1] interface GigabitEthernet0/0/0
[R2-GigabitEthernet0/0/0] ip address 192.168.2.1 24
[R2-GigabitEthernet0/0/0] quit

# R3
[R3] interface Ethernet0/0/0
[R3-Ethernet0/0/0] ip address 192.168.3.2 24
[R3-Ethernet0/0/0] interface Ethernet0/0/1
[R3-Ethernet0/0/1] ip address 192.168.4.1 24
[R3-Ethernet0/0/1] interface GigabitEthernet0/0/0
[R3-GigabitEthernet0/0/0] ip address 192.168.1.1 24
[R3-GigabitEthernet0/0/0] quit
```

Contrôle : `display ip interface brief` sur chaque routeur (interfaces utilisées en `up / up`), puis ping des voisins directs.

### Étape 3 · Routes statiques principales (préférence 60 par défaut)

Chaque routeur doit connaître les **3 réseaux qui ne lui sont pas directement connectés**.

```text
# R1 : il lui manque 192.168.1.0 (LAN de R3), 192.168.2.0 (LAN de R2), 192.168.4.0 (lien R2-R3)
[R1] ip route-static 192.168.1.0 255.255.255.0 192.168.3.2
[R1] ip route-static 192.168.2.0 255.255.255.0 192.168.5.2
[R1] ip route-static 192.168.4.0 255.255.255.0 192.168.5.2

# R2 : il lui manque 192.168.0.0, 192.168.1.0, 192.168.3.0
[R2] ip route-static 192.168.0.0 255.255.255.0 192.168.5.1
[R2] ip route-static 192.168.1.0 255.255.255.0 192.168.4.1
[R2] ip route-static 192.168.3.0 255.255.255.0 192.168.5.1

# R3 : il lui manque 192.168.0.0, 192.168.2.0, 192.168.5.0
[R3] ip route-static 192.168.0.0 255.255.255.0 192.168.3.1
[R3] ip route-static 192.168.2.0 255.255.255.0 192.168.4.2
[R3] ip route-static 192.168.5.0 255.255.255.0 192.168.4.2
[R3] ip route-static 192.168.5.0 255.255.255.0 192.168.3.1
```

Sur R3, les **deux routes vers 192.168.5.0** ont la même préférence (60) et deux next-hops différents : R3 fait du **partage de charge (ECMP)**. Le réseau 192.168.5.0 (lien R1-R2) est à égale distance de R3 par R1 ou par R2.

### Étape 4 · Routes flottantes de secours (préférence 100)

Même destination, autre next-hop (par le troisième routeur), **préférence 100** : la route reste inactive tant que la route principale (60) existe.

```text
# R1
[R1] ip route-static 192.168.1.0 255.255.255.0 192.168.5.2 preference 100
[R1] ip route-static 192.168.2.0 255.255.255.0 192.168.3.2 preference 100

# R2
[R2] ip route-static 192.168.0.0 255.255.255.0 192.168.4.1 preference 100
[R2] ip route-static 192.168.1.0 255.255.255.0 192.168.5.1 preference 100

# R3
[R3] ip route-static 192.168.0.0 255.255.255.0 192.168.4.2 preference 100
[R3] ip route-static 192.168.2.0 255.255.255.0 192.168.3.1 preference 100
```

Seuls les LAN des PC reçoivent une route de secours : ce sont eux qui portent le trafic utile.

### Étape 5 · Sauvegarder

Sur chaque routeur : `return`, `save`, `y`. Puis **Ctrl+S** dans eNSP pour enregistrer la topologie.

### Résumé des routes par routeur

| Routeur | Destination | Next-hop principal (Pre 60) | Next-hop de secours (Pre 100) |
| --- | --- | --- | --- |
| R1 | 192.168.1.0/24 | 192.168.3.2 (R3) | 192.168.5.2 (R2) |
| R1 | 192.168.2.0/24 | 192.168.5.2 (R2) | 192.168.3.2 (R3) |
| R1 | 192.168.4.0/24 | 192.168.5.2 (R2) | — |
| R2 | 192.168.0.0/24 | 192.168.5.1 (R1) | 192.168.4.1 (R3) |
| R2 | 192.168.1.0/24 | 192.168.4.1 (R3) | 192.168.5.1 (R1) |
| R2 | 192.168.3.0/24 | 192.168.5.1 (R1) | — |
| R3 | 192.168.0.0/24 | 192.168.3.1 (R1) | 192.168.4.2 (R2) |
| R3 | 192.168.2.0/24 | 192.168.4.2 (R2) | 192.168.3.1 (R1) |
| R3 | 192.168.5.0/24 | 192.168.4.2 **et** 192.168.3.1 (ECMP) | — |

## 5. Vérification

### P1-01 · Topologie

**Où / commande** : vue d'ensemble dans eNSP, équipements démarrés.

![P1-01 Topologie](captures/P1-01-topologie.png)

La capture montre les trois routeurs en triangle, chacun avec son LAN et son PC, et les étiquettes d'adressage de chaque lien. Elle sert de référence pour lire toutes les captures suivantes.

### P1-02 · Interfaces de R1

**Où / commande** : sur R1, `display ip interface brief`

![P1-02 Interfaces de R1](captures/P1-02-interfaces-R1.png)

Les trois interfaces utilisées (Ethernet0/0/0, Ethernet0/0/1, GigabitEthernet0/0/0) sont **up / up** avec les adresses du plan d'adressage. Les autres ports (GE0/0/1 à 0/0/3, série) ne sont pas câblés et restent *down*. La couche physique et l'adressage sont donc corrects avant tout routage.

### P1-03 · Table statique de R1 : routes actives et flottantes

**Où / commande** : sur R1, `display ip routing-table protocol static`

![P1-03 Table statique de R1](captures/P1-03-table-R1.png)

R1 a **5 routes configurées** pour 3 destinations. Les 3 routes principales sont **Active** (`Pre 60`, flags `RD`). Les 2 routes flottantes vers 192.168.1.0 et 192.168.2.0 sont **Inactive** (`Pre 100`, flag `R` seul) : elles sont prêtes mais pas utilisées, ce qui prouve le fonctionnement de la préférence.

### P1-04 · Partage de charge (ECMP) sur R3

**Où / commande** : sur R3, `display ip routing-table 192.168.5.0`

![P1-04 ECMP sur R3](captures/P1-04-ecmp-R3.png)

La destination 192.168.5.0/24 a **deux routes actives** de même préférence (60) et même coût, l'une via 192.168.4.2 (Ethernet0/0/1, vers R2) et l'autre via 192.168.3.1 (Ethernet0/0/0, vers R1). Les deux portent le flag `D` : R3 répartit le trafic sur les deux chemins.

### P1-05 · Ping de PC2 vers PC1

**Où / commande** : sur PC2, `ping 192.168.1.2`

![P1-05 Ping PC2 vers PC1](captures/P1-05-ping-PC2-PC1.png)

5 paquets envoyés, 5 reçus, 0 % de perte. Le `ttl=126` (128 − 2) indique que les paquets ont traversé **deux routeurs** (R1 puis R3). L'aller et le retour sont donc routés correctement.

### P1-06 · Chemin avant la panne

**Où / commande** : sur PC2, `tracert 192.168.1.2`

![P1-06 Tracert avant la panne](captures/P1-06-tracert-avant.png)

Le chemin est **192.168.0.1 (R1) → 192.168.3.2 (R3) → 192.168.1.2 (PC1)** : le trafic prend le lien direct R1-R3, comme prévu par la route principale de R1.

### P1-07 · Panne : coupure du lien R1-R3

**Où / commande** : sur R1 puis sur R3, `system-view`, `interface Ethernet0/0/0`, `shutdown`

![P1-07 Panne du lien R1-R3](captures/P1-07-panne.png)

Les logs `PHY ... change status to down` et `LINK_STATE ... has entered the DOWN state` confirment la coupure du lien 192.168.3.0/24. On voit que dans eNSP, l'interface de R3 passe déjà *down* dès le `shutdown` de R1 (même horodatage 11:17:05) ; le `shutdown` sur R3 garantit que les deux sens basculent, comme si le câble était arraché.

### P1-08 · Table de R1 après la panne

**Où / commande** : sur R1, `display ip routing-table 192.168.1.0`

![P1-08 Table de R1 après la panne](captures/P1-08-table-apres-panne.png)

La route principale via 192.168.3.2 a disparu, et la route flottante **`Pre 100` via 192.168.5.2** (vers R2) est devenue active (flags `RD`). La bascule s'est faite automatiquement, sans aucune commande supplémentaire.

### P1-09 · Chemin après la panne

**Où / commande** : sur PC2, `tracert 192.168.1.2`

![P1-09 Tracert après la panne](captures/P1-09-tracert-apres.png)

Le nouveau chemin est **192.168.0.1 (R1) → 192.168.5.2 (R2) → 192.168.4.1 (R3) → 192.168.1.2 (PC1)** : un saut de plus, par le détour via R2. Le PC1 reste joignable malgré la panne. L'astérisque sur le premier essai du dernier saut est une simple perte ponctuelle d'une sonde.

### P1-10 · Rétablissement

**Où / commande** : sur R1 et R3, `interface Ethernet0/0/0`, `undo shutdown`, puis `display ip routing-table protocol static` (et `save` sur R3)

![P1-10 Rétablissement](captures/P1-10-retablissement.png)

Les interfaces repassent *up* et les deux tables reviennent à l'état initial : routes principales `Pre 60` actives, routes flottantes `Pre 100` de nouveau inactives. Sur R3, on retrouve aussi les deux routes ECMP vers 192.168.5.0. La configuration est sauvegardée sans le `shutdown` du test.

## 6. Analyse : les limites du routage statique

Le projet fonctionne, mais il met en évidence les faiblesses du statique :

1. **Détection de panne limitée au lien local.** Une route statique ne disparaît que si le routeur voit son next-hop devenir injoignable, en pratique quand **son interface locale** tombe. Si la panne était plus loin (par exemple un switch entre R1 et R3, ou un routeur planté dont l'interface reste *up*), R1 continuerait d'envoyer le trafic vers un chemin mort.
2. **Il faut couper des deux côtés.** L'aller et le retour basculent indépendamment. Si un seul routeur bascule, le ping échoue quand même dans l'autre sens. Le test a donc été fait des deux côtés, comme une vraie coupure de câble.
3. **Le nombre de routes explose.** Avec 3 routeurs, il faut déjà 10 routes principales et 6 routes de secours. Avec n routeurs et n réseaux, chaque routeur a besoin d'environ une route par réseau distant, et autant de routes de secours. Le [projet 2](../02-madagascar-ospf-multiarea/README.md) chiffre ce coût à environ 700 routes pour 25 routeurs.
4. **Pas de choix intelligent du chemin.** La préférence et le next-hop sont fixés à la main : le routeur ne sait pas si le chemin de secours est plus lent ou saturé.
5. **Risque d'erreur humaine.** Une route retour oubliée, et un réseau devient injoignable dans un seul sens, ce qui est difficile à diagnostiquer.

Ces limites justifient le passage à un **protocole de routage dynamique** : c'est l'objet du projet 2, en OSPF.

## 7. Fichiers du projet

| Dossier | Contenu |
| --- | --- |
| [`configs/`](configs/) | `R1.cfg`, `R2.cfg`, `R3.cfg` : configurations sauvegardées des routeurs (mots de passe retirés) |
| [`captures/`](captures/) | Les 10 captures `P1-*.png` |
| [`lab/`](lab/) | Le lab eNSP complet : `threerouteur.topo` et un dossier par routeur (`flash.efz`) |

## 8. Références Huawei

- [Static Route Configuration Commands — AR2200 V200R009](https://support.huawei.com/enterprise/en/doc/EDOC1000174086/3a7bfc3f/static-route-configuration-commands)
- [IP Routing Basic Configuration Commands (`display ip routing-table`) — AR V200R009](https://support.huawei.com/enterprise/my/doc/EDOC1000174086/88f1fc79/ip-routing-basic-configuration-commands)
- [Example for Configuring IPv4 Static Routes — AR](https://support.huawei.com/enterprise/en/doc/EDOC0100585934/5e3dca8e/example-for-configuring-ipv4-static-routes)
