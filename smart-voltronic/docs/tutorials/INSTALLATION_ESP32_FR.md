# Installation d'une passerelle ESP32-S3 pour Smart Voltronic

[← Retour au README](../../../README.md) · [English](INSTALLATION_ESP32_EN.md)

> **Version bêta — installation sur ESP32-S3 neuf.** Le flasher Windows Voltronic 0.3.10 Dual OTA contient directement le firmware précompilé et est disponible sur GitHub. La validation sur une carte physique reste nécessaire avant diffusion générale.

## 1. Principe

La passerelle ESP32-S3 communique avec le port RS232 de l'onduleur et fournit les mesures à Smart Voltronic sur le réseau Wi-Fi local. Home Assistant conserve ses entités MQTT. Une passerelle par onduleur. L'application Android et un VPN ne sont pas nécessaires au fonctionnement local de l'add-on. Ne pas exposer le port HTTP de la passerelle sur Internet.

## 2. Matériel

- ESP32-S3 N16R8 (16 Mo flash, 8 Mo PSRAM).
- Convertisseur MAX3232 RS232 / TTL compatible 3,3 V (interface DB9 si adaptée au câble).
- Quatre fils Dupont adaptés aux connecteurs.
- Câble de communication RS232 compatible avec le modèle exact de l'onduleur (souvent DB9/RJ45, pas Ethernet).
- Câble USB de données et alimentation USB 5 V adaptée à la carte.
- PC Windows, réseau Wi-Fi 2,4 GHz et accès à la box pour réserver une IP DHCP.

### Les deux composants principaux

| ESP32-S3 N16R8 | Convertisseur MAX3232 RS232 / TTL 3,3 V |
| --- | --- |
| ![Carte ESP32-S3 N16R8](../images/esp32-s3-board.jpg) | ![Convertisseur MAX3232](../images/max3232-rs232-ttl.jpg) |

Le MAX3232 doit être compatible avec une alimentation et des signaux TTL de 3,3 V. Un MAX232 classique 5 V ne convient pas à ce montage.

## 3. Câblage

### Schéma de raccordement complet

![Schéma ESP32-S3, MAX3232 DB9 et onduleur Voltronic RJ45](../images/shema.png)

Le connecteur DB9 est du côté MAX3232 ; le RJ45 est du côté port COM de l'onduleur dans ce montage. Ce schéma est une illustration de principe, pas le brochage physique de la carte : repérez les GPIO sur la sérigraphie de votre ESP32. Le sens des signaux est **GPIO17 TX → RX du MAX3232** et **TX du MAX3232 → GPIO16 RX**. Le câble RS232 est bidirectionnel.

> **Attention :** ne jamais connecter le port RS232 directement aux GPIO de l'ESP32. Le MAX3232 est indispensable. Le port COM RJ45 n'est pas un port Ethernet.

```text
Home Assistant <-- Wi-Fi 2,4 GHz --> ESP32-S3
                                     | UART TTL 3,3 V
                                     v
                                   MAX3232
                                     | RS232 (câble COM compatible)
                                     v
                                   Onduleur
```

Débrancher l'alimentation de la passerelle et déconnecter le câble COM avant de câbler. Ne pas ouvrir l'onduleur ni intervenir sur ses connexions de puissance.

| ESP32-S3 | MAX3232 côté TTL |
|---|---|
| 3V3 | VCC (module compatible 3,3 V) |
| GND | GND |
| GPIO17 (TX) | RX |
| GPIO16 (RX) | TX |

Relier le côté RS232 du MAX3232 au port COM de l'onduleur avec le câble spécifique. Vérifier les sens TX/RX et le brochage DB9/RJ45 du modèle ; les connecteurs RJ45 ne garantissent pas la compatibilité. Ne jamais connecter directement des niveaux RS232 aux GPIO. Paramètres UART : 2400 bauds, 8 bits, sans parité, 1 bit stop, sans contrôle de flux.

### Câble de communication Voltronic (exemples du dépôt)

| Câble RJ45 COM | Adaptateur RJ45 / DB9 |
| --- | --- |
| ![Câble RJ45](../images/cable-rj45-inside.jpg) | ![Adaptateur DB9](../images/cable-rj45-db9.jpg) |

![Exemple de brochage RJ45 / DB9](../images/cable-rj45-db9-pinout.jpg)

Ces illustrations montrent le câble RS232, pas un câble réseau. Vérifiez le brochage de votre modèle et du MAX3232. L'adaptateur USB-RS232 utilisé dans le tutoriel Serial n'est pas nécessaire pour l'ESP32.

## 4. Télécharger le flasher Windows

**[Télécharger SmartEnergyFlasher.exe — Voltronic 0.3.10 Dual OTA bêta](https://github.com/tapion69/smart-energy-android/releases/download/flasher-voltronic-v0.3.10/SmartEnergyFlasher.exe)**

[Notes de version](https://github.com/tapion69/smart-energy-android/releases/tag/flasher-voltronic-v0.3.10). Ne pas utiliser l’ancien flasher 0.3.14.2, qui contient Voltronic 0.3.8.

**Le firmware Voltronic est déjà précompilé et intégré dans le nouveau flasher.** Il n'y a aucun fichier `.bin` à télécharger, aucune adresse mémoire à saisir, ni Arduino IDE, Python ou ESP-IDF à installer. L'exécutable contient le firmware, le bootloader et la table de partitions Dual OTA nécessaires à l'installation FACTORY. Il permet ainsi de préparer directement une carte vierge compatible avec les futures mises à jour OTA.

Le flasher est commun aux équipements JK, VPN et onduleurs : sélectionner impérativement **Onduleurs → Voltronic / Axpert**, et non un autre équipement. Vérifier la provenance du fichier et le SHA-256 si publié avec la release. Le mode APP-ONLY USB de Voltronic est bloqué dans ce nouveau flasher ; il ne faut pas l'utiliser pour mettre à jour une carte Dual OTA.

## 5. Préparer une carte neuve par USB

1. Brancher un seul ESP32-S3 au PC par un câble USB de données.
2. Ouvrir SmartEnergyFlasher.exe, sélectionner le port COM correspondant.
3. Choisir l'onglet **Onduleurs**, puis **Voltronic / Axpert**. Vérifier que la carte est bien une **ESP32-S3 N16R8**.
4. Sélectionner **Nouvel ESP32-S3 — FACTORY** uniquement pour une carte vierge. Ce mode remplace les partitions et les données de configuration. Pour une carte existante, suivre la procédure de mise à jour compatible avec son partitionnement ; ne pas utiliser FACTORY pour une mise à jour normale.
5. Saisir le nom de la passerelle (ex. Onduleur1), le SSID Wi-Fi 2,4 GHz, le mot de passe Wi-Fi, et un code d'accès privé de 8 à 32 caractères ASCII imprimables sans espace (16 à 32 aléatoires recommandés).
6. Cliquer sur **Flasher onduleur S3**, confirmer et suivre les indications de l'outil. Ne pas débrancher le câble pendant l'opération. Le provisionnement USB doit confirmer l'enregistrement de la configuration et le redémarrage (`SEVOLT_OK_REBOOT`).
7. Si la carte n'est pas détectée, vérifier le câble et le port USB approprié à la carte, actualiser la liste COM. Si nécessaire, suivre la procédure BOOT/RESET du fabricant pour entrer en mode téléchargement. Pour un firmware Voltronic existant, la récupération du provisionnement USB se fait en redémarrant puis en maintenant BOOT environ 3 secondes dans les 9 premières secondes (selon le firmware documenté).
8. Relever l'adresse IP de la passerelle dans la liste des équipements de la box ; réserver cette adresse DHCP. Ne pas communiquer le mot de passe Wi-Fi ni le code dans des captures ou journaux publics.

## 6. Configurer Home Assistant

Dans Smart Voltronic, Configuration, choisir le numéro d'onduleur à migrer. Ne pas faire interroger simultanément le même port COM par l'ancienne passerelle et l'ESP32.

```yaml
inv1_link: esp32
inv1_esp_host: "192.168.1.100" # exemple, remplacer par l'adresse réelle
inv1_esp_port: 18081
inv1_esp_code: "REMPLACER_PAR_LE_CODE_PRIVE"
inv1_esp_write_enabled: false
```

Conserver le reste des options (MQTT, licence, paramètres batterie, dashboard, etc.). Enregistrer et redémarrer l'add-on. Pour les autres onduleurs, conserver leurs modes Serial/Gateway ou utiliser les champs inv2_/inv3_. Chaque ESP possède sa propre IP et son code. Le mode disabled est disponible dans la nouvelle configuration.

Commencer impérativement en lecture seule. Vérifier les remontées PV, batterie, réseau, consommation et paramètres, puis les diagnostics de communication. Activer `inv1_esp_write_enabled: true` seulement après validation du firmware et du matériel. Tester un réglage non critique autorisé par le constructeur, vérifier sa relecture puis restaurer la valeur initiale. Vérifier ensuite les automatismes importants avec confirmation effective de l'état. Les commandes prises en charge dépendent du firmware et du modèle ; une écriture en échec ne doit pas être considérée comme appliquée.

## 7. Dépannage

| Symptôme | Vérification |
|---|---|
| Aucun port COM | Câble USB de données, port USB de la carte, pilote adapté, BOOT/RESET si nécessaire |
| ESP absent du Wi-Fi | SSID 2,4 GHz, mot de passe, couverture, réseau local |
| HA ne rejoint pas l'ESP | IP actuelle, port 18081, code identique au flash, isolation réseau |
| Wi-Fi OK mais aucune mesure | Câble COM, MAX3232, GND, TX/RX, brochage, UART |
| Écriture refusée | Autorisation dans l'add-on, version firmware, paramètre réellement supporté |
| Déconnexion | Voltronic Doctor si activé et disponible, Wi-Fi, alimentation, file d'attente et état confirmé |

Test local facultatif dans PowerShell :

```powershell
$ip = Read-Host "IP locale de l'ESP32"
$code = Read-Host "Code de l'ESP32"
Invoke-RestMethod -Uri "http://${ip}:18081/api/v1/info" -Headers @{"X-Setup-Code"=$code}
Invoke-RestMethod -Uri "http://${ip}:18081/api/v1/diagnostics" -Headers @{"X-Setup-Code"=$code}
Remove-Variable code
```

Ne pas publier les réponses brutes contenant des informations d'identification. En cas d'échec, désactiver les écritures et revenir à la connexion précédente si nécessaire.

## 8. Mise à jour ultérieure

Sur un module Dual OTA compatible, la mise à jour OTA est volontaire via l'application Smart Energy compatible ; vérifier la version et le partitionnement. Ne jamais flasher une image OTA comme image FACTORY. Pour une carte déjà configurée, ne jamais utiliser FACTORY ou APP-ONLY USB. Un ancien partitionnement single-app peut nécessiter le bouton **Préparer OTA Voltronic (USB + sauvegarde NVS)** ; respecter les vérifications de compatibilité et ne jamais contourner un refus. Ne jamais partager la sauvegarde NVS, qui contient les identifiants privés.

## Sources techniques

- [Documentation firmware et câblage](https://github.com/tapion69/smart-energy-android/blob/flasher-vpn-ota-bootstrap-v0.3.14.2/firmware/voltronic-esp32/README.md)
- [Documentation du flasher](https://github.com/tapion69/smart-energy-android/blob/flasher-vpn-ota-bootstrap-v0.3.14.2/tools/windows-flasher/README.md)
- [Source firmware 0.3.10](https://github.com/tapion69/smart-energy-android/blob/voltronic-v0.3.10/firmware/voltronic-esp32/main/main.c)
- [Configuration add-on Jean-Luc](https://github.com/jean-luc1203/voltronic-rs232-addon/blob/6051616a6c4925f75e805a89ffdc6ae2f06ef63a/smart-voltronic/config.yaml)

Autres connexions : [Serial](INSTALLATION_SERIAL_FR.md) · [Gateway](INSTALLATION_GATEWAY_FR.md).
