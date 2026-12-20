# LoomGuard

[Français](#français) | [English](#english)

## Français

LoomGuard est un programme (firmware) pour les **répéteurs MeshCore**. Il remplace le firmware officiel de votre répéteur, dont il reprend la version 1.19.

**C'est la première version, encore jeune.** Elle n'a tourné que sur quelques répéteurs. Commencez de préférence par un répéteur facile à atteindre.

### À quoi ça sert

- **Éviter que quelques appareils bavards occupent tout le réseau.** Chaque appareil a droit à la même part de temps d'émission. S'il dépasse, seul le surplus n'est pas relayé.
- **Économiser la batterie.** Le GPS ne s'allume que quelques minutes par jour.
- **Mieux savoir ce que fait le répéteur**, avec des statistiques heure par heure.

Rien ne change pour les autres : votre répéteur continue de fonctionner avec l'application MeshCore et avec les répéteurs officiels.

### Les différences avec MeshCore 1.19

| | MeshCore | LoomGuard |
|---|---|---|
| Appareil qui émet trop | Tout est relayé | Le surplus n'est pas relayé |
| Réseau très chargé | Le plus proche passe d'abord | Les messages passent avant les données automatiques |
| Répétitions d'un même message | Mémoire de 160 messages | Mémoire de 1024 messages |
| Statistiques | Depuis le démarrage | Aussi heure par heure |
| GPS | Éteint, ou allumé selon vos réglages | Allumé brièvement une fois par jour pour mettre l'heure |

Les messages des canaux ne sont jamais limités. Les messages privés peuvent l'être si l'échange est très intense.

### Télécharger

Choisissez la ligne de votre carte et cliquez sur le fichier.

| Votre carte | Fichier à télécharger | Autre possibilité |
|---|---|---|
| **Heltec V4** | [LoomGuard-lg3-Heltec-V4.bin](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/LoomGuard-lg3-Heltec-V4.bin) | Mise à jour par Wi-Fi avec le même fichier |
| **Heltec V3** | [LoomGuard-lg3-Heltec-V3.bin](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/LoomGuard-lg3-Heltec-V3.bin) | Mise à jour par Wi-Fi avec le même fichier |
| **RAK4631** | [LoomGuard-lg3-RAK4631.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/LoomGuard-lg3-RAK4631.zip) | Par copie sur la carte : [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/LoomGuard-lg3-RAK4631.uf2) |
| **SenseCAP Solar (P1, P1 Pro)** | [LoomGuard-lg3-SenseCAP-Solar.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/LoomGuard-lg3-SenseCAP-Solar.zip) | Par copie sur la carte : [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/LoomGuard-lg3-SenseCAP-Solar.uf2) |

Votre carte n'est pas dans la liste ? Demandez à la personne qui vous a envoyé ici. **N'installez pas le fichier d'une autre carte.**

### Installer avec un câble USB

1. Branchez la carte à un ordinateur et ouvrez [flasher.meshcore.io](https://flasher.meshcore.io) avec **Chrome** ou **Edge**.
2. Cliquez sur **Custom Firmware** et choisissez le fichier téléchargé.
3. **Ne cochez pas « Erase device »** et ne cliquez pas sur « Erase Flash » : cela effacerait l'identité de votre répéteur.
4. Pour un RAK4631 ou un SenseCAP, cliquez d'abord sur **Enter DFU mode**.
5. Cliquez sur **Flash!** et attendez la fin.

Votre répéteur garde son nom, son mot de passe et ses réglages.

Si la carte est neuve, installez d'abord MeshCore « Repeater » depuis ce même site et réglez-la. Passez ensuite à LoomGuard.

### Installer sans câble

Connectez-vous au répéteur en administrateur dans l'application MeshCore, ouvrez la ligne de commande et envoyez `start ota`. Restez à côté du répéteur.

- **Heltec :** connectez-vous au réseau Wi-Fi `MeshCore-OTA`, ouvrez l'adresse donnée dans la réponse et envoyez le fichier `.bin`.
- **RAK4631 et SenseCAP :** envoyez le fichier `.zip` avec l'application **nRF Device Firmware Update** (Bluetooth). Si l'envoi échoue, il faudra peut-être brancher la carte en USB.

### Vérifier

Envoyez la commande `ver`. La réponse doit contenir `v1.19.0-lg.3`, sans `-rc` après.

Si vous voyez encore l'ancienne version, envoyez `reboot`, puis de nouveau `ver`. Si rien ne change sur une Heltec, refaites la mise à jour par Wi-Fi.

### Désactiver une fonction

Tout est activé par défaut, il n'y a rien à régler. Ces commandes désactivent une fonction. Remplacez `off` par `on` pour la réactiver.

| Commande | Effet |
|---|---|
| `set flood.limit off` | Ne plus limiter les appareils bavards |
| `set flood.limit.dm off` | Ne plus limiter les messages privés |
| `set flood.congestion off` | Ne plus donner de priorité aux messages |
| `set gps.sched off` | Ne plus gérer le GPS automatiquement |
| `set lgstats off` | Ne plus fournir les statistiques horaires |

### Revenir au firmware officiel

Sur [flasher.meshcore.io](https://flasher.meshcore.io), choisissez votre carte, puis « Repeater », en version 1.17 ou plus récente. Ne cochez pas « Erase device ». Vos réglages sont gardés.

### En savoir plus

LoomGuard est un projet indépendant, basé sur [MeshCore](https://github.com/meshcore-dev/MeshCore) (Copyright © 2025 Scott Powell / rippleradios.com, licence MIT). Ce n'est pas une version officielle. Pour toute question sur LoomGuard, adressez-vous à la personne qui vous l'a proposé, pas à MeshCore.

## English

LoomGuard is a firmware for **MeshCore repeaters**. It replaces the official firmware of your repeater and is based on its version 1.19.

**This is the first version, and it is still young.** It has run on a few repeaters only. Start with a repeater that is easy to reach if you can.

### What it is for

- **Keep a few talkative devices from filling the network.** Every device gets the same share of airtime. If it sends more, only the excess is not relayed.
- **Save battery.** The GPS is on for only a few minutes a day.
- **Know better what the repeater does**, with hour-by-hour statistics.

Nothing changes for others: your repeater still works with the MeshCore app and with official repeaters.

### Differences from MeshCore 1.19

| | MeshCore | LoomGuard |
|---|---|---|
| A device sends too much | Everything is relayed | The excess is not relayed |
| Very busy network | The closest goes first | Messages go before automatic data |
| Repeats of the same message | Remembers 160 messages | Remembers 1024 messages |
| Statistics | Since start-up | Also hour by hour |
| GPS | Off, or on as you set it | On briefly once a day to set the clock |

Channel messages are never limited. Private messages can be if the exchange is very intense.

### Download

Find your board and click the file.

| Your board | File to download | Other way |
|---|---|---|
| **Heltec V4** | [LoomGuard-lg3-Heltec-V4.bin](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/LoomGuard-lg3-Heltec-V4.bin) | Update over Wi-Fi with the same file |
| **Heltec V3** | [LoomGuard-lg3-Heltec-V3.bin](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/LoomGuard-lg3-Heltec-V3.bin) | Update over Wi-Fi with the same file |
| **RAK4631** | [LoomGuard-lg3-RAK4631.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/LoomGuard-lg3-RAK4631.zip) | By copying to the board: [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/LoomGuard-lg3-RAK4631.uf2) |
| **SenseCAP Solar (P1, P1 Pro)** | [LoomGuard-lg3-SenseCAP-Solar.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/LoomGuard-lg3-SenseCAP-Solar.zip) | By copying to the board: [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/LoomGuard-lg3-SenseCAP-Solar.uf2) |

Your board is not listed? Ask the person who sent you here. **Do not install the file of another board.**

### Install with a USB cable

1. Connect the board to a computer and open [flasher.meshcore.io](https://flasher.meshcore.io) with **Chrome** or **Edge**.
2. Click **Custom Firmware** and choose the file you downloaded.
3. **Do not tick "Erase device"** and do not click "Erase Flash": that would erase the identity of your repeater.
4. For a RAK4631 or a SenseCAP, click **Enter DFU mode** first.
5. Click **Flash!** and wait until it ends.

Your repeater keeps its name, password and settings.

If the board is new, first install MeshCore "Repeater" from the same site and set it up. Then install LoomGuard.

### Install without a cable

Log in to the repeater as administrator in the MeshCore app, open the command line and send `start ota`. Stay next to the repeater.

- **Heltec:** join the `MeshCore-OTA` Wi-Fi network, open the address given in the reply and upload the `.bin` file.
- **RAK4631 and SenseCAP:** send the `.zip` file with the **nRF Device Firmware Update** app (Bluetooth). If it fails, you may need to connect the board over USB.

### Check

Send the `ver` command. The reply must contain `v1.19.0-lg.3`, with no `-rc` after it.

If you still see the old version, send `reboot`, then `ver` again. If nothing changes on a Heltec, update again over Wi-Fi.

### Turn off a function

Everything is on by default and there is nothing to set. These commands turn a function off. Replace `off` with `on` to turn it back on.

| Command | Effect |
|---|---|
| `set flood.limit off` | Stop limiting talkative devices |
| `set flood.limit.dm off` | Stop limiting private messages |
| `set flood.congestion off` | Stop giving priority to messages |
| `set gps.sched off` | Stop managing the GPS automatically |
| `set lgstats off` | Stop providing hourly statistics |

### Go back to the official firmware

On [flasher.meshcore.io](https://flasher.meshcore.io), choose your board, then "Repeater", version 1.17 or later. Do not tick "Erase device". Your settings are kept.

### More

LoomGuard is an independent project based on [MeshCore](https://github.com/meshcore-dev/MeshCore) (Copyright © 2025 Scott Powell / rippleradios.com, MIT License). It is not an official version. For questions about LoomGuard, ask the person who offered it to you, not MeshCore.
