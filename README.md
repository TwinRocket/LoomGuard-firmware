# LoomGuard

[Français](#français) | [English](#english)

## Français

LoomGuard est un firmware pour les **répéteurs MeshCore**. Il s'appuie sur le firmware officiel, dont il suit les versions, et y ajoute une protection contre les appareils trop bavards.

Le projet avance grâce à vos retours. Commencez de préférence par un répéteur facile à mettre à jour.

### Installation

**Le plus simple, avec un câble USB :** ouvrez le [flasher Meshloom](https://meshloom.app/flasher/) avec **Chrome** ou **Edge**, choisissez votre carte, puis « Répéteur · LoomGuard ». Il n'y a aucun fichier à télécharger.

**Sans câble :** téléchargez le fichier de votre carte ci-dessous, puis [suivez ces étapes](#installer-sans-câble).

Votre répéteur garde son nom, son mot de passe et ses réglages.

| Votre carte | Fichier à télécharger | Copie par USB |
|---|---|---|
| **Heltec V4** | [.bin](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/heltec_v4_repeater-v1.19.0-lg.3-df86daf.bin) | - |
| **Heltec V4 R8** | [.bin](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/heltec_v4_r8_repeater-v1.19.0-lg.3-df86daf.bin) | - |
| **SenseCAP Solar (P1, P1 Pro)** | [.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/SenseCap_Solar_repeater-v1.19.0-lg.3-df86daf.zip) | [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/SenseCap_Solar_repeater-v1.19.0-lg.3-df86daf.uf2) |
| **RAK4631** | [.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/RAK_4631_repeater-v1.19.0-lg.3-df86daf.zip) | [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/RAK_4631_repeater-v1.19.0-lg.3-df86daf.uf2) |
| **Heltec V3** | [.bin](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/Heltec_v3_repeater-v1.19.0-lg.3-df86daf.bin) | - |
| **Seeed Xiao nRF52 WIO** | [.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/Xiao_nrf52_repeater-v1.19.0-lg.3-df86daf.zip) | [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/Xiao_nrf52_repeater-v1.19.0-lg.3-df86daf.uf2) |
| **RAK 1W (RAK3401)** | [.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/RAK_3401_repeater-v1.19.0-lg.3-df86daf.zip) | [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/RAK_3401_repeater-v1.19.0-lg.3-df86daf.uf2) |
| **Seeed Xiao S3 WIO** | [.bin](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/Xiao_S3_WIO_repeater-v1.19.0-lg.3-df86daf.bin) | - |
| **GAT562 30S** | [.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/GAT562_30S_Mesh_Kit_repeater-v1.19.0-lg.3-df86daf.zip) | [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/GAT562_30S_Mesh_Kit_repeater-v1.19.0-lg.3-df86daf.uf2) |
| **Heltec T114** | [.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/Heltec_t114_repeater-v1.19.0-lg.3-df86daf.zip) | [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/Heltec_t114_repeater-v1.19.0-lg.3-df86daf.uf2) |
| **ThinkNode M6** | [.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/ThinkNode_M6_repeater-v1.19.0-lg.3-df86daf.zip) | [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/ThinkNode_M6_repeater-v1.19.0-lg.3-df86daf.uf2) |

**Une autre carte ?** Presque toutes les cartes compatibles MeshCore sont dans la [liste complète](https://github.com/TwinRocket/LoomGuard-firmware/releases/latest). Prenez le fichier qui porte le nom exact de votre carte, sans `-merged` dans le nom : les fichiers `-merged` effacent la carte. **N'installez pas le fichier d'une autre carte.**

### À quoi ça sert

- **Éviter que quelques appareils bavards occupent tout le réseau.** Chaque appareil a droit à la même part de temps d'émission. S'il dépasse, seul le surplus n'est pas relayé.
- **Économiser la batterie.** Le GPS ne s'allume que quelques minutes par jour.
- **Mieux savoir ce que fait le répéteur**, avec des statistiques heure par heure.

Rien ne change pour les autres : votre répéteur continue de fonctionner avec l'application MeshCore et avec les répéteurs officiels.

### Les différences avec le firmware officiel

| | MeshCore | LoomGuard |
|---|---|---|
| Appareil qui émet trop | Tout est relayé | Le surplus n'est pas relayé |
| Réseau très chargé | Le plus proche passe d'abord | Les messages passent avant les données automatiques |
| Répétitions d'un même message | Mémoire de 160 messages | Mémoire de 1024 messages |
| Statistiques | Depuis le démarrage | Aussi heure par heure |
| GPS | Éteint, ou allumé selon vos réglages | Allumé brièvement une fois par jour pour mettre l'heure |

Les messages des canaux ne sont jamais limités. Les messages privés peuvent l'être si l'échange est très intense.

### Installer avec un câble USB

1. Branchez la carte à un ordinateur et ouvrez le [flasher Meshloom](https://meshloom.app/flasher/) avec **Chrome** ou **Edge**.
2. Choisissez votre carte, puis « Répéteur · LoomGuard ».
3. Si la case **« Tout effacer »** apparaît, **ne la cochez pas** : elle efface l'identité et les réglages de votre répéteur.
4. Si le bouton **Forcer le mode DFU** apparaît, cliquez d'abord dessus.
5. Cliquez sur **Flasher** et attendez la fin.

Si la carte est neuve, installez d'abord le répéteur MeshCore officiel depuis cette même page et réglez-le. Passez ensuite à LoomGuard.

Votre carte n'est pas dans le flasher ? Téléchargez son fichier, ouvrez [flasher.meshcore.io](https://flasher.meshcore.io) et cliquez sur **Custom Firmware**. Ne cochez pas « Erase device ». Avec un fichier `.zip`, cliquez d'abord sur **Enter DFU mode**.

### Installer sans câble

Connectez-vous au répéteur en administrateur dans l'application MeshCore, ouvrez la ligne de commande et envoyez `start ota`. Restez à côté du répéteur.

- **Cartes avec un fichier `.bin` :** connectez-vous au réseau Wi-Fi `MeshCore-OTA`, ouvrez l'adresse donnée dans la réponse et envoyez le fichier `.bin`.
- **Cartes avec un fichier `.zip` :** envoyez-le avec l'application **nRF Device Firmware Update** (Bluetooth). Si l'envoi échoue, il faudra peut-être brancher la carte en USB.

### Vérifier

Envoyez la commande `ver`. La réponse doit contenir `lg.3`, sans `-rc` après.

Si vous voyez encore l'ancienne version, envoyez `reboot`, puis de nouveau `ver`. Si rien ne change, refaites la mise à jour par Wi-Fi.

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

LoomGuard is a firmware for **MeshCore repeaters**. It builds on the official firmware, follows its versions, and adds protection against devices that talk too much.

The project moves forward with your feedback. Start with a repeater that is easy to update if you can.

### Installation

**The easiest way, with a USB cable:** open the [Meshloom flasher](https://meshloom.app/en/flasher/) with **Chrome** or **Edge**, choose your board, then "Repeater · LoomGuard". There is no file to download.

**Without a cable:** download the file for your board below, then [follow these steps](#install-without-a-cable).

Your repeater keeps its name, password and settings.

| Your board | File to download | USB copy |
|---|---|---|
| **Heltec V4** | [.bin](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/heltec_v4_repeater-v1.19.0-lg.3-df86daf.bin) | - |
| **Heltec V4 R8** | [.bin](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/heltec_v4_r8_repeater-v1.19.0-lg.3-df86daf.bin) | - |
| **SenseCAP Solar (P1, P1 Pro)** | [.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/SenseCap_Solar_repeater-v1.19.0-lg.3-df86daf.zip) | [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/SenseCap_Solar_repeater-v1.19.0-lg.3-df86daf.uf2) |
| **RAK4631** | [.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/RAK_4631_repeater-v1.19.0-lg.3-df86daf.zip) | [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/RAK_4631_repeater-v1.19.0-lg.3-df86daf.uf2) |
| **Heltec V3** | [.bin](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/Heltec_v3_repeater-v1.19.0-lg.3-df86daf.bin) | - |
| **Seeed Xiao nRF52 WIO** | [.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/Xiao_nrf52_repeater-v1.19.0-lg.3-df86daf.zip) | [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/Xiao_nrf52_repeater-v1.19.0-lg.3-df86daf.uf2) |
| **RAK 1W (RAK3401)** | [.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/RAK_3401_repeater-v1.19.0-lg.3-df86daf.zip) | [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/RAK_3401_repeater-v1.19.0-lg.3-df86daf.uf2) |
| **Seeed Xiao S3 WIO** | [.bin](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/Xiao_S3_WIO_repeater-v1.19.0-lg.3-df86daf.bin) | - |
| **GAT562 30S** | [.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/GAT562_30S_Mesh_Kit_repeater-v1.19.0-lg.3-df86daf.zip) | [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/GAT562_30S_Mesh_Kit_repeater-v1.19.0-lg.3-df86daf.uf2) |
| **Heltec T114** | [.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/Heltec_t114_repeater-v1.19.0-lg.3-df86daf.zip) | [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/Heltec_t114_repeater-v1.19.0-lg.3-df86daf.uf2) |
| **ThinkNode M6** | [.zip](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/ThinkNode_M6_repeater-v1.19.0-lg.3-df86daf.zip) | [.uf2](https://github.com/TwinRocket/LoomGuard-firmware/releases/download/v1.19.0-lg.3/ThinkNode_M6_repeater-v1.19.0-lg.3-df86daf.uf2) |

**Another board?** Almost every board that MeshCore supports is in the [full list](https://github.com/TwinRocket/LoomGuard-firmware/releases/latest). Take the file with the exact name of your board, without `-merged` in its name: `-merged` files erase the board. **Do not install the file of another board.**

### What it is for

- **Keep a few talkative devices from filling the network.** Every device gets the same share of airtime. If it sends more, only the excess is not relayed.
- **Save battery.** The GPS is on for only a few minutes a day.
- **Know better what the repeater does**, with hour-by-hour statistics.

Nothing changes for others: your repeater still works with the MeshCore app and with official repeaters.

### Differences from the official firmware

| | MeshCore | LoomGuard |
|---|---|---|
| A device sends too much | Everything is relayed | The excess is not relayed |
| Very busy network | The closest goes first | Messages go before automatic data |
| Repeats of the same message | Remembers 160 messages | Remembers 1024 messages |
| Statistics | Since start-up | Also hour by hour |
| GPS | Off, or on as you set it | On briefly once a day to set the clock |

Channel messages are never limited. Private messages can be if the exchange is very intense.

### Install with a USB cable

1. Connect the board to a computer and open the [Meshloom flasher](https://meshloom.app/en/flasher/) with **Chrome** or **Edge**.
2. Choose your board, then "Repeater · LoomGuard".
3. If the **"Erase everything"** box appears, **do not tick it**: it erases the identity and settings of your repeater.
4. If the **Force DFU mode** button appears, click it first.
5. Click **Flash** and wait until it ends.

If the board is new, first install the official MeshCore repeater from the same page and set it up. Then install LoomGuard.

Your board is not in the flasher? Download its file, open [flasher.meshcore.io](https://flasher.meshcore.io) and click **Custom Firmware**. Do not tick "Erase device". With a `.zip` file, click **Enter DFU mode** first.

### Install without a cable

Log in to the repeater as administrator in the MeshCore app, open the command line and send `start ota`. Stay next to the repeater.

- **Boards with a `.bin` file:** join the `MeshCore-OTA` Wi-Fi network, open the address given in the reply and upload the `.bin` file.
- **Boards with a `.zip` file:** send it with the **nRF Device Firmware Update** app (Bluetooth). If it fails, you may need to connect the board over USB.

### Check

Send the `ver` command. The reply must contain `lg.3`, with no `-rc` after it.

If you still see the old version, send `reboot`, then `ver` again. If nothing changes, update again over Wi-Fi.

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
