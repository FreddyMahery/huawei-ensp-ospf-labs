# 02 · Routage : notions et routage statique

> **Objectif** : comprendre comment un routeur choisit un chemin (préférence, coût), puis savoir configurer et vérifier une route statique sur Huawei, y compris une route flottante et un partage de charge (ECMP).

[← 01 · VRP et CLI](01-vrp-cli.md) · [Retour au README](../README.md) · [03 · Théorie OSPF →](03-ospf-theorie.md)

Mise en pratique : [Projet 1 · Trois routeurs en routage statique](../projets/01-trois-routeurs-statique/README.md)

## 1. Qu'est-ce que le routage ?

Le routage, c'est le **transport des paquets entre réseaux différents**. Un routeur relie plusieurs réseaux et décide, pour chaque paquet, par quelle interface le faire sortir.

```mermaid
flowchart LR
    subgraph N1["Réseau 1"]
      PC1["PC"]
    end
    subgraph N2["Réseau 2"]
      PC2["PC"]
    end
    subgraph N3["Réseau 3"]
      PC3["PC"]
    end
    PC1 --- RT(("Routeur"))
    RT --- PC2
    RT --- PC3
```

- **Routage direct** : la destination est dans le même réseau qu'une interface du routeur. Le routeur la connaît automatiquement (route `Direct`).
- **Routage indirect** : la destination est dans un autre réseau. Il faut une route **statique** (écrite à la main) ou **dynamique** (apprise par un protocole comme OSPF).

## 2. Ce qu'il faut pour écrire une route

Une route a besoin de deux informations :

1. **Le réseau de destination** et son masque.
2. **Le next-hop** : l'adresse IP du **routeur voisin direct** à qui confier le paquet (ou l'interface de sortie).

```mermaid
flowchart LR
    C1["Client C1"] --> R1(("R1"))
    R1 -->|"next-hop de R1 = R2"| R2(("R2"))
    R2 -->|"next-hop de R2 = R3"| R3(("R3"))
    R3 --> C3["Client C3"]
    R1 -.->|"chemin direct possible"| R3
```

S'il existe **plusieurs chemins** vers la même destination, le routeur compare d'abord la **préférence** de la source de la route, puis le **coût**. Et quel que soit le choix, la **correspondance la plus longue** (le masque le plus précis) l'emporte toujours en premier.

```mermaid
flowchart TD
    P["Paquet vers une destination"] --> L{"Plusieurs routes<br/>correspondent ?"}
    L -->|"Non"| U["Utiliser la seule route"]
    L -->|"Oui"| M["1. Masque le plus long<br/>(le plus précis) gagne"]
    M --> PR["2. À masque égal :<br/>plus petite préférence gagne"]
    PR --> C["3. À préférence égale :<br/>plus petit coût gagne"]
    C --> E["4. Égalité parfaite :<br/>partage de charge (ECMP)"]
```

## 3. Préférence et coût

### Préférence (*preference*) : choisir entre sources de routes

Plus la valeur est **petite**, plus la route est **prioritaire**.

| Source de la route | Préférence par défaut (Huawei) |
| --- | --- |
| Direct | **0** |
| OSPF (routes internes) | **10** |
| IS-IS | 15 |
| Statique | **60** |
| RIP | **100** |
| OSPF ASE (routes externes) | **150** |
| BGP | 255 |

> **Différence avec Cisco** : Cisco parle de « distance administrative », avec statique = 1 et OSPF = 110. Chez Huawei, la statique vaut **60** et OSPF **10** : une route OSPF est donc préférée à une route statique par défaut.

### Coût (*cost*, métrique) : choisir entre chemins d'un même protocole

Plus le coût est **petit**, plus le chemin est **prioritaire**. Pour OSPF :

```text
coût d'une interface = 100 Mbit/s (bande passante de référence) / bande passante de l'interface
```

Donc plus la bande passante est grande, plus le coût est petit :

| Interface | Bande passante | Coût OSPF (référence 100 Mbit/s) |
| --- | --- | --- |
| Ethernet | 10 Mbit/s | 10 |
| FastEthernet / Ethernet eNSP | 100 Mbit/s | 1 |
| GigabitEthernet | 1 Gbit/s | 1 (arrondi au minimum) |

Avec la référence par défaut, une interface à 1 Gbit/s coûte autant qu'une interface à 100 Mbit/s. Pour les distinguer, on augmente la référence avec `bandwidth-reference 10000` dans le processus OSPF, sur **tous** les routeurs. C'est d'ailleurs ce qu'on observe dans le projet 2 : toutes les interfaces OSPF ont un coût de 1.

## 4. Configurer une route statique

Syntaxe (system view) :

```text
[Huawei] ip route-static <réseau-destination> <masque> <next-hop> [preference <valeur>]
```

Le masque s'écrit en entier (`255.255.255.0`) ou en longueur (`24`). Exemple réel, routeur R1 du projet 1 :

```text
[R1] ip route-static 192.168.1.0 24 192.168.3.2
[R1] ip route-static 192.168.2.0 24 192.168.5.2
[R1] ip route-static 192.168.4.0 24 192.168.5.2
```

> **Ne jamais oublier la route retour** : un ping n'aboutit que si l'aller **et** le retour sont routés. Chaque routeur doit connaître tous les réseaux qui ne lui sont pas directement connectés.

### Variantes utiles

| Besoin | Commande |
| --- | --- |
| Route par défaut | `ip route-static 0.0.0.0 0 <next-hop>` |
| Route flottante (secours) | `ip route-static 192.168.1.0 24 192.168.5.2 preference 100` |
| Partage de charge (ECMP) | deux routes vers la même destination, deux next-hops, **même** préférence |
| Supprimer une route | `undo ip route-static 192.168.1.0 24 192.168.3.2` |

### Route flottante : comment elle bascule

```mermaid
sequenceDiagram
    participant T as Table de routage de R1
    participant P as Route principale (Pre 60, via R3)
    participant S as Route flottante (Pre 100, via R2)
    Note over T: État normal
    P->>T: Active (Pre 60 la plus petite)
    S-->>T: Inactive (Pre 100)
    Note over T: Interface vers R3 en panne (shutdown)
    P--xT: Retirée (next-hop injoignable)
    S->>T: Devient Active
    Note over T: Lien rétabli
    P->>T: Redevient Active
    S-->>T: Repasse Inactive
```

> **Limite importante** : une route statique ne disparaît que si le routeur voit son next-hop devenir injoignable, en pratique quand **son interface locale** tombe. Une panne plus loin sur le chemin n'est pas détectée. C'est pour cela que, dans le projet 1, le lien est coupé des deux côtés, et c'est la principale raison de passer à OSPF.

## 5. Vérifier

| Commande | Ce qu'on regarde |
| --- | --- |
| `display ip routing-table` | Toutes les routes : `Proto` (Direct/Static/OSPF), `Pre` (préférence), `Cost`, `Flags`, `NextHop`, `Interface` |
| `display ip routing-table protocol static` | Seulement les routes statiques, séparées en **Active** et **Inactive** |
| `display ip routing-table 192.168.1.0` | Les routes vers une destination précise (utile pour voir un ECMP) |
| `ping 192.168.1.2` | Test de bout en bout |
| `ping -a <source> <destination>` | Ping en choisissant l'adresse source |
| `tracert 192.168.1.2` | Chemin suivi, saut par saut |

Lecture des *flags* : `R` = *relay* (la route a un next-hop), `D` = *download to fib* (la route est réellement utilisée pour transférer les paquets). Une route flottante au repos apparaît en `R` seul, dans la partie *Inactive*.

## Documentation officielle Huawei

- [Static Route Configuration Commands — AR2200 V200R009](https://support.huawei.com/enterprise/en/doc/EDOC1000174086/3a7bfc3f/static-route-configuration-commands)
- [IP Routing Basic Configuration Commands (`display ip routing-table`) — AR V200R009](https://support.huawei.com/enterprise/my/doc/EDOC1000174086/88f1fc79/ip-routing-basic-configuration-commands)
- [Example for Configuring IPv4 Static Routes — AR](https://support.huawei.com/enterprise/en/doc/EDOC0100585934/5e3dca8e/example-for-configuring-ipv4-static-routes)
