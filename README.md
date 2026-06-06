# 🛡️ Lab 6 : Analyse Statique d'un APK avec MobSF dans la VM Mobexler

## Repo Name : `android-security-lab6-mobsf-static-analysis`

---

## Objectif

Découvrir l'analyse statique d'applications Android (APK) à l'aide de **MobSF** (Mobile Security Framework), un outil open-source d'analyse automatisée de sécurité mobile, dans un environnement contrôlé (VM Mobexler).

---

## Objectifs Pédagogiques

- Comprendre le processus d'analyse statique d'un APK
- Identifier les composants sensibles d'une application Android
- Interpréter un rapport d'analyse de sécurité mobile
- Reconnaître les vulnérabilités courantes dans les applications Android
- Associer les vulnérabilités aux standards **OWASP MASVS**
- Formuler des recommandations de sécurité pertinentes
- Produire un mini-rapport d'audit professionnel

---

## ⚠️ Règles de Sécurité (Obligatoires)

**Analyser uniquement :**
- L'APK pédagogique fourni par l'enseignant
- Un APK généré depuis un projet de cours (version debug)

**Ne jamais analyser :**
- Des APK du Play Store sans autorisation explicite
- Des applications commerciales ou propriétaires
- Des applications système

**Objectif exclusivement défensif :**
- Identifier les risques, recommander des remédiations
- Ne pas tenter d'exploiter les vulnérabilités découvertes

---

## Prérequis

- VM Mobexler installée et fonctionnelle
- APK pédagogique fourni par l'enseignant ou généré depuis un projet de cours

---

## Glossaire

| Terme | Définition |
|-------|-----------|
| APK | Archive contenant code, ressources et manifeste Android |
| DEX | Dalvik Executable — bytecode de la VM Android |
| Manifest | Fichier XML déclarant composants, permissions, configurations |
| Exported | Composant accessible depuis d'autres applications |
| Triage | Priorisation des vulnérabilités selon leur criticité |
| Faux positif | Alerte incorrecte générée par l'analyse automatisée |

---

## Tâche 1 — Préparation de l'Environnement

```bash
# Créer un dossier de travail daté
mkdir -p ~/apk_analysis/$(date +%Y-%m-%d)
cd ~/apk_analysis/$(date +%Y-%m-%d)

# Copier l'APK
mv ~/Downloads/app-debug.apk ./

# Calculer le hash SHA-256 pour traçabilité
sha256sum app-debug.apk > apk_hash.txt

# Créer un fichier de traçabilité
echo "Date d'analyse : $(date)" > analyse_info.txt
echo "Analyste : [Votre nom]" >> analyse_info.txt
echo "APK analysé : app-debug.apk" >> analyse_info.txt
cat apk_hash.txt >> analyse_info.txt
```

**Checkpoints :**
- [ ] Dossier de travail créé et organisé
- [ ] APK disponible dans le dossier
- [ ] Hash SHA-256 documenté
- [ ] Fichier de traçabilité créé

---

## Tâche 2 — Lancement de MobSF

```bash
cd ~/tools/Mobile-Security-Framework-MobSF
./run.sh 127.0.0.1:8000
```

Ouvrir Firefox → `http://127.0.0.1:8000`

**À observer :**
- Version de MobSF (noter pour traçabilité)
- Interface d'accueil avec formulaire d'upload
- Menus disponibles : Static Analysis, Dynamic Analysis, API Tester

**Checkpoints :**
- [ ] MobSF démarré correctement
- [ ] Interface web accessible
- [ ] Version de MobSF notée

---

## Tâche 3 — Import et Analyse de l'APK

1. Cliquer sur **Upload & Analyze**
2. Sélectionner l'APK dans le dossier de travail
3. Cliquer sur **Analyze**
4. Attendre la fin de l'analyse (2 à 10 minutes)

```bash
echo "Début d'analyse : $(date)" >> analyse_info.txt
# Après l'analyse :
echo "Score de sécurité : [score affiché]" >> analyse_info.txt
```

**À observer :**
- Score de sécurité global
- Catégories d'analyse (Info, Warning, Critical)
- Temps nécessaire pour l'analyse

**Checkpoints :**
- [ ] APK importé avec succès
- [ ] Analyse terminée sans erreur
- [ ] Score de sécurité noté

---

## Tâche 4 — Analyse du Manifeste et des Permissions

### Éléments critiques à examiner

| Attribut | Risque si présent |
|---------|------------------|
| `android:debuggable="true"` | 🔴 App déboguable en production |
| `android:allowBackup="true"` | 🟡 Sauvegarde des données possible |
| `android:usesCleartextTraffic="true"` | 🟡 HTTP non chiffré autorisé |
| `android:exported="true"` | 🟡 Composant accessible de l'extérieur |

### Classification des permissions

```bash
echo "Permissions dangereuses :" > permissions.txt
# ACCESS_FINE_LOCATION, READ_CONTACTS, READ_SMS, etc.

echo "Composants exportés :" > composants_exportes.txt
# Activities, Services, Receivers, Providers avec exported=true
```

**Checkpoints :**
- [ ] Liste des permissions dangereuses établie
- [ ] Composants exportés identifiés
- [ ] Configurations sensibles notées

---

## Tâche 5 — Analyse de la Configuration Réseau

```bash
echo "Configuration réseau :" > config_reseau.txt
echo "usesCleartextTraffic : [valeur]" >> config_reseau.txt
echo "networkSecurityConfig : [présent/absent]" >> config_reseau.txt
```

### network_security_config.xml — Éléments à analyser

| Élément | Description |
|---------|-------------|
| `<domain-config>` | Domaines de confiance configurés |
| `<certificates>` | Certificats personnalisés |
| `<debug-overrides>` | Configurations de débogage |

**Endpoints à rechercher :**
```bash
echo "Endpoints identifiés :" > endpoints.txt
# http://, https://, noms de domaine, endpoints API
```

**Checkpoints :**
- [ ] Configuration réseau analysée
- [ ] Problèmes TLS identifiés
- [ ] Endpoints et domaines listés

---

## Tâche 6 — Analyse du Code et des Ressources

### Patterns à rechercher dans la section "Code Analysis"

| Catégorie | Ce qu'on cherche |
|-----------|-----------------|
| Hardcoded Secrets | API keys, tokens, passwords en clair |
| URLs | Endpoints de dev, test, production |
| Logs sensibles | `Log.d`, `Log.e` avec données sensibles |
| WebView | `setJavaScriptEnabled(true)` |
| Cryptographie | MD5, DES, algorithmes faibles |

```bash
echo "Vulnérabilités critiques :" > vulnerabilites.txt
echo "Ressources sensibles :" > ressources_sensibles.txt
```

> ⚠️ Vérifier manuellement chaque alerte — l'analyse automatique peut générer des faux positifs

**Checkpoints :**
- [ ] Secrets hardcodés identifiés
- [ ] URLs et endpoints documentés
- [ ] Vulnérabilités de code prioritisées

---

## Tâche 7 — Corrélation avec OWASP MASVS

**Ressources :**
- MASVS : https://mas.owasp.org/MASVS/
- MASTG : https://mas.owasp.org/MASTG/

### Exemples de corrélation

| Vulnérabilité | Référence MASVS |
|--------------|----------------|
| Secret hardcodé | MSTG-STORAGE-14 |
| Trafic HTTP non chiffré | MSTG-NETWORK-1 |
| Composant exporté non protégé | MSTG-PLATFORM-1 |
| Mode debug activé | MSTG-RESILIENCE-2 |
| Backup autorisé | MSTG-STORAGE-8 |

```bash
echo "Corrélation MASVS :" > correlation_masvs.txt
# Pour chaque vulnérabilité :
# - Référence MASVS
# - Description de l'exigence
# - Preuve de non-conformité
# - Impact potentiel
```

**Checkpoints :**
- [ ] Au moins 2 vulnérabilités associées à des exigences MASVS
- [ ] 2 tests MASTG identifiés pour analyse complémentaire
- [ ] Preuves de non-conformité documentées

---

## Tâche 8 — Export et Analyse du Rapport

1. Cliquer sur **Generate PDF Report** dans MobSF
2. Télécharger dans le dossier de travail

```bash
mv ~/Downloads/MobSF_Report*.pdf ~/apk_analysis/$(date +%Y-%m-%d)/MobSF_Report_$(date +%Y%m%d).pdf
```

### Grille de Sévérité

| Niveau | Description | Exemple |
|--------|-------------|---------|
| 🔴 Critique | Exploitation facile, impact majeur | RCE, credential leak |
| 🟠 Élevée | Compromission de données sensibles | Fuite de token |
| 🟡 Moyenne | Impact limité ou exploitation complexe | Élévation de privilèges |
| 🟢 Faible | Risque théorique ou minimal | Info disclosure mineure |

**Checkpoints :**
- [ ] Rapport exporté avec succès
- [ ] Vulnérabilités critiques identifiées
- [ ] Faux positifs potentiels notés et justifiés

---

## Tâche 9 — Mini-Rapport d'Audit

### Template de Rapport

```markdown
# Rapport d'Analyse Statique — [Nom de l'application]

## Informations Générales
- Date d'analyse : [date]
- Analyste : [nom]
- APK : [nom_fichier.apk] (SHA-256: [hash])
- Version : [version]
- Outils : MobSF v[x.x] dans VM Mobexler v[x.x]

## Résumé Exécutif
L'analyse statique révèle un niveau de risque [faible/moyen/élevé].
Principales préoccupations : [2-3 problèmes majeurs].
Actions prioritaires recommandées :
1. [action 1]
2. [action 2]
3. [action 3]

## Vulnérabilités Critiques

### Vulnérabilité #1 : [titre]
**Sévérité :** [Critique/Élevée/Moyenne/Faible]
**Référence MASVS :** [ex: MSTG-STORAGE-14]
**Description :** [description factuelle]
**Localisation :** [fichier/classe/ligne précise]
**Impact :** [conséquences possibles]
**Remédiation :** [solution actionnable]

## Recommandations Prioritaires
1. [Recommandation concrète 1]
2. [Recommandation concrète 2]
3. [Recommandation concrète 3]

## Annexes
- Liste des permissions dangereuses
- Composants exportés
- Endpoints identifiés
```

**Checkpoints :**
- [ ] Toutes les sections complétées
- [ ] Top 3-5 vulnérabilités documentées avec preuves
- [ ] Recommandations actionnables
- [ ] Format professionnel

---

## Checklist de Fin de Séance

- [ ] Mini-rapport finalisé et sauvegardé
- [ ] Rapport MobSF exporté
- [ ] Artefacts temporaires supprimés
- [ ] Dossier de travail organisé
- [ ] VM arrêtée proprement

---

## Troubleshooting

| Problème | Solution |
|---------|---------|
| MobSF ne démarre pas | Vérifier les ports, relancer `./run.sh 127.0.0.1:8000` |
| Erreur d'upload APK | Vérifier l'intégrité de l'APK et les permissions |
| Analyse incomplète | Vérifier l'espace disque, consulter les logs MobSF |
| Rapport non généré | Essayer le format JSON comme alternative |
| Nombreux faux positifs | Vérification manuelle obligatoire pour les alertes critiques |

---

## Ressources Officielles

| Ressource | URL |
|-----------|-----|
| MobSF | https://github.com/MobSF/Mobile-Security-Framework-MobSF |
| OWASP MAS | https://mas.owasp.org/ |
| OWASP MASTG | https://mas.owasp.org/MASTG/ |
| OWASP MASVS | https://mas.owasp.org/MASVS/ |
| Android Security | https://source.android.com/docs/security |
| Network Security Config | https://developer.android.com/privacy-and-security/security-config |

---

## Référence du Lab

- **Numéro du lab :** 6 (Sécurité Android)
- **Titre :** Analyse Statique d'un APK avec MobSF dans la VM Mobexler
- **Outil principal :** MobSF (Mobile Security Framework)
- **Environnement :** VM Mobexler
- **Concepts clés :** Analyse statique, OWASP MASVS, permissions, composants exportés, rapport d'audit
