# 04 · OSPF : configuration et vérification sur Huawei

> **Objectif** : configurer OSPF pas à pas sur des routeurs Huawei dans eNSP, en single-area puis en multi-area, et vérifier les voisins, la LSDB, les routes et le DR/BDR. Finir avec un arbre de dépannage.

[← 03 · Théorie OSPF](03-ospf-theorie.md) · [Retour au README](../README.md)

Mise en pratique : [Projet 2 · Réseau Madagascar en OSPF multi-area](../projets/02-madagascar-ospf-multiarea/README.md)

## 1. Les étapes de configuration

```mermaid
flowchart TD
    S0["0. Adresser les interfaces<br/>(et vérifier les pings directs)"] --> S1["1. system-view"]
    S1 --> S2["2. ospf 1 router-id X.X.X.X<br/>(numéro de processus + identifiant)"]
    S2 --> S3["3. area 0.0.0.0<br/>(ou l'area du routeur)"]
    S3 --> S4["4. network réseau wildcard<br/>(une ligne par réseau connecté)"]
    S4 --> S5["5. Vérifier : display ospf peer brief<br/>display ip routing-table protocol ospf"]
    S5 --> S6["6. return puis save"]
```

### Étape 0 : adresser les interfaces

```text
<Huawei> system-view
[Huawei] sysname R21
[R21] interface Ethernet0/0/0
[R21-Ethernet0/0/0] ip address 1.1.7.2 24
[R21-Ethernet0/0/0] quit
```

### Étapes 1 à 4 : activer OSPF et déclarer les réseaux

Exemple réel : R21, routeur du backbone du projet 2.

```text
[R21] ospf 1 router-id 1.1.0.1
[R21-ospf-1] area 0.0.0.0
[R21-ospf-1-area-0.0.0.0] network 1.1.7.0 0.0.0.255
[R21-ospf-1-area-0.0.0.0] network 1.1.1.0 0.0.0.255
[R21-ospf-1-area-0.0.0.0] network 1.1.5.0 0.0.0.255
[R21-ospf-1-area-0.0.0.0] return
<R21> save
```

Décomposition de `network 1.1.7.0 0.0.0.255` :

| Partie | Sens |
| --- | --- |
| `area 0.0.0.0` | L'area **backbone** (on peut aussi écrire `area 0`) |
| `1.1.7.0` | L'adresse réseau |
| `0.0.0.255` | Le **wildcard** = l'inverse du masque (255.255.255.0 → 0.0.0.255). Les bits à 0 doivent correspondre, les bits à 1 sont libres |

> La commande `network` fait **deux choses** : elle **active OSPF sur l'interface** dont l'adresse tombe dans ce réseau (envoi de Hello), et elle **annonce** ce réseau aux autres routeurs.

Calcul du wildcard : `255.255.255.255 − masque`.

| Masque | Préfixe | Wildcard |
| --- | --- | --- |
| 255.255.255.255 | /32 | 0.0.0.0 |
| 255.255.255.252 | /30 | 0.0.0.3 |
| 255.255.255.0 | /24 | 0.0.0.255 |
| 255.255.0.0 | /16 | 0.0.255.255 |

## 2. Multi-area : configurer un ABR

Sur un ABR, on ouvre **plusieurs blocs `area` dans le même processus** et on place chaque réseau dans la bonne area. Exemple réel : R4, ABR entre l'area 0 et l'area 1 du projet 2.

```text
[R4] ospf 1
[R4-ospf-1] area 0.0.0.0
[R4-ospf-1-area-0.0.0.0] network 1.1.7.0 0.0.0.255
[R4-ospf-1-area-0.0.0.0] quit
[R4-ospf-1] area 0.0.0.1
[R4-ospf-1-area-0.0.0.1] network 1.2.3.0 0.0.0.255
[R4-ospf-1-area-0.0.0.1] network 1.2.4.0 0.0.0.255
```

```mermaid
flowchart LR
    subgraph A1["Area 0.0.0.1"]
      R2["R2"]
      R3["R3"]
    end
    subgraph A0["Area 0.0.0.0"]
      R21["R21"]
    end
    R2 ---|"1.2.3.0/24<br/>area 1"| R4["R4 — ABR"]
    R3 ---|"1.2.4.0/24<br/>area 1"| R4
    R4 ---|"1.1.7.0/24<br/>area 0"| R21
```

Règles à respecter :

- Les deux extrémités d'un lien doivent déclarer ce lien dans la **même area**.
- Chaque area non backbone doit toucher l'area 0 par au moins un ABR (sinon, elle est isolée : c'est la panne étudiée dans le projet 2 avec R17).

## 3. Commandes de vérification

| Commande | Ce qu'elle montre | Ce qu'on attend |
| --- | --- | --- |
| `display ospf brief` | Router ID, rôle (`Border Router: AREA` sur un ABR), areas, interfaces, coût, DR/BDR | Le bon Router ID, les bonnes areas |
| `display ospf peer brief` | Liste courte des voisins par area et interface | Un voisin par lien, état **Full** |
| `display ospf peer` | Détail : Router ID, adresse, priorité, DR, BDR, durée | Les DR/BDR attendus |
| `display ospf interface` | Interfaces OSPF, coût, type de réseau, rôle DR/BDR/DROther | Toutes les interfaces prévues |
| `display ospf lsdb` | Contenu de la LSDB : `Router`, `Network`, `Sum-Net`… | Identique sur tous les routeurs d'une area |
| `display ospf abr-asbr` | Les ABR et ASBR connus, avec leur coût et leur next-hop | Tous les ABR du domaine |
| `display ip routing-table protocol ospf` | Seulement les routes OSPF | Tous les réseaux distants, `Pre 10` |
| `display ip routing-table <réseau>` | Le ou les chemins vers une destination | Le next-hop et le coût attendus |
| `display current-configuration configuration ospf` | Le bloc OSPF de la configuration | Les bonnes déclarations `network` |
| `tracert <ip>` | Chemin réellement suivi | Le chemin de plus petit coût |

Redémarrer OSPF (après un changement de Router ID, ou pour refaire l'élection DR) :

```text
<R1> reset ospf process
Warning: The OSPF process will be reset. Continue? [Y/N]:y
```

Afficher une longue table d'un seul bloc sur la **console** (et non en VTY) :

```text
[R1] user-interface console 0
[R1-ui-console0] screen-length 0
[R1-ui-console0] return
<R1> display ip routing-table protocol ospf
```

Puis remettre le réglage par défaut avec `undo screen-length` dans la même vue, sans sauvegarder entre-temps.

## 4. Arbre de dépannage : pourquoi mes voisins ne montent pas ?

```mermaid
flowchart TD
    P["Pas de voisin dans<br/>display ospf peer brief"] --> Q1{"Ping du voisin<br/>direct OK ?"}
    Q1 -->|"Non"| F1["Adressage, câble<br/>ou interface en shutdown"]
    Q1 -->|"Oui"| Q2{"Interface présente dans<br/>display ospf interface ?"}
    Q2 -->|"Non"| F2["Commande network manquante<br/>ou wildcard faux"]
    Q2 -->|"Oui"| Q3{"Même area<br/>des deux côtés ?"}
    Q3 -->|"Non"| F3["Corriger l'area"]
    Q3 -->|"Oui"| Q4{"Router ID<br/>différents ?"}
    Q4 -->|"Non"| F4["Changer le Router ID<br/>puis reset ospf process"]
    Q4 -->|"Oui"| F5["Vérifier masque, timers Hello/Dead,<br/>authentification, MTU"]
```

### Et si les voisins sont Full mais qu'un réseau reste injoignable ?

```mermaid
flowchart TD
    P["Voisins Full mais<br/>réseau injoignable"] --> Q1{"Le réseau est-il dans<br/>display ip routing-table ?"}
    Q1 -->|"Non"| Q2{"Est-il dans une<br/>autre area ?"}
    Q2 -->|"Oui"| F2["Vérifier l'ABR :<br/>display ospf abr-asbr<br/>(cas de R17 dans le projet 2)"]
    Q2 -->|"Non"| F3["Réseau non déclaré par<br/>son routeur (network oublié)"]
    Q1 -->|"Oui"| Q3{"Les PC ont-ils<br/>la bonne passerelle ?"}
    Q3 -->|"Non"| F4["Corriger la passerelle<br/>(.1 du LAN)"]
    Q3 -->|"Oui"| F5["Vérifier la route retour<br/>avec tracert depuis l'autre côté"]
```

| Symptôme | Cause probable | Vérification / correction |
| --- | --- | --- |
| Une area entière injoignable | ABR non configuré | `display ospf abr-asbr` : l'ABR doit apparaître |
| Aucun voisin sur un lien | `network` oublié ou wildcard faux | `display ospf interface` |
| Voisin bloqué en Init ou ExStart | Masques, areas ou MTU différents | Comparer `display ospf interface` des deux côtés |
| Les routeurs se joignent, pas les PC | Passerelle du PC fausse | Gateway = .1 du LAN |
| Un nouveau Router ID ne s'applique pas | Processus non relancé | `reset ospf process` puis `y` |

## 5. Aller plus loin

- **Route par défaut** : sur le routeur de sortie, `default-route-advertise always` dans la vue OSPF.
- **Importer des routes statiques** (le routeur devient ASBR) : `import-route static`.
- **Authentification d'area** : `authentication-mode md5 1 cipher <mot-de-passe>` dans la vue area.
- **Interface passive** vers les PC : `silent-interface GigabitEthernet0/0/0` dans la vue OSPF.
- **Résumé de routes sur un ABR** : `abr-summary 1.2.0.0 255.255.0.0` dans la vue area.

## Documentation officielle Huawei

- [OSPF Configuration Commands — AR2200 V200R009 (proche d'eNSP)](https://support.huawei.com/enterprise/en/doc/EDOC1000174046/753f0155/ospf-configuration-commands)
- [OSPF Configuration Commands — NetEngine AR V300R021](https://support.huawei.com/enterprise/en/doc/EDOC1100203224/753f0155/ospf-configuration-commands)
- [Understanding OSPF — Huawei](https://support.huawei.com/enterprise/en/doc/EDOC1100282196/c1083833/understanding-ospf)
- [What Is OSPF? — Huawei Info-Finder](https://info.support.huawei.com/info-finder/encyclopedia/en/OSPF.html)
