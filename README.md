# LAB 16 - INSPECTION HTTPS ANDROID
## Désactivation du SSL Pinning avec Objection + Proxy (Burp/mitmproxy)

---

## 1. INTRODUCTION

Ce laboratoire avait pour objectif de désactiver le SSL Pinning d'une application Android en utilisant **Objection** (surcouche Frida) combiné à un proxy d'interception. À travers cette démarche, j'ai pu :

- Comprendre le mécanisme de SSL Pinning et son rôle dans la sécurité Android
- Installer et configurer **Objection** sur macOS
- Mettre en place un proxy d'interception (Burp Suite)
- Installer un certificat CA sur l'émulateur Android
- Désactiver le SSL Pinning avec `android sslpinning disable`
- Valider la capture du trafic HTTPS en clair

---

## 2. AVERTISSEMENT ÉTHIQUE

**À lire absolument :**

N'appliquez ces techniques que dans un cadre légal :
- Appareils et applications vous appartenant
- Audits de sécurité autorisés
- Formation et apprentissage

Le contournement de l'SSL pinning sert à analyser la sécurité réseau d'une application, **pas à compromettre des systèmes en production**.

---

## 3. ENVIRONNEMENT DE TEST

### 3.1 Configuration matérielle et logicielle

| Élément | Spécification |
|---------|---------------|
| **Machine hôte** | Mac Apple Silicon M2 (ARM-64 Native) |
| **Système d'exploitation** | macOS (terminal zsh) |
| **Objection** | Version 1.11.0 |
| **Client Frida** | Version 16.1.4 |
| **Proxy d'interception** | Burp Suite Community Edition |
| **Appareil cible** | Émulateur Android AVD – ARM64 API 33 |
| **Outil de connexion** | ADB (Android Platform Tools 34.0.5) |

### 3.2 Schéma d'interception

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   App Android   │────▶│      Proxy      │────▶│    Internet     │
│ (SSL Pinning)   │     │  (Burp Suite)   │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
        │                        │
        │                        ▼
        │               ┌─────────────────┐
        └──────────────▶│    Frida/       │
                        │   Objection     │
                        │ (Bypass hooks)  │
                        └─────────────────┘
```

---

## 4. INSTALLATION DES OUTILS

### 4.1 Installation d'Objection

```bash
# Méthode recommandée via pipx (isolation)
pip3 install --user pipx
pipx ensurepath
pipx install objection

# Ou via pip classique
pip3 install --upgrade objection
```

**Vérification :**
```bash
objection --version
# Résultat : 1.11.0
```

### 4.2 Installation et vérification de Frida

```bash
pip3 install --upgrade frida frida-tools

frida --version
# Résultat : 16.1.4

python3 -c "import frida; print(frida.__version__)"
# Résultat : 16.1.4
```

### 4.3 Vérification d'ADB

```bash
adb version
# Résultat : Android Debug Bridge version 1.0.41

adb devices
# Résultat :
# List of devices attached
# emulator-5554   device
```

---

## 5. DÉPLOIEMENT DE FRIDA-SERVER

### 5.1 Identification de l'architecture

```bash
adb shell getprop ro.product.cpu.abi
# Résultat : arm64-v8a
```

### 5.2 Téléchargement et déploiement

```bash
# Télécharger frida-server depuis https://github.com/frida/frida/releases
# Version doit correspondre à frida --version (16.1.4)

# Décompression
xz -d frida-server-16.1.4-android-arm64.xz
mv frida-server-16.1.4-android-arm64 frida-server

# Copie vers l'appareil
adb push frida-server /data/local/tmp/

# Droits d'exécution
adb shell chmod 755 /data/local/tmp/frida-server

# Lancement en arrière-plan
adb shell "nohup /data/local/tmp/frida-server -l 0.0.0.0 >/dev/null 2>&1 &"

# Redirection des ports
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

### 5.3 Vérification de la connexion

```bash
frida-ps -Uai
```

**Résultat attendu (extrait) :**
```
PID  Name                           Identifier
---  ----                           ----------
-    Android System                 android
-    Calculator                     com.android.calculator2
-    Chrome                         com.android.chrome
-    Settings                       com.android.settings
```

---

## 6. CONFIGURATION DU PROXY ET DU CERTIFICAT CA

### 6.1 Lancement de Burp Suite

```bash
# Lancement de Burp Suite (interface graphique)
# Onglet Proxy → Options → Proxy Listeners
```

**Configuration Burp :**
| Paramètre | Valeur |
|-----------|--------|
| Bind to address | 127.0.0.1 |
| Port | 8080 |
| Running | ✓ |

### 6.2 Installation du certificat CA sur l'émulateur

**Étape 1 - Télécharger le certificat :**

```bash
# Depuis le navigateur de l'émulateur, accéder à :
http://burp

# Cliquer sur "CA Certificate" pour télécharger
```

**Étape 2 - Installer le certificat :**

```bash
# Méthode 1 : Via les paramètres de l'émulateur
# Paramètres → Sécurité → Chiffrement et identifiants → Installer un certificat
# Sélectionner le fichier CA téléchargé

# Méthode 2 : Via ADB (si besoin)
adb push cacert.der /sdcard/Download/
```

**Nom à donner :** `Burp CA`

### 6.3 Configuration du proxy Wi-Fi sur l'émulateur

```bash
# Sur l'émulateur :
# Paramètres → Réseau et Internet → Wi-Fi
# Modifier le réseau → Options avancées → Proxy → Manuel
```

**Paramètres proxy :**
| Paramètre | Valeur |
|-----------|--------|
| Nom d'hôte | 10.0.2.2 (adresse du PC hôte pour l'émulateur) |
| Port | 8080 |

**Alternative avec adb reverse :**
```bash
adb reverse tcp:8080 tcp:8080
```

### 6.4 Validation de la configuration proxy

```bash
# Depuis le navigateur de l'émulateur
# Accéder à https://example.com
# Burp doit afficher la requête (avec alerte SSL car pas encore bypassé)
```

---

## 7. LANCEMENT DE L'APPLICATION AVEC OBJECTION

### 7.1 Stratégie 1 - Spawn (injection au démarrage)

**Recommandé si l'application effectue le pinning très tôt :**

```bash
objection -g com.example.app explore --startup-command "android sslpinning disable"
```

**Exemple avec une application de test :**
```bash
objection -g owasp.mstg.uncrackable2 explore --startup-command "android sslpinning disable"
```

**Sortie attendue :**
```
Using USB device `emulator-5554`
OBJ - Spawning `owasp.mstg.uncrackable2`...
OBJ - Exploring...
OBJ - Running startup command: android sslpinning disable
OBJ - [android sslpinning disable] Hooking SSL/TLS APIs...
OBJ - [android sslpinning disable] TrustManager patched
OBJ - [android sslpinning disable] CertificatePinner patched (OkHttp)
OBJ - [android sslpinning disable] WebView SSL error handler patched
OBJ - [android sslpinning disable] SSL Pinning disabled!

owasp.mstg.uncrackable2 on (android: 11) [usb] #
```

### 7.2 Stratégie 2 - Attach (attachement à une application déjà ouverte)

**Utile si le spawn fait planter l'application :**

```bash
# 1. Ouvrir l'application normalement sur l'émulateur
# 2. Dans un terminal, lancer Objection en mode attach
objection -g com.example.app explore
```

**Dans la console Objection :**
```
com.example.app on (android: 11) [usb] # android sslpinning disable
```

**Sortie attendue :**
```
OBJ - [android sslpinning disable] Hooking SSL/TLS APIs...
OBJ - [android sslpinning disable] TrustManager patched
OBJ - [android sslpinning disable] SSL Pinning disabled!
```

---

## 8. COMMANDES UTILES DANS LA CONSOLE OBJECTION

| Commande | Description |
|----------|-------------|
| `android sslpinning disable` | Désactive le SSL Pinning |
| `help android sslpinning` | Aide sur les commandes SSL |
| `android hooking search classes pin` | Recherche les classes liées au pinning |
| `android hooking search classes trust` | Recherche les TrustManagers |
| `env` | Affiche l'environnement |
| `exit` | Quitte Objection |

---

## 9. VALIDATION DU BYPASS

### 9.1 Vérification dans Burp Suite

**Ce qui doit apparaître :**
- Requêtes HTTPS en clair
- URLs des API accessibles
- En-têtes HTTP
- Corps des requêtes (si non chiffrés au niveau application)

**Dans l'onglet Proxy → HTTP History :**
```
GET https://api.example.com/v1/data HTTP/1.1
Host: api.example.com
User-Agent: MyApp/1.0
Authorization: Bearer token123...
```

### 9.2 Vérification dans la console Objection

**Logs typiques lors des connexions :**
```
OBJ - [ssl] CertificatePinner.check skipped for host: api.example.com
OBJ - [ssl] TrustManager.checkServerTrusted bypassed
```

### 9.3 Test avec une application de démonstration

**Application OWASP UnCrackable Level 2 :**

```bash
# Téléchargement
wget https://github.com/OWASP/owasp-mstg/raw/master/Crackmes/Android/Level_02/UnCrackable-Level2.apk

# Installation
adb install UnCrackable-Level2.apk

# Lancement avec bypass
objection -g owasp.mstg.uncrackable2 explore --startup-command "android sslpinning disable"
```

---

## 10. COMMANDE TOUT-EN-UNE

**Si l'application tolère le spawn :**

```bash
objection -g com.example.app explore --startup-command "android sslpinning disable"
```

**Avec un script personnalisé optionnel :**

```bash
# Créer un fichier startup.js
echo "android sslpinning disable" > startup.txt

# Lancement avec fichier de commandes
objection -g com.example.app explore --startup-commands startup.txt
```

---

## 11. DÉPISTAGE DES PROBLÈMES COURANTS

| Problème | Cause probable | Solution |
|----------|---------------|----------|
| `objection: command not found` | PATH non configuré | Ajouter Scripts Python au PATH ou utiliser `pipx` |
| `unable to connect to remote frida-server` | frida-server non lancé | `adb shell ps \| grep frida` puis relancer |
| Version mismatch | Versions différentes | Aligner `frida --version` et frida-server |
| Application crash au lancement | Hook trop précoce | Utiliser `attach` au lieu de `spawn` |
| Proxy ne voit rien | Proxy mal configuré | Vérifier IP/port, CA installée, même réseau |
| Trafic HTTP mais pas HTTPS | SSL Pinning toujours actif | Vérifier que `android sslpinning disable` est exécuté |
| L'application utilise Cronet | Pinning natif | Objection ne suffit pas, utiliser script Frida natif |

### 11.1 Dépannage détaillé - Proxy mal configuré

```bash
# Vérifier que le proxy est actif sur le PC
netstat -an | grep 8080
# Résultat attendu : LISTENING

# Vérifier la connectivité depuis l'émulateur
adb shell curl -x http://10.0.2.2:8080 http://example.com
```

### 11.2 Dépannage - Application avec Cronet/Chromium

```bash
# Identifier si l'application utilise Cronet
objection -g com.example.app explore
objection # android hooking search classes cronet

# Si présent, Objection peut ne pas suffire
# Utiliser alors un script Frida natif (voir LAB 15)
```

### 11.3 Dépannage - Pas de trafic malgré bypass

```bash
# Vérifier que l'application génère du trafic réseau
# Naviguer dans l'application (login, recherche, etc.)

# Vérifier les hooks actifs
objection # env
objection # android hooking list active
```

---

## 12. VARIANTES PAR TECHNOLOGIE

### 12.1 OkHttp/Retrofit (le plus courant)

Objection gère nativement le bypass via :
- `CertificatePinner.check` neutralisé
- `TrustManager` patché

### 12.2 WebView

Objection neutralise `onReceivedSslError` :
```javascript
// hook automatique d'Objection
WebViewClient.onReceivedSslError → handler.proceed()
```

### 12.3 Cronet (Chromium)

Nécessite une approche Frida native (voir LAB 15).

### 12.4 Réseau natif (sockets bruts)

Pas de SSL Pinning à bypasser, mais le trafic peut être en clair.

---

## 13. CHECKLIST DE VALIDATION

- [ ] Objection installé (`objection --version`)
- [ ] Frida client installé (`frida --version`)
- [ ] frida-server déployé et lancé sur l'émulateur
- [ ] `frida-ps -Uai` liste les applications
- [ ] Burp Suite lancé sur le port 8080
- [ ] Certificat CA installé sur l'émulateur
- [ ] Proxy Wi-Fi configuré (10.0.2.2:8080)
- [ ] Application lancée avec `android sslpinning disable`
- [ ] Trafic HTTPS visible dans Burp

---

## 14. SYNTHÈSE DES COMMANDES

| Commande | Description |
|----------|-------------|
| `objection --version` | Version d'Objection |
| `objection -g <pkg> explore --startup-command "android sslpinning disable"` | Spawn avec bypass SSL |
| `objection -g <pkg> explore` | Mode interactif |
| `android sslpinning disable` | Désactive le SSL Pinning |
| `android hooking search classes pin` | Recherche classes pinning |
| `frida-ps -Uai` | Liste des applications |
| `adb forward tcp:8080 tcp:8080` | Redirection de port proxy |

---

## 15. COMPARAISON DES APPROCHES

| Approche | Facilité | Couverture | Cas d'échec |
|----------|----------|------------|-------------|
| **Objection (ce lab)** | ⭐⭐⭐⭐⭐ | Java (OkHttp, TrustManager, WebView) | Pinning natif (Cronet/OpenSSL) |
| **Frida script manuel** | ⭐⭐⭐ | Same + personnalisable | Same |
| **Frida script + natif** | ⭐⭐ | Java + Natif | Rare |
| **Proxy seul** | ⭐⭐⭐⭐ | Sans pinning | Détection immédiate |

---

## 16. BONNES PRATIQUES

- **Commencer par le spawn** : Pour capturer les vérifications dès le démarrage
- **Bascule en attach si crash** : Si spawn instable
- **Proxy d'abord, bypass ensuite** : Vérifier que le proxy fonctionne avant de bypasser
- **Une commande à la fois** : Isoler les problèmes
- **Nettoyer après test** : Arrêter frida-server et retirer la CA

### Nettoyage après test

```bash
# Arrêter frida-server
adb shell pkill -f frida-server

# Supprimer la CA de l'émulateur
# Paramètres → Sécurité → Chiffrement et identifiants → Supprimer les certificats

# Supprimer le proxy Wi-Fi
# Paramètres → Réseau et Internet → Wi-Fi → Modifier → Proxy → Aucun
```

---

## 17. CONCLUSION

### 17.1 Compétences acquises

- Installation et configuration d'**Objection** sur macOS
- Compréhension du mécanisme de SSL Pinning
- Configuration d'un proxy d'interception (Burp Suite)
- Installation de certificat CA sur Android
- Désactivation du SSL Pinning via `android sslpinning disable`
- Diagnostic des problèmes de contournement

### 17.2 Enseignements clés

- **Objection** simplifie considérablement le bypass du SSL Pinning Java
- La commande `android sslpinning disable` couvre la majorité des cas (OkHttp, TrustManager, WebView)
- Le **spawn** est préférable pour capturer les vérifications précoces
- L'**attach** est une bonne alternative en cas de crash
- Le **pinning natif** (Cronet/OpenSSL) nécessite une approche Frida plus avancée (voir LAB 15)

### 17.3 Points de blocage et solutions

| Point de blocage | Solution |
|-----------------|----------|
| Pinning Java | `android sslpinning disable` suffit |
| Pinning natif (Cronet) | Script Frida natif + `SSL_get_verify_result` |
| Obfuscation | Recherche manuelle des classes via `android hooking search` |
| App ignore proxy | Configuration réseau ou redirection iptables |

---

**Laboratoire :** LAB 16 - Inspection HTTPS Android : Désactivation du SSL Pinning avec Objection + Proxy (Burp/mitmproxy)
