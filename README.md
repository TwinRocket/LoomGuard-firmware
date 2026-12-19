# LoomGuard

[English](#english) | [Français](#français)

## English

LoomGuard is a firmware for [MeshCore](https://github.com/meshcore-dev/MeshCore) **repeaters**, based on MeshCore 1.19.0. It has two goals:

1. **Cope with floods of machine traffic without limiting the network.** No packet type, channel or scope is blocked. A source that sends more than its share of airtime keeps that share, and only the excess is not relayed.
2. **Last longer on battery.** The GPS runs for a few minutes a day instead of all the time, and power saving is on by default on nRF52 boards.

It works with standard MeshCore nodes and apps. You can mix LoomGuard and MeshCore repeaters in the same network.

**[Download the firmware](../../releases)**. This repository holds only this page and the releases. The LoomGuard source code is not published.

LoomGuard is an independent fork. It is not an official MeshCore release and the MeshCore project does not endorse it. Please report LoomGuard problems [here](../../issues), not to MeshCore.

### Differences from MeshCore 1.19

| Function | MeshCore 1.19 | LoomGuard |
|---|---|---|
| Relaying floods | No airtime quota per source | Every source has the same airtime quota. Above it, adverts, channel data and private messages are not relayed |
| Busy network | Fewest hops first | Direct and local traffic first, then chat, then repeater management, then the rest |
| Duplicate detection | Last 160 packets | Last 1024 packets, for 30 minutes |
| Statistics | Counters since boot | Also hourly statistics, read by radio |
| GPS | Off by default; when on, all the time or periodic | By default, one short fix after a power cut, then one every 24 hours |
| Clock on nRF52 | Lost at every reset | Kept across a reset, but not across a power cut |
| Power saving on nRF52 | Off by default | On by default for new installs |

- **The quota:** a source can use 15 seconds of airtime at once, then earns back 1 second every 10 minutes. A source is a node that advertises, a pair of nodes that talk to each other, or a channel.
- **Never refused by the quota:** channel messages, acknowledgements, and the traffic used to manage repeaters (logins, requests, responses and returned paths). Direct traffic is not counted.
- **Remote commands** are private messages. Once you are logged in they usually go direct, so the quota does not apply. `set flood.limit.dm off` stops refusing private messages.

### Settings

Read a setting with `get <key>` and change it with `set <key> <value>`, over USB or from a remote admin session.

| Key | Values | Default | Effect |
|---|---|---|---|
| `flood.limit` | `on`, `off` | `on` | Airtime quota per source |
| `flood.limit.dm` | `on`, `off` | `on` | Private messages follow the quota |
| `flood.congestion` | `on`, `off` | `on` | Order of relays and reserved space when the network is busy |
| `lgstats` | `on`, `admin`, `off` | `on` | Who can read the hourly statistics. With `on`, guests can too, except the pages that identify senders |
| `gps.sched` | `on`, `off` | `on` | Scheduled GPS |

All the MeshCore settings are still there. LoomGuard never changes the duty cycle: set it for your country with `set dutycycle`.

### Install and update

Take the file that has the exact name of your board. An update from MeshCore or from an older LoomGuard keeps the identity, name, password and settings, as long as you do not erase the board. Try it first on a repeater you can reach with a USB cable.

| Board | Over USB | By radio |
|---|---|---|
| **ESP32** (Heltec V3 and V4, LilyGo, Station G2…) | Write the `.bin` file without `merged` at address `0x10000` | Send `start ota` as admin, join the `MeshCore-OTA` Wi-Fi network, open the address given in the reply and upload the same `.bin` file |
| **nRF52** (RAK4631, Heltec T114, SenseCAP Solar…) | Press reset twice quickly, then copy the `.uf2` file to the USB drive that appears | Send `start ota` as admin, then send the `.zip` file with the nRF Device Firmware Update app (Bluetooth) |
| **RP2040** (Pico W, RAK11310…) | Hold BOOTSEL while you plug in the board, then copy the `.uf2` file | Not available |

- **First install on an empty ESP32 board:** write the `-merged.bin` file at address `0x0`. Then set the frequency for your country, the name and the admin password, for example with the [MeshCore configuration page](https://config.meshcore.io).
- **Check the version** with `ver` after an update.
  - After a Wi-Fi update, if you still see the old version, send `reboot`.
  - After a USB update of an ESP32 board that was once updated by Wi-Fi, the old version may still run. Update by Wi-Fi, or write the `-merged.bin` file at `0x0` without erasing the board.
- **If a Bluetooth update fails**, you may need physical access to the board. The [OTAFIX bootloader](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX) lowers that risk.

**To go back to MeshCore,** install the official repeater firmware from the [MeshCore flasher](https://flasher.meshcore.io) without erasing the board. Version 1.17 or later keeps your settings. An older version may bring back old or factory settings, including the default admin password, so check them.

### Known limits

- The quota shares airtime between talkative sources. It is not a defence against a determined attacker.
- On a very busy network, a new private conversation may start with little credit. `set flood.limit.dm off` avoids this.
- At the slowest radio settings (SF12, 62.5 kHz, CR8), the longest adverts, channel data and private messages cost more than the quota, so they are not relayed.
- A GPS that never sees the sky is on about half of the time after a power cut, until the clock is set. Use `clock sync` or `set gps.sched off`.

### Licence

LoomGuard contains MeshCore, Copyright (c) 2025 Scott Powell / rippleradios.com, and its own changes, Copyright (c) 2026 Pascal M, both under the MIT License. The firmware also contains libraries with their own licences. Every release comes with the licence texts and the list of these libraries.

## Français

LoomGuard est un firmware pour les **répéteurs** [MeshCore](https://github.com/meshcore-dev/MeshCore), basé sur MeshCore 1.19.0. Il a deux objectifs :

1. **Tenir face aux floods de trafic machine sans limiter le réseau.** Aucun type de paquet, aucun canal et aucun scope n'est bloqué. Une source qui émet plus que sa part de temps d'antenne garde cette part, et seul l'excédent n'est pas relayé.
2. **Durer plus longtemps sur batterie.** Le GPS fonctionne quelques minutes par jour au lieu de rester allumé, et l'économie d'énergie est activée par défaut sur les cartes nRF52.

Il fonctionne avec les nœuds et les applications MeshCore habituels. Les répéteurs LoomGuard et MeshCore peuvent cohabiter dans un même réseau.

**[Télécharger le firmware](../../releases)**. Ce dépôt ne contient que cette page et les versions publiées. Le code source de LoomGuard n'est pas publié.

LoomGuard est un fork indépendant. Ce n'est pas une version officielle de MeshCore, et le projet MeshCore ne le cautionne pas. Signalez les problèmes de LoomGuard [ici](../../issues), pas à MeshCore.

### Différences avec MeshCore 1.19

| Fonction | MeshCore 1.19 | LoomGuard |
|---|---|---|
| Relais des floods | Pas de quota de temps d'antenne par source | Chaque source a le même quota de temps d'antenne. Au-delà, les annonces, les données de canal et les messages privés ne sont pas relayés |
| Réseau chargé | Le moins de sauts d'abord | Le trafic direct et local d'abord, puis les messages, puis la gestion des répéteurs, puis le reste |
| Détection des doublons | Les 160 derniers paquets | Les 1024 derniers paquets, pendant 30 minutes |
| Statistiques | Compteurs depuis le démarrage | En plus, des statistiques horaires lues par radio |
| GPS | Éteint par défaut ; une fois activé, en permanence ou périodique | Par défaut, une courte acquisition après une coupure de courant, puis une toutes les 24 heures |
| Horloge sur nRF52 | Perdue à chaque reset | Gardée après un reset, mais pas après une coupure de courant |
| Économie d'énergie sur nRF52 | Désactivée par défaut | Activée par défaut sur une nouvelle installation |

- **Le quota :** une source peut utiliser 15 secondes de temps d'antenne d'un coup, puis regagne 1 seconde toutes les 10 minutes. Une source est un nœud qui s'annonce, une paire de nœuds qui se parlent, ou un canal.
- **Ce que le quota ne refuse jamais :** les messages de canal, les accusés de réception, et le trafic qui sert à gérer les répéteurs (connexions, requêtes, réponses et chemins de retour). Le trafic direct n'est pas compté.
- **Les commandes à distance** sont des messages privés. Une fois connecté, elles passent en général en direct et le quota ne s'applique pas. `set flood.limit.dm off` arrête de refuser les messages privés.

### Réglages

Lisez un réglage avec `get <clé>` et modifiez-le avec `set <clé> <valeur>`, par USB ou depuis une session d'administration à distance.

| Clé | Valeurs | Défaut | Effet |
|---|---|---|---|
| `flood.limit` | `on`, `off` | `on` | Quota de temps d'antenne par source |
| `flood.limit.dm` | `on`, `off` | `on` | Les messages privés suivent le quota |
| `flood.congestion` | `on`, `off` | `on` | Ordre des relais et places réservées quand le réseau est chargé |
| `lgstats` | `on`, `admin`, `off` | `on` | Qui peut lire les statistiques horaires. Avec `on`, les invités aussi, sauf les pages qui identifient les émetteurs |
| `gps.sched` | `on`, `off` | `on` | GPS planifié |

Tous les réglages de MeshCore sont toujours là. LoomGuard ne modifie jamais le rapport cyclique (duty cycle) : réglez-le selon votre pays avec `set dutycycle`.

### Installer et mettre à jour

Prenez le fichier qui porte le nom exact de votre carte. Une mise à jour depuis MeshCore ou un LoomGuard plus ancien conserve l'identité, le nom, le mot de passe et les réglages, tant que vous n'effacez pas la carte. Essayez d'abord sur un répéteur que vous pouvez atteindre avec un câble USB.

| Carte | Par USB | Sans fil |
|---|---|---|
| **ESP32** (Heltec V3 et V4, LilyGo, Station G2…) | Écrivez le fichier `.bin` sans `merged` à l'adresse `0x10000` | Envoyez `start ota` en admin, rejoignez le réseau Wi-Fi `MeshCore-OTA`, ouvrez l'adresse donnée dans la réponse et envoyez le même fichier `.bin` |
| **nRF52** (RAK4631, Heltec T114, SenseCAP Solar…) | Appuyez deux fois rapidement sur reset, puis copiez le fichier `.uf2` sur la clé USB qui apparaît | Envoyez `start ota` en admin, puis envoyez le fichier `.zip` avec l'application nRF Device Firmware Update (Bluetooth) |
| **RP2040** (Pico W, RAK11310…) | Maintenez BOOTSEL en branchant la carte, puis copiez le fichier `.uf2` | Pas disponible |

- **Première installation sur une carte ESP32 vide :** écrivez le fichier `-merged.bin` à l'adresse `0x0`. Réglez ensuite la fréquence de votre pays, le nom et le mot de passe d'administration, par exemple avec la [page de configuration MeshCore](https://config.meshcore.io).
- **Vérifiez la version** avec `ver` après une mise à jour.
  - Après une mise à jour par Wi-Fi, si l'ancienne version s'affiche encore, envoyez `reboot`.
  - Après une mise à jour USB d'une carte ESP32 déjà mise à jour par Wi-Fi, l'ancienne version peut continuer à tourner. Passez par le Wi-Fi, ou écrivez le fichier `-merged.bin` à `0x0` sans effacer la carte.
- **Si une mise à jour Bluetooth échoue**, il faudra peut-être accéder physiquement à la carte. Le [bootloader OTAFIX](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX) réduit ce risque.

**Pour revenir à MeshCore,** installez le firmware répéteur officiel depuis le [flasher MeshCore](https://flasher.meshcore.io), sans effacer la carte. Une version 1.17 ou plus récente garde vos réglages. Une version plus ancienne peut ramener d'anciens réglages ou ceux d'usine, y compris le mot de passe d'administration par défaut : vérifiez-les.

### Limites connues

- Le quota répartit l'antenne entre des sources bavardes. Ce n'est pas une défense contre un attaquant déterminé.
- Sur un réseau très chargé, une nouvelle conversation privée peut démarrer avec peu de crédit. `set flood.limit.dm off` évite ce cas.
- Avec les réglages radio les plus lents (SF12, 62,5 kHz, CR8), les annonces, données de canal et messages privés les plus longs coûtent plus que le quota : ils ne sont pas relayés.
- Un GPS qui ne voit jamais le ciel reste allumé environ la moitié du temps après une coupure de courant, tant que l'horloge n'est pas réglée. Utilisez `clock sync` ou `set gps.sched off`.

### Licence

LoomGuard contient MeshCore, Copyright (c) 2025 Scott Powell / rippleradios.com, et ses propres modifications, Copyright (c) 2026 Pascal M, tous deux sous licence MIT. Le firmware contient aussi des bibliothèques qui ont leur propre licence. Chaque version publiée est accompagnée des textes de licence et de la liste de ces bibliothèques.
