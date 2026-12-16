# Routage statique et OSPF multi-area sur Huawei (eNSP)

Deux labs réseau réalisés sur le simulateur Huawei eNSP, accompagnés de quatre fiches de cours.
Le projet 1 construit un triangle de trois routeurs en routage statique redondant (ECMP, routes flottantes, test de panne).
Le projet 2 passe à l'échelle : un réseau national de 25 routeurs en OSPF multi-area, avec vérification de chaque routeur de bordure de zone (ABR, Area Border Router) et observation de la reconvergence après la coupure d'un lien du backbone (nouveau chemin constaté au `tracert`).

## Compétences démontrées

| Domaine | Ce qui est montré | Où |
| --- | --- | --- |
| **Huawei VRP** | Vues de la CLI, `display` / `undo`, sauvegarde, lecture d'une configuration | [Fiche 01](docs/01-vrp-cli.md), les deux projets |
| **Routage statique** | Routes avec next-hop, routes retour, préférence 60 | [Projet 1](projets/01-trois-routeurs-statique/README.md) |
| **Routes flottantes** | Secours en préférence 100, bascule automatique sur panne locale | [Projet 1](projets/01-trois-routeurs-statique/README.md#p1-08--table-de-r1-après-la-panne) |
| **ECMP** | Partage de charge statique (R3) et OSPF (anneaux régionaux) | Projets 1 et 2 |
| **OSPF multi-area** | Backbone area 0 et 5 areas régionales, 25 routeurs, 66 déclarations `network` | [Projet 2](projets/02-madagascar-ospf-multiarea/README.md) |
| **ABR** | 5 ABR, vérification avec `display ospf brief` et `display ospf abr-asbr` | [Projet 2](projets/02-madagascar-ospf-multiarea/README.md#73-rôle-des-abr) |
| **LSDB et LSA type 3** | Lecture de la LSDB : LSA Router, Network et 31 Sum-Net venues de l'ABR | [Projet 2, P2-11](projets/02-madagascar-ospf-multiarea/README.md#p2-11--lsdb-de-r1-et-lsa-de-type-3) |
| **Convergence** | Coupure d'un lien du backbone, nouveau chemin calculé sans intervention | [Projet 2](projets/02-madagascar-ospf-multiarea/README.md#74-convergence-après-la-coupure-du-lien-r21-r25) |
| **Dépannage** | Arbre de dépannage OSPF (voisins, areas, ABR), vérification de bout en bout avec `ping` et `tracert` | [Projet 2](projets/02-madagascar-ospf-multiarea/README.md#72-area-4-raccordée-par-son-abr), [Fiche 04](docs/04-ospf-configuration-verification.md#4-arbre-de-dépannage--pourquoi-mes-voisins-ne-montent-pas-) |

## Parcours

```mermaid
flowchart LR
    subgraph COURS["Cours (docs/)"]
      C1["01 · VRP et CLI"] --> C2["02 · Routage statique"]
      C2 --> C3["03 · Théorie OSPF"]
      C3 --> C4["04 · Config et vérification OSPF"]
    end
    subgraph P1["Projet 1"]
      L1["3 routeurs<br/>statique, ECMP,<br/>routes flottantes"]
    end
    subgraph P2["Projet 2"]
      L2["25 routeurs<br/>OSPF multi-area,<br/>ABR, convergence"]
    end
    C2 --> L1
    L1 -->|"limites du statique"| L2
    C4 --> L2
```

## Les projets

| # | Projet | Routeurs | Notions clés | Captures |
| --- | --- | --- | --- | --- |
| 1 | [Trois routeurs en routage statique redondant](projets/01-trois-routeurs-statique/README.md) | 3 | Routes statiques, ECMP, routes flottantes, panne et rétablissement | 10 |
| 2 | [Réseau national Madagascar en OSPF multi-area](projets/02-madagascar-ospf-multiarea/README.md) | 25 | Area 0 et 5 areas, ABR, LSDB, LSA type 3, convergence | 16 |

## Suite : supervision et détection de pannes

Le réseau du projet 2 est repris dans un dépôt séparé,
[**supervision-ensp-zabbix**](https://github.com/FreddyMahery/supervision-ensp-zabbix) :
les 25 routeurs sont supervisés par Zabbix (SNMP et syslog), 12 pannes sont provoquées
(lien du backbone coupé, routeur isolé, lien instable, pic de trafic), puis détectées en Python
(règle de seuil contre IsolationForest) et les alarmes sont regroupées par voisinage dans la topologie.
C'est la mise en pratique du dernier point de la section « Lien avec ma recherche de mémoire » ci-dessous.

## Fiches de cours

| Fiche | Contenu |
| --- | --- |
| [01 · Huawei VRP et la CLI](docs/01-vrp-cli.md) | Vues, niveaux, console et VTY, commandes `display` et `undo`, structure d'une configuration |
| [02 · Routage statique](docs/02-routage-statique.md) | Préférences Huawei (Direct 0, OSPF 10, statique 60, RIP 100, OSPF ASE 150), coût, routes flottantes, ECMP |
| [03 · Théorie OSPF](docs/03-ospf-theorie.md) | LSA, LSDB, SPF, états des voisins, Router ID, DR/BDR/DROther, areas, ABR et ASBR, types de LSA |
| [04 · Configuration et vérification OSPF](docs/04-ospf-configuration-verification.md) | `network` et wildcard, ABR, commandes de vérification, arbres de dépannage |

## Environnement

| Élément | Détail |
| --- | --- |
| Simulateur | Huawei **eNSP** (Enterprise Network Simulation Platform) |
| Routeurs | Modèle eNSP **`Router`** (VRP, gamme AR) : 2 ports Ethernet, 4 ports GigabitEthernet, 4 ports série. 3 routeurs dans le projet 1, 25 dans le projet 2 |
| Switches | **S5700** (6 dans le projet 2, LSW4 à LSW9), utilisés comme switches d'accès, configuration d'usine |
| Postes | **PC** simulés eNSP (3 dans le projet 1, 6 dans le projet 2) |
| Système hôte | Windows |

Les modèles ont été lus dans les fichiers `.topo` des labs ([projet 1](projets/01-trois-routeurs-statique/lab/threerouteur.topo), [projet 2](projets/02-madagascar-ospf-multiarea/lab/Madagascar.topo)).

## Rejouer un lab dans eNSP

1. Installer eNSP et ses dépendances (VirtualBox, WinPcap, Wireshark), comme indiqué par Huawei.
2. Cloner ou télécharger ce dépôt.
3. Copier **tout le dossier** `lab/` du projet voulu à un emplacement local, sans renommer les sous-dossiers : chaque sous-dossier au nom de type `3567DC34-…` contient la mémoire flash (`flash.efz`) d'un équipement, donc sa configuration sauvegardée.
4. Dans eNSP : **File → Open**, puis choisir `threerouteur.topo` (projet 1) ou `Madagascar.topo` (projet 2).
5. Tout sélectionner, puis **Start**. Pour le projet 2, démarrer les routeurs par groupes de 5 environ : 25 routeurs chargent fortement la machine.
6. Attendre que les équipements soient démarrés, puis vérifier avec les commandes de la section « Vérification » de chaque projet (`display ip interface brief`, `display ospf peer brief`, `ping`, `tracert`).

Pour repartir de zéro au lieu d'ouvrir le lab, les commandes complètes de chaque routeur sont dans la section « Configuration pas à pas » des README de projet, et les configurations sauvegardées dans les dossiers `configs/`.

## Arborescence du dépôt

```text
huawei-ensp-ospf-labs/
├── README.md
├── .gitignore
├── docs/
│   ├── 01-vrp-cli.md
│   ├── 02-routage-statique.md
│   ├── 03-ospf-theorie.md
│   └── 04-ospf-configuration-verification.md
└── projets/
    ├── 01-trois-routeurs-statique/
    │   ├── README.md
    │   ├── configs/        R1.cfg, R2.cfg, R3.cfg
    │   ├── captures/       P1-01 à P1-10 (.png)
    │   └── lab/            threerouteur.topo + 3 dossiers d'équipements
    └── 02-madagascar-ospf-multiarea/
        ├── README.md
        ├── configs/        R1.cfg à R25.cfg
        ├── captures/       P2-01, P2-05 à P2-17 (.png)
        └── lab/            Madagascar.topo + 31 dossiers d'équipements
```

## Note sur la publication

- Les fichiers `configs/*.cfg` ont été extraits des routeurs (`flash.efz` → `vrpcfg.zip` → `vrpcfg.cfg`). Toute ligne contenant un mot de passe ou son empreinte (`local-user … password cipher …`) a été remplacée par `# mot de passe retiré pour publication`.
- Aucune capture ne montre de mot de passe.
- Les fichiers `flash.efz` des dossiers `lab/` sont les mémoires flash brutes des équipements eNSP : ils contiennent la configuration d'usine du compte `admin` d'eNSP sous forme chiffrée (aucun mot de passe personnel n'a été défini dans ces labs).

## Lien avec ma recherche de mémoire

**L'informatique et l'IA au service des télécommunications.** J'ai commencé par les télécommunications, puis j'ai étudié l'informatique, la statistique appliquée et l'intelligence artificielle en Master MISA. Mon sujet de mémoire est en cours de définition : je cherche un stage de mémoire à Madagascar pour appliquer ces connaissances aux réseaux et aux télécoms.

Ces labs, réalisés seul en Master 1 MISA, en sont la base pratique :

- Ils m'ont permis de maîtriser le fonctionnement d'un réseau routé réel (Huawei VRP, OSPF multi-area) et de comparer concrètement routage statique et routage dynamique : 834 routes manuelles contre 66 déclarations OSPF, et une reprise automatique après la coupure d'un lien.
- Ils produisent le type de données qu'une approche fondée sur l'IA exploite : tables de routage, LSDB, états des voisins, événements de panne et de convergence.
- Ils forment un banc d'essai reproductible (fichiers eNSP fournis) pour tester ensuite des scripts d'automatisation ou des modèles de détection d'anomalies et de prédiction de pannes. C'est ce que fait la [suite de ce projet](https://github.com/FreddyMahery/supervision-ensp-zabbix).

**Ce que j'ai appris :** organiser un grand réseau en zones ; un plan d'adressage lisible facilite le dépannage ; vérifier la configuration enregistrée, pas seulement le schéma.

## Auteur

**Freddy MAHERY NOMENA**, étudiant en Master MISA. Je m'intéresse à l'application de l'informatique et de l'intelligence artificielle aux réseaux de télécommunications.
