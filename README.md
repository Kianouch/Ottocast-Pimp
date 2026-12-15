# Ottocast-Pimp

Améliorations d'un boîtier **Ottocast OttoAibox P3 Pro** (Android 13, firmware A0611 Europe) branché sur une Renault Captur E-Tech.

Tout se fait sans root, par ADB en Wi-Fi depuis un serveur de la maison, et chaque changement peut être annulé.

## Ce qui a été fait

- **Nettoyage** : 15 applications inutiles du fabricant et de Qualcomm mises en pause (pas supprimées). La mémoire libre passe d'un boîtier saturé à environ 4,4 Go.
- **Écran partagé réparé** : il ne marchait plus avec un lanceur tiers. La petite appli SplitHelper le fait remarcher, y compris après un redémarrage.
- **Réglages** : animations plus rapides, bouton Assistant vers Gemini, recherche Bluetooth de Home Assistant coupée (le Bluetooth passe de 14 % à 0,2 % du processeur).
- **Sauvegarde** : la configuration du boîtier est sauvegardée automatiquement sur le serveur de la maison.

Le détail, version par version, est dans [CHANGELOG.md](CHANGELOG.md).

## À ne jamais mettre en pause

Ces applications font marcher la barre du bas, la liaison avec la voiture ou l'écran partagé :
`com.android.systemui`, `com.cartizan.ctzpanel`, `com.android.launcher3`, `com.cartizan.widgetcenter`, `mylink`, `com.ap.play`, `com.goodocom.bttek`, `bluetoothcaller`, `networkupgrade`, `ctzdevice`, `controlserver`, `com.ly.storageservice`.

## Avertissement

Projet personnel, sans lien avec Ottocast ni Renault. À tester à vos risques.
