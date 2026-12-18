# Pimp my Ottocast P3 Pro

Améliorations d'un boîtier **Ottocast OttoAibox P3 Pro** (Android 13, firmware A0611 Europe) branché sur une Renault Captur E-Tech.

Tout se fait sans root, par ADB en Wi-Fi depuis un serveur de la maison, et chaque changement peut être annulé.

## Ce qui a été fait

- **Nettoyage** : 15 applications inutiles du fabricant et de Qualcomm mises en pause (pas supprimées). La mémoire libre passe d'un boîtier saturé à environ 4,4 Go.
- **Écran partagé enfin fonctionnel** : il n'avait jamais marché sur ce boîtier, même avec le lanceur d'origine. La petite appli SplitHelper le fait fonctionner, y compris après un redémarrage.
- **Réglages** : animations plus rapides, bouton Assistant vers Gemini, recherche Bluetooth de Home Assistant coupée (le Bluetooth passe de 14 % à 0,2 % du processeur).
- **Sauvegarde** : la configuration du boîtier est sauvegardée automatiquement sur le serveur de la maison.

Le détail, version par version, est [en bas de cette page](#journal-des-versions).

## À ne jamais mettre en pause

Ces applications font marcher la barre du bas, la liaison avec la voiture ou l'écran partagé :
`com.android.systemui`, `com.cartizan.ctzpanel`, `com.android.launcher3`, `com.cartizan.widgetcenter`, `mylink`, `com.ap.play`, `com.goodocom.bttek`, `bluetoothcaller`, `networkupgrade`, `ctzdevice`, `controlserver`, `com.ly.storageservice`.

## Avertissement

Projet personnel, sans lien avec Ottocast ni Renault. À tester à vos risques.

## Journal des versions

La plus récente en haut. Chaque changement s'annule sans root.

| Version | Date | Thème | Ce qui a changé | Résultat |
|:---:|:---:|---|---|---|
| **1.6** | 15/12/2026 | 🚀 Démarrage et Torque | • SplitHelper 1.5 lance Torque en arrière-plan au démarrage, sans l'afficher, et le protège de l'économie de batterie. L'appli AutoStart n'est plus utile et est retirée<br>• 6 applis qui se relançaient malgré la pause (3 services de statistiques Qualcomm, store, guide et `lzylog` Cartizan) retirées pour l'utilisateur (`pm uninstall -k --user 0`)<br>• Point d'accès Wi-Fi vérifié : éteint, aucun service ne le rallume | Torque n'apparaît plus à l'écran et reste actif (3 redémarrages)<br>≈ 45 Mo libérés<br>Démarrage mesuré : ≈ 31 s jusqu'à l'accueil (incompressible sans root) |
| **1.5** | 15/12/2026 | 📲 Applis, Bluetooth, accueil, sauvegarde | • OttoClaude 0.22 et Génépi Ops 1.9 installées (aucune connexion faite à la place du propriétaire)<br>• Home Assistant n'a plus le droit de chercher en boucle des appareils Bluetooth (`BLUETOOTH_SCAN` retiré)<br>• Accueil : tuile « Caméras » vers Home Assistant, nouvelles tuiles Génépi Ops, Belib' et Musicolet<br>• Sauvegarde automatique de la configuration sur le serveur de la maison, avec script de restauration<br>• Écran de démarrage : étudié, non modifié (demanderait root ou reflash) | Bluetooth : **14 % → 0,2 %** du processeur<br>Écran partagé toujours OK |
| **1.4** | 15/12/2026 | ⚙️ Réglages | • CloudSIM coupé (`com.ucloudlink.uservice`, `com.cartizan.simhelper`), le boîtier a sa propre SIM<br>• Animations Android 1 → 0,5<br>• Bouton Assistant de la barre du bas → Gemini (`persist.ctz.dock.custom_app`) | SIM et 4G toujours OK<br>Interface plus vive |
| **1.3** | 15/12/2026 | 🪟 Écran partagé enfin fonctionnel | • Il n'avait jamais marché, même avec le lanceur d'origine<br>• Cause : seul le bureau d'origine Ottocast exécute l'ordre du bouton, et seulement s'il a été affiché au moins une fois depuis le démarrage<br>• Petite appli **SplitHelper** (13 Ko, sans Internet) qui le réveille au démarrage et relance l'ordre | Marche après chaque redémarrage (5 tests, à la maison)<br>Haut/bas attendu sur l'écran de la voiture, à confirmer |
| **1.2** | 15/12/2026 | 🧹 Nettoyage fabricant | • Mis en pause, APK sauvegardés : Hey Nano, explorateur de fichiers, store et guide Cartizan, `lzylog`, moniteur processeur, GPS Test, outils d'usine | Moins d'applis en arrière-plan |
| **1.1** | 15/12/2026 | 🧹 Accès et premier nettoyage | • Accès ADB en Wi-Fi, sans écran<br>• Mis en pause : 3 services de statistiques Qualcomm, Facebook, Google Photos<br>• Optimisation des applis (`pm compile -m speed-profile -a`) | Mémoire disponible : **≈ 4,4 Go** avec les applis ouvertes |
| **1.0** | 12/12/2026 | ⬆️ Firmware | • Mise à jour officielle par carte SD (A0611, juin 2026) | Firmware à jour |

### Constats sans solution

| Sujet | Constat |
|---|---|
| `cnss_diag` | Diagnostic Wi-Fi du fabricant, 15 à 40 % du processeur, impossible à arrêter sans root |
| Mises à jour | Le boîtier interroge bien Ottocast au démarrage, le firmware est à jour |
| Appli Claude officielle | Connexion refusée côté serveur sur ce matériel non certifié par Google |

### Pour annuler

| Changement | Commande |
|---|---|
| Une appli mise en pause | `adb shell pm enable <paquet>` |
| Recherche Bluetooth de Home Assistant | `adb shell pm grant io.homeassistant.companion.android android.permission.BLUETOOTH_SCAN` |
| Bouton Assistant | `adb shell setprop persist.ctz.dock.custom_app com.google.android.apps.googleassistant` |
| Animations | `adb shell settings put global window_animation_scale 1` (idem `transition_animation_scale`, `animator_duration_scale`) |
| SplitHelper | `adb uninstall net.kianouch.splithelper` |
| Appli système retirée pour l'utilisateur | `adb shell cmd package install-existing <paquet>` |
