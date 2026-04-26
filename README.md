#  LAB 3 : Analyse statique de l’APK — UnCrackable-Level1
## 1. 📌 Informations générales
Date : 03 mars 2026
Application analysée : UnCrackable-Level1.apk
Version : 1.0 (versionCode: 1)
Source : OWASP MSTG
Outils utilisés : JADX GUI, dex2jar v2.4, unzip

## 2. 🧠 Vue d’ensemble

L’analyse statique de l’application UnCrackable-Level1 met en évidence plusieurs faiblesses liées à la sécurité du code et à la structure de l’APK.

L’étude révèle notamment :

présence de données sensibles dans le code source
vérification du mode debug
absence d’une obfuscation efficace

👉 Le niveau de risque global est considéré comme élevé.

🎯 Recommandations principales
suppression des données sensibles hardcodées
désactivation du debug en production
utilisation d’un obfuscateur de code

## 3. 🔍 Analyse détaillée
📦 3.1 Vérification de l’APK
APK valide


👉 Structure standard d’une application Android.

📑 3.2 Analyse du manifeste
Package : owasp.mstg.uncrackable1
Activité principale : MainActivity
<img width="1257" height="640" alt="image" src="https://github.com/user-attachments/assets/5d8b142e-dbc1-496b-be50-4bd58c28c42b" />

👉 Point d’entrée unique de l’application.


🔄 3.3 Extraction du DEX

Le fichier classes.dex a été :
<img width="802" height="364" alt="image" src="https://github.com/user-attachments/assets/59ed295b-b843-4f64-8378-c7bafa77beaf" />

extrait
converti en JAR avec dex2jar

👉 Objectif : rendre le code plus lisible pour analyse.

📖 3.5 Analyse du code décompilé
code facilement lisible
structure des classes visible
logique métier compréhensible

👉 Cela indique une faible protection contre la rétro-ingénierie.

🐞 3.6 Détection du mode debug
<img width="988" height="592" alt="image" src="https://github.com/user-attachments/assets/15898551-8d3d-4a66-be10-1db508cdc4cf" />

Le code contient :

"App is debuggable!"

👉 L’application vérifie explicitement si elle est en mode debug.

Même si ce mécanisme vise la sécurité, il peut être exploité pour analyser le comportement interne.

## 4. 📊 Synthèse des vulnérabilités
🔴 Secrets présents dans le code
🔴 Mode debug détectable
🔴 Absence d’obfuscation forte
🟠 Code facilement décompilable

👉 Niveau de risque global : ÉLEVÉ

## 5. 📌 Conclusion

L’analyse statique de UnCrackable-Level1 montre une application relativement simple à analyser, avec plusieurs faiblesses de conception.

Les principaux problèmes identifiés concernent :

la présence de secrets dans le code source
la faible protection contre la rétro-ingénierie
l’exposition de logiques internes sensibles

🛡️ Recommandations finales
suppression des secrets codés en dur
configuration stricte du mode production
intégration d’un système d’obfuscation avancé
