# Calculateur Bosch EDC15C7 (0 281 010 955 / 39110-4A700)

## Identification
- **Type** : Bosch EDC15C7 (diesel common rail, MCU C167)
- **Référence Bosch** : 0 281 010 955
- **Référence Kia/Hyundai** : 39110-4A700
- **Code logiciel** : 85B4TD01
- **Moteur** : Kia Sorento BL 2.5 CRDi D4CB 140 ch (avant restylage)
- **Communication** : K-Line (ISO 9141 / KWP2000)

## Pins de base (bench / alimentation / diagnostic)
D'après les schémas EDC15C7 Kia/Hyundai/Honda/Fiat :
- **+12 V** : pins **4** et **58**
- **Masse (GND)** : pin **1**
- **K-Line** : pin **48**

**Attention** : Ces pins sont pour la connexion bench de base. Le pin-out complet des injecteurs, capteurs, etc. nécessite le schéma électrique officiel du Sorento BL D4CB.

## Procédure de remplacement / clonage (résumé)
1. Vérifier la compatibilité exacte de la référence.
2. Configurer le type de boîte (manuelle/auto) avec Hi-Scan.
3. Réapprendre les clés (immobilizer).
4. Copier l'EEPROM de l'ancien calculateur si possible (plus sûr).
5. Vérifier les alimentations et masses avant mise en route.

## Simulation sur PC
Possible pour la communication diagnostic (K-Line) via simulateurs OBD logiciels ou adaptateurs K-Line. Pas de simulation physique complète du moteur.

Section ajoutée le 16 décembre 2026.