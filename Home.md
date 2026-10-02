# dataCastres — Suivi cardiaque connecté avec Arduino UNO R4 WiFi, MQTT et Node-RED

> **Auteurs :** _[Prénom NOM]_, _[Prénom NOM]_ — ISIS, cours INNOSanté — _[date]_
>
> **Code source :** dépôt [baudrysouvignet/Arduino](https://github.com/baudrysouvignet/Arduino) — `arduino1_capteurs/arduino1_capteurs.ino`, `arduino2_alarme/arduino2_alarme.ino`, `node-red/flow.json`

---

## Comment utiliser ce modèle

Chaque emplacement d'image est signalé par un bloc **📷 Image à insérer**. Il indique le nom de fichier à utiliser, ce que l'image doit montrer et comment la réaliser. Rangez toutes les images dans un dossier `images/` placé à côté de ce fichier : les liens `![...](images/...)` s'afficheront alors automatiquement. Supprimez les blocs 📷 une fois les images ajoutées, ainsi que cette section.

Le récapitulatif de toutes les images à produire se trouve à la fin du document.

---

## 1. Introduction

Ce projet mesure le rythme cardiaque d'un utilisateur pendant une activité sportive et alerte à distance si son cœur s'emballe. L'utilisateur scanne son badge pour démarrer une session, pose son doigt dans une pince, puis suit son BPM, sa distance et sa vitesse sur un petit écran. Les mesures partent en temps réel vers un tableau de bord Node-RED. Si le BPM dépasse un seuil réglable, une sirène se déclenche sur un second Arduino.

![Photo du prototype complet](images/01-photo-prototype.jpg)

> 📷 **Image à insérer : `images/01-photo-prototype.jpg`**
>
> **Attendu :** une photo nette, prise de dessus ou de trois quarts, qui permet de comprendre le projet en un coup d'œil.
> - Les deux Arduino visibles, la breadboard câblée, l'écran OLED **allumé sur l'écran BPM** (une valeur réelle affichée), la pince sur un doigt, le badge RFID posé à côté.
> - Si possible, un ordinateur ou un téléphone en arrière-plan qui affiche le dashboard Node-RED.
> - Fond neutre et uni, bonne lumière, sans fils qui débordent hors du cadre.
> - Optionnel : flèches et étiquettes ajoutées par-dessus (« Capteur cardiaque », « Lecteur RFID », « Sirène »…).

---

## 2. Aperçu du projet (Project Overview)

Le système repose sur trois éléments qui communiquent par MQTT, via un broker public :

- **Arduino 1 (poste utilisateur)** : lit le badge, mesure le BPM, affiche les données localement et publie les mesures.
- **Node-RED** : affiche les données sur un dashboard et décide de déclencher l'alarme.
- **Arduino 2 (alarme)** : fait sonner une sirène quand Node-RED le demande.

![Schéma général du projet](images/02-schema-general.png)

> 📷 **Image à insérer : `images/02-schema-general.png`**
>
> **Attendu :** un diagramme d'architecture dans l'esprit de la figure « Project Overview » du tutoriel Random Nerd.
> - Trois blocs : **Arduino 1** (à gauche, avec les icônes des capteurs), **Broker MQTT `broker.emqx.io`** (au centre), **Node-RED** et **Arduino 2** (à droite).
> - Une flèche par topic, avec son nom et son sens : `dataCastres/bpm`, `dataCastres/bouton`, `dataCastres/rfid` vers Node-RED ; `dataCastres/led` vers l'Arduino 1 ; `dataCastres/alarme_cmd` vers l'Arduino 2.
> - **Outils :** draw.io (app.diagrams.net), Canva, Figma ou PowerPoint. Exportez en PNG, largeur 1200 px minimum.

### Topics MQTT

| Topic | Sens | Valeurs | Rôle |
|---|---|---|---|
| `dataCastres/bpm` | Arduino 1 → Node-RED | nombre (ex. `72`) | Rythme cardiaque, envoyé chaque seconde pendant une session |
| `dataCastres/bouton` | Arduino 1 → Node-RED | `on` / `off` | État de la session, envoyé à chaque scan de badge et à la connexion |
| `dataCastres/rfid` | Arduino 1 → Node-RED | UID hexadécimal (ex. `045871FABA1C90`) | Identifiant du badge scanné, envoyé juste avant `bouton` |
| `dataCastres/led` | Node-RED → Arduino 1 | `on` / `off` | Allume la matrice LED de l'Arduino 1 depuis le switch du dashboard |
| `dataCastres/alarme_cmd` | Node-RED → Arduino 2 | `1` / `0` | Déclenche ou coupe la sirène |

### Déroulement d'une session

1. L'utilisateur scanne son badge. L'Arduino 1 émet un bip, publie l'UID sur `dataCastres/rfid`, puis `on` sur `dataCastres/bouton`. L'écran affiche `START`.
2. Avec le doigt dans la pince, l'Arduino 1 publie le BPM chaque seconde sur `dataCastres/bpm`. La LED clignote au rythme du cœur.
3. Node-RED affiche le BPM sur un graphique et une jauge, puis le compare au seuil réglé sur le dashboard.
4. Si le BPM dépasse le seuil et que la session est active, Node-RED publie `1` sur `dataCastres/alarme_cmd` : l'Arduino 2 déclenche la sirène. Sinon, il publie `0`.
5. Le joystick fait défiler trois écrans sur l'OLED : BPM, km parcourus, km/h moyen. Les deux derniers affichent pour l'instant des valeurs fixes.
6. Un second scan du badge termine la session : `off` est publié, l'écran affiche `STOP`, puis revient sur `En attente`.

---

## 3. Prérequis

### Logiciels

| Outil | Rôle | Lien |
|---|---|---|
| Arduino IDE 2 | Programmer les cartes | https://www.arduino.cc/en/software |
| Prise en main de l'UNO R4 WiFi | Installer la carte dans l'IDE | https://docs.arduino.cc/hardware/uno-r4-wifi/ |
| Node-RED | Logique et tableau de bord | https://nodered.org/docs/getting-started/local |
| Node-RED Dashboard | Jauges, graphiques, boutons | https://flows.nodered.org/node/node-red-dashboard |
| Tutoriel dashboard (Random Nerd) | Premiers pas avec le dashboard | https://randomnerdtutorials.com/getting-started-node-red-dashboard/ |
| MQTTX (client web) | Tester les messages sans Node-RED | https://mqttx.app/web-client |

### Broker MQTT

Le projet utilise le **broker public `broker.emqx.io`** : il n'y a rien à installer. Les Arduino s'y connectent sur le port 1883, MQTTX sur le port 8083 (WebSocket).

Pour héberger votre propre broker, ce qui est recommandé dès qu'il y a de vraies données : Mosquitto, https://mosquitto.org/download/

### Notions utiles

- Comprendre MQTT : https://randomnerdtutorials.com/what-is-mqtt-and-how-it-works/
- Tutoriel de référence (ESP32, même principe) : https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/

### Réseau

La UNO R4 WiFi ne fonctionne qu'en **WiFi 2,4 GHz**, avec un mot de passe simple de type WPA2. Elle ne gère ni eduroam, ni les réseaux d'établissement avec page de connexion. Nous avons utilisé le **partage de connexion d'un iPhone**, avec l'option **« Maximiser la compatibilité »** activée.

---

## 4. Composants nécessaires (Parts Required)

### Cartes et modules

| Qté | Composant | Référence | Lien / documentation |
|---|---|---|---|
| 2 | Arduino UNO R4 WiFi | ABX00087 | https://docs.arduino.cc/hardware/uno-r4-wifi/ |
| 1 | Capteur de rythme cardiaque à pince | Seeed **Grove – Finger-clip Heart Rate Sensor** | https://wiki.seeedstudio.com/Grove-Finger-clip_Heart_Rate_Sensor/ |
| 1 | Lecteur RFID 13,56 MHz + badge | Joy-IT **SBC-RFID-RC522** (puce NXP MFRC522) | https://www.joy-it.net/en/products/SBC-RFID-RC522 |
| 1 | Écran OLED 0,96" 128×64 | Seeed **Grove – OLED Display 0.96" V1.1** (SSD1308Z) | https://wiki.seeedstudio.com/Grove-OLED_Display_0.96inch/ |
| 1 | Joystick analogique | Seeed **Grove – Thumb Joystick V1.1** | https://wiki.seeedstudio.com/Grove-Thumb_Joystick/ |
| 1 | Module haut-parleur amplifié | Gotronic **GT520** | https://www.gotronic.fr/pj-3113.pdf |

### Autres composants

| Qté | Composant | Rôle |
|---|---|---|
| 1 | Bouton poussoir 4 pattes | Allumer / éteindre l'écran |
| 1 | LED rouge 5 mm | Clignote au rythme cardiaque |
| 1 | Buzzer piézo **passif** | Bip au scan du badge |
| 1 | Résistance **470 Ω** | Limite le courant de la LED |
| 1 | Résistance **10 kΩ** | Pull-down du bouton |
| 1 | Breadboard 830 points | Montage |
| 3 | Câbles Grove → jumpers mâles | Raccorder les modules Grove sans shield |
| — | Fils Dupont mâle-mâle | Liaisons |
| 1 | _(recommandé)_ Convertisseur de niveau 4 canaux 5 V ↔ 3,3 V | Protéger le lecteur RFID (voir §6.3) |

![Composants utilisés](images/03-composants.jpg)

> 📷 **Image à insérer : `images/03-composants.jpg`**
>
> **Attendu :** une photo « à plat » de **tous les composants avant montage**, alignés sur une table, chacun étiqueté (étiquettes papier ou texte ajouté sur la photo). Elle sert à vérifier qu'on a tout le matériel avant de commencer.

---

## 5. Présentation des modules

### 5.1 Capteur de rythme cardiaque Grove

Le capteur se fixe au bout du doigt. Il calcule lui-même le rythme cardiaque et le transmet en **I²C** (adresse `0x50`), sous la forme d'un seul octet qui contient directement le BPM. Il renvoie `0` tant que la mesure n'est pas stable : comptez 10 à 30 secondes, doigt immobile.

### 5.2 Lecteur RFID Joy-IT RC522

Il lit les badges **13,56 MHz (Mifare)** et communique en **SPI**. Il s'alimente **uniquement en 3,3 V**. Les badges d'immeuble en 125 kHz ne sont pas lus. Chaque badge a un identifiant unique (UID), que nous utilisons pour identifier l'utilisateur.

### 5.3 Écran OLED Grove 0,96"

Écran monochrome de 128×64 pixels, en **I²C** (adresse `0x3C`). Il partage le bus I²C avec le capteur cardiaque sans conflit, car leurs adresses sont différentes.

### 5.4 Joystick Grove

Deux potentiomètres donnent une valeur analogique par axe. Sur ce modèle, l'axe X varie d'environ **206 à 798**, avec un centre vers **516**. **Un appui fait passer X à 1023**, ce que le code doit filtrer pour ne pas le confondre avec un mouvement à droite.

### 5.5 Module haut-parleur GT520

Haut-parleur avec amplificateur et potentiomètre de volume. Il joue une note quand on lui envoie une fréquence avec `tone()`.

![Gros plan sur les modules](images/04-modules.jpg)

> 📷 **Image à insérer : `images/04-modules.jpg`** _(optionnelle)_
>
> **Attendu :** un montage de 4 photos rapprochées (capteur, lecteur RFID, OLED, joystick) où l'on **lit les noms des broches** sérigraphiés sur chaque module. Utile pour le câblage.

---

## 6. Schémas électriques

### 6.1 Arduino 1 — schéma simplifié

![Schéma électrique Arduino 1](images/05-schema-arduino1.png)

> 📷 **Image à insérer : `images/05-schema-arduino1.png`**
>
> **Attendu :** un schéma de câblage **vue breadboard**, dans le style de celui du tutoriel Random Nerd (fils de couleur, composants dessinés), réalisé avec **Wokwi** (https://wokwi.com/) ou **Cirkit Designer** (https://app.cirkitdesigner.com/project).
> - Il doit montrer : l'Arduino, la breadboard, la LED + 470 Ω sur D9, le bouton + 10 kΩ sur D2, le piézo sur D3, le capteur cardiaque et l'OLED sur SDA/SCL, le joystick sur A0/A1, le lecteur RFID sur D7, D10–D13 et 3,3 V.
> - **Code couleur des fils :** rouge = 5 V, orange = 3,3 V, noir = GND, une couleur différente par signal.
> - **Si un composant manque dans l'outil** (la UNO R4 WiFi, le capteur Grove ou le GT520 peuvent être absents de la bibliothèque) : utilisez la pièce la plus proche (Arduino Uno, module I²C générique à 4 broches, buzzer) et **renommez-la** dans le schéma. Gardez les numéros de broches exacts.
> - Export en PNG haute résolution, fond blanc.

**Brochage de l'Arduino 1**

| Arduino | Composant | Broche du composant |
|---|---|---|
| 5V | Ligne + de la breadboard | alimente bouton, capteur, OLED, joystick |
| GND | Ligne − de la breadboard | masse commune |
| **3.3V** | Lecteur RFID | VCC (**jamais en 5 V**) |
| D2 | Bouton (pull-down 10 kΩ vers GND) | patte opposée au 5 V |
| D3 | Buzzer piézo | + |
| D7 | Lecteur RFID | RST |
| D9 | LED (via 470 Ω) | anode (patte longue) |
| D10 | Lecteur RFID | NSS |
| D11 | Lecteur RFID | MOSI |
| D12 | Lecteur RFID | MISO |
| D13 | Lecteur RFID | SCK |
| A0 | Joystick | X (fil jaune) |
| A1 | Joystick | Y (fil blanc) |
| SDA / A4 | Capteur cardiaque + OLED | SDA (fil blanc) |
| SCL / A5 | Capteur cardiaque + OLED | SCL (fil jaune) |

### 6.2 Arduino 2 — schéma simplifié

![Schéma électrique Arduino 2](images/06-schema-arduino2.png)

> 📷 **Image à insérer : `images/06-schema-arduino2.png`**
>
> **Attendu :** même style que le schéma précédent, avec seulement 3 fils : D3 → S, 5V → + (broche du milieu), GND → −.

| Arduino 2 | Module GT520 |
|---|---|
| D3 | S (signal) |
| 5V | + (broche du milieu) |
| GND | − |

### 6.3 Points de câblage importants

- **Résistance de la LED : 470 Ω.** Les broches de la R4 sont limitées à environ 8 mA. Une 220 Ω ferait passer environ 14 mA.
- **Bouton :** il se pose à cheval sur la rainure centrale de la breadboard. Le 5 V arrive sur une patte, et D2 se prend sur la patte opposée en diagonale.
- **Lecteur RFID :** Joy-IT recommande un **convertisseur de niveau 5 V → 3,3 V** sur les lignes qui vont de l'Arduino vers le lecteur (NSS, SCK, MOSI, RST). Sans convertisseur, le montage fonctionne dans la plupart des cas, mais reste hors spécification.
- **RST du lecteur sur D7** : la documentation Joy-IT utilise D9, déjà prise par la LED.

### 6.4 Montage réel

![Photo du montage réel](images/07-montage-reel.jpg)

> 📷 **Image à insérer : `images/07-montage-reel.jpg`**
>
> **Attendu :** l'équivalent de « Here's how your circuit should look » du tutoriel. Une photo **de dessus** du montage réel de l'Arduino 1, assez nette pour suivre chaque fil de la carte jusqu'à la breadboard. Si possible, prenez la même orientation que le schéma de la §6.1 pour faciliter la comparaison.

---

## 7. Préparer l'IDE Arduino

### 7.1 Installer la carte

1. Ouvrez **Outils → Type de carte → Gestionnaire de cartes**, cherchez **Arduino UNO R4 Boards** et installez-le.
2. Sélectionnez **Outils → Type de carte → Arduino UNO R4 WiFi**.
3. Si la connexion WiFi échoue sans raison, mettez à jour le firmware du module WiFi avec **Outils → Firmware Updater**. Version testée : 0.6.0.

### 7.2 Installer les bibliothèques

Toutes les bibliothèques s'installent depuis **Croquis → Inclure une bibliothèque → Gérer les bibliothèques**.

| Bibliothèque | Auteur | Rôle | Dépôt |
|---|---|---|---|
| **PubSubClient** | Nick O'Leary | Client MQTT | https://github.com/knolleary/pubsubclient |
| **MFRC522** | GithubCommunity | Lecteur RFID | https://github.com/miguelbalboa/rfid |
| **U8g2** | oliver | Écran OLED | https://github.com/olikraus/u8g2 |

`WiFiS3`, `Arduino_LED_Matrix`, `Wire` et `SPI` sont fournies avec la carte.

**Attention aux homonymes :** n'installez ni `MFRC522v2`, ni `U8glib` (l'ancienne version de U8g2). Le code ne compile pas avec ces deux bibliothèques.

### 7.3 Téléverser

1. Dans les deux programmes, remplacez `NOM_DU_RESEAU` et `MOT_DE_PASSE` par vos identifiants WiFi. Le nom du réseau est **sensible aux majuscules**.
2. Téléversez `arduino1_capteurs.ino` sur l'Arduino 1 et `arduino2_alarme.ino` sur l'Arduino 2.
3. Ouvrez le moniteur série à **115200 bauds**. À 9600, la console affiche des caractères illisibles.

---

## 8. Explications du code

Seules les parties essentielles sont détaillées ici. Le code complet et commenté est joint au rapport.

### 8.1 Une boucle qui ne bloque jamais

Tout le programme de l'Arduino 1 repose sur `millis()` plutôt que sur `delay()`. À chaque tour de `loop()`, il traite le réseau, le badge, le joystick et le bouton, puis la mesure si une session est active. Cela permet de lire le capteur, faire clignoter la LED et rester réactif aux commandes en même temps.

```cpp
void loop() {
  unsigned long maintenant = millis();

  // 1. Réseau : toujours traité en premier
  if (WiFi.status() != WL_CONNECTED) { connectWiFi(); afficher(); }
  if (!mqtt.connected()) {
    if (maintenant - lastReconnect >= 5000) { lastReconnect = maintenant; connectMQTT(); }
  } else {
    mqtt.loop();                 // indispensable pour recevoir les messages
  }

  lireRFID();
  lireJoystick();
  // ... bouton, transitions d'écran ...

  if (!actif) { digitalWrite(LED, LOW); return; }   // pas de session : on s'arrête ici

  // 2. Mesure, seulement pendant une session
  // ...
}
```

**Point clé :** la partie réseau se trouve **avant** le `return` du mode inactif. Placée après, la carte ne recevrait plus aucun message hors session et finirait déconnectée du broker.

### 8.2 Connexion au broker et réception des messages

Chaque carte se connecte avec un **identifiant aléatoire**. Deux clients qui utilisent le même identifiant sur un broker se déconnectent l'un l'autre en boucle, problème fréquent sur un broker public.

```cpp
client_id = "dataCastres-A1-" + String(random(0xFFFF), HEX);

bool connectMQTT() {
  if (mqtt.connect(client_id.c_str())) {
    mqtt.subscribe(TOPIC_LED);   // l'Arduino 1 écoute la commande de LED
    publishBouton();             // Node-RED connaît l'état dès la connexion
    return true;
  }
  return false;
}
```

Les messages reçus arrivent dans la fonction `callback`, qui compare le topic et agit :

```cpp
void callback(char *topic, byte *payload, unsigned int length) {
  String msg;
  for (unsigned int i = 0; i < length; i++) msg += (char)payload[i];
  if (String(topic) == TOPIC_LED) matrix.loadFrame(msg == "on" ? PLEIN : VIDE);
}
```

### 8.3 Lecture du capteur et publication du BPM

Le capteur fournit directement le BPM : un seul octet lu chaque seconde, publié aussitôt.

```cpp
if (maintenant - derniereLecture >= 1000) {
  derniereLecture = maintenant;
  if (Wire.requestFrom(0x50, 1) && Wire.available()) {
    int nouveau = Wire.read();
    mqtt.publish(TOPIC_BPM, String(nouveau).c_str());
  }
}
```

La LED clignote ensuite pendant 100 ms toutes les `60000 / BPM` millisecondes : un flash par seconde à 60 BPM, deux par seconde à 120 BPM.

### 8.4 Scan du badge

À chaque scan, le programme émet un bip, publie l'UID, puis bascule la session. **L'UID part avant l'état `on`/`off`** : Node-RED sait donc qui démarre ou arrête la session au moment où il reçoit le changement d'état.

```cpp
if (!rfid.PICC_IsNewCardPresent() || !rfid.PICC_ReadCardSerial()) return;
tone(BUZZER, 2000, 80);                          // bip
mqtt.publish(TOPIC_RFID, lireUID().c_str());     // 1. qui ?
basculerPartie();                                // 2. on / off (publie dataCastres/bouton)
```

Deux protections rendent la lecture fiable :
- un délai de 1,5 s entre deux scans évite qu'un seul passage de badge compte deux fois ;
- toutes les 5 s, le programme vérifie que le lecteur répond encore et le réinitialise si besoin. Ce contrôle a été ajouté après des décrochages du lecteur une fois le WiFi actif.

### 8.5 Affichage par machine à états

L'écran suit quatre états : `ATTENTE` → `START` (3 s) → `MESURE` → `STOP` (3 s) → `ATTENTE`. Une fonction `afficher()` dessine l'écran selon l'état courant. Elle n'est appelée **que lorsque quelque chose change**, car redessiner l'écran prend environ 0,1 s et ferait saccader la LED.

```cpp
enum Etat { ATTENTE, START, MESURE, STOP };

// dans loop() : les messages START / STOP s'effacent seuls après 3 s
if (etat == START && maintenant - etatDepuis >= DUREE_MESSAGE) changerEtat(MESURE);
if (etat == STOP  && maintenant - etatDepuis >= DUREE_MESSAGE) changerEtat(ATTENTE);
```

**Pour modifier l'affichage :** la taille d'un texte dépend de la police choisie avec `oled.setFont(...)` (le nombre dans son nom donne à peu près la hauteur en pixels). Sa position verticale correspond au second argument de `texteCentre(texte, y)` (0 en haut, 63 en bas).

### 8.6 Navigation au joystick

Un mouvement ne change de page qu'**une seule fois**, et le joystick doit revenir au centre avant le mouvement suivant. L'appui (X = 1023) est ignoré.

```cpp
int x = analogRead(JOY_X);
if (x > 950) return;                                   // appui : ignoré
if (joyAuCentre && (x < 330 || x > 700)) {
  joyAuCentre = false;
  page = (x > 700) ? (page + 1) % NB_PAGES : (page + NB_PAGES - 1) % NB_PAGES;
  afficher();
} else if (x > 430 && x < 600) {
  joyAuCentre = true;                                  // retour au centre : réarmé
}
```

### 8.7 Arduino 2 : la sirène

L'Arduino 2 s'abonne à `dataCastres/alarme_cmd`. La sirène fait varier la fréquence de 600 à 1500 Hz par petits pas, sans bloquer la boucle :

```cpp
void sirene() {
  if (millis() - derniereEtape >= 5) {
    derniereEtape = millis();
    frequence += pas;
    if (frequence >= 1500 || frequence <= 600) pas = -pas;   // on inverse le sens
    tone(BUZZER, frequence);
  }
}
```

**Choix de conception :** la carte garde le dernier ordre reçu. Si Node-RED s'arrête pendant une alarme, la sirène continue. Pour un système de santé, nous avons jugé une fausse alarme préférable à une alarme muette.

---

## 9. Le flow Node-RED

### 9.1 Importer le flow

1. Dans Node-RED, ouvrez le menu en haut à droite, puis **Import → Clipboard**.
2. Collez le contenu de `node-red/flow.json` et cliquez sur **Import**.
3. Vérifiez que les nœuds MQTT pointent vers `broker.emqx.io`, port **1883**.
4. Cliquez sur **Deploy**.

Si des nœuds apparaissent comme « inconnus » après l'import, le module Node-RED Dashboard n'est pas installé (voir §3).

### 9.2 Vue d'ensemble du flow

![Capture du flow Node-RED](images/08-flow-nodered.png)

> 📷 **Image à insérer : `images/08-flow-nodered.png`**
>
> **Attendu :** une **capture d'écran de l'éditeur Node-RED** montrant le flow entier, lisible sans zoom.
> - On doit voir : les nœuds `mqtt in` (bpm, bouton, rfid), les nœuds du dashboard (graphique, jauge, indicateur, switch, slider), le nœud `function` de la logique d'alarme, et les nœuds `mqtt out` (led, alarme_cmd).
> - Avant la capture, renommez chaque nœud avec un nom explicite (« Réception BPM », « Logique alarme »…) : par défaut, Node-RED n'affiche que le topic ou le type.
> - Le petit indicateur vert « connected » doit être visible sous les nœuds MQTT.
> - Si le flow est grand, faites une capture globale, puis une capture zoomée sur la logique d'alarme.

| Nœud | Topic | Rôle |
|---|---|---|
| mqtt in | `dataCastres/bpm` | Alimente le graphique, la jauge et la logique d'alarme |
| mqtt in | `dataCastres/bouton` | Indicateur 🟢 / 🔴 et condition de l'alarme |
| mqtt in | `dataCastres/rfid` | Identifie l'utilisateur |
| slider (dashboard) | — | Seuil d'alarme réglable |
| switch (dashboard) | — | Commande de la LED 2 |
| function | — | Logique d'alarme |
| mqtt out | `dataCastres/led` | Envoie `on` / `off` à l'Arduino 1 |
| mqtt out | `dataCastres/alarme_cmd` | Envoie `1` / `0` à l'Arduino 2 |

### 9.3 Logique d'alarme

La règle est simple :

```
alarme = (BPM > seuil) ET (session = "on")
→ publier "1" si alarme, sinon "0"
```

Exemple de nœud `function` qui met en œuvre cette règle. Il reçoit le BPM, le seuil et l'état de la session sur la même entrée, chacun avec son propre `msg.topic` :

```javascript
// msg.topic : "dataCastres/bpm", "seuil" (slider) ou "dataCastres/bouton"
if (msg.topic === "seuil") flow.set("seuil", Number(msg.payload));
if (msg.topic === "dataCastres/bouton") flow.set("session", msg.payload);
if (msg.topic === "dataCastres/bpm") flow.set("bpm", Number(msg.payload));

const bpm = flow.get("bpm") || 0;
const seuil = flow.get("seuil") || 120;
const session = flow.get("session") === "on";

msg.topic = "dataCastres/alarme_cmd";
msg.payload = (session && bpm > seuil) ? "1" : "0";
return msg;
```

Remplacez ce code par celui de votre propre flow s'il diffère, et gardez cette section à jour.

### 9.4 Le dashboard

Le dashboard est accessible à l'adresse `http://<adresse-de-la-machine-Node-RED>:1880/ui`.

![Dashboard Node-RED](images/09-dashboard.png)

> 📷 **Image à insérer : `images/09-dashboard.png`**
>
> **Attendu :** une capture du **dashboard en fonctionnement, pendant une vraie session** :
> - le graphique avec une courbe de BPM sur au moins une minute ;
> - la jauge sur une valeur réelle ;
> - l'indicateur de session au vert ;
> - le slider de seuil et le switch de LED.
>
> Idéalement, ajoutez une seconde capture `images/10-dashboard-alarme.png` prise **pendant une alarme** (seuil réglé sous le BPM actuel), pour montrer l'état déclenché.

---

## 10. Démonstration

![Démonstration vidéo](images/11-demo.gif)

> 🎥 **Média à insérer : `images/11-demo.gif`, ou un lien vers une vidéo (YouTube non répertoriée, Google Drive…)**
>
> **Attendu :** une vidéo de 30 à 60 secondes qui montre une session complète :
> 1. scan du badge (bip, écran `START`) ;
> 2. doigt dans la pince, BPM qui s'affiche et LED qui clignote ;
> 3. défilement des trois écrans au joystick ;
> 4. le dashboard qui reçoit les valeurs ;
> 5. le seuil abaissé sur le dashboard et la sirène qui se déclenche ;
> 6. second scan : `STOP`, la sirène se tait.
>
> Filmez l'écran du dashboard et le montage en même temps (écran d'ordinateur à côté du montage), ou faites un montage vidéo en écran partagé.

### Ce qu'affiche le moniteur série

![Moniteur série](images/12-moniteur-serie.png)

> 📷 **Image à insérer : `images/12-moniteur-serie.png`**
>
> **Attendu :** une capture du moniteur série de l'Arduino 1 (115200 bauds) montrant dans l'ordre : `WiFi OK, IP : …`, `MQTT OK`, `Lecteur RFID OK`, `Carte UID : …`, `PARTIE DEMARREE`, puis plusieurs lignes `BPM : …`. **Masquez le nom du réseau** s'il apparaît.

### Vérifier les messages avec MQTTX

![Messages dans MQTTX](images/13-mqttx.png)

> 📷 **Image à insérer : `images/13-mqttx.png`** _(optionnelle)_
>
> **Attendu :** une capture de MQTTX abonné à `dataCastres/#`, où l'on voit passer les messages `rfid`, `bouton` et `bpm`. Elle prouve que les données transitent bien par le broker, indépendamment de Node-RED.

---

## 11. Problèmes rencontrés et solutions

| Symptôme | Cause | Solution |
|---|---|---|
| Caractères illisibles dans la console | Moniteur à 9600 bauds | Régler le moniteur sur **115200** |
| Connexion WiFi qui échoue en boucle | Nom du réseau mal recopié (majuscule) | Scanner les réseaux et recopier le nom exact |
| Réseau du téléphone invisible | Partage émis en 5 GHz | Activer « Maximiser la compatibilité » (iPhone) |
| `xxx.h: No such file or directory` | Bibliothèque manquante | Installer la bibliothèque exacte (§7.2) |
| BPM bloqué à 0 | Mesure pas encore stable | Doigt au fond de la pince, immobile, 10 à 30 s |
| Lecteur RFID en version `0x0` | Faux contact ou câblage | Vérifier les soudures, MISO/MOSI, NSS sur D10, VCC en 3,3 V |
| Badge non détecté | Badge en 125 kHz | Utiliser un badge 13,56 MHz Mifare |
| Page qui change à l'appui du joystick | Appui = X 1023 | Filtre `x > 950` dans `lireJoystick()` |
| Textes superposés sur l'OLED | Positions trop proches | Ajuster la police et la valeur y (§8.5) |
| Code d'exemple fourni qui ne compile pas | Écrit pour ESP32 (`WiFi.h`, `IRAM_ATTR`) | Code réécrit pour la R4 (`WiFiS3.h`) |

---

## 12. Conclusion

Nous avons réalisé un système de suivi cardiaque connecté complet. Il identifie l'utilisateur par badge, mesure son rythme cardiaque, l'affiche localement et à distance, et déclenche une alarme sur une carte séparée quand un seuil est franchi. La décision d'alarme est centralisée dans Node-RED : on règle le seuil depuis le dashboard sans reprogrammer les cartes.

### Limites

- Le broker est **public et sans authentification** : n'importe qui peut lire les données et envoyer des commandes. C'est inadapté à de vraies données de santé.
- Les écrans **km parcourus** et **km/h moyen** affichent des valeurs fixes.
- N'importe quel badge peut démarrer une session.
- Le capteur à pince est sensible aux mouvements, donc peu adapté à une activité réelle sans filtrage.

### Pistes d'amélioration

- Broker privé (Mosquitto) avec identifiants et chiffrement TLS.
- Mesure réelle de la distance et de la vitesse (GPS, accéléromètre, roue codeuse).
- Liste de badges autorisés et affichage du prénom de l'utilisateur.
- Historique des sessions par utilisateur dans une base de données côté Node-RED.
- Boîtier imprimé en 3D et circuit soudé.

---

## 13. Fichiers joints

| Fichier | Contenu |
|---|---|
| `arduino1_capteurs/arduino1_capteurs.ino` | Code de l'Arduino 1 (capteurs, écran, RFID, MQTT) |
| `arduino2_alarme/arduino2_alarme.ino` | Code de l'Arduino 2 (sirène) |
| `node-red/flow.json` | Export du flow Node-RED (menu → Export → Clipboard → copier dans un fichier) |
| `images/` | Toutes les images de ce document |

Avant de partager le code, **remplacez vos identifiants WiFi** par `NOM_DU_RESEAU` et `MOT_DE_PASSE`.

---

## Récapitulatif des images à produire

| # | Fichier | Section | Contenu | Outil | Obligatoire |
|---|---|---|---|---|---|
| 1 | `01-photo-prototype.jpg` | 1 | Photo explicite du prototype en fonctionnement | Téléphone | ✅ |
| 2 | `02-schema-general.png` | 2 | Diagramme d'architecture avec les topics MQTT | draw.io, Canva | ✅ |
| 3 | `03-composants.jpg` | 4 | Tous les composants étiquetés, avant montage | Téléphone | ✅ |
| 4 | `04-modules.jpg` | 5 | Gros plans des modules et de leurs broches | Téléphone | ➖ |
| 5 | `05-schema-arduino1.png` | 6.1 | Schéma de câblage de l'Arduino 1 | Wokwi, Cirkit Designer | ✅ |
| 6 | `06-schema-arduino2.png` | 6.2 | Schéma de câblage de l'Arduino 2 | Wokwi, Cirkit Designer | ✅ |
| 7 | `07-montage-reel.jpg` | 6.4 | Photo de dessus du montage réel | Téléphone | ✅ |
| 8 | `08-flow-nodered.png` | 9.2 | Capture du flow Node-RED, nœuds renommés | Capture d'écran | ✅ |
| 9 | `09-dashboard.png` | 9.4 | Dashboard pendant une session | Capture d'écran | ✅ |
| 10 | `10-dashboard-alarme.png` | 9.4 | Dashboard pendant une alarme | Capture d'écran | ➖ |
| 11 | `11-demo.gif` ou lien vidéo | 10 | Session complète filmée | Téléphone + montage | ✅ |
| 12 | `12-moniteur-serie.png` | 10 | Sortie du moniteur série | Capture d'écran | ✅ |
| 13 | `13-mqttx.png` | 10 | Messages dans MQTTX | Capture d'écran | ➖ |

✅ obligatoire selon les consignes · ➖ recommandée
