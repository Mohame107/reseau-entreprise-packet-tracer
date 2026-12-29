# Réseau d'entreprise sur trois étages (Cisco Packet Tracer)

Projet d'apprentissage : relier trois étages, séparer les services par VLAN et contrôler les accès avec des ACL.

![Topologie](images/Topologie.jpeg)

## Technologies

- VLAN, trunk 802.1Q et routage inter-VLAN (router-on-a-stick)
- OSPF, zone 0
- DHCP pour le Wi-Fi invité
- ACL étendues et standard
- SSH pour l'administration des routeurs

## Plan d'adressage

| Étage | VLAN | Service | Réseau |
| --- | --- | --- | --- |
| 1 | 50 | R&D | 192.168.5.0/24 |
| 1 | 60 | Logistics | 192.168.6.0/24 |
| 1 | 70 | HR | 192.168.7.0/24 |
| 1 | 91 | Invités | 192.168.91.0/24 |
| 2 | 20 | IT | 192.168.2.0/24 |
| 2 | 30 | Sales | 192.168.3.0/24 |
| 2 | 40 | Finance | 192.168.4.0/24 |
| 2 | 92 | Invités | 192.168.92.0/24 |
| 3 | 10 | Serveurs | 192.168.1.0/24 |
| 3 | 80 | Admin | 192.168.8.0/24 |
| 3 | 93 | Invités | 192.168.93.0/24 |

Liaisons série : R1 – R2 en 10.10.2.0/24 et R2 – R3 en 10.10.3.0/24.

## Politique de sécurité

| Source | Accès autorisé |
| --- | --- |
| IT et Admin | Tous les services internes, SSH sur les routeurs |
| HR, R&D, Logistics, Sales, Finance | Serveur web et imprimante uniquement |
| Invités | Aucun réseau interne |

## Principaux tests

| Depuis | Vers | Test | Résultat |
| --- | --- | --- | --- |
| HR | Serveur web | HTTP | Autorisé |
| HR | Finance | Ping | Bloqué |
| IT | HR | Ping | Autorisé |
| HR | IT | Ping | Bloqué |
| Invités | R&D | Ping | Bloqué |
| Invités | Serveur web | HTTP | Bloqué |
| IT | R1 | SSH | Autorisé |
| HR | R1 | SSH | Bloqué |

![Ping bloqué par une ACL](images/ping-bloque.png)

## Ce que j'ai appris

- **Penser au retour :** une ACL étendue ne mémorise pas les connexions. Il faut autoriser les réponses avec `echo-reply` et `established`.
- **L'ordre compte :** le routeur s'arrête à la première règle qui correspond.
- **Bien lire un ping :** `Destination host unreachable` envoyé par un routeur n'est pas une réussite.

## Contenu du dépôt

- `projet.pkt` : la maquette Packet Tracer
- `configs/` : la configuration des routeurs et des switchs, sans les mots de passe
- `images/` : la topologie et les captures des tests

## Pistes d'amélioration

- Ajouter une sortie Internet avec NAT
- Créer un Wi-Fi séparé pour les employés
- Ajouter un VLAN de gestion pour les switchs

Projet réalisé avec l'aide d'une IA pour l'énoncé et les corrections.
