# Changelog

Builds personnels pour HAOS (branche `haos`), construits depuis les tags de
[Gskill75/tydom2mqtt](https://github.com/Gskill75/tydom2mqtt).

## 3.7.0-gskill75.6 (2026-12-18)

- Accès local : l'authentification Digest reprend le realm, le nonce et
  l'opaque envoyés par la box au lieu de la valeur codée en dur
  « protected area ». Les firmwares Tydom récents répondent « Protected Area »,
  ce qui faisait échouer la reconnexion après un redémarrage de la box
  (`did not receive a valid HTTP response`).
- Ajout d'un test unitaire sur le header Digest.

## 3.7.0-gskill75.5 (2026-10-12)

- Relecture périodique de la configuration Tydom pour découvrir les nouveaux
  équipements sans redémarrer l'add-on : option `TYDOM_CONFIG_REFRESH_INTERVAL`
  (3600 s par défaut, 0 pour désactiver).
- La liste de polling (Tywatt) ne se remplit plus de doublons à chaque
  reconnexion.

## 3.7.0-gskill75.4 (2026-10-10)

- Fenêtres K-Line : un appareil HA par fenêtre, nommé d'après le groupe Tydom
  (Baie salon, Fenêtre cuisine...). Chaque ouvrant y garde ses entités
  (ouverture, openState, pile, intrusionDetect) sous son propre nom ; les
  identifiants uniques ne changent pas.
- tydom2mqtt lit désormais /groups/file (juste après /configs/file).
- Retire le rattachement parent/enfant de 3.7.0-gskill75.3, démenti par les
  données réelles.
- Sens de UNLOCKED confirmé sur une vraie installation : ouvert.
- Outil local de découverte : tools/tydom_discover.py.

Après mise à jour, les anciens appareils individuels « Ouvrant ... » restent
vides dans HA et peuvent être supprimés.

## 3.7.0-gskill75.3 (2026-10-09)

- Détecteurs d'ouverture K-Line rattachés à leur équipement parent (la baie,
  dont l'élément principal est le volet) : volet, ouverture, openState, pile et
  défauts sur un seul appareil HA, au nom de la baie.
- Capteur d'ouverture aussi créé pour les détecteurs déclarés sans type dans la
  Tydom.

## 3.7.0-gskill75.2 (2026-10-09)

- Fenêtres / portes (dont K-Line) : tous les attributs sont publiés et nouveau
  capteur binaire d'ouverture, fermé uniquement si openState = LOCKED.
- Le nom Tydom de chaque équipement est conservé quel que soit son type ; les
  types et attributs non gérés sont signalés une fois dans le journal.
- Pile et défauts en capteurs de diagnostic (batterie / problème).

## 3.7.0-gskill75.1 (2026-10-09)

- Correctifs de tydom2mqtt/tydom2mqtt#319 : alarme, consignes chaud/froid,
  presets thermostat depuis l'add-on, temperature_unit.
