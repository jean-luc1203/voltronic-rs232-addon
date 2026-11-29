# 🔋 Smart Voltronic – Add-on Home Assistant

Surveillez et contrôlez vos **onduleurs Voltronic / Axpert** directement depuis Home Assistant : découverte MQTT automatique, apprentissage des commandes, trois modes de connexion et dashboards Premium optionnels.

🇬🇧 [English documentation](../README.md)

## ☕ Soutenir le développement

Smart Voltronic est un projet open source développé sur le temps libre.

Si vous le trouvez utile, vous pouvez soutenir son développement et débloquer les fonctionnalités Premium :

<a href="https://ko-fi.com/tapion69">
  <img src="docs/images/kofi-button.png" width="300" alt="Soutenir Smart Voltronic sur Ko-fi">
</a>

![Home Assistant](https://img.shields.io/badge/Home%20Assistant-Addon-blue)
![Voltronic](https://img.shields.io/badge/Onduleur-Voltronic-orange)
![MQTT](https://img.shields.io/badge/MQTT-D%C3%A9couverte%20automatique-green)
![ESP32](https://img.shields.io/badge/ESP32--S3-Wi--Fi-0078D4)
![Premium](https://img.shields.io/badge/Premium-Disponible-gold)

## 💬 Communauté et assistance

Rejoignez la communauté **Simply Home Energy** pour obtenir de l'aide, partager votre installation, proposer des améliorations et suivre les nouveautés : [Discord](https://discord.gg/nwVmvxYJa5).

Pour signaler un bug ou un problème de compatibilité : [GitHub Issues](https://github.com/jean-luc1203/voltronic-rs232-addon/issues).

---

## 🚀 Nouveautés

- **Connexion ESP32-S3 en Wi-Fi**, en complément des modes Serial et Gateway TCP/IP.
- Jusqu'à trois onduleurs configurables indépendamment, avec possibilité de désactiver les emplacements inutilisés.
- Traitement prioritaire et ordonné des changements de paramètres, avec vérification par relecture lorsque celle-ci est prise en charge.
- Amélioration du diagnostic de communication et gestion des commandes ESP32 différées.
- Dashboards HTML Premium adaptés aux différentes tailles d'écran et Voltronic Doctor.

> [!IMPORTANT]
> Le mode ESP32 et le firmware Voltronic 0.3.10 sont en phase de validation sur le terrain. Le flasher Windows est disponible en bêta. Vérifiez l'état réel de l'onduleur après chaque modification, notamment avant d'utiliser des automatismes critiques.

## 🔌 Choisissez votre mode de connexion

| Matériel | Connexion | Tutoriels d'installation |
| --- | --- | --- |
| <img src="docs/images/usb-rs232-adapter.png" width="135" alt="Adaptateur USB RS232"> | **Serial — USB / RS232**<br>Connexion directe à Home Assistant, idéale lorsque l'onduleur est à proximité. | [🇫🇷 Français](docs/tutorials/INSTALLATION_SERIAL_FR.md) · [🇬🇧 English](docs/tutorials/INSTALLATION_SERIAL_EN.md) |
| <img src="docs/images/gateway.jpg" width="135" alt="Passerelle réseau RS232"> | **Gateway — TCP/IP**<br>Connexion via une passerelle réseau RS232 (Elfin, USR…). | [🇫🇷 Français](docs/tutorials/INSTALLATION_GATEWAY_FR.md) · [🇬🇧 English](docs/tutorials/INSTALLATION_GATEWAY_EN.md) |
| <img src="docs/images/esp32-s3-board.jpg" width="135" alt="Carte ESP32-S3"> | **ESP32-S3 — Wi-Fi**<br>Passerelle indépendante équipée du firmware Voltronic. | [🇫🇷 Français](docs/tutorials/INSTALLATION_ESP32_FR.md) · [🇬🇧 English](docs/tutorials/INSTALLATION_ESP32_EN.md) |

Vous pouvez combiner ces trois modes sur des onduleurs différents. Si vous utilisez déjà une connexion Serial ou Gateway, vous n'avez pas besoin d'acheter un ESP32.

### 📥 Flasher Windows — ESP32-S3

**[Télécharger SmartEnergyFlasher.exe — Voltronic 0.3.10 Dual OTA (bêta)](https://github.com/tapion69/smart-energy-android/releases/download/flasher-voltronic-v0.3.10/SmartEnergyFlasher.exe)** · [Notes de version](https://github.com/tapion69/smart-energy-android/releases/tag/flasher-voltronic-v0.3.10)

Le firmware Voltronic est **déjà précompilé et intégré dans le flasher**. Aucun fichier `.bin` supplémentaire à télécharger, ni Arduino IDE, Python ou ESP-IDF à installer. Le tutoriel ESP32 détaille le matériel, le câblage, le flash initial et les mises à jour.

L'application Android et la passerelle VPN ne sont pas nécessaires pour une utilisation locale avec Home Assistant.

## 🏠 Installer dans Home Assistant

[![Ajouter le dépôt dans Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fjean-luc1203%2Fvoltronic-rs232-addon)

Ajoutez le dépôt à la boutique des modules complémentaires, puis installez **Voltronic - Axpert rs232 wired management**. Un broker MQTT fonctionnel et ses identifiants sont nécessaires. Suivez le tutoriel correspondant à votre mode de connexion.

Architectures prises en charge : AMD64 et AArch64.

---

## 🖥️ Dashboards Smart Energy

### 🏠 Dashboard HTML Premium — Smart Energy House

Une vue complète de votre installation : production solaire, batteries, réseau et consommation de la maison.

![Dashboard Smart Energy House](docs/images/dashboard%20house.png)

### ⚡ Dashboard HTML Premium — Global Flow

Visualisation en temps réel des flux d'énergie, de la répartition des puissances et des historiques.

![Dashboard Global Flow](docs/images/dashboard%20flux.png)

Le paramètre `dashboard_output` permet de choisir Lovelace (`lovelace`), HTML (`html`), les deux (`both`) ou de désactiver la génération (`disabled`). Les dashboards HTML Premium sont adaptés aux PC, tablettes et smartphones, disponibles en français et en anglais, et s'intègrent aux modules Smart Energy compatibles.

### 📸 Aperçus dans Home Assistant

| Informations de l'appareil | Paramètres de l'onduleur |
| --- | --- |
| ![Informations de l'appareil](docs/images/dashboard-overview.png) | ![Paramètres de l'onduleur](docs/images/inverter-settings.png) |
| **Suivi des puissances** | **Production solaire** |
| ![Suivi des puissances](docs/images/inverter-power.png) | ![Production solaire](docs/images/inverter-pv.png) |

## ✨ Fonctionnalités principales

| Surveillance | Contrôle et compatibilité |
| --- | --- |
| Puissances PV, batterie, réseau et consommation | Priorités de sortie et de charge |
| Tensions, courants, SOC et températures | Type de batterie, tensions de charge et limites de courant |
| Compteurs d'énergie, alarmes et états de fonctionnement | Apprentissage des commandes et vérification par relecture |
| Découverte MQTT automatique | Modes moderne, legacy et priorité à deux choix |
| Diagnostic des communications | Jusqu'à trois onduleurs configurés indépendamment |

Les entités MQTT sont créées automatiquement dans Home Assistant : capteurs, nombres, sélecteurs, interrupteurs et capteurs binaires. Aucun YAML manuel n'est nécessaire pour créer ces entités.

Les mesures, paramètres disponibles et fréquences de rafraîchissement dépendent du modèle, du firmware et du transport. Les écritures ESP32 sont désactivées par défaut. Une commande non prise en charge ou non confirmée ne doit pas être considérée comme appliquée.

### 🧠 Apprentissage automatique des commandes

Smart Voltronic s'adapte aux commandes réellement prises en charge par votre onduleur et construit des profils de compatibilité.

- **Mode moderne (`modern`)** : recommandé pour les firmwares récents.
- **Mode legacy (`legacy_usb_sub_sbu`)** : à utiliser uniquement lorsque le modèle ancien nécessite cette compatibilité.
- **Priorité à deux choix** : à activer uniquement pour les modèles limités à deux modes de priorité de sortie.

La compatibilité des écritures via ESP32 peut différer de celle des connexions Serial ou Gateway.

### 🩺 Voltronic Doctor (Premium)

Le dashboard de diagnostic de communication permet de visualiser l'activité des transports, les timeouts, les statistiques de commandes et de réponses, l'arrêt nocturne et l'état des files d'attente. Activez `dashboard_diag_communication` dans la configuration de l'add-on pour en bénéficier.

## ⭐ Gratuit ou Premium ?

**Smart Voltronic reste entièrement fonctionnel sans Premium.** Les valeurs natives de l'onduleur sont toujours utilisées en priorité. Premium apporte des calculs complémentaires lorsque les données nécessaires sont disponibles.

| Fonctionnalité | Gratuit | Premium |
| --- | --- | --- |
| Énergie PV et consommation journalières | ✅ | ✅ |
| Énergie PV et consommation mensuelles / annuelles | Valeurs natives si disponibles | Calcul de remplacement si absent et possible |
| Charge / décharge batterie journalière | ✅ | ✅ |
| Énergie batterie mensuelle / annuelle | — | ✅ |
| Énergie réseau journalière | Si fournie par l'onduleur | Si fournie par l'onduleur |
| Énergie réseau mensuelle / annuelle | Valeurs natives si disponibles | Calcul de remplacement si données suffisantes |
| Indicateurs de santé batterie et onduleur | — | ✅ |
| Répartition journalière solaire / batterie / réseau (%) | — | ✅ |
| Dashboards avancés et diagnostics Premium | — | ✅ |

L'énergie réseau ne peut pas être estimée de manière fiable si les données nécessaires ne sont pas fournies. Les indicateurs de santé sont uniquement informatifs.

### 🔑 Activer Premium

1. Dans Home Assistant, ouvrez **Paramètres → Appareils et services → MQTT → Smart Voltronic System**.
2. Relevez le capteur **Install ID**.
3. Achetez Premium sur [Ko-fi](https://ko-fi.com/tapion69) en communiquant votre Install ID.
4. Renseignez la clé reçue dans la configuration de l'add-on :

   ```yaml
   premium_key: VOTRE_CLE_PREMIUM
   ```

5. Redémarrez l'add-on.

### 🎨 Cartes Lovelace personnalisées (facultatives)

Pour profiter du dashboard Lovelace visuel complet, installez manuellement les cartes `mini-graph-card`, `apexcharts-card` et `card-mod` via HACS, puis activez :

```yaml
dashboard_custom_cards_installed: true
```

Si ces cartes ne sont pas installées, laissez `dashboard_custom_cards_installed: false` pour utiliser le dashboard de secours avec les cartes natives Home Assistant. L'installation manuelle évite les problèmes de ressources et de cache liés aux installations automatiques. Les dashboards HTML n'ont pas besoin de ces cartes Lovelace.

## 🔧 Compatibilité

Familles utilisant le protocole Voltronic / Axpert : VM, MKS, MAX, MAX II, MAX IV et clones compatibles. La prise en charge dépend du modèle et du firmware ; une famille compatible ne garantit pas la disponibilité de toutes les commandes et mesures.

[Documentation des paramètres](PARAMETERS.md) · [Historique des versions](CHANGELOG.md)

## ❤️ Participer au projet

Les tests, retours de compatibilité, améliorations de documentation et contributions sont les bienvenus. Les évolutions envisagées comprennent la prise en charge d'autres marques d'onduleurs, des outils autonomes, des diagnostics avancés et des extensions Premium.

Si Smart Voltronic vous aide, ajoutez une étoile au dépôt, partagez vos retours ou soutenez son développement sur [Ko-fi](https://ko-fi.com/tapion69).

**🔋 Contrôle intelligent des onduleurs directement dans Home Assistant.**
