# Documentation Électronique Complète - Kia Sorento Phase 1 (BL) 2005-2007
## Tous types de moteurs

**Synthèse technique en français**  
Couvre les motorisations essence (3.5L Sigma, 3.3L/3.8L Lambda) et diesel 2.5L CRDi (D4CB).

## Moteurs Essence

### 3.5L V6 Sigma (principal sur 2005-2006)
- **Capteurs clés** : MAF (hot-film) dans le conduit d'air, MAP sur collecteur, ECT sur culasse, CKP près poulie vilebrequin, CMP sur couvercle distribution, 4 sondes O2 (2 amont, 2 aval).
- **Tests typiques** :
  - ECT : ~2.5 kΩ à 20°C, ~300 Ω à 80°C.
  - MAF : signal fréquence ou tension variable 0.5-4.5V.
  - O2 : oscillation 0.1-0.9V.
- **Problèmes fréquents** : MAF encrassé, oxydation connecteurs, sondes lambda usées.

### 3.3L / 3.8L Lambda (2006-2007+)
- Similaire au 3.5L mais avec possible ETC (papillon électronique) et plus de contrôles CVVT.
- Capteurs : souvent MAP + MAF, CMP double sur certains, APS sur pédale.
- Différences : gestion plus avancée, codes spécifiques Lambda.
- Problèmes : même que Sigma + parfois problèmes de papillon électronique.

## Moteur Diesel 2.5L CRDi (D4CB)
- **Système** : Common Rail, EGR, VGT turbo.
- **Capteurs spécifiques** :
  - MAF (pour EGR feedback)
  - Capteur pression rail (RPS) sur le rail
  - Capteur boost (après turbo)
  - IAT double (avant/après turbo)
  - ECTS, CKP, CMP
  - Pas de sondes O2 classiques (ou limitées selon version)
- **Tests** :
  - Pression rail : signal analogique, valeurs élevées (jusqu'à 1600+ bar).
  - ECTS similaire essence.
- **Problèmes fréquents** : EGR encrassé, injecteurs common rail, turbo VGT, capteur pression rail, démarrage à froid (bougies de préchauffage).

## Emplacements généraux (tous moteurs)
- MAF : conduit d'admission
- ECT : passage liquide refroidissement culasse
- CKP : avant moteur, près poulie
- CMP : haut moteur / distribution
- MAP / Boost : collecteur ou après turbo
- O2 (essence) : échappement
- ECM : sous tableau de bord

## Conseils de diagnostic
1. Lire codes OBD-II.
2. Vérifier alimentations et masses.
3. Tester résistances et signaux.
4. Nettoyer connecteurs (problème très fréquent sur Sorento BL).
5. Pour diesel : vérifier système common rail et EGR en priorité.

**Ressources** : Diagrammes gratuits diagramaselectricos.net, manuels partiels kiaclub.cz, manuels complets payants pour pin-outs exacts.

Document enrichi - 16 décembre 2026.