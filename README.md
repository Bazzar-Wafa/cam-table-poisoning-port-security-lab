# CAM Table Poisoning & Port Security – Lab GNS3
Lab GNS3 : attaque CAM Table Poisoning et prévention avec Port Security

Lab de sécurité réseau (niveau 2) réalisé sous GNS3 : simulation d'une attaque
d'empoisonnement de la table CAM d'un switch et mise en place de Port Security.

> ⚠️ Projet strictement pédagogique, réalisé dans un environnement de
> laboratoire isolé. Ne pas reproduire sur un réseau sans autorisation.

## Objectifs
- Comprendre le fonctionnement de la table CAM d'un switch
- Réaliser une attaque CAM Table Poisoning avec un paquet forgé
- Observer l'impact : corruption de la table et déni de service
- Prévenir l'attaque avec Port Security (modes Restrict et Shutdown)

## Environnement
- GNS3, switch Cisco vIOS-L2
- Host A : VM Windows 10 (attaquant) avec CommView
- Host B et Host C : VPCS
- Réseau 192.168.1.0/24

## Déroulement
1. **État initial** : relevé de la table CAM (`show mac address-table`)
2. **Attaque** : paquet ICMP forgé avec l'adresse MAC source de Host B,
   envoyé depuis le port de Host A
3. **Impact** : MAC de Host B associée au mauvais port, ping Host C → Host B en timeout
4. **Défense** : Port Security sur Gi0/2
   - `restrict` : violations journalisées, paquets rejetés, service maintenu
   - `shutdown` : port en `err-disabled`, réactivation manuelle nécessaire

## Résultats
| Mode     | Comportement                              | Disponibilité     |
|----------|-------------------------------------------|-------------------|
| Aucun    | Table CAM corrompue, DoS sur Host B       | Dégradée          |
| Restrict | Violations journalisées, trafic rejeté    | Maintenue         |
| Shutdown | Port err-disabled                         | Port coupé        |

## Contenu
- 📄 [Rapport complet (PDF)](./Rapport_TP_CAM_Table_Poisoning_BAZZAR_WAFA.pdf)
- ⚙️ [Configurations Cisco](./configs/port-security.txt)

## Compétences mises en œuvre
Sécurité réseau L2 · Cisco IOS · GNS3 · Port Security · Analyse de trafic (CommView)

## Auteure
Wafa Bazzar – Étudiante ingénieure en Réseaux & Télécoms, option Cybersécurité (EMI, Rabat)
