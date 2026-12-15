# Ottocast-Pimp

Améliorations d'un boîtier **Ottocast OttoAibox P3 Pro** (Android 13, firmware A0611 Europe) branché sur une Renault Captur E-Tech.

Tout se fait sans root, par ADB en Wi-Fi depuis un serveur de la maison, et chaque changement peut être annulé.

## Ce qui a été fait

- **Nettoyage** : 15 applications inutiles du fabricant et de Qualcomm mises en pause (pas supprimées). La mémoire libre passe d'un boîtier saturé à environ 4,4 Go.
- **Écran partagé réparé** : il ne marchait plus avec un lanceur tiers. La petite appli SplitHelper le fait remarcher, y compris après un redémarrage.
- **Réglages** : animations plus rapides, bouton Assistant vers Gemini, recherche Bluetooth de Home Assistant coupée (le Bluetooth passe de 14 % à 0,2 % du processeur).
- **Sauvegarde** : la configuration du boîtier est sauvegardée automatiquement sur le serveur de la maison.

Le détail, version par version, est [en bas de cette page](#journal-des-versions).

## À ne jamais mettre en pause

Ces applications font marcher la barre du bas, la liaison avec la voiture ou l'écran partagé :
`com.android.systemui`, `com.cartizan.ctzpanel`, `com.android.launcher3`, `com.cartizan.widgetcenter`, `mylink`, `com.ap.play`, `com.goodocom.bttek`, `bluetoothcaller`, `networkupgrade`, `ctzdevice`, `controlserver`, `com.ly.storageservice`.

## Avertissement

Projet personnel, sans lien avec Ottocast ni Renault. À tester à vos risques.

## Journal des versions

Chaque version regroupe un lot de changements sur le boîtier. La plus récente est en haut.

### 1.5 (2026-12-15) : applis, Bluetooth, accueil, sauvegarde

#### Applications
- OttoClaude 0.22 et Génépi Ops 1.9 installées depuis leurs releases GitHub. Lancées une fois : pas de plantage. Aucune connexion ni autorisation faite à la place du propriétaire.
- L'écran partagé a été re-testé après ces installations : il marche toujours.

#### Bluetooth
- L'application Home Assistant cherchait des appareils Bluetooth toutes les 8 secondes (environ 900 recherches en 2 heures). Le service Bluetooth occupait environ 14 % du processeur en permanence.
- Correctif : retrait à Home Assistant du seul droit de recherche Bluetooth (`pm revoke io.homeassistant.companion.android android.permission.BLUETOOTH_SCAN`). Son droit de connexion Bluetooth est conservé.
- Résultat : environ 0,2 % du processeur. Le Bluetooth reste allumé et les appareils appairés sont inchangés.
- Pour annuler : `pm grant io.homeassistant.companion.android android.permission.BLUETOOTH_SCAN`.

#### Accueil du lanceur (projekt.auto)
- Le lanceur n'autorise pas la sauvegarde de ses réglages : des captures ont été faites avant les changements.
- Tuile « Enregistreur numérique » (le boîtier n'a pas de caméra) renommée « Caméras » : elle ouvre Home Assistant.
- Tuiles ajoutées : Génépi Ops, Belib' (recharge) et Musique locale (Musicolet).

#### Sauvegarde automatique
- Un script sur le serveur de la maison sauvegarde la configuration du boîtier quand il est joignable : réglages, propriétés, liste et état des applications, autorisations des applications importantes, et les applications installées. Les 5 dernières sauvegardes sont gardées.
- La sauvegarde ne fait que lire : rien n'est écrit sur le boîtier.
- Un script de restauration remet les réglages après une remise à zéro. Il demande une confirmation avant d'agir.

#### Écran de démarrage (étude, rien changé)
- L'animation de démarrage est dans une partie du système en lecture seule. La remplacer demanderait de rooter ou de reflasher le boîtier, avec un risque qu'il ne démarre plus. Ce n'est donc pas fait.

### 1.4 (2026-12-15) : réglages et constats

- CloudSIM coupé (le boîtier utilise sa propre carte SIM) : `com.ucloudlink.uservice` et `com.cartizan.simhelper` mis en pause. La carte SIM reste en service et la 4G connectée.
- Animations d'Android réduites de 1 à 0,5 (fenêtres, transitions, animateur).
- Bouton Assistant de la barre du bas : `persist.ctz.dock.custom_app` passe de `com.google.android.apps.googleassistant` à `com.google.android.apps.bard` (Gemini).
- Constat : `cnss_diag` (diagnostic Wi-Fi, 15 à 40 % du processeur) est un service système du fabricant, impossible à arrêter sans root.
- Constat : le boîtier interroge bien le serveur Ottocast au démarrage pour les mises à jour, et le firmware est à jour.
- Constat : l'application Claude officielle refuse la connexion côté serveur sur ce matériel non certifié par Google. Pas de solution.

### 1.3 (2026-12-15) : écran partagé réparé

- Cause : le bouton « écran partagé » de la barre du bas envoie un ordre (`com.cartizan.ACTION_SPLIT_SCREEN_APPS`) que seul le bureau d'origine Ottocast (`com.android.launcher3`) sait exécuter, et seulement s'il a été ouvert une fois depuis le démarrage. Avec un autre lanceur comme écran d'accueil, personne n'écoutait.
- Correctif : petite appli **SplitHelper** (13 Ko, sans écran, sans accès Internet). Au démarrage, elle ouvre le bureau d'origine moins d'une seconde puis remet l'application qui était devant. Quand le bouton est pressé, elle rouvre le bureau d'origine si besoin et relance l'ordre. Testée sur 5 redémarrages.
- Le sens du découpage suit la forme de l'écran : côte à côte sur un écran large, haut et bas sur l'écran vertical de la voiture.

### 1.2 (2026-12-15) : nettoyage des applis du fabricant

APK sauvegardés avant la mise en pause :
- `com.cartizan.heynano` (assistant Hey Nano)
- `com.cxinventor.file.explorer`
- `com.cartizan.appstore`
- `com.cartizan.guide`
- `com.cartizan.lzylog`
- `com.glgjing.stark` (moniteur processeur)
- `com.chartcross.gpstest`
- `com.ly.factory` (outils d'usine)

### 1.1 (2026-12-15) : accès à distance et premier nettoyage

- Connexion au boîtier par ADB en Wi-Fi (débogage sans fil d'Android), sans écran ni clic sur le boîtier.
- Mis en pause (`pm disable-user --user 0`) : `com.qualcomm.qti.devicestatisticsservice`, `com.qti.qualcomm.mstatssystemservice`, `com.qualcomm.qti.workloadclassifier`, `com.facebook.katana`, `com.google.android.apps.photos`.
- Optimisation des applications : `pm compile -m speed-profile -a` (256 sur 257 réussies).
- Résultat : 2,74 Go utilisés 10 minutes après un démarrage (contre 2,9 Go), environ 4,4 Go disponibles avec les applications ouvertes.

### 1.0 (2026-12-12) : firmware à jour

- Mise à jour officielle du firmware par carte SD (paquet A0611 de juin 2026, environ 15 minutes).
