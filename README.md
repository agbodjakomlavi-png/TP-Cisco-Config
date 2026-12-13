TP Réseau — Segmentation en VLAN et routage inter-VLAN
1. Brève description du TP
Conception d’un réseau local avec quatre VLANs, routage inter-VLAN via Router-on-a-Stick, attribution automatique des adresses IP par DHCP et vérification de la connectivité avec Ping et Traceroute dans Cisco Packet Tracer.
2. Objectifs du TP
- Organiser le réseau en quatre VLANs : ADMIN, USERS, SERVERS et DMZ.
- Vérifier le transport des VLANs sur les liaisons trunk.
- Vérifier le routage inter-VLAN assuré par un routeur Cisco 1941.
- Vérifier l’attribution automatique des adresses IP par un serveur DHCP centralisé.
- Tester la connectivité entre les différents réseaux.
- Documenter les résultats et joindre les captures d’écran.
3. Équipements utilisés
  | Équipement | Modèle / type | Quantité | Rôle |
|---|---|---:|---|
| Routeur | Cisco 1941 | 1 | Routage inter-VLAN (Router-on-a-Stick) |
| Switches | Cisco 2960 | 4 | Commutation et transport des VLANs |
| Postes clients | PC-PT / Laptop-PT | 4 | Tests dans les différents VLANs |
| Serveur | Server-PT | 1 | Service DHCP centralisé |

4. Topologie logique
Le switch central SW1 est relié au routeur R1 et aux trois switches d’accès. Les liaisons entre les switches transportent les VLANs nécessaires. Chaque poste client est associé au VLAN correspondant à son service.

                         Routeur R1 (Cisco 1941)
                                  G0/0
                                   |
                              TRUNK 802.1Q
                                   |
                         SW1 — Switch central
                         /        |        \\
                      TRUNK     TRUNK     TRUNK
                       /          |          \\
                  SW0 (ADMIN)  SW3 (USERS)  SW2 (DMZ)
                    PC0          Laptop0      Laptop1

                 Sur SW1 : PC1 et serveur DHCP (VLAN 30)
Répartition des équipements
| Switch | Équipement connecté | VLAN | Nom |
|---|---|---:|---|
| SW0 | PC0 | 10 | ADMIN |
| SW3 | Laptop0 | 20 | USERS |
| SW1 | PC1 et Server0 | 30 | SERVERS |
| SW2 | Laptop1 | 40 | DMZ |

	40	DMZ


5. Plan d’adressage IP
Masque commun : 255.255.255.0 (/24).
| VLAN ID | Nom | Réseau | Passerelle | Plage DHCP prévue |
|---:|---|---|---|---|
| 10 | ADMIN | `192.168.10.0/24` | `192.168.10.1` | `192.168.10.100` à `192.168.10.200` |
| 20 | USERS | `192.168.20.0/24` | `192.168.20.1` | `192.168.20.100` à `192.168.20.200` |
| 30 | SERVERS | `192.168.30.0/24` | `192.168.30.1` | `192.168.30.100` à `192.168.30.200` |
| 40 | DMZ | `192.168.40.0/24` | `192.168.40.1` | `192.168.40.100` à `192.168.40.200` |


Adresse du serveur DHCP
| Paramètre | Valeur |
|---|---|
| Adresse IP | `192.168.30.10` (statique) |
| Masque | `255.255.255.0` |
| Passerelle par défaut | `192.168.30.1` |
| DNS | `0.0.0.0` (aucun serveur DNS défini dans ce TP) |


Le serveur DHCP est placé dans le VLAN 30. Les adresses de passerelle et l’adresse statique du serveur sont réservées et ne doivent pas être attribuées aux clients par DHCP.
6. Affectation des ports
Les ports ci-dessous correspondent au plan de câblage prévu. Vérifier les ports réellement utilisés dans Packet Tracer avant l’évaluation.
Switch central SW1
| Port SW1 | Connexion | Mode attendu |
|---|---|---|
| Fa0/1 | R1 G0/0 | Trunk |
| Fa0/2 | SW2 Fa0/1 | Trunk |
| Fa0/3 | SW3 Fa0/1 | Trunk |
| Fa0/4 | SW0 Fa0/1 | Trunk |
| Fa0/5 | Server0 | Access — VLAN 30 |
| Fa0/6 | PC1 | Access — VLAN 30 |


Switches d’accès
| Switch | Port uplink | Port du poste | Poste | VLAN attendu |
|---|---|---|---|---:|
| SW0 | Fa0/1 (vers SW1) | Fa0/2 | PC0 | 10 |
| SW3 | Fa0/1 (vers SW1) | Fa0/2 | Laptop0 | 20 |
| SW2 | Fa0/1 (vers SW1) | Fa0/2 | Laptop1 | 40 |


7. Commandes de vérification
Cette section contient uniquement des commandes de consultation et de test. Elle ne contient pas les commandes servant à configurer les équipements.
7.1 Vérifications sur les switches Cisco 2960
À exécuter sur chacun des quatre switches :
| Commande | Vérification |
|---|---|
| `show vlan brief` | Affiche les VLANs existants et les ports associés. |
| `show interfaces trunk` | Affiche les ports trunk et les VLANs autorisés. |
| `show interfaces status` | Affiche l’état des ports du switch. |
| `show mac address-table` | Affiche les adresses MAC apprises par le switch. |


Commandes à saisir :
show vlan brief
show interfaces trunk
show interfaces status
show mac address-table

7.2 Vérifications sur le routeur Cisco 1941
| Commande | Vérification |
|---|---|
| `show ip interface brief` | Vérifie l’état des interfaces physiques et des sous-interfaces. |
| `show ip route` | Affiche la table de routage et les réseaux connectés. |
| `show running-config` | Permet d’inspecter la configuration active, notamment les sous-interfaces et les relais DHCP. |

Commandes à saisir :
show ip interface brief
show ip route
show running-config
Les quatre réseaux attendus dans la table de routage sont : 192.168.10.0/24, 192.168.20.0/24, 192.168.30.0/24 et 192.168.40.0/24.
7.3 Vérifications sur les PC et les laptops
Dans Desktop → Command Prompt, utiliser :
ipconfig /all
Cette commande permet de vérifier l’adresse IP reçue, le masque, la passerelle par défaut et les informations DHCP.
7.4 Vérification du serveur DHCP
Dans Packet Tracer, ouvrir Server0 → Services → DHCP et vérifier visuellement :
- que le service DHCP est activé (On) ;
- que les quatre pools ADMIN, USERS, SERVERS et DMZ sont présents ;
- que chaque pool possède la bonne passerelle, la bonne adresse de départ et le masque 255.255.255.0.
Les adresses effectivement attribuées aux postes sont à vérifier avec ipconfig /all sur chaque client.
8. Tests de connectivité
Les tests suivants sont à exécuter après avoir vérifié que les postes ont reçu une adresse IP correcte par DHCP. Remplacer les adresses des clients par les adresses réellement obtenues si elles diffèrent des exemples ci-dessous.
Depuis PC0 (VLAN 10)
Tester la passerelle du VLAN ADMIN, puis les autres réseaux :
ping 192.168.10.1
ping 192.168.20.100
ping 192.168.30.10
ping 192.168.40.100
Tester le chemin vers le serveur DHCP :
tracert 192.168.30.10
Résultats attendus
- Chaque poste doit pouvoir joindre sa propre passerelle.
- Les communications entre VLANs doivent fonctionner en l’absence de règle ACL bloquante.
- Les postes doivent pouvoir joindre le serveur DHCP 192.168.30.10.
- Le traceroute vers un autre VLAN doit montrer le passage par la passerelle du routeur R1.
Un premier ping peut échouer pendant la résolution ARP. Le relancer avant de conclure à une panne. Les résultats doivent être constatés dans Packet Tracer et illustrés par des captures réelles.
9. Captures d’écran à joindre
- 01_topologie.png — topologie complète dans Packet Tracer.
- 02_vlan.png — résultat de show vlan brief.
- 03_trunk.png — résultat de show interfaces trunk.
- 04_routeur_interfaces.png — résultat de show ip interface brief.
- 05_routeur_routes.png — résultat de show ip route.
- 06_dhcp_pools.png — les quatre pools DHCP visibles dans Server0.
- 07_dhcp_clients.png — résultat de ipconfig /all sur les postes.
- 08_ping.png — résultats des tests Ping entre VLANs et vers le serveur.
- 09_traceroute.png — résultat de Traceroute.
10. État de validation
Cocher les éléments uniquement après les avoir vérifiés dans Packet Tracer :
- [ ] Les quatre VLANs sont visibles sur les switches concernés.
- [ ] Les ports d’accès appartiennent aux bons VLANs.
- [ ] Les trunks transportent les VLANs nécessaires.
- [ ] Les interfaces et sous-interfaces du routeur sont opérationnelles.
- [ ] Les quatre réseaux apparaissent dans la table de routage.
- [ ] Le serveur DHCP est activé et les quatre pools sont présents.
- [ ] Les quatre postes reçoivent une adresse dans le bon réseau.
- [ ] Les tests Ping sont concluants.
- [ ] Le test Traceroute est effectué et documenté.
- [ ] Les captures d’écran sont réunies.
11. Contenu à remettre
Projet-VLAN/
├── Projet_VLAN.pkt
├── README.md
└── captures/
    ├── 01_topologie.png
    ├── 02_vlan.png
    ├── 03_trunk.png
    ├── 04_routeur_interfaces.png
    ├── 05_routeur_routes.png
    ├── 06_dhcp_pools.png
    ├── 07_dhcp_clients.png
    ├── 08_ping.png
    └── 09_traceroute.png	
