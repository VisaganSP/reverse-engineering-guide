# Module 8: Mobile App RE

### Days 39–45 | APK teardown, certificate pinning bypass

---

## Day 39: How Mobile Apps Talk to Servers

### The "ELI5" Version

Mobile apps are like websites, but instead of a browser, it's a custom-built app that makes the same HTTP requests. The difference: the code is compiled (harder to read) and they often add extra protections (certificate pinning).

### The Architecture

```
Website:      Browser → HTTP → Server
Mobile App:   APK/IPA → HTTP → SAME Server (usually same API!)

The API is often identical. The mobile app just has a different
"frontend" making the same requests.

This means: if you can intercept mobile traffic, you often
discover the same API endpoints — sometimes with LESS
protection than the web version.
```

### Why Mobile Apps Are RE Targets

- Often use the same API as the website but with fewer restrictions
- API versioning sometimes lags — older, less-secured endpoints
- Hardcoded secrets are compiled into the binary (harder to change)
- Mobile clients often get higher rate limits
- Less obfuscation than web JavaScript (especially Android/Java)

---

## Day 40–41: Intercepting Mobile Traffic

### Setup: mitmproxy as Mobile Proxy

```bash
# 1. Start mitmproxy on your laptop
mitmproxy -p 8080

# 2. Find your laptop's local IP
ifconfig | grep "inet " | grep -v 127.0.0.1   # Mac/Linux

# 3. On your phone:
#    WiFi settings → Proxy → Manual
#    Server: your laptop's IP (e.g., 192.168.1.100)
#    Port: 8080

# 4. Install the CA certificate on your phone:
#    Visit http://mitm.it on the phone's browser
#    Download and install the certificate for your OS
#    Android: Settings → Security → Install certificate
#    iOS: Settings → Profile Downloaded → Install → trust in Certificate Trust Settings
```

### The Certificate Pinning Problem

Many apps hardcode which TLS certificate they trust, refusing your proxy's certificate.

```
Normal app:
  App → checks certificate against OS trust store → connects
  Your proxy cert is in trust store → works!

Pinned app:
  App → checks certificate against HARDCODED cert hash → rejects
  Your proxy cert doesn't match → connection refused!
```

### Bypassing Certificate Pinning (Android)

**Option 1: Frida + objection (recommended)**
```bash
# Install Frida
pip install frida-tools objection

# On a rooted Android device or emulator:
# Push frida-server to device
adb push frida-server-16.x.x-android-arm64 /data/local/tmp/frida-server
adb shell chmod 755 /data/local/tmp/frida-server
adb shell /data/local/tmp/frida-server &

# Use objection to disable pinning
objection -g com.target.app explore
# Then in objection console:
android sslpinning disable
```

**Option 2: Modify the APK's network security config**
```bash
# Decompile
apktool d target.apk -o target_unpacked

# Edit res/xml/network_security_config.xml to trust user certs:
# <network-security-config>
#   <base-config>
#     <trust-anchors>
#       <certificates src="system"/>
#       <certificates src="user"/>   ← add this line
#     </trust-anchors>
#   </base-config>
# </network-security-config>

# Recompile, sign, install
apktool b target_unpacked -o target_modified.apk
```

### Practice Exercise (Day 40–41)

1. Set up mitmproxy on your laptop
2. Configure your phone to use it as proxy
3. Install the mitmproxy CA certificate
4. Open any non-pinned app (a news app, weather app, etc.)
5. Watch the API traffic flow through mitmproxy
6. Compare the mobile API calls vs the web API calls

---

## Day 42–43: Android APK Teardown

### Decompiling an APK

```bash
# Install tools
pip install apktool
# Or: brew install apktool

# Download jadx (Java decompiler) from https://github.com/skylot/jadx
# jadx converts .dex bytecode back to readable Java

# Step 1: Unpack the APK (it's just a ZIP)
unzip target.apk -d apk_contents/
# You'll see: classes.dex, resources, AndroidManifest.xml, lib/, assets/

# Step 2: Decompile with apktool (gets resources + smali bytecode)
apktool d target.apk -o apk_decoded/

# Step 3: Decompile with jadx (gets readable Java source)
jadx target.apk -d apk_java/
```

### What to Look For in Decompiled Code

```
File: AndroidManifest.xml
  → Permissions, activities, services, API keys in metadata

File: res/values/strings.xml
  → String constants (API URLs, keys, app secrets)

File: assets/
  → Config files, embedded databases, certificates

Search in Java source:
  "https://"         → API endpoints
  "api_key"          → Hardcoded keys
  "Bearer"           → Auth token handling
  "SharedPreferences"→ Where tokens/settings are stored
  "encrypt"          → Encryption/decryption logic
  "BuildConfig"      → Build-time constants
```

### Practice Exercise (Day 42–43)

1. Download any APK from APKMirror or APKPure
2. Decompile with jadx
3. Search for API endpoints and keys
4. Find the authentication logic
5. Map out the API from the decompiled source

---

## Day 44: Frida — Runtime Instrumentation

### The "ELI5" Version

Frida is like being able to pause a running app, peek inside its brain, change what it's thinking, and then let it continue. It hooks into running processes and lets you override any function.

### Basic Frida Usage

```javascript
// frida_script.js — Hook an Android method
Java.perform(function() {
    // Find the class
    var AuthManager = Java.use("com.target.app.AuthManager");

    // Override a method
    AuthManager.isUserPremium.implementation = function() {
        console.log("[*] isUserPremium called — returning true");
        return true;  // Always return premium
    };

    // Hook API calls to log URLs
    var URL = Java.use("java.net.URL");
    URL.$init.overload("java.lang.String").implementation = function(url) {
        console.log("[*] URL: " + url);
        this.$init(url);
    };
});
```

```bash
# Run the Frida script against a target app
frida -U -f com.target.app -l frida_script.js --no-pause
```

### Practice Exercise (Day 44)

1. Install Frida and frida-tools
2. Set up an Android emulator (Android Studio's emulator works)
3. Install a simple app and hook a basic method
4. Log all URL connections the app makes

---

## Day 45: iOS App RE Basics

### Key Differences from Android

```
Android:                          iOS:
  .apk (ZIP with .dex)            .ipa (ZIP with Mach-O binary)
  Java/Kotlin → bytecode          Swift/ObjC → compiled ARM
  jadx decompiles to Java         Hopper/Ghidra for binary analysis
  Rooting is easier                Jailbreaking required
  Frida works great                Frida works (on jailbroken device)
```

### iOS-Specific Techniques

```bash
# Decrypt IPA (on jailbroken device):
# Use frida-ios-dump or Clutch
frida-ios-dump -H 192.168.1.x target.app

# Analyze binary:
# Use Hopper Disassembler (Mac, free trial) or Ghidra (free, cross-platform)
# Search for strings: API URLs, hardcoded keys

# Use class-dump to get class headers:
class-dump target.app > headers.h
# This reveals class names, method signatures — very useful for Frida hooks
```

### Practice Exercise (Day 45)

If you have a jailbroken iOS device:
1. Install Frida on the device
2. Use `frida-ps -U` to list running processes
3. Hook into an app and log network calls
4. Compare what you find with the Android version of the same app

If not, focus on reviewing decompiled Android APKs and documenting APIs.

---

## Module 8 Summary

| Technique | Application |
|-----------|------------|
| Mobile traffic interception | Same APIs as web, often less protected |
| Certificate pinning bypass | Frida/objection to disable SSL pinning |
| APK decompilation | jadx gives you readable Java source |
| Static analysis | Find hardcoded URLs, keys, auth logic in source |
| Frida instrumentation | Override functions at runtime, log everything |

**Next:** [Module 9: Anti-RE Countermeasures →](./09-anti-re-countermeasures.md)
