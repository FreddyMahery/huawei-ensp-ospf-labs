# 03 · OSPF : la théorie à connaître

> **Objectif** : comprendre comment OSPF construit ses routes (LSA, LSDB, SPF), comment les routeurs deviennent voisins, comment sont élus le Router ID et le DR/BDR, et le rôle des areas, des ABR et des ASBR.

[← 02 · Routage statique](02-routage-statique.md) · [Retour au README](../README.md) · [04 · Configuration et vérification OSPF →](04-ospf-configuration-verification.md)

## 1. Routage dynamique : pourquoi ?

Avec le routage statique, tout s'écrit à la main et rien ne se corrige seul quand un lien tombe. Avec le **routage dynamique**, les routeurs échangent des informations et recalculent eux-mêmes les meilleurs chemins.

| Famille | Principe | Exemples |
| --- | --- | --- |
| **État de liens** (*link-state*) | Chaque routeur connaît la **carte complète** de son area et calcule lui-même le plus court chemin | **OSPF**, IS-IS |
| **Vecteur de distance** | Chaque routeur ne connaît que la distance et la direction annoncées par ses voisins | RIP |

EIGRP est propriétaire Cisco et n'existe pas sur Huawei. Sur Huawei on utilise OSPF (le plus courant), IS-IS, RIP et BGP.

## 2. OSPF en une phrase

**OSPF** (*Open Shortest Path First*) est un protocole ouvert (RFC 2328), à état de liens, qui calcule le plus court chemin avec l'algorithme **SPF de Dijkstra**, en utilisant le **coût** comme métrique.

```mermaid
flowchart LR
    A["1. Découvrir les voisins<br/>(paquets Hello)"] --> B["2. Échanger les LSA<br/>(descriptions de liens)"]
    B --> C["3. Construire la LSDB<br/>(même carte dans toute l'area)"]
    C --> D["4. Lancer SPF (Dijkstra)<br/>arbre des plus courts chemins"]
    D --> E["5. Remplir la table de routage<br/>(routes OSPF, préférence 10)"]
```

## 3. Vocabulaire clé : LSA, LSDB, SPF

| Terme | Signification |
| --- | --- |
| **LSA** (*Link State Advertisement*) | Une « fiche » qui décrit un routeur, un lien ou un réseau (interfaces, coûts). C'est le contenu échangé entre routeurs. |
| **LSDB** (*Link State DataBase*) | La base qui stocke toutes les LSA reçues. Tous les routeurs d'une même area ont **la même** LSDB. |
| **SPF** | Algorithme qui transforme la LSDB en arbre des plus courts chemins, avec le routeur lui-même comme racine. |
| **Router ID** | Identifiant unique du routeur dans OSPF, au format d'une adresse IPv4 (ex. `1.1.0.1`). |
| **Area** | Groupe de routeurs qui partagent la même LSDB. |
| **Voisin / adjacence** | Deux routeurs qui se voient (voisins), puis qui synchronisent leur LSDB (adjacence, état `Full`). |

## 4. Les paquets OSPF

| Type | Nom | Rôle |
| --- | --- | --- |
| 1 | **Hello** | Découvrir et garder les voisins, élire DR/BDR. Toutes les 10 s sur Ethernet (multicast 224.0.0.5) |
| 2 | DD (*Database Description*) | Résumé de la LSDB |
| 3 | LSR (*Link State Request*) | Demander une LSA manquante |
| 4 | LSU (*Link State Update*) | Envoyer des LSA |
| 5 | LSAck | Accuser réception |

Pour devenir voisins, deux routeurs doivent avoir dans leurs Hello : la **même area**, le **même masque** (sur un réseau broadcast), les **mêmes timers** Hello/Dead (10 s / 40 s par défaut sur Ethernet), la même authentification, et des **Router ID différents**.

## 5. Les états d'un voisin

```mermaid
stateDiagram-v2
    [*] --> Down
    Down --> Init: Hello reçu
    Init --> TwoWay: je me vois dans son Hello
    TwoWay --> ExStart: on doit devenir adjacents
    ExStart --> Exchange: maître et esclave choisis
    Exchange --> Loading: DD échangés, LSR et LSU
    Loading --> Full: LSDB synchronisées
    TwoWay --> TwoWay: DROther avec DROther
```

- L'état normal entre un routeur et son DR ou son BDR est **Full**.
- Entre deux DROther, l'état **2-Way** est normal : ce n'est pas une panne.
- Le passage *Exchange → Loading → Full* est visible dans les logs de la capture [P2-17](../projets/02-madagascar-ospf-multiarea/README.md#p2-17--rétablissement-du-lien) du projet 2.

## 6. Élection du Router ID

```mermaid
flowchart TD
    A{"router-id configuré<br/>à la main ?"} -->|"Oui"| R1["On prend celui-là<br/>ospf 1 router-id 1.1.0.1"]
    A -->|"Non"| B{"Une interface LoopBack<br/>a une adresse IP ?"}
    B -->|"Oui"| R2["Plus grande adresse<br/>de LoopBack"]
    B -->|"Non"| R3["Plus grande adresse<br/>d'interface physique"]
```

Bonne pratique : **toujours fixer le Router ID à la main**. Un changement de Router ID ne prend effet qu'après `reset ospf process`.

Sur Huawei, le Router ID peut être fixé de deux façons, toutes deux présentes dans le projet 2 :

- globalement : `router id 1.1.2.1` en system view (utilisé par tous les protocoles) ;
- pour le seul processus OSPF : `ospf 1 router-id 1.1.5.1` (c'est le cas de R17).

## 7. DR, BDR et DROther

Sur un réseau **multi-accès** (Ethernet), si chaque routeur faisait une adjacence avec tous les autres, on aurait n(n-1)/2 adjacences. OSPF élit donc, **par segment** :

| Rôle | Nom | Rôle dans le segment |
| --- | --- | --- |
| **DR** | *Designated Router* | Point central : reçoit les LSA de tous (224.0.0.6) et les redistribue (224.0.0.5). Génère la LSA de type 2 |
| **BDR** | *Backup Designated Router* | Remplaçant du DR, prêt à prendre la place |
| **DROther** | Tous les autres | Full seulement avec le DR et le BDR, 2-Way entre eux |

```mermaid
flowchart TB
    DR["R5 — DR<br/>router-id 5.5.5.5"]
    BDR["R4 — BDR<br/>router-id 4.4.4.4"]
    O1["R1 — DROther"]
    O2["R2 — DROther"]
    O3["R3 — DROther"]
    O1 <-->|"Full"| DR
    O2 <-->|"Full"| DR
    O3 <-->|"Full"| DR
    O1 <-->|"Full"| BDR
    O2 <-->|"Full"| BDR
    O3 <-->|"Full"| BDR
    DR <-->|"Full"| BDR
    O1 -.-|"2-Way"| O2
    O2 -.-|"2-Way"| O3
```

Règles d'élection :

1. La plus grande **priorité d'interface** gagne (0 à 255, par défaut **1**). Priorité 0 = jamais DR ni BDR. Commande : `ospf dr-priority 100` en vue interface.
2. À priorité égale, le plus grand **Router ID** gagne.
3. L'élection est **non préemptive** : un meilleur routeur qui arrive plus tard ne prend pas la place. Il faut relancer les processus (`reset ospf process`).

Sur un lien point à point (série, ou `ospf network-type p2p`), il n'y a **pas** de DR/BDR. Dans les projets de ce dépôt, tous les liens sont en Ethernet : chaque lien entre deux routeurs a donc son DR et son BDR (voir la capture P2-07).

## 8. Les areas, ABR et ASBR

Pour limiter la taille des LSDB et contenir les recalculs SPF, on découpe le domaine OSPF en **areas**. Toutes les areas doivent être reliées à l'**area 0 (backbone)**.

```mermaid
flowchart LR
    subgraph A0["Area 0 — backbone"]
      R1(("R1")) --- R2(("R2"))
    end
    subgraph A1["Area 1"]
      R3(("R3")) --- R4(("R4"))
    end
    subgraph EXT["Autre domaine : statique, RIP, BGP"]
      X(("ISP"))
    end
    R2 ---|"R2 = ABR (area 0 + area 1)"| R3
    R4 ---|"R4 = ASBR (OSPF + autre protocole)"| X
```

| Type de routeur | Définition |
| --- | --- |
| **Internal Router** | Toutes ses interfaces sont dans la même area |
| **Backbone Router** | Au moins une interface dans l'area 0 |
| **ABR** (*Area Border Router*) | Interfaces dans **au moins deux areas**, dont l'area 0. Il annonce les réseaux d'une area dans l'autre sous forme de LSA de type 3 |
| **ASBR** (*AS Boundary Router*) | Frontière entre OSPF et un **autre protocole** (statique, RIP, BGP). Il importe des routes externes (`import-route`) |

## 9. Les types de LSA

| Type | Nom (affichage Huawei) | Qui le génère | Portée |
| --- | --- | --- | --- |
| 1 | Router LSA (`Router`) | Chaque routeur | Son area |
| 2 | Network LSA (`Network`) | Le DR d'un segment | Son area |
| 3 | Network Summary LSA (`Sum-Net`) | L'ABR | Les autres areas |
| 4 | ASBR Summary LSA (`Sum-Asbr`) | L'ABR | Indique où se trouve l'ASBR |
| 5 | AS External LSA (`External`) | L'ASBR | Tout le domaine OSPF (sauf areas stub) |
| 7 | NSSA External LSA (`NSSA`) | L'ASBR d'une NSSA | L'area NSSA |

```mermaid
flowchart LR
    subgraph AREA1["Area 1"]
      RI["Routeurs internes<br/>LSA 1 (Router)"]
      DR1["DR de chaque segment<br/>LSA 2 (Network)"]
    end
    ABR["ABR"]
    subgraph AREA0["Area 0 et autres areas"]
      AUT["Autres routeurs"]
    end
    RI --> ABR
    DR1 --> ABR
    ABR -->|"LSA 3 (Sum-Net)<br/>un par réseau de l'area 1"| AUT
    AUT -->|"LSA 3 (Sum-Net)<br/>réseaux des autres areas"| ABR
    ABR -->|"LSA 3 vers l'area 1"| RI
```

C'est exactement ce que montre la LSDB de R1 dans le projet 2 (capture P2-11) : des LSA `Router` et `Network` pour l'area 1, et une longue liste de `Sum-Net` toutes annoncées par 1.1.2.3, le Router ID de l'ABR R4.

## 10. Le coût OSPF

- Coût d'une interface = 100 Mbit/s / bande passante de l'interface (minimum 1).
- Coût d'un chemin = **somme** des coûts des interfaces de **sortie** le long du chemin.
- Plus petit coût = meilleur chemin. Deux chemins de même coût = **ECMP** (partage de charge).
- Forcer un coût : `ospf cost 10` (vue interface). Changer la référence : `bandwidth-reference 10000` (vue OSPF, sur tous les routeurs).

## Documentation officielle Huawei

- [What Is OSPF? — Huawei Info-Finder](https://info.support.huawei.com/info-finder/encyclopedia/en/OSPF.html)
- [Understanding OSPF — Huawei](https://support.huawei.com/enterprise/en/doc/EDOC1100282196/c1083833/understanding-ospf)
- [Example for Configuring OSPF DR Election — S5700](https://support.huawei.com/enterprise/en/doc/EDOC1000178171/50e7f6e0/example-for-configuring-ospf-dr-election)
- [RFC 2328 — OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328.html)
