# 🌐 Installation Gateway — TCP/IP

[← Retour au README](../../../README.md) · [English](INSTALLATION_GATEWAY_EN.md)

Une passerelle RS232/TCP transparente permet de connecter un onduleur distant au réseau local. Exemples de passerelles : Elfin EE10A et EW10A. Aucun ESP32 ni flasher n'est nécessaire.

## Matériel commun et câblage RS232

Utilisez le câble COM Voltronic adapté à votre modèle. Le connecteur RJ45 ne signifie pas Ethernet : vérifiez le brochage avant tout branchement. Débranchez le câble de communication et l'alimentation de l'adaptateur avant de modifier le câblage. N'ouvrez pas l'onduleur.

### Câble RJ45 de communication

![Câble RJ45](../images/cable-rj45-inside.jpg)

### Adaptateur RJ45 / DB9

![Adaptateur DB9](../images/cable-rj45-db9.jpg)

### Brochage RJ45 / DB9

![Brochage](../images/cable-rj45-db9-pinout.jpg)

Le schéma est un exemple : vérifiez sa compatibilité avec votre onduleur et votre adaptateur.

## Passerelle réseau

![Passerelle réseau](../images/gateway.jpg)

```text
Onduleur COM → câble RS232 compatible → Gateway TCP/IP → réseau local → Home Assistant
```

## Configuration de la passerelle

Dans l'interface de configuration propre à votre passerelle, renseignez :

| Réglage | Valeur de référence |
| --- | --- |
| Interface | RS232 |
| Débit | 2400 bauds |
| Bits de données | 8 |
| Parité | Aucune |
| Bits d'arrêt | 1 |
| Contrôle de flux | Aucun |
| Mode réseau | TCP Server |
| Port TCP | 8899 (ou celui que vous avez configuré) |
| Protocole | Transparent, sans encapsulation supplémentaire |

Connectez la passerelle au réseau local, relevez son adresse IP et privilégiez une réservation DHCP. Home Assistant doit pouvoir joindre cette adresse et ce port. Ne redirigez pas le port TCP vers Internet.

## Configuration Home Assistant

Installez Smart Voltronic et configurez le broker MQTT, son port, son utilisateur et son mot de passe. Sélectionnez `gateway` pour l'onduleur concerné. Exemple :

```yaml
inv1_link: gateway
inv1_gateway_host: "192.168.1.40"
inv1_gateway_port: 8899
```

Remplacez l'adresse et le port par les valeurs réelles. Utilisez `inv2_*` ou `inv3_*` pour les autres onduleurs et `disabled` pour les emplacements inutilisés. Conservez les autres réglages.

## Vérification et dépannage

- Enregistrez puis redémarrez l'add-on. Consultez ses journaux et vérifiez les données MQTT dans Home Assistant.
- Si la connexion TCP échoue, vérifiez l'adresse, le port, le mode TCP Server, le réseau et le pare-feu. Depuis un PC Windows du même réseau : `Test-NetConnection 192.168.1.40 -Port 8899` (adapter l'adresse et le port). Un port ouvert ne prouve pas que le RS232 communique.
- Si le TCP répond mais que les données ne remontent pas : vérifiez le brochage, le câble, les paramètres série, le mode transparent et l'absence d'un autre client actif. Testez en Serial direct si nécessaire.
- Avant de confier des automatismes critiques à la passerelle, testez un réglage non critique, vérifiez sa relecture réelle et restaurez la valeur initiale.

Autres connexions : [Serial](INSTALLATION_SERIAL_FR.md) · [ESP32-S3](INSTALLATION_ESP32_FR.md).
