# LAB 15 : Analyse Dynamique Android : Inspection TLS/HTTPS et Gestion du SSL Pinning

## Avertissement ethique
Utilisez ces techniques uniquement dans un cadre legal (tests sur vos propres apps/appareils, formation, audit autorise). Le contournement de l'SSL pinning vise l'inspection de trafic a des fins de securite. N'exposez pas des donnees reelles, et ne deployez pas ces methodes en production.

## Objectifs du lab
- Installer et verifier Frida cote PC et frida-server sur Android.
- Mettre en place un proxy (Burp Suite ou mitmproxy) et un certificat CA sur l'appareil.
- Neutraliser l'SSL pinning via hooks Java (TrustManager/Conscrypt/OkHttp/WebView).
- Diagnostiquer et completer le bypass si le pinning est natif (BoringSSL/OpenSSL).
- Valider en capturant le trafic HTTPS dechiffre.

## Prerequis
- PC Windows (PowerShell) ou macOS/Linux.
- Python 3.8+ et pip.
- ADB (Android Platform Tools).
- Frida cote PC; frida-server sur l'appareil (meme version).
- Un appareil Android 8+ avec "Debogage USB" active.
- Un proxy TLS (Burp Suite Community/Pro ou mitmproxy) installe sur le PC.

Verifications rapides :
```bash
python --version
pip --version
adb version
```

## Etape 1 - Installer Frida (PC) et demarrer frida-server (Android)

### 1.1 Installer Frida cote PC
```bash
python -m pip install --upgrade frida frida-tools
```

Verification :
```bash
frida --version
python -c "import frida; print(frida.__version__)"
```

### 1.2 Preparer ADB et l'appareil
Sur l'appareil : Options developpeur -> activer "Debogage USB".
Branchez en USB, acceptez l'empreinte de debogage.
```bash
adb devices
```
Attendu : l'appareil liste "device" (pas "unauthorized").

### 1.3 Deployer et lancer frida-server
Identifier l'architecture CPU :
```bash
adb shell getprop ro.product.cpu.abi
```
Telecharger le frida-server correspondant, le decompresser, puis le transferer et le lancer :
```bash
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"
```
Verification :
```bash
frida-ps -Uai
```

## Etape 2 - Mettre en place le proxy et le certificat CA

### 2.1 Lancer le proxy sur le PC
Burp : onglet Proxy -> Intercept ON/OFF; notez l'adresse/port.
mitmproxy : `mitmproxy -p 8080`.

### 2.2 Installer la CA proxy sur l'appareil
Accedez a `http://burp` ou `http://mitm.it` depuis le telephone via le navigateur, telechargez le certificat, installez-le en tant que "certificat CA utilisateur".

### 2.3 Rediriger le trafic de l'appareil vers le proxy
Rediriger le port local PC 8080 vers le telephone (en USB) :
```bash
adb reverse tcp:8080 tcp:8080
```

## Etape 3 - Lancer l'app cible sous Frida

Identifier le package :
```bash
frida-ps -Uai | Select-String -Pattern okhttp,webview,ssl,https
```

Deux modes pour s'attacher :
Spawn :
```bash
frida -U -f com.example.app -l sslpin_bypass_universal.js --no-pause
```
Attach :
```bash
frida -U -n "NomDuProcessus" -l sslpin_bypass_universal.js
```

## Etape 4 - Script universel Java pour bypass SSL pinning
Un script Frida universel a ete cree (`sslpin_bypass_universal.js`) pour neutraliser les implementations Java (TrustManager, Conscrypt, OkHttp, WebView).

## Etape 5 - Variantes et cibles specifiques
Si le script universel ne suffit pas, il peut etre necessaire de cibler les classes obfusquees ou d'autres librairies specifiques.

## Etape 6 - Cas avance : pinning natif (BoringSSL/OpenSSL)
Pour le pinning natif, le script `sslpin_bypass_native.js` hooke `SSL_get_verify_result` de `libssl.so`.

Decouverte des symboles :
```bash
frida-trace -U -i SSL_* -i X509_* com.example.app
```

Execution combinee :
```bash
frida -U -f com.example.app -l sslpin_bypass_universal.js -l sslpin_bypass_native.js --no-pause
```

## Etape 7 - Validation et livrables
Dans le proxy, verifiez que les requetes HTTPS de l'app apparaissent avec l'URL, les en-tetes et le corps en clair.
Cote console Frida, observez les logs `[+] SSL bypass:` au moment des connexions.

## Depannage (FAQ)
- Erreur de connexion au frida-server : alignez les versions Frida (PC/Android).
- Pas de trafic dans le proxy : verifiez l'installation du certificat CA et les hooks TrustManager.
- L'app crash au demarrage : essayez le mode attach tardif ou injectez un script plus cible.
