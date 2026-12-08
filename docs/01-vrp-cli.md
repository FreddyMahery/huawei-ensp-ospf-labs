# 01 · Huawei VRP et la CLI

> **Objectif** : savoir se déplacer dans la CLI d'un routeur ou d'un switch Huawei (VRP), comprendre les vues, les niveaux d'utilisateur, l'accès VTY, et lire la structure d'une configuration.

[← Retour au README](../README.md) · Fiche suivante : [02 · Routage statique →](02-routage-statique.md)

## 1. Le système d'exploitation : VRP

Chaque constructeur a son propre système d'exploitation réseau. Chez Cisco c'est IOS, chez Huawei c'est **VRP** (*Versatile Routing Platform*). VRP tourne sur les routeurs AR, les switches S et CloudEngine et les pare-feu USG. C'est lui que l'on émule dans eNSP.

```mermaid
flowchart TD
    OS["Système d'exploitation réseau"] --> CISCO["Cisco : IOS / IOS-XE"]
    OS --> HW["Huawei : VRP<br/>Versatile Routing Platform"]
    HW --> AR["Routeurs AR (AR2220, AR3260…)"]
    HW --> SW["Switches S5700 / S3700 / CE"]
    HW --> FW["Pare-feu USG"]
```

## 2. Les modes de gestion d'un équipement

```mermaid
flowchart LR
    G["Gestion de l'équipement"] --> WEB["Web (interface graphique)"]
    G --> CLI["CLI : Command Line Interface"]
    CLI --> LOCAL["Locale : port Console"]
    CLI --> DIST["Distante : lignes VTY<br/>(Telnet / SSH)"]
    DIST --> AUTH["Authentification :<br/>mot de passe ou AAA"]
```

- **Console** : câble branché directement sur l'équipement. Dans eNSP, un double-clic sur le routeur ouvre la console.
- **VTY** (*Virtual Type Terminal*) : accès à distance par Telnet ou SSH, à travers le réseau.
- Chaque accès est protégé par un **mode d'authentification** (mot de passe ou AAA) et donne un **niveau** d'utilisateur.

> **À retenir (vécu en lab)** : certaines commandes ne marchent que sur une ligne VTY. Par exemple `screen-length 0 temporary` renvoie *« The type of the included user interface must be VTY »* sur la console eNSP. Sur la console, on règle la ligne elle-même : `system-view`, `user-interface console 0`, `screen-length 0`, puis `undo screen-length` pour revenir au réglage par défaut.

## 3. Niveaux d'utilisateur et niveaux de commande

Sur VRP, chaque commande a un **niveau** (0 à 3 par défaut) et chaque utilisateur a un **niveau** (0 à 15). Un utilisateur ne peut lancer que les commandes d'un niveau inférieur ou égal au sien.

| Niveau de commande | Nom | Exemples |
| --- | --- | --- |
| 0 | Visite (*visit*) | `ping`, `tracert`, `telnet` |
| 1 | Surveillance (*monitoring*) | `display …` |
| 2 | Configuration | commandes de service (routage, interfaces) |
| 3 à 15 | Gestion (*management*) | fichiers, utilisateurs, `debugging` |

Configurer l'accès VTY (Telnet) avec AAA (remplacer `<mot-de-passe>` par un vrai mot de passe, jamais publié) :

```text
[Huawei] user-interface vty 0 4
[Huawei-ui-vty0-4] authentication-mode aaa
[Huawei-ui-vty0-4] protocol inbound telnet
[Huawei-ui-vty0-4] quit
[Huawei] aaa
[Huawei-aaa] local-user admin password cipher <mot-de-passe>
[Huawei-aaa] local-user admin privilege level 15
[Huawei-aaa] local-user admin service-type telnet
```

Variante plus simple, avec un seul mot de passe : `authentication-mode password`, puis `set authentication password cipher <mot-de-passe>` et `user privilege level 3` dans la vue VTY. La syntaxe exacte change un peu selon la version de VRP : vérifier la référence de commande de sa version.

## 4. Les vues (*views*) de la CLI

C'est le point le plus important de VRP : **le prompt indique la vue** dans laquelle on se trouve.

```mermaid
flowchart TD
    UV["#60;Huawei#62;<br/>User view"] -->|"system-view"| SV["[Huawei]<br/>System view"]
    SV -->|"interface GigabitEthernet0/0/0"| IV["[Huawei-GigabitEthernet0/0/0]<br/>Interface view"]
    SV -->|"ospf 1"| PV["[Huawei-ospf-1]<br/>Protocol view"]
    PV -->|"area 0"| AV["[Huawei-ospf-1-area-0.0.0.0]<br/>Area view"]
    SV -->|"user-interface vty 0 4"| UIV["[Huawei-ui-vty0-4]<br/>User-interface view"]
    IV -->|"quit"| SV
    PV -->|"quit"| SV
    SV -->|"quit / return / Ctrl+Z"| UV
    IV -->|"return / Ctrl+Z"| UV
```

| Vue | Prompt | À quoi elle sert |
| --- | --- | --- |
| User view | `<Huawei>` | Lecture (`display`), fichiers (`dir`), tests (`ping`, `tracert`), `save`, démarrage (`startup`) |
| System view | `[Huawei]` | Paramètres globaux (`sysname`, routes statiques, création des processus) |
| Interface view | `[Huawei-GigabitEthernet0/0/0]` | Adresse IP, état de l'interface (`shutdown`), coût OSPF |
| Protocol view | `[Huawei-ospf-1]` | Paramètres d'un protocole (OSPF, RIP, BGP) |

Se déplacer :

- `system-view` : passer de la user view à la system view.
- `quit` : remonter d'**un** niveau.
- `return` ou **Ctrl+Z** : revenir directement à la user view.

## 5. Commandes de base : `display` et `undo`

| Action | Huawei VRP | Équivalent Cisco |
| --- | --- | --- |
| Entrer en configuration | `system-view` | `configure terminal` |
| Renommer l'équipement | `sysname R1` | `hostname R1` |
| Afficher la config en cours | `display current-configuration` | `show running-config` |
| Afficher un seul bloc de config | `display current-configuration configuration ospf` | `show run \| section ospf` |
| Afficher la config sauvegardée | `display saved-configuration` | `show startup-config` |
| Lister les fichiers | `dir` | `dir` |
| Annuler une commande | `undo <commande>` | `no <commande>` |
| Éteindre une interface | `shutdown` | `shutdown` |
| Réactiver une interface | `undo shutdown` | `no shutdown` |
| Sauvegarder | `save` (user view) | `write` / `copy run start` |
| Résumé des interfaces | `display ip interface brief` | `show ip interface brief` |
| Table de routage | `display ip routing-table` | `show ip route` |

> **Règle d'or** : Cisco = `show` / `no`, Huawei = `display` / `undo`.

Aides de saisie : `?` liste les commandes possibles, **Tab** complète, et les commandes peuvent être abrégées (`dis cu` = `display current-configuration`, `sys` = `system-view`).

## 6. Structure d'une configuration Huawei

Une configuration VRP (`display current-configuration`) est découpée en **blocs** séparés par `#`. Chaque bloc correspond à une vue. Exemple réel, extrait de [R1 du projet 2](../projets/02-madagascar-ospf-multiarea/configs/R1.cfg) (mot de passe retiré) :

```text
#
sysname R1
#
router id 1.1.2.1
#
interface Ethernet0/0/0
 ip address 1.2.2.1 255.255.255.0
#
interface Ethernet0/0/1
 ip address 1.2.5.1 255.255.255.0
#
interface GigabitEthernet0/0/0
 ip address 1.2.1.1 255.255.255.0
#
ospf 1
 area 0.0.0.1
  network 1.2.5.0 0.0.0.255
  network 1.2.2.0 0.0.0.255
  network 1.2.1.0 0.0.0.255
#
return
```

Sur un switch S5700, les ports physiques sont en **couche 2** : l'adresse IP se met sur une interface **Vlanif** (interface virtuelle d'un VLAN).

```mermaid
flowchart LR
    subgraph ROUTEUR["Routeur AR"]
      R1["Interfaces physiques<br/>= couche 3<br/>ip address direct"]
    end
    subgraph SWITCH["Switch S5700"]
      S1["Ports physiques<br/>= couche 2 (access / trunk)"] --> S2["VLAN"] --> S3["Vlanif<br/>= couche 3, ip address"]
    end
```

Dans les deux projets de ce dépôt, les S5700 servent uniquement de switch d'accès entre un routeur et un PC : ils gardent leur configuration d'usine (pas de VLAN, pas d'adresse IP).

## Documentation officielle Huawei

- [User Login Configuration Commands (user-interface, authentication-mode) — AR V300R021](https://support.huawei.com/enterprise/en/doc/EDOC1100203224/902007d8/user-login-configuration-commands)
- [Configuring an Authentication Mode for a VTY User Interface — S5700 V200R011C10](https://support.huawei.com/enterprise/en/doc/EDOC1000178166/8643ad13/configuring-an-authentication-mode-for-a-vty-user-interface)
- [IP Routing Basic Configuration Commands (`display ip routing-table`) — AR V200R009](https://support.huawei.com/enterprise/my/doc/EDOC1000174086/88f1fc79/ip-routing-basic-configuration-commands)
