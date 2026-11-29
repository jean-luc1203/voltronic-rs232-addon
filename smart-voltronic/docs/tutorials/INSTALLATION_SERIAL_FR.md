# 🔌 Installation Serial — USB / RS232

[← Retour au README](../../../README.md) · [English](INSTALLATION_SERIAL_EN.md)

La connexion directe est recommandée lorsque l'onduleur est proche du serveur Home Assistant. Aucun ESP32 ni flasher n'est nécessaire.

## Matériel commun et câblage RS232

Utilisez le câble COM Voltronic adapté à votre modèle. Le connecteur RJ45 ne signifie pas Ethernet : vérifiez le brochage avant tout branchement. Débranchez le câble de communication et l'alimentation de l'adaptateur avant de modifier le câblage. N'ouvrez pas l'onduleur.

### Câble RJ45 de communication

![Câble RJ45](../images/cable-rj45-inside.jpg)

### Adaptateur RJ45 / DB9

![Adaptateur DB9](../images/cable-rj45-db9.jpg)

### Brochage RJ45 / DB9

![Brochage](../images/cable-rj45-db9-pinout.jpg)

Le schéma est un exemple : vérifiez sa compatibilité avec votre onduleur et votre adaptateur.

## Adaptateur USB / RS232

Utilisez un adaptateur RS232 véritable (par exemple FTDI ou PL2303), pas un adaptateur USB-TTL.

![Adaptateur USB RS232](../images/usb-rs232-adapter.png)

```text
Onduleur COM → câble RJ45/DB9 compatible → USB RS232 → Home Assistant
```

## Configuration Home Assistant

1. Installez Smart Voltronic et configurez le broker MQTT, son port, son utilisateur et son mot de passe.
2. Branchez l'adaptateur USB au serveur Home Assistant.
3. Dans **Paramètres → Système → Matériel**, affichez le matériel et relevez le chemin `/dev/serial/by-id/…` correspondant à l'adaptateur.
4. Dans la configuration de l'add-on, sélectionnez `serial` pour l'onduleur concerné et renseignez son port série. Exemple :

```yaml
inv1_link: serial
inv1_serial_port: /dev/serial/by-id/usb-FTDI_EXEMPLE
```

Remplacez le chemin par celui de votre adaptateur. Pour les autres emplacements, utilisez les champs `inv2_*` et `inv3_*`. Sélectionnez `disabled` pour les emplacements inutilisés. Conservez les réglages existants des autres onduleurs.

Le protocole de référence utilise 2400 bauds, 8 bits, sans parité, 1 bit d'arrêt, sans contrôle de flux. Vérifiez la compatibilité du modèle.

## Vérification et dépannage

- Enregistrez puis redémarrez l'add-on. Consultez ses journaux.
- Vérifiez la découverte MQTT et les mesures dans Home Assistant. N'utilisez pas simultanément deux lecteurs sur le même port COM de l'onduleur.
- Si aucune donnée ne remonte : vérifiez le chemin USB, le câble, le brochage, le chipset, l'accès au port par l'add-on et les identifiants MQTT. Fermez tout autre logiciel utilisant le port.
- Si certaines mesures ou commandes sont absentes, vérifiez le modèle et le firmware. Utilisez le mode legacy ou deux choix uniquement si nécessaire.
- Avant d'activer des automatismes critiques, testez un réglage non critique, vérifiez sa relecture réelle et restaurez sa valeur initiale.

Autres connexions : [Gateway](INSTALLATION_GATEWAY_FR.md) · [ESP32-S3](INSTALLATION_ESP32_FR.md).
