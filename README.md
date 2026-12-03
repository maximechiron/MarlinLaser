# MarlinLaser

MarlinLaser est mon adaptation du firmware [Marlin](https://github.com/MarlinFirmware/Marlin) pour une découpeuse laser à deux axes. Le but est de déplacer la tête depuis l’écran, de régler la puissance du laser et de lancer une découpe depuis une carte SD.

## La machine

- **Commande** — Arduino Mega 2560 et RAMPS 1.4.
- **Déplacements** — Un moteur NEMA 17 par axe, des drivers A4988 et des courroies GT2 avec poulies de 20 dents. La prise d’origine se fait sur X‑MIN et Y‑MIN.
- **Écran** — RepRap Full Graphic Smart Controller, avec menu en français et lecteur de carte SD.
- **Laser** — Module à alimentation séparée, commandé en PWM sur la broche D5 de la RAMPS.

La machine est prévue pour une course de **2 500 mm en X et 1 700 mm en Y**. Ces dimensions servent de référence pendant la mise au point. Les limites logicielles de déplacement sont désactivées dans la configuration de test.

## Le firmware

La configuration du projet retire les fonctions de chauffe et d’extrusion. Elle garde les déplacements manuels, le pilotage laser et la sélection d’un fichier `.gcode` sur la carte SD.

Une première version a été compilée pour la Mega 2560. Les essais de déplacement et de prise d’origine se font avec l’alimentation du laser coupée.

## Arduino IDE

La version configurée pour la machine et le kit Arduino IDE sont en cours de mise au point en local. Le croquis à ouvrir est `Marlin/Marlin.ino`. La compilation utilise **Arduino AVR Boards** pour la Mega 2560 et **U8glib-HAL** pour l’écran.

## Crédits

MarlinLaser est basé sur [Marlin Firmware](https://github.com/MarlinFirmware/Marlin) et distribué sous [licence GPL‑3.0](LICENSE).
