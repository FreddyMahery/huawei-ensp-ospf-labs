# Projet 2 · Réseau national Madagascar en OSPF multi-area

[← Retour au README](../../README.md) · Projet précédent : [← Projet 1 · Trois routeurs en statique](../01-trois-routeurs-statique/README.md)

Fiches de cours associées : [03 · Théorie OSPF](../../docs/03-ospf-theorie.md) · [04 · Configuration et vérification OSPF](../../docs/04-ospf-configuration-verification.md)

## Sommaire

1. [Contexte et objectif](#1-contexte-et-objectif)
2. [Pourquoi le statique a été abandonné](#2-pourquoi-le-statique-a-été-abandonné)
3. [Topologie](#3-topologie)
4. [Plan d'adressage](#4-plan-dadressage)
5. [Configuration pas à pas](#5-configuration-pas-à-pas)
6. [Vérification (16 captures)](#6-vérification)
7. [Analyse](#7-analyse)
8. [Fichiers du projet](#8-fichiers-du-projet)
9. [Références Huawei](#9-références-huawei)

## 1. Contexte et objectif

Le réseau relie six régions de Madagascar avec **25 routeurs Huawei** en **OSPF multi-area** :

- un **backbone (area 0)** en anneau de 5 routeurs, à Antananarivo ;
- **5 régions (areas 1 à 5)**, chacune en anneau de 4 routeurs avec un LAN et un PC ;
- dans chaque région, un **ABR** relie l'area au backbone.

| Area | Région (étiquette du schéma eNSP) | Routeurs | ABR | LAN / PC |
| --- | --- | --- | --- | --- |
| 0.0.0.0 | Antananarivo (backbone) | R21, R22, R23, R24, R25 | — | 1.1.6.0/24, PC8 (derrière R24) |
| 0.0.0.1 | Mahajanga | R1, R2, R3, R4 | **R4** | 1.2.1.0/24, PC1 (derrière R1) |
| 0.0.0.2 | Antsiranana | R5, R6, R7, R8 | **R7** | 1.3.1.0/24, PC2 (derrière R8) |
| 0.0.0.3 | Toamasina | R9, R10, R11, R12 | **R11** | 1.4.1.0/24, PC5 (derrière R10) |
| 0.0.0.4 | Fianarantsoa | R17, R18, R19, R20 | **R17** | 1.5.1.0/24, PC4 (derrière R20) |
| 0.0.0.5 | Toliara | R13, R14, R15, R16 | **R14** | 1.6.1.0/24, PC3 (derrière R16) |

Ce que le projet démontre :

- découper un réseau en areas et configurer des **ABR** ;
- lire les **voisins** OSPF, l'élection **DR/BDR**, la **LSDB** et les **LSA de type 3** ;
- diagnostiquer une **area isolée** (ABR sans OSPF) puis la réparer ;
- constater la **reconvergence automatique** après la coupure d'un lien du backbone (nouveau chemin et nouveau coût ; la durée n'a pas été chronométrée).

## 2. Pourquoi le statique a été abandonné

Une première version, `MadagascarStatic`, reprend exactement la même topologie et le même adressage, mais sans protocole de routage. Pour la terminer en statique, il faudrait écrire **environ 700 routes** (estimation de départ : une trentaine par routeur). Le calcul exact est même plus élevé :

- le réseau compte **36 réseaux /24** (11 dans le backbone et ses liens vers les ABR, 5 par région) ;
- chaque routeur doit connaître tous les réseaux auxquels il n'est pas directement relié ;
- soit 25 × 36 − 66 réseaux directement connectés = **834 routes principales**, sans compter les routes de secours.

Et, comme l'a montré le [projet 1](../01-trois-routeurs-statique/README.md), aucune de ces routes ne s'adapterait seule à une panne distante. La version statique a donc été abandonnée au profit d'OSPF : **chaque routeur ne déclare que ses 2 à 4 réseaux directement connectés**, soit 66 lignes `network` au total pour tout le pays, et OSPF calcule le reste.

## 3. Topologie

![Topologie eNSP du projet 2](captures/P2-01-topologie.png)

Équipements (lus dans [`lab/Madagascar.topo`](lab/Madagascar.topo)) : 25 routeurs de modèle eNSP `Router`, 6 switches **S5700** (LSW4 à LSW9, configuration d'usine, utilisés comme switches d'accès) et 6 PC simulés.

### 3.1 Backbone (area 0) et liens vers les ABR

```mermaid
flowchart TB
    subgraph A0["Area 0 — backbone Antananarivo"]
      R21["R21<br/>RID 1.1.0.1"]
      R25["R25<br/>RID 1.1.0.2"]
      R22["R22<br/>RID 1.1.0.3"]
      R24["R24<br/>RID 1.1.0.4"]
      R23["R23<br/>RID 1.1.0.5"]
      R21 ---|"1.1.1.0/24<br/>R21 Eth0/0/1 .1 / R25 Eth0/0/1 .2"| R25
      R25 ---|"1.1.2.0/24<br/>R25 GE0/0/0 .1 / R22 Eth0/0/0 .2"| R22
      R22 ---|"1.1.3.0/24<br/>R22 GE0/0/0 .1 / R24 Eth0/0/1 .2"| R24
      R24 ---|"1.1.4.0/24<br/>R24 GE0/0/0 .1 / R23 Eth0/0/0 .2"| R23
      R23 ---|"1.1.5.0/24<br/>R23 GE0/0/0 .2 / R21 GE0/0/0 .1"| R21
    end
    R4["R4 — ABR area 1<br/>RID 1.1.2.3"] ---|"1.1.7.0/24<br/>R4 GE0/0/0 .1 / R21 Eth0/0/0 .2"| R21
    R7["R7 — ABR area 2<br/>RID 1.1.3.3"] ---|"1.1.8.0/24<br/>R7 GE0/0/0 .1 / R25 Eth0/0/0 .2"| R25
    R11["R11 — ABR area 3<br/>RID 1.1.4.4"] ---|"1.1.9.0/24<br/>R22 Eth0/0/1 .1 / R11 GE0/0/0 .2"| R22
    R17["R17 — ABR area 4<br/>RID 1.1.5.1"] ---|"1.1.10.0/24<br/>R24 Eth0/0/0 .1 / R17 Eth0/0/0 .2"| R24
    R14["R14 — ABR area 5<br/>RID 1.1.6.2"] ---|"1.1.11.0/24<br/>R14 Eth0/0/0 .1 / R23 Eth0/0/1 .2"| R23
    R24 ---|"1.1.6.0/24<br/>R24 GE0/0/1 .1"| LSW4["LSW4 (S5700)"]
    LSW4 --- PC8["PC8<br/>1.1.6.2/24"]
```

### 3.2 Area 1 · Mahajanga

```mermaid
flowchart LR
    PC1["PC1<br/>1.2.1.2/24"] --- LSW5["LSW5 (S5700)"]
    LSW5 ---|"1.2.1.0/24<br/>R1 GE0/0/0 .1"| R1["R1<br/>RID 1.1.2.1"]
    R1 ---|"1.2.2.0/24<br/>R1 Eth0/0/0 .1 / R2 Eth0/0/0 .2"| R2["R2<br/>RID 1.1.2.2"]
    R1 ---|"1.2.5.0/24<br/>R1 Eth0/0/1 .1 / R3 Eth0/0/0 .2"| R3["R3<br/>RID 1.1.2.4"]
    R2 ---|"1.2.3.0/24<br/>R2 Eth0/0/1 .1 / R4 Eth0/0/0 .2"| R4["R4 — ABR<br/>RID 1.1.2.3"]
    R3 ---|"1.2.4.0/24<br/>R3 Eth0/0/1 .1 / R4 Eth0/0/1 .2"| R4
    R4 ---|"1.1.7.0/24 (area 0)"| BB["Backbone : R21"]
```

### 3.3 Area 2 · Antsiranana

```mermaid
flowchart LR
    PC2["PC2<br/>1.3.1.2/24"] --- LSW6["LSW6 (S5700)"]
    LSW6 ---|"1.3.1.0/24<br/>R8 GE0/0/0 .1"| R8["R8<br/>RID 1.1.3.2"]
    R5["R5<br/>RID 1.1.3.1"] ---|"1.3.2.0/24<br/>R5 Eth0/0/1 .1 / R8 Eth0/0/0 .2"| R8
    R5 ---|"1.3.5.0/24<br/>R5 Eth0/0/0 .1 / R6 Eth0/0/0 .2"| R6["R6<br/>RID 1.1.3.4"]
    R8 ---|"1.3.3.0/24<br/>R8 Eth0/0/1 .1 / R7 Eth0/0/0 .2"| R7["R7 — ABR<br/>RID 1.1.3.3"]
    R7 ---|"1.3.4.0/24<br/>R7 Eth0/0/1 .1 / R6 Eth0/0/1 .2"| R6
    R7 ---|"1.1.8.0/24 (area 0)"| BB["Backbone : R25"]
```

### 3.4 Area 3 · Toamasina

```mermaid
flowchart LR
    PC5["PC5<br/>1.4.1.2/24"] --- LSW7["LSW7 (S5700)"]
    LSW7 ---|"1.4.1.0/24<br/>R10 GE0/0/0 .1"| R10["R10<br/>RID 1.1.4.2"]
    R9["R9<br/>RID 1.1.4.1"] ---|"1.4.2.0/24<br/>R9 Eth0/0/0 .1 / R10 Eth0/0/0 .2"| R10
    R10 ---|"1.4.3.0/24<br/>R10 Eth0/0/1 .1 / R12 Eth0/0/0 .2"| R12["R12<br/>RID 1.1.4.3"]
    R9 ---|"1.4.5.0/24<br/>R9 Eth0/0/1 .1 / R11 Eth0/0/0 .2"| R11["R11 — ABR<br/>RID 1.1.4.4"]
    R11 ---|"1.4.4.0/24<br/>R11 Eth0/0/1 .1 / R12 Eth0/0/1 .2"| R12
    R11 ---|"1.1.9.0/24 (area 0)"| BB["Backbone : R22"]
```

### 3.5 Area 4 · Fianarantsoa

```mermaid
flowchart LR
    BB["Backbone : R24"] ---|"1.1.10.0/24 (area 0)"| R17["R17 — ABR<br/>RID 1.1.5.1"]
    R17 ---|"1.5.2.0/24<br/>R17 Eth0/0/1 .1 / R18 Eth0/0/0 .2"| R18["R18<br/>RID 1.1.5.2"]
    R17 ---|"1.5.5.0/24<br/>R17 GE0/0/0 .1 / R19 Eth0/0/0 .2"| R19["R19<br/>RID 1.1.5.4"]
    R18 ---|"1.5.3.0/24<br/>R18 Eth0/0/1 .1 / R20 Eth0/0/0 .2"| R20["R20<br/>RID 1.1.5.3"]
    R19 ---|"1.5.4.0/24<br/>R19 Eth0/0/1 .1 / R20 Eth0/0/1 .2"| R20
    R20 ---|"1.5.1.0/24<br/>R20 GE0/0/0 .1"| LSW8["LSW8 (S5700)"]
    LSW8 --- PC4["PC4<br/>1.5.1.2/24"]
```

### 3.6 Area 5 · Toliara

```mermaid
flowchart LR
    BB["Backbone : R23"] ---|"1.1.11.0/24 (area 0)"| R14["R14 — ABR<br/>RID 1.1.6.2"]
    R14 ---|"1.6.2.0/24<br/>R13 Eth0/0/0 .1 / R14 Eth0/0/1 .2"| R13["R13<br/>RID 1.1.6.1"]
    R14 ---|"1.6.3.0/24<br/>R14 GE0/0/0 .1 / R16 Eth0/0/0 .2"| R16["R16<br/>RID 1.1.6.3"]
    R13 ---|"1.6.5.0/24<br/>R13 Eth0/0/1 .1 / R15 Eth0/0/0 .2"| R15["R15<br/>RID 1.1.6.4"]
    R15 ---|"1.6.4.0/24<br/>R15 Eth0/0/1 .1 / R16 Eth0/0/1 .2"| R16
    R16 ---|"1.6.1.0/24<br/>R16 GE0/0/0 .1"| LSW9["LSW9 (S5700)"]
    LSW9 --- PC3["PC3<br/>1.6.1.2/24"]
```

## 4. Plan d'adressage

Règles :

- tous les réseaux sont en **/24** ;
- backbone et liens vers les ABR : `1.1.x.0` ;
- area *n* : `1.(n+1).x.0`, et le LAN de la région est `1.(n+1).1.0` ;
- passerelle des PC : `.1` du LAN ;
- Router ID : `1.1.0.x` dans le backbone, `1.1.(n+1).x` dans l'area *n*.

### 4.1 Routeurs

| Routeur | Area(s) | Rôle | Router ID | Ethernet0/0/0 | Ethernet0/0/1 | GigabitEthernet0/0/0 |
| --- | --- | --- | --- | --- | --- | --- |
| R21 | 0 | Backbone | 1.1.0.1 | 1.1.7.2 | 1.1.1.1 | 1.1.5.1 |
| R25 | 0 | Backbone | 1.1.0.2 | 1.1.8.2 | 1.1.1.2 | 1.1.2.1 |
| R22 | 0 | Backbone | 1.1.0.3 | 1.1.2.2 | 1.1.9.1 | 1.1.3.1 |
| R24 | 0 | Backbone + LAN | 1.1.0.4 | 1.1.10.1 | 1.1.3.2 | 1.1.4.1 (et GE0/0/1 1.1.6.1) |
| R23 | 0 | Backbone | 1.1.0.5 | 1.1.4.2 | 1.1.11.2 | 1.1.5.2 |
| R1 | 1 | Interne + LAN | 1.1.2.1 | 1.2.2.1 | 1.2.5.1 | 1.2.1.1 |
| R2 | 1 | Interne | 1.1.2.2 | 1.2.2.2 | 1.2.3.1 | — |
| R3 | 1 | Interne | 1.1.2.4 | 1.2.5.2 | 1.2.4.1 | — |
| R4 | 0 et 1 | **ABR** | 1.1.2.3 | 1.2.3.2 | 1.2.4.2 | 1.1.7.1 |
| R5 | 2 | Interne | 1.1.3.1 | 1.3.5.1 | 1.3.2.1 | — |
| R6 | 2 | Interne | 1.1.3.4 | 1.3.5.2 | 1.3.4.2 | — |
| R7 | 0 et 2 | **ABR** | 1.1.3.3 | 1.3.3.2 | 1.3.4.1 | 1.1.8.1 |
| R8 | 2 | Interne + LAN | 1.1.3.2 | 1.3.2.2 | 1.3.3.1 | 1.3.1.1 |
| R9 | 3 | Interne | 1.1.4.1 | 1.4.2.1 | 1.4.5.1 | — |
| R10 | 3 | Interne + LAN | 1.1.4.2 | 1.4.2.2 | 1.4.3.1 | 1.4.1.1 |
| R11 | 0 et 3 | **ABR** | 1.1.4.4 | 1.4.5.2 | 1.4.4.1 | 1.1.9.2 |
| R12 | 3 | Interne | 1.1.4.3 | 1.4.3.2 | 1.4.4.2 | — |
| R17 | 0 et 4 | **ABR** | 1.1.5.1 | 1.1.10.2 | 1.5.2.1 | 1.5.5.1 |
| R18 | 4 | Interne | 1.1.5.2 | 1.5.2.2 | 1.5.3.1 | — |
| R19 | 4 | Interne | 1.1.5.4 | 1.5.5.2 | 1.5.4.1 | — |
| R20 | 4 | Interne + LAN | 1.1.5.3 | 1.5.3.2 | 1.5.4.2 | 1.5.1.1 |
| R13 | 5 | Interne | 1.1.6.1 | 1.6.2.1 | 1.6.5.1 | — |
| R14 | 0 et 5 | **ABR** | 1.1.6.2 | 1.1.11.1 | 1.6.2.2 | 1.6.3.1 |
| R15 | 5 | Interne | 1.1.6.4 | 1.6.5.2 | 1.6.4.1 | — |
| R16 | 5 | Interne + LAN | 1.1.6.3 | 1.6.3.2 | 1.6.4.2 | 1.6.1.1 |

Toutes les adresses sont en /24 (masque 255.255.255.0).

### 4.2 PC

| PC | Adresse | Passerelle | Derrière | Area |
| --- | --- | --- | --- | --- |
| PC1 | 1.2.1.2/24 | 1.2.1.1 | R1 via LSW5 | 1 |
| PC2 | 1.3.1.2/24 | 1.3.1.1 | R8 via LSW6 | 2 |
| PC5 | 1.4.1.2/24 | 1.4.1.1 | R10 via LSW7 | 3 |
| PC4 | 1.5.1.2/24 | 1.5.1.1 | R20 via LSW8 | 4 |
| PC3 | 1.6.1.2/24 | 1.6.1.1 | R16 via LSW9 | 5 |
| PC8 | 1.1.6.2/24 | 1.1.6.1 | R24 via LSW4 | 0 |

> **Remarque** : plusieurs Router ID ressemblent à des adresses d'interfaces d'autres routeurs (par exemple le Router ID de R1, 1.1.2.1, est aussi l'adresse de R25 sur GE0/0/0). OSPF fonctionne quand même, car un Router ID doit seulement être unique **parmi les Router ID**. Il faut juste ne pas les confondre en lisant les `display`.

## 5. Configuration pas à pas

### 5.1 Méthode commune à tous les routeurs

1. Adresser les interfaces (`interface …`, `ip address …`).
2. Fixer le Router ID : `router id X.X.X.X` en system view, ou directement `ospf 1 router-id X.X.X.X`.
3. Lancer le processus `ospf 1`.
4. Ouvrir l'area du routeur et déclarer **chaque réseau directement connecté** avec `network <réseau> 0.0.0.255`.
5. Sur un **ABR**, ouvrir **deux blocs `area`** dans le même processus : l'area 0 pour le lien vers le backbone, l'area régionale pour les deux liens internes.
6. `return`, puis `save`.

Exemple d'ABR (R4), à lire comme modèle :

```text
[R4] ospf 1
[R4-ospf-1] area 0.0.0.0
[R4-ospf-1-area-0.0.0.0] network 1.1.7.0 0.0.0.255
[R4-ospf-1-area-0.0.0.0] quit
[R4-ospf-1] area 0.0.0.1
[R4-ospf-1-area-0.0.0.1] network 1.2.3.0 0.0.0.255
[R4-ospf-1-area-0.0.0.1] network 1.2.4.0 0.0.0.255
```

Les blocs ci-dessous sont **générés à partir des configurations réellement sauvegardées** dans les routeurs ([`configs/`](configs/)). Cliquer sur un routeur pour dérouler ses commandes. Le Router ID a été défini avec `router id` en system view sur 24 routeurs, et avec `ospf 1 router-id` sur R17.

### 5.2 Backbone · area 0 (Antananarivo)

<details>
<summary><b>R21</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R21
[R21] router id 1.1.0.1
[R21] interface Ethernet0/0/0
[R21-Ethernet0/0/0] ip address 1.1.7.2 255.255.255.0
[R21-Ethernet0/0/0] quit
[R21] interface Ethernet0/0/1
[R21-Ethernet0/0/1] ip address 1.1.1.1 255.255.255.0
[R21-Ethernet0/0/1] quit
[R21] interface GigabitEthernet0/0/0
[R21-GigabitEthernet0/0/0] ip address 1.1.5.1 255.255.255.0
[R21-GigabitEthernet0/0/0] quit
[R21] ospf 1
[R21-ospf-1] area 0.0.0.0
[R21-ospf-1-area-0.0.0.0] network 1.1.7.0 0.0.0.255
[R21-ospf-1-area-0.0.0.0] network 1.1.1.0 0.0.0.255
[R21-ospf-1-area-0.0.0.0] network 1.1.5.0 0.0.0.255
[R21-ospf-1-area-0.0.0.0] return
<R21> save
```

Configuration sauvegardée : [configs/R21.cfg](configs/R21.cfg)

</details>

<details>
<summary><b>R25</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R25
[R25] router id 1.1.0.2
[R25] interface Ethernet0/0/0
[R25-Ethernet0/0/0] ip address 1.1.8.2 255.255.255.0
[R25-Ethernet0/0/0] quit
[R25] interface Ethernet0/0/1
[R25-Ethernet0/0/1] ip address 1.1.1.2 255.255.255.0
[R25-Ethernet0/0/1] quit
[R25] interface GigabitEthernet0/0/0
[R25-GigabitEthernet0/0/0] ip address 1.1.2.1 255.255.255.0
[R25-GigabitEthernet0/0/0] quit
[R25] ospf 1
[R25-ospf-1] area 0.0.0.0
[R25-ospf-1-area-0.0.0.0] network 1.1.1.0 0.0.0.255
[R25-ospf-1-area-0.0.0.0] network 1.1.8.0 0.0.0.255
[R25-ospf-1-area-0.0.0.0] network 1.1.2.0 0.0.0.255
[R25-ospf-1-area-0.0.0.0] return
<R25> save
```

Configuration sauvegardée : [configs/R25.cfg](configs/R25.cfg)

</details>

<details>
<summary><b>R22</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R22
[R22] router id 1.1.0.3
[R22] interface Ethernet0/0/0
[R22-Ethernet0/0/0] ip address 1.1.2.2 255.255.255.0
[R22-Ethernet0/0/0] quit
[R22] interface Ethernet0/0/1
[R22-Ethernet0/0/1] ip address 1.1.9.1 255.255.255.0
[R22-Ethernet0/0/1] quit
[R22] interface GigabitEthernet0/0/0
[R22-GigabitEthernet0/0/0] ip address 1.1.3.1 255.255.255.0
[R22-GigabitEthernet0/0/0] quit
[R22] ospf 1
[R22-ospf-1] area 0.0.0.0
[R22-ospf-1-area-0.0.0.0] network 1.1.2.0 0.0.0.255
[R22-ospf-1-area-0.0.0.0] network 1.1.9.0 0.0.0.255
[R22-ospf-1-area-0.0.0.0] network 1.1.3.0 0.0.0.255
[R22-ospf-1-area-0.0.0.0] return
<R22> save
```

Configuration sauvegardée : [configs/R22.cfg](configs/R22.cfg)

</details>

<details>
<summary><b>R24</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R24
[R24] router id 1.1.0.4
[R24] interface Ethernet0/0/0
[R24-Ethernet0/0/0] ip address 1.1.10.1 255.255.255.0
[R24-Ethernet0/0/0] quit
[R24] interface Ethernet0/0/1
[R24-Ethernet0/0/1] ip address 1.1.3.2 255.255.255.0
[R24-Ethernet0/0/1] quit
[R24] interface GigabitEthernet0/0/0
[R24-GigabitEthernet0/0/0] ip address 1.1.4.1 255.255.255.0
[R24-GigabitEthernet0/0/0] quit
[R24] interface GigabitEthernet0/0/1
[R24-GigabitEthernet0/0/1] ip address 1.1.6.1 255.255.255.0
[R24-GigabitEthernet0/0/1] quit
[R24] ospf 1
[R24-ospf-1] area 0.0.0.0
[R24-ospf-1-area-0.0.0.0] network 1.1.3.0 0.0.0.255
[R24-ospf-1-area-0.0.0.0] network 1.1.10.0 0.0.0.255
[R24-ospf-1-area-0.0.0.0] network 1.1.4.0 0.0.0.255
[R24-ospf-1-area-0.0.0.0] network 1.1.6.0 0.0.0.255
[R24-ospf-1-area-0.0.0.0] return
<R24> save
```

Configuration sauvegardée : [configs/R24.cfg](configs/R24.cfg)

</details>

<details>
<summary><b>R23</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R23
[R23] router id 1.1.0.5
[R23] interface Ethernet0/0/0
[R23-Ethernet0/0/0] ip address 1.1.4.2 255.255.255.0
[R23-Ethernet0/0/0] quit
[R23] interface Ethernet0/0/1
[R23-Ethernet0/0/1] ip address 1.1.11.2 255.255.255.0
[R23-Ethernet0/0/1] quit
[R23] interface GigabitEthernet0/0/0
[R23-GigabitEthernet0/0/0] ip address 1.1.5.2 255.255.255.0
[R23-GigabitEthernet0/0/0] quit
[R23] ospf 1
[R23-ospf-1] area 0.0.0.0
[R23-ospf-1-area-0.0.0.0] network 1.1.4.0 0.0.0.255
[R23-ospf-1-area-0.0.0.0] network 1.1.5.0 0.0.0.255
[R23-ospf-1-area-0.0.0.0] network 1.1.11.0 0.0.0.255
[R23-ospf-1-area-0.0.0.0] return
<R23> save
```

Configuration sauvegardée : [configs/R23.cfg](configs/R23.cfg)

</details>


### 5.3 Area 1 · Mahajanga

<details>
<summary><b>R4</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R4
[R4] router id 1.1.2.3
[R4] interface Ethernet0/0/0
[R4-Ethernet0/0/0] ip address 1.2.3.2 255.255.255.0
[R4-Ethernet0/0/0] quit
[R4] interface Ethernet0/0/1
[R4-Ethernet0/0/1] ip address 1.2.4.2 255.255.255.0
[R4-Ethernet0/0/1] quit
[R4] interface GigabitEthernet0/0/0
[R4-GigabitEthernet0/0/0] ip address 1.1.7.1 255.255.255.0
[R4-GigabitEthernet0/0/0] quit
[R4] ospf 1
[R4-ospf-1] area 0.0.0.0
[R4-ospf-1-area-0.0.0.0] network 1.1.7.0 0.0.0.255
[R4-ospf-1-area-0.0.0.0] quit
[R4-ospf-1] area 0.0.0.1
[R4-ospf-1-area-0.0.0.1] network 1.2.3.0 0.0.0.255
[R4-ospf-1-area-0.0.0.1] network 1.2.4.0 0.0.0.255
[R4-ospf-1-area-0.0.0.1] return
<R4> save
```

Configuration sauvegardée : [configs/R4.cfg](configs/R4.cfg)

</details>

<details>
<summary><b>R1</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R1
[R1] router id 1.1.2.1
[R1] interface Ethernet0/0/0
[R1-Ethernet0/0/0] ip address 1.2.2.1 255.255.255.0
[R1-Ethernet0/0/0] quit
[R1] interface Ethernet0/0/1
[R1-Ethernet0/0/1] ip address 1.2.5.1 255.255.255.0
[R1-Ethernet0/0/1] quit
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] ip address 1.2.1.1 255.255.255.0
[R1-GigabitEthernet0/0/0] quit
[R1] ospf 1
[R1-ospf-1] area 0.0.0.1
[R1-ospf-1-area-0.0.0.1] network 1.2.5.0 0.0.0.255
[R1-ospf-1-area-0.0.0.1] network 1.2.2.0 0.0.0.255
[R1-ospf-1-area-0.0.0.1] network 1.2.1.0 0.0.0.255
[R1-ospf-1-area-0.0.0.1] return
<R1> save
```

Configuration sauvegardée : [configs/R1.cfg](configs/R1.cfg)

</details>

<details>
<summary><b>R2</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R2
[R2] router id 1.1.2.2
[R2] interface Ethernet0/0/0
[R2-Ethernet0/0/0] ip address 1.2.2.2 255.255.255.0
[R2-Ethernet0/0/0] quit
[R2] interface Ethernet0/0/1
[R2-Ethernet0/0/1] ip address 1.2.3.1 255.255.255.0
[R2-Ethernet0/0/1] quit
[R2] ospf 1
[R2-ospf-1] area 0.0.0.1
[R2-ospf-1-area-0.0.0.1] network 1.2.2.0 0.0.0.255
[R2-ospf-1-area-0.0.0.1] network 1.2.3.0 0.0.0.255
[R2-ospf-1-area-0.0.0.1] return
<R2> save
```

Configuration sauvegardée : [configs/R2.cfg](configs/R2.cfg)

</details>

<details>
<summary><b>R3</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R3
[R3] router id 1.1.2.4
[R3] interface Ethernet0/0/0
[R3-Ethernet0/0/0] ip address 1.2.5.2 255.255.255.0
[R3-Ethernet0/0/0] quit
[R3] interface Ethernet0/0/1
[R3-Ethernet0/0/1] ip address 1.2.4.1 255.255.255.0
[R3-Ethernet0/0/1] quit
[R3] ospf 1
[R3-ospf-1] area 0.0.0.1
[R3-ospf-1-area-0.0.0.1] network 1.2.4.0 0.0.0.255
[R3-ospf-1-area-0.0.0.1] network 1.2.5.0 0.0.0.255
[R3-ospf-1-area-0.0.0.1] return
<R3> save
```

Configuration sauvegardée : [configs/R3.cfg](configs/R3.cfg)

</details>


### 5.4 Area 2 · Antsiranana

<details>
<summary><b>R7</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R7
[R7] router id 1.1.3.3
[R7] interface Ethernet0/0/0
[R7-Ethernet0/0/0] ip address 1.3.3.2 255.255.255.0
[R7-Ethernet0/0/0] quit
[R7] interface Ethernet0/0/1
[R7-Ethernet0/0/1] ip address 1.3.4.1 255.255.255.0
[R7-Ethernet0/0/1] quit
[R7] interface GigabitEthernet0/0/0
[R7-GigabitEthernet0/0/0] ip address 1.1.8.1 255.255.255.0
[R7-GigabitEthernet0/0/0] quit
[R7] ospf 1
[R7-ospf-1] area 0.0.0.0
[R7-ospf-1-area-0.0.0.0] network 1.1.8.0 0.0.0.255
[R7-ospf-1-area-0.0.0.0] quit
[R7-ospf-1] area 0.0.0.2
[R7-ospf-1-area-0.0.0.2] network 1.3.4.0 0.0.0.255
[R7-ospf-1-area-0.0.0.2] network 1.3.3.0 0.0.0.255
[R7-ospf-1-area-0.0.0.2] return
<R7> save
```

Configuration sauvegardée : [configs/R7.cfg](configs/R7.cfg)

</details>

<details>
<summary><b>R8</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R8
[R8] router id 1.1.3.2
[R8] interface Ethernet0/0/0
[R8-Ethernet0/0/0] ip address 1.3.2.2 255.255.255.0
[R8-Ethernet0/0/0] quit
[R8] interface Ethernet0/0/1
[R8-Ethernet0/0/1] ip address 1.3.3.1 255.255.255.0
[R8-Ethernet0/0/1] quit
[R8] interface GigabitEthernet0/0/0
[R8-GigabitEthernet0/0/0] ip address 1.3.1.1 255.255.255.0
[R8-GigabitEthernet0/0/0] quit
[R8] ospf 1
[R8-ospf-1] area 0.0.0.2
[R8-ospf-1-area-0.0.0.2] network 1.3.2.0 0.0.0.255
[R8-ospf-1-area-0.0.0.2] network 1.3.1.0 0.0.0.255
[R8-ospf-1-area-0.0.0.2] network 1.3.3.0 0.0.0.255
[R8-ospf-1-area-0.0.0.2] return
<R8> save
```

Configuration sauvegardée : [configs/R8.cfg](configs/R8.cfg)

</details>

<details>
<summary><b>R5</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R5
[R5] router id 1.1.3.1
[R5] interface Ethernet0/0/0
[R5-Ethernet0/0/0] ip address 1.3.5.1 255.255.255.0
[R5-Ethernet0/0/0] quit
[R5] interface Ethernet0/0/1
[R5-Ethernet0/0/1] ip address 1.3.2.1 255.255.255.0
[R5-Ethernet0/0/1] quit
[R5] ospf 1
[R5-ospf-1] area 0.0.0.2
[R5-ospf-1-area-0.0.0.2] network 1.3.5.0 0.0.0.255
[R5-ospf-1-area-0.0.0.2] network 1.3.2.0 0.0.0.255
[R5-ospf-1-area-0.0.0.2] return
<R5> save
```

Configuration sauvegardée : [configs/R5.cfg](configs/R5.cfg)

</details>

<details>
<summary><b>R6</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R6
[R6] router id 1.1.3.4
[R6] interface Ethernet0/0/0
[R6-Ethernet0/0/0] ip address 1.3.5.2 255.255.255.0
[R6-Ethernet0/0/0] quit
[R6] interface Ethernet0/0/1
[R6-Ethernet0/0/1] ip address 1.3.4.2 255.255.255.0
[R6-Ethernet0/0/1] quit
[R6] ospf 1
[R6-ospf-1] area 0.0.0.2
[R6-ospf-1-area-0.0.0.2] network 1.3.4.0 0.0.0.255
[R6-ospf-1-area-0.0.0.2] network 1.3.5.0 0.0.0.255
[R6-ospf-1-area-0.0.0.2] return
<R6> save
```

Configuration sauvegardée : [configs/R6.cfg](configs/R6.cfg)

</details>


### 5.5 Area 3 · Toamasina

<details>
<summary><b>R11</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R11
[R11] router id 1.1.4.4
[R11] interface Ethernet0/0/0
[R11-Ethernet0/0/0] ip address 1.4.5.2 255.255.255.0
[R11-Ethernet0/0/0] quit
[R11] interface Ethernet0/0/1
[R11-Ethernet0/0/1] ip address 1.4.4.1 255.255.255.0
[R11-Ethernet0/0/1] quit
[R11] interface GigabitEthernet0/0/0
[R11-GigabitEthernet0/0/0] ip address 1.1.9.2 255.255.255.0
[R11-GigabitEthernet0/0/0] quit
[R11] ospf 1
[R11-ospf-1] area 0.0.0.0
[R11-ospf-1-area-0.0.0.0] network 1.1.9.0 0.0.0.255
[R11-ospf-1-area-0.0.0.0] quit
[R11-ospf-1] area 0.0.0.3
[R11-ospf-1-area-0.0.0.3] network 1.4.5.0 0.0.0.255
[R11-ospf-1-area-0.0.0.3] network 1.4.4.0 0.0.0.255
[R11-ospf-1-area-0.0.0.3] return
<R11> save
```

Configuration sauvegardée : [configs/R11.cfg](configs/R11.cfg)

</details>

<details>
<summary><b>R10</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R10
[R10] router id 1.1.4.2
[R10] interface Ethernet0/0/0
[R10-Ethernet0/0/0] ip address 1.4.2.2 255.255.255.0
[R10-Ethernet0/0/0] quit
[R10] interface Ethernet0/0/1
[R10-Ethernet0/0/1] ip address 1.4.3.1 255.255.255.0
[R10-Ethernet0/0/1] quit
[R10] interface GigabitEthernet0/0/0
[R10-GigabitEthernet0/0/0] ip address 1.4.1.1 255.255.255.0
[R10-GigabitEthernet0/0/0] quit
[R10] ospf 1
[R10-ospf-1] area 0.0.0.3
[R10-ospf-1-area-0.0.0.3] network 1.4.2.0 0.0.0.255
[R10-ospf-1-area-0.0.0.3] network 1.4.3.0 0.0.0.255
[R10-ospf-1-area-0.0.0.3] network 1.4.1.0 0.0.0.255
[R10-ospf-1-area-0.0.0.3] return
<R10> save
```

Configuration sauvegardée : [configs/R10.cfg](configs/R10.cfg)

</details>

<details>
<summary><b>R9</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R9
[R9] router id 1.1.4.1
[R9] interface Ethernet0/0/0
[R9-Ethernet0/0/0] ip address 1.4.2.1 255.255.255.0
[R9-Ethernet0/0/0] quit
[R9] interface Ethernet0/0/1
[R9-Ethernet0/0/1] ip address 1.4.5.1 255.255.255.0
[R9-Ethernet0/0/1] quit
[R9] ospf 1
[R9-ospf-1] area 0.0.0.3
[R9-ospf-1-area-0.0.0.3] network 1.4.5.0 0.0.0.255
[R9-ospf-1-area-0.0.0.3] network 1.4.2.0 0.0.0.255
[R9-ospf-1-area-0.0.0.3] return
<R9> save
```

Configuration sauvegardée : [configs/R9.cfg](configs/R9.cfg)

</details>

<details>
<summary><b>R12</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R12
[R12] router id 1.1.4.3
[R12] interface Ethernet0/0/0
[R12-Ethernet0/0/0] ip address 1.4.3.2 255.255.255.0
[R12-Ethernet0/0/0] quit
[R12] interface Ethernet0/0/1
[R12-Ethernet0/0/1] ip address 1.4.4.2 255.255.255.0
[R12-Ethernet0/0/1] quit
[R12] ospf 1
[R12-ospf-1] area 0.0.0.3
[R12-ospf-1-area-0.0.0.3] network 1.4.3.0 0.0.0.255
[R12-ospf-1-area-0.0.0.3] network 1.4.4.0 0.0.0.255
[R12-ospf-1-area-0.0.0.3] return
<R12> save
```

Configuration sauvegardée : [configs/R12.cfg](configs/R12.cfg)

</details>


### 5.6 Area 4 · Fianarantsoa (ABR R17 ajouté en dernier)

Au départ, R17 avait ses adresses mais **pas de configuration OSPF** : l'area 4 était coupée du reste du pays (voir l'[analyse](#72-area-4-isolée-puis-réparée)). La configuration de R17 ci-dessous est la correction appliquée.

<details>
<summary><b>R17</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R17
[R17] interface Ethernet0/0/0
[R17-Ethernet0/0/0] ip address 1.1.10.2 255.255.255.0
[R17-Ethernet0/0/0] quit
[R17] interface Ethernet0/0/1
[R17-Ethernet0/0/1] ip address 1.5.2.1 255.255.255.0
[R17-Ethernet0/0/1] quit
[R17] interface GigabitEthernet0/0/0
[R17-GigabitEthernet0/0/0] ip address 1.5.5.1 255.255.255.0
[R17-GigabitEthernet0/0/0] quit
[R17] ospf 1 router-id 1.1.5.1
[R17-ospf-1] area 0.0.0.0
[R17-ospf-1-area-0.0.0.0] network 1.1.10.0 0.0.0.255
[R17-ospf-1-area-0.0.0.0] quit
[R17-ospf-1] area 0.0.0.4
[R17-ospf-1-area-0.0.0.4] network 1.5.2.0 0.0.0.255
[R17-ospf-1-area-0.0.0.4] network 1.5.5.0 0.0.0.255
[R17-ospf-1-area-0.0.0.4] return
<R17> save
```

Configuration sauvegardée : [configs/R17.cfg](configs/R17.cfg)

</details>

<details>
<summary><b>R18</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R18
[R18] router id 1.1.5.2
[R18] interface Ethernet0/0/0
[R18-Ethernet0/0/0] ip address 1.5.2.2 255.255.255.0
[R18-Ethernet0/0/0] quit
[R18] interface Ethernet0/0/1
[R18-Ethernet0/0/1] ip address 1.5.3.1 255.255.255.0
[R18-Ethernet0/0/1] quit
[R18] ospf 1
[R18-ospf-1] area 0.0.0.4
[R18-ospf-1-area-0.0.0.4] network 1.5.2.0 0.0.0.255
[R18-ospf-1-area-0.0.0.4] network 1.5.3.0 0.0.0.255
[R18-ospf-1-area-0.0.0.4] return
<R18> save
```

Configuration sauvegardée : [configs/R18.cfg](configs/R18.cfg)

</details>

<details>
<summary><b>R19</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R19
[R19] router id 1.1.5.4
[R19] interface Ethernet0/0/0
[R19-Ethernet0/0/0] ip address 1.5.5.2 255.255.255.0
[R19-Ethernet0/0/0] quit
[R19] interface Ethernet0/0/1
[R19-Ethernet0/0/1] ip address 1.5.4.1 255.255.255.0
[R19-Ethernet0/0/1] quit
[R19] ospf 1
[R19-ospf-1] area 0.0.0.4
[R19-ospf-1-area-0.0.0.4] network 1.5.4.0 0.0.0.255
[R19-ospf-1-area-0.0.0.4] network 1.5.5.0 0.0.0.255
[R19-ospf-1-area-0.0.0.4] return
<R19> save
```

Configuration sauvegardée : [configs/R19.cfg](configs/R19.cfg)

</details>

<details>
<summary><b>R20</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R20
[R20] router id 1.1.5.3
[R20] interface Ethernet0/0/0
[R20-Ethernet0/0/0] ip address 1.5.3.2 255.255.255.0
[R20-Ethernet0/0/0] quit
[R20] interface Ethernet0/0/1
[R20-Ethernet0/0/1] ip address 1.5.4.2 255.255.255.0
[R20-Ethernet0/0/1] quit
[R20] interface GigabitEthernet0/0/0
[R20-GigabitEthernet0/0/0] ip address 1.5.1.1 255.255.255.0
[R20-GigabitEthernet0/0/0] quit
[R20] ospf 1
[R20-ospf-1] area 0.0.0.4
[R20-ospf-1-area-0.0.0.4] network 1.5.3.0 0.0.0.255
[R20-ospf-1-area-0.0.0.4] network 1.5.1.0 0.0.0.255
[R20-ospf-1-area-0.0.0.4] network 1.5.4.0 0.0.0.255
[R20-ospf-1-area-0.0.0.4] return
<R20> save
```

Configuration sauvegardée : [configs/R20.cfg](configs/R20.cfg)

</details>


### 5.7 Area 5 · Toliara

<details>
<summary><b>R14</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R14
[R14] router id 1.1.6.2
[R14] interface Ethernet0/0/0
[R14-Ethernet0/0/0] ip address 1.1.11.1 255.255.255.0
[R14-Ethernet0/0/0] quit
[R14] interface Ethernet0/0/1
[R14-Ethernet0/0/1] ip address 1.6.2.2 255.255.255.0
[R14-Ethernet0/0/1] quit
[R14] interface GigabitEthernet0/0/0
[R14-GigabitEthernet0/0/0] ip address 1.6.3.1 255.255.255.0
[R14-GigabitEthernet0/0/0] quit
[R14] ospf 1
[R14-ospf-1] area 0.0.0.0
[R14-ospf-1-area-0.0.0.0] network 1.1.11.0 0.0.0.255
[R14-ospf-1-area-0.0.0.0] quit
[R14-ospf-1] area 0.0.0.5
[R14-ospf-1-area-0.0.0.5] network 1.6.2.0 0.0.0.255
[R14-ospf-1-area-0.0.0.5] network 1.6.3.0 0.0.0.255
[R14-ospf-1-area-0.0.0.5] return
<R14> save
```

Configuration sauvegardée : [configs/R14.cfg](configs/R14.cfg)

</details>

<details>
<summary><b>R16</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R16
[R16] router id 1.1.6.3
[R16] interface Ethernet0/0/0
[R16-Ethernet0/0/0] ip address 1.6.3.2 255.255.255.0
[R16-Ethernet0/0/0] quit
[R16] interface Ethernet0/0/1
[R16-Ethernet0/0/1] ip address 1.6.4.2 255.255.255.0
[R16-Ethernet0/0/1] quit
[R16] interface GigabitEthernet0/0/0
[R16-GigabitEthernet0/0/0] ip address 1.6.1.1 255.255.255.0
[R16-GigabitEthernet0/0/0] quit
[R16] ospf 1
[R16-ospf-1] area 0.0.0.5
[R16-ospf-1-area-0.0.0.5] network 1.6.3.0 0.0.0.255
[R16-ospf-1-area-0.0.0.5] network 1.6.1.0 0.0.0.255
[R16-ospf-1-area-0.0.0.5] network 1.6.4.0 0.0.0.255
[R16-ospf-1-area-0.0.0.5] return
<R16> save
```

Configuration sauvegardée : [configs/R16.cfg](configs/R16.cfg)

</details>

<details>
<summary><b>R13</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R13
[R13] router id 1.1.6.1
[R13] interface Ethernet0/0/0
[R13-Ethernet0/0/0] ip address 1.6.2.1 255.255.255.0
[R13-Ethernet0/0/0] quit
[R13] interface Ethernet0/0/1
[R13-Ethernet0/0/1] ip address 1.6.5.1 255.255.255.0
[R13-Ethernet0/0/1] quit
[R13] ospf 1
[R13-ospf-1] area 0.0.0.5
[R13-ospf-1-area-0.0.0.5] network 1.6.5.0 0.0.0.255
[R13-ospf-1-area-0.0.0.5] network 1.6.2.0 0.0.0.255
[R13-ospf-1-area-0.0.0.5] return
<R13> save
```

Configuration sauvegardée : [configs/R13.cfg](configs/R13.cfg)

</details>

<details>
<summary><b>R15</b></summary>

```text
<Huawei> system-view
[Huawei] sysname R15
[R15] router id 1.1.6.4
[R15] interface Ethernet0/0/0
[R15-Ethernet0/0/0] ip address 1.6.5.2 255.255.255.0
[R15-Ethernet0/0/0] quit
[R15] interface Ethernet0/0/1
[R15-Ethernet0/0/1] ip address 1.6.4.1 255.255.255.0
[R15-Ethernet0/0/1] quit
[R15] ospf 1
[R15-ospf-1] area 0.0.0.5
[R15-ospf-1-area-0.0.0.5] network 1.6.4.0 0.0.0.255
[R15-ospf-1-area-0.0.0.5] network 1.6.5.0 0.0.0.255
[R15-ospf-1-area-0.0.0.5] return
<R15> save
```

Configuration sauvegardée : [configs/R15.cfg](configs/R15.cfg)

</details>


### 5.8 Les PC

Double-clic sur chaque PC → **Basic Config** → IPv4 **Static** → adresse, masque `255.255.255.0`, passerelle `.1` du LAN (voir le tableau 4.2) → **Apply**. Les switches S5700 n'ont besoin d'aucune configuration.

## 6. Vérification

> **Captures manquantes, en toute transparence** : le guide prévoyait trois captures « avant correction » (P2-02 : ping de PC1 vers PC4 en échec, P2-03 : R24 sans voisin vers R17, P2-04 : saisie de la configuration de R17). Elles **n'ont pas été faites** : la configuration de R17 a été appliquée avant la séance de captures. La panne de l'area 4 et sa correction sont donc décrites dans l'[analyse](#72-area-4-isolée-puis-réparée), et les captures commencent directement avec l'état corrigé (P2-05).

### P2-01 · Topologie

**Où / commande** : vue complète dans eNSP, équipements démarrés.

![P2-01 Topologie](captures/P2-01-topologie.png)

Les 25 routeurs, le backbone circulaire au centre et les 5 régions carrées autour, chacune avec son nom de ville, son numéro d'area, les Router ID et les ABR repérés. Les étiquettes vertes donnent l'adressage de chaque lien.

### P2-05 · Voisins de R17 après correction

**Où / commande** : sur R17, `display ospf peer brief`

![P2-05 Voisins de R17](captures/P2-05-voisins-R17.png)

R17 (Router ID 1.1.5.1) a **3 voisins Full** : 1.1.0.4 (R24) dans l'**area 0.0.0.0** sur Ethernet0/0/0, puis 1.1.5.2 (R18) et 1.1.5.4 (R19) dans l'**area 0.0.0.4**. R17 a donc bien une patte dans chaque area : c'est un ABR qui fonctionne.

### P2-06 · Ping de PC1 vers PC4 après correction

**Où / commande** : sur PC1, `ping 1.5.1.2`

![P2-06 Ping vers l'area 4](captures/P2-06-ping-apres.png)

5 réponses sur 5 de PC4, situé dans l'area 4 à l'autre bout du pays. Le `ttl=119` (128 − 9) montre que les paquets traversent **9 routeurs**. L'area 4, isolée tant que R17 n'avait pas OSPF, est maintenant joignable.

### P2-07 · Voisins et DR/BDR de R21 (backbone)

**Où / commande** : sur R21, `display ospf peer`

![P2-07 Voisins de R21](captures/P2-07-backbone-R21.png)

R21 a trois voisins **Full** dans l'area 0 : 1.1.2.3 (R4, l'ABR de l'area 1), 1.1.0.2 (R25) et 1.1.0.5 (R23). Chaque lien Ethernet a son DR et son BDR : sur chaque segment, le DR est le routeur au **plus grand Router ID** (R4 1.1.2.3, R25 1.1.0.2 et R23 1.1.0.5 sont DR face à R21 1.1.0.1, qui est BDR), ce qui confirme la règle d'élection à priorité égale.

### P2-08 · R4 est bien un ABR

**Où / commande** : sur R4, `display ospf brief`

![P2-08 R4 ABR](captures/P2-08-abr-R4.png)

`Border Router: AREA` et `Area Count: 2` : R4 participe à l'**area 0.0.0.0** (GE0/0/0, 1.1.7.1) et à l'**area 0.0.0.1** (Ethernet0/0/0 et 0/0/1). On lit aussi la préférence OSPF (10) et ASE (150), les timers Hello 10 s / Dead 40 s, et un **coût de 1** sur toutes les interfaces, Ethernet comme GE (référence 100 Mbit/s).

### P2-09 · Liste des ABR vue du backbone

**Où / commande** : sur R21, `display ospf abr-asbr`

![P2-09 Liste des ABR](captures/P2-09-liste-abr.png)

Les **5 ABR** sont connus : 1.1.2.3 (R4), 1.1.3.3 (R7), 1.1.4.4 (R11), 1.1.5.1 (R17) et 1.1.6.2 (R14), avec leur coût et leur next-hop depuis R21. La présence de 1.1.5.1 prouve que l'ABR de l'area 4 est désormais actif.

### P2-10 · Table OSPF complète de R1 (2 parties)

**Où / commande** : sur R1, `display ip routing-table protocol ospf` (console réglée avec `user-interface console 0` puis `screen-length 0` pour éviter la pagination, puis remise par défaut)

![P2-10 Routes OSPF de R1, partie a](captures/P2-10-routes-R1-a.png)

![P2-10 Routes OSPF de R1, partie b](captures/P2-10-routes-R1-b.png)

R1 apprend **33 destinations et 64 routes** par OSPF (`Pre 10`), qui couvrent le backbone (1.1.x) et toutes les régions (1.3.x à 1.6.x). Presque chaque destination a **deux next-hops de même coût**, 1.2.2.2 (R2) et 1.2.5.2 (R3) : OSPF fait de l'**ECMP** automatiquement dans l'anneau de l'area 1. Seuls 1.2.3.0 et 1.2.4.0, voisins directs de R2 et R3, ont un chemin unique.

### P2-11 · LSDB de R1 et LSA de type 3

**Où / commande** : sur R1, `display ospf lsdb`

![P2-11 LSDB de R1](captures/P2-11-lsdb-R1.png)

La LSDB de R1 ne contient que l'**area 0.0.0.1** : 4 LSA `Router` (type 1, une par routeur de l'area), 4 LSA `Network` (type 2, une par segment, générée par son DR), et **31 LSA `Sum-Net` (type 3)**, toutes annoncées par **1.1.2.3, l'ABR R4**. R1 ne connaît donc pas la topologie détaillée des autres areas, seulement leurs réseaux résumés par l'ABR : c'est l'intérêt du multi-area.

### P2-12 · Ping de PC1 vers toutes les régions (2 parties)

**Où / commande** : sur PC1, `ping 1.3.1.2`, `ping 1.4.1.2`, `ping 1.5.1.2`, `ping 1.6.1.2`

![P2-12 Pings, partie a](captures/P2-12-ping-tous-a.png)

![P2-12 Pings, partie b](captures/P2-12-ping-tous-b.png)

Les 4 autres régions répondent. Le premier paquet perdu vers 1.3.1.2 et 1.5.1.2 correspond à la résolution ARP du premier échange, pas à un problème de routage. Les TTL (121 ou 119) montrent que les paquets traversent 7 à 9 routeurs.

### P2-13 · Chemin vers l'area 2 avant la panne

**Où / commande** : sur PC1, `tracert 1.3.1.2`

![P2-13 Tracert avant la panne](captures/P2-13-tracert-avant.png)

Chemin : 1.2.1.1 (R1) → 1.2.2.2 (R2) → 1.2.3.2 (R4, ABR) → 1.1.7.2 (R21) → **1.1.1.2 (R25)** → 1.1.8.1 (R7, ABR) → 1.3.3.1 (R8) → 1.3.1.2 (PC2). Dans le backbone, le trafic emprunte le lien direct **R21 → R25**, le plus court.

### P2-14 · Panne : coupure du lien R21-R25

**Où / commande** : sur R21, `system-view`, `interface Ethernet0/0/1`, `shutdown`

![P2-14 Panne du lien R21-R25](captures/P2-14-panne.png)

L'interface passe *down*, et OSPF réagit immédiatement : `NBR_CHG_DOWN` pour le voisin 1.1.0.2 (R25), événement `KillNbr`, raison `Physical Interface State Change`. Un seul `shutdown` suffit : contrairement au statique, chaque routeur informe tout le domaine du changement par de nouvelles LSA.

### P2-15 · Convergence vue de R21

**Où / commande** : sur R21, `display ospf peer brief` puis `display ip routing-table 1.3.1.0`

![P2-15 Convergence sur R21](captures/P2-15-convergence-R21.png)

R25 (1.1.0.2) a disparu des voisins : il ne reste que R4 et R23. La route vers 1.3.1.0 passe maintenant par **1.1.5.2 (R23)** avec un **coût de 7**, contre 4 avant la panne par R25. OSPF a recalculé le chemin tout seul.

### P2-16 · Chemin de secours après la panne

**Où / commande** : sur R1, `tracert -m 15 1.3.1.2` (le tracert du PC est limité à 8 sauts, insuffisant pour ce chemin de 10 sauts)

![P2-16 Tracert après la panne](captures/P2-16-tracert-apres.png)

Nouveau chemin : 1.2.5.2 (R3) → 1.2.3.2 (R4) → 1.1.7.2 (R21) → **1.1.5.2 (R23) → 1.1.4.1 (R24) → 1.1.3.1 (R22) → 1.1.2.1 (R25)** → 1.1.8.1 (R7) → 1.3.3.1 (R8) → **1.3.1.2 (PC2)** au 10e saut. Le trafic fait le tour de l'anneau du backbone par l'autre côté, sans aucune intervention manuelle.

### P2-17 · Rétablissement du lien

**Où / commande** : sur R21, `undo shutdown`, puis `display ospf peer brief`

![P2-17 Rétablissement](captures/P2-17-retablissement.png)

Les logs montrent l'adjacence avec 1.1.1.2 (R25) qui repasse par **Exchange → Loading → Full**. R21 retrouve ses 3 voisins Full, et le trafic reprend le chemin direct. La configuration a été sauvegardée sans le `shutdown` du test.

## 7. Analyse

### 7.1 Pourquoi le statique a été abandonné

Voir la [section 2](#2-pourquoi-le-statique-a-été-abandonné) : environ 700 routes selon l'estimation initiale (834 au calcul exact) contre 66 déclarations `network` en OSPF, et aucune tolérance aux pannes distantes en statique. Le projet 1 a montré qu'une route flottante ne bascule que si l'interface locale tombe ; ici, la panne du lien R21-R25 a été contournée par des routeurs (R1, R3, R4) situés à plusieurs sauts de la coupure.

### 7.2 Area 4 isolée, puis réparée

```mermaid
flowchart LR
    subgraph AVANT["Avant : R17 sans OSPF"]
      direction LR
      B1["Backbone R24"] -.-|"pas d'adjacence<br/>sur 1.1.10.0"| X17["R17<br/>adresses seulement"]
      X17 -.- A4a["R18, R19, R20<br/>area 4 seule"]
    end
    subgraph APRES["Après : R17 en ABR"]
      direction LR
      B2["Backbone R24"] ---|"Full, area 0"| O17["R17 ABR<br/>1.1.5.1"]
      O17 ---|"Full, area 4"| A4b["R18, R19, R20"]
    end
    AVANT -->|"ospf 1 router-id 1.1.5.1<br/>area 0 + area 4"| APRES
```

- **Le symptôme** : R17 avait ses adresses IP, mais aucun processus OSPF. R18, R19 et R20 formaient bien une area 4 entre eux, mais sans aucun lien vers l'area 0. Une area non backbone ne peut recevoir les réseaux des autres areas **que par un ABR relié à l'area 0** : l'area 4 (et PC4) était donc injoignable depuis le reste du pays, et inversement.
- **Le diagnostic** : R24 n'avait pas de voisin sur Ethernet0/0/0 (lien 1.1.10.0), et 1.1.5.1 n'apparaissait pas dans `display ospf abr-asbr`.
- **La correction** : configurer OSPF sur R17 avec deux areas, `area 0.0.0.0` pour 1.1.10.0/24 et `area 0.0.0.4` pour 1.5.2.0/24 et 1.5.5.0/24 (voir [section 5.6](#56-area-4--fianarantsoa-abr-r17-ajouté-en-dernier)).
- **La preuve** : P2-05 (3 voisins Full dans deux areas), P2-06 (ping de PC1 vers PC4), P2-09 (1.1.5.1 dans la liste des ABR). Dans la LSDB de R1 (P2-11), les LSA `Sum-Net` de l'area 4 (1.5.x.0, 1.1.10.0) ont un âge d'environ 60 secondes, bien plus récent que les autres : elles venaient d'être annoncées.

### 7.3 Rôle des ABR

- Chaque ABR a une interface dans l'area 0 et deux dans son area régionale (P2-08 pour R4).
- Il garde **une LSDB par area** et annonce chaque réseau d'une area dans l'autre sous forme de **LSA de type 3** (`Sum-Net`).
- Un routeur interne comme R1 ne voit que les LSA de type 1 et 2 de sa propre area, plus des LSA de type 3 (P2-11). Si un lien tombe dans une autre région, seuls les routeurs de cette région relancent un calcul SPF complet ; les autres reçoivent simplement une LSA de type 3 mise à jour.
- Résultat : LSDB plus petites, calculs SPF plus légers et pannes mieux contenues, ce qui compte avec 25 routeurs dans un simulateur.

### 7.4 Convergence après la coupure du lien R21-R25

```mermaid
flowchart LR
    R4["R4 (ABR area 1)"] --> R21["R21"]
    R21 ==>|"avant : coût 4 jusqu'à 1.3.1.0"| R25["R25"]
    R21 -.->|"après"| R23["R23"]
    R23 -.-> R24["R24"]
    R24 -.-> R22["R22"]
    R22 -.-> R25
    R25 --> R7["R7 (ABR area 2)"]
    R7 --> R8["R8"]
    R8 --> PC2["PC2 1.3.1.2"]
```

| | Avant la panne | Après la panne |
| --- | --- | --- |
| Chemin dans le backbone | R21 → R25 | R21 → **R23 → R24 → R22** → R25 |
| Coût de R21 vers 1.3.1.0 | 4 | **7** (P2-15) |
| Nombre de sauts de R1 vers PC2 | 7 | 10 (P2-16) |
| Intervention manuelle | — | **aucune** |

Déroulement : R21 détecte la perte de son interface et supprime l'adjacence avec R25 sur-le-champ (P2-14). Les deux routeurs génèrent de nouvelles LSA de type 1 sans ce lien, qui sont inondées dans l'area 0. Chaque routeur du backbone relance SPF ; les ABR mettent à jour leurs LSA de type 3 pour les autres areas. Les routes passent alors par l'autre côté de l'anneau. Si l'interface était restée *up* (panne invisible au niveau physique), le voisin aurait été déclaré mort à l'expiration du **Dead timer (40 s)**.

### 7.5 Autres observations

- **ECMP automatique** : dans chaque anneau régional, OSPF installe deux chemins de même coût (P2-10). Cela explique que le tracert de PC1 (P2-13) passe par R2 et celui de R1 (P2-16) par R3.
- **Coût identique partout** : avec la référence de 100 Mbit/s, Ethernet et GigabitEthernet coûtent 1 (P2-08). Le chemin choisi est donc celui qui a le moins de sauts. Pour favoriser les liens GE, il faudrait `bandwidth-reference 1000` (ou plus) sur tous les routeurs.
- **Adresse de réponse dans un tracert** : au saut 2 de P2-16, R4 répond avec 1.2.3.2 alors que le paquet est arrivé par R3. Le routeur répond avec l'adresse de l'interface par laquelle il renvoie le message ICMP, et le retour vers R1 peut passer par R2 (ECMP).
- **Pistes d'amélioration** : `silent-interface` vers les LAN des PC, résumé des routes sur les ABR (`abr-summary 1.2.0.0 255.255.0.0` pour l'area 1), authentification OSPF, et Router ID sur des LoopBack dédiées.

## 8. Fichiers du projet

| Dossier | Contenu |
| --- | --- |
| [`configs/`](configs/) | `R1.cfg` à `R25.cfg` : configurations sauvegardées des 25 routeurs (mots de passe retirés). Les switches S5700 n'ont pas de configuration sauvegardée |
| [`captures/`](captures/) | Les 16 captures `P2-*.png` (P2-02 à P2-04 non réalisées) |
| [`lab/`](lab/) | Le lab eNSP complet : `Madagascar.topo` et un dossier par équipement (`flash.efz`) |

## 9. Références Huawei

- [OSPF Configuration Commands — AR2200 V200R009](https://support.huawei.com/enterprise/en/doc/EDOC1000174046/753f0155/ospf-configuration-commands)
- [OSPF Configuration Commands — NetEngine AR V300R021 (`display ospf abr-asbr`, `display ospf brief`…)](https://support.huawei.com/enterprise/en/doc/EDOC1100203224/753f0155/ospf-configuration-commands)
- [Understanding OSPF (areas, ABR, LSA) — Huawei](https://support.huawei.com/enterprise/en/doc/EDOC1100282196/c1083833/understanding-ospf)
- [What Is OSPF? — Huawei Info-Finder](https://info.support.huawei.com/info-finder/encyclopedia/en/OSPF.html)
- [IP Routing Basic Configuration Commands (`display ip routing-table`) — AR V200R009](https://support.huawei.com/enterprise/my/doc/EDOC1000174086/88f1fc79/ip-routing-basic-configuration-commands)
