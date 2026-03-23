# Simulation Réseau Cisco - VLANs et Router-on-a-Stick

## Description

**Simulation réseau d’entreprise sous Cisco Packet Tracer**

Ce projet montre la configuration d’un réseau avec deux VLANs (VLAN 10 IT et VLAN 20 RH), un serveur et un routage inter-VLAN via un **router-on-a-stick**.

- Les **PC** sont connectés aux VLANs correspondants.  
- Les **switches** sont interconnectés avec des trunks 802.1Q pour faire circuler tous les VLANs.  
- Le **routeur** gère le routage entre VLANs, permettant à tous les clients de communiquer avec le serveur.  
- Les **tests ping** ont validé la connectivité entre tous les appareils.

Ce projet illustre la mise en place pratique de VLANs, trunks, routage inter-VLAN et configuration DHCP/statique pour un réseau d’entreprise.

---

## Topologie et configuration des appareils

| Appareil     | Interface      | VLAN  | IP Address       | Default Gateway   | Rôle                       |
|-------------|---------------|-------|----------------|-----------------|----------------------------|
| PC0         | Fa0/2         | 20    | 192.168.20.2   | 192.168.20.1    | Client VLAN RH             |
| PC1         | Fa0/1         | 10    | 192.168.10.2   | 192.168.10.1    | Client VLAN IT             |
| PC2         | Fa0/3         | 10    | 192.168.10.3   | 192.168.10.1    | Client VLAN IT             |
| PC3         | Fa0/4         | 20    | 192.168.20.3   | 192.168.20.1    | Client VLAN RH             |
| Switch0     | G0/1           | Trunk | N/A             | N/A             | Interconnexion Switch0↔Switch1 |
| Switch1     | G0/1           | Trunk | N/A             | N/A             | Interconnexion Switch1↔Switch0 |
| Router      | G0/0.10        | 10    | 192.168.10.1    | N/A             | Router-on-a-stick VLAN10   |
| Router      | G0/0.20        | 20    | 192.168.20.1    | N/A             | Router-on-a-stick VLAN20   |
| Serveur     | Fa0            | 10    | 192.168.10.10   | 192.168.10.1    | Serveur DHCP / statique    |

---

## Fichiers inclus dans le projet

- `PacketTracer/TP_Simulation.pkt` → fichier Packet Tracer complet  
- `Config/switch0_config.txt` → configuration Switch0  
- `Config/switch1_config.txt` → configuration Switch1  
- `Config/router_config.txt` → configuration Router  
- `Config/server_config.txt` → configuration serveur  
- `README.md` → ce fichier explicatif

---

## Test de connectivité

- Tous les PCs peuvent **pinguer leur gateway** respective.  
- Tous les PCs peuvent **pinguer le serveur** dans VLAN10.  
- Routage inter-VLAN confirmé grâce aux pings entre VLANs.

---

## Notes

Ce projet est idéal pour illustrer :

- La création et gestion de VLANs  
- La configuration de trunks 802.1Q  
- La mise en place d’un routage inter-VLAN via router-on-a-stick  
- La gestion IP statique et DHCP dans un réseau simulé  