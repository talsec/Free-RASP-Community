<h1 align=center>
<img src="visuals/freeRASP.png" width=100%>
</h1>

<p align="center">
  <a href="https://docs.talsec.app/freerasp/freerasp/integration?utm_source=github"><b>Get started</b></a> ·
  <a href="https://docs.talsec.app/freerasp/freerasp/introduction?utm_source=github">Docs</a> ·
  <a href="https://my.talsec.app/?utm_source=github">Talsec Portal</a> ·
  <a href="https://docs.talsec.app/freerasp/freerasp/whats-new-and-changelog?utm_source=github">Changelog</a> ·
  <a href="https://docs.talsec.app/appsec-articles?utm_source=github">Articles</a>
</p>

[![The most widely adopted Runtime App Security SDK globally](https://img.shields.io/badge/%F0%9F%8F%86%20most%20widely%20adopted-Runtime%20App%20Security%20SDK%20globally-1DFEEF?labelColor=1B2336)](https://42matters.com/sdk-analysis/top-security-and-privacy-sdks#talsec) [![Used by 8,000+ apps](https://img.shields.io/badge/Used%20by-8%2C000%2B%20apps-2B7BE4)](https://42matters.com/sdk-analysis/top-security-and-privacy-sdks#talsec) [![Android 6.0+ (API 23)](https://img.shields.io/badge/Android-6.0%2B%20%28API%2023%29-3DDC84?logo=android&logoColor=white)](https://docs.talsec.app/freerasp/freerasp/integration/android?utm_source=github) [![iOS 13+](https://img.shields.io/badge/iOS-13%2B-000000?logo=apple&logoColor=white)](https://docs.talsec.app/freerasp/freerasp/integration/ios?utm_source=github) ![GitHub](https://img.shields.io/github/license/talsec/Free-RASP-Community) ![GitHub](https://img.shields.io/github/last-commit/talsec/Free-RASP-Community) ![Publisher](https://img.shields.io/pub/publisher/freerasp)

[<img src="https://assets.42matters.com/badges/2024/04/rising-star.svg?m=04" width="100"/>](https://42matters.com/sdk-analysis/top-security-and-privacy-sdks#talsec)

# freeRASP
In-App protection is a mobile security technology that allows mobile applications to check the security state of the environment they run within, actively counteract attack attempts, and control the integrity of the app. Such technology is also called RASP (Runtime App Self Protection) or App Shielding.

freeRASP is a mobile in-app threat detection and security monitoring SDK. It aims to cover the  main aspects of RASP and application shielding.

:loudspeaker: [The official documentation has been moved to a new location. You can now find it here](https://docs.talsec.app/docs-and-articles-portal?utm_source=github). :loudspeaker:

## Overview
The freeRASP is a lightweight and easy-to-integrate security library designed to protect apps from potential  threats during their runtime. It contains multiple security checks, each aimed to cover a possible attack vector to ensure a high level of application security. Among other options, it is able to detect reverse engineering, repackaging or cloning attempts, and running in an unsafe OS environment. Freely available for iOS and Android, and compatible with Flutter, Capacitor, Cordova, React Native, Kotlin Multiplatform, Unity, and Unreal Engine.

### Key advantages
* Reactions to attacks and detected security threats via an API
* Simple download and install with clear source code snippets
* Insignificant effect on the app performance
* Weekly security report via email indicating security status of devices and app integrity
* Fulfills [OWASP MASVS-RESILIENCE: Resilience Against Reverse Engineering and Tampering](https://mas.owasp.org/MASVS/11-MASVS-RESILIENCE/)

## :iphone: Pick your platform
You can check platform-specific submodules for the installation guide and specific details down below:

<table>
  <tr>
    <td align="center" width="33%">
      <img src="visuals/readme/platforms/android.svg" width="44" alt="Android" /><br/>
      <b>Android</b><br/>
      <a href="https://docs.talsec.app/freerasp/freerasp/integration/android?utm_source=github"><b>Integration guide</b></a><br/>
      <sub><a href="https://github.com/talsec/Free-RASP-Android/releases">Releases</a>, <a href="https://github.com/talsec/Free-RASP-Android/issues">Issues</a></sub>
    </td>
    <td align="center" width="33%">
      <img src="visuals/readme/platforms/ios.svg" width="44" alt="iOS" /><br/>
      <b>iOS</b><br/>
      <a href="https://docs.talsec.app/freerasp/freerasp/integration/ios?utm_source=github"><b>Integration guide</b></a><br/>
      <sub><a href="https://github.com/talsec/Free-RASP-iOS/releases">Releases</a>, <a href="https://github.com/talsec/Free-RASP-iOS/issues">Issues</a></sub>
    </td>
    <td align="center" width="33%">
      <img src="visuals/readme/platforms/flutter.svg" width="44" alt="Flutter" /><br/>
      <b>Flutter</b><br/>
      <a href="https://docs.talsec.app/freerasp/freerasp/integration/flutter?utm_source=github"><b>Integration guide</b></a><br/>
      <sub><a href="https://github.com/talsec/Free-RASP-Flutter/releases">Releases</a>, <a href="https://github.com/talsec/Free-RASP-Flutter/issues">Issues</a>, <a href="https://pub.dev/packages/freerasp">pub.dev</a></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="visuals/readme/platforms/react-native.svg" width="44" alt="React Native" /><br/>
      <b>React Native</b> <sub>+ Expo</sub><br/>
      <a href="https://docs.talsec.app/freerasp/freerasp/integration/react-native?utm_source=github"><b>Integration guide</b></a><br/>
      <sub><a href="https://github.com/talsec/Free-RASP-ReactNative/releases">Releases</a>, <a href="https://github.com/talsec/Free-RASP-ReactNative/issues">Issues</a>, <a href="https://www.npmjs.com/package/freerasp-react-native">npm</a></sub>
    </td>
    <td align="center" width="33%">
      <img src="visuals/readme/platforms/capacitor.svg" width="44" alt="Capacitor" /><br/>
      <b>Capacitor</b><br/>
      <a href="https://docs.talsec.app/freerasp/freerasp/integration/capacitor?utm_source=github"><b>Integration guide</b></a><br/>
      <sub><a href="https://github.com/talsec/Free-RASP-Capacitor/releases">Releases</a>, <a href="https://github.com/talsec/Free-RASP-Capacitor/issues">Issues</a>, <a href="https://www.npmjs.com/package/capacitor-freerasp">npm</a></sub>
    </td>
    <td align="center" width="33%">
      <img src="visuals/readme/platforms/cordova.svg" width="44" alt="Cordova" /><br/>
      <b>Cordova</b><br/>
      <a href="https://docs.talsec.app/freerasp/freerasp/integration/cordova?utm_source=github"><b>Integration guide</b></a><br/>
      <sub><a href="https://github.com/talsec/Free-RASP-Cordova/releases">Releases</a>, <a href="https://github.com/talsec/Free-RASP-Cordova/issues">Issues</a>, <a href="https://www.npmjs.com/package/cordova-talsec-plugin-freerasp">npm</a></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="visuals/readme/platforms/kotlin-multiplatform.svg" width="44" alt="Kotlin Multiplatform" /><br/>
      <b>Kotlin Multiplatform</b><br/>
      <a href="https://docs.talsec.app/freerasp/freerasp/integration/kotlin-multiplatform?utm_source=github"><b>Integration guide</b></a><br/>
      <sub><a href="https://github.com/talsec/Free-RASP-KMP/releases">Releases</a>, <a href="https://github.com/talsec/Free-RASP-KMP/issues">Issues</a></sub>
    </td>
    <td align="center" width="33%">
      <img src="visuals/readme/platforms/unity.svg" width="44" alt="Unity" /><br/>
      <b>Unity</b><br/>
      <a href="https://docs.talsec.app/freerasp/freerasp/integration/unity?utm_source=github"><b>Integration guide</b></a><br/>
      <sub><a href="https://github.com/talsec/Free-RASP-Unity-POC/releases">Releases</a>, <a href="https://github.com/talsec/Free-RASP-Unity-POC/issues">Issues</a></sub>
    </td>
    <td align="center" width="33%">
      <img src="visuals/readme/platforms/unreal-engine.svg" width="44" alt="Unreal Engine" /><br/>
      <b>Unreal Engine</b><br/>
      <a href="https://docs.talsec.app/freerasp/freerasp/integration/unreal-engine?utm_source=github"><b>Integration guide</b></a><br/>
      <sub><a href="https://github.com/talsec/Free-RASP-UnrealEngine-POC/releases">Releases</a>, <a href="https://github.com/talsec/Free-RASP-UnrealEngine-POC/issues">Issues</a></sub>
    </td>
  </tr>
</table>

## :dart: What freeRASP detects
freeRASP **provides threat detection and security monitoring** of potentially dangerous behavior, including the following:

<table>
  <thead>
    <tr><th align="left">Threat</th><th>Android</th><th>iOS</th></tr>
  </thead>
  <tbody>
    <tr><td colspan="3"><b>🔓 Compromised device</b></td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/detecting-rooted-or-jailbroken-devices?utm_source=github">Root / jailbreak</a><br/><sub>su, Magisk, KernelSU, Shamiko, HideMyApplist, unc0ver, checkra1n, Dopamine</sub></td><td align="center">✅</td><td align="center">✅</td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/bootloader-detection-android-only?utm_source=github">Unlocked bootloader</a><br/><sub>Unlocked or compromised bootloader</sub></td><td align="center">✅</td><td align="center">➖</td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/secure-hardware-detection-keystore-keychain-secure-storage-check?utm_source=github">Missing secure hardware</a><br/><sub>No hardware-backed Keystore / Keychain</sub></td><td align="center">✅</td><td align="center">✅</td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/passcode?utm_source=github">No screen lock</a><br/><sub>Device without passcode</sub></td><td align="center">✅</td><td align="center">✅</td></tr>
    <tr><td colspan="3"><b>🧪 Reverse engineering</b></td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/hook-detection?utm_source=github">Hooking frameworks</a><br/><sub>Frida, LSPosed, Xposed, Shadow</sub></td><td align="center">✅</td><td align="center">✅</td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/debugger-detection?utm_source=github">Debugger</a><br/><sub>Attached debuggers</sub></td><td align="center">✅</td><td align="center">✅</td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/emulator-detection?utm_source=github">Emulator / simulator</a><br/><sub>Running outside a real device</sub></td><td align="center">✅</td><td align="center">✅</td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/automation-detection-android-only?utm_source=github">UI automation</a><br/><sub>Appium and driven-input attacks</sub></td><td align="center">✅</td><td align="center">➖</td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/missing-obfuscation-detection-android-devices-only?utm_source=github">Missing obfuscation</a><br/><sub>Release build shipped without obfuscation</sub></td><td align="center">✅</td><td align="center">➖</td></tr>
    <tr><td colspan="3"><b>📦 App integrity &amp; distribution</b></td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/app-tampering-detection?utm_source=github">Tampering / repackaging</a><br/><sub>Modified, re-signed or cloned app</sub></td><td align="center">✅</td><td align="center">✅</td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/detecting-unofficial-installation?utm_source=github">Unofficial installation</a><br/><sub>Sideloaded or installed from an untrusted store</sub></td><td align="center">✅</td><td align="center">✅</td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/multi-instance-detection-android-devices-only?utm_source=github">Multi-instance</a><br/><sub>App cloned into parallel spaces</sub></td><td align="center">✅</td><td align="center">➖</td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/app-data-migration-detection-formerly-device-binding?utm_source=github">App data migration</a><br/><sub>App data moved to another device</sub></td><td align="center">✅</td><td align="center">✅</td></tr>
    <tr><td colspan="3"><b>🎭 Spoofing &amp; unsafe environment</b></td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/location-spoofing-detection-android-only?utm_source=github">Location spoofing</a><br/><sub>GPS mocking</sub></td><td align="center">✅</td><td align="center">➖</td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/time-spoofing-detection?utm_source=github">Time spoofing</a><br/><sub>Manipulated device time</sub></td><td align="center">✅</td><td align="center">✅</td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/system-vpn-detection?utm_source=github">System VPN</a><br/><sub>Traffic routed through a VPN</sub></td><td align="center">✅</td><td align="center">✅</td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/unsecure-wifi-detection-android-only?utm_source=github">Unsecure Wi-Fi</a><br/><sub>Open or weakly secured networks</sub></td><td align="center">✅</td><td align="center">➖</td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/developer-mode-detection-android-devices-only?utm_source=github">Developer mode</a> / <a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/adb-enabled-detection-android-devices-only?utm_source=github">ADB</a><br/><sub>Developer options or USB debugging enabled</sub></td><td align="center">✅</td><td align="center">➖</td></tr>
    <tr><td colspan="3"><b>🔒 Data leakage &amp; user safety</b></td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/screen-capture?utm_source=github">Screen capture</a><br/><sub>Screenshots and screen recording, with optional blocking</sub></td><td align="center">✅</td><td align="center">✅</td></tr>
    <tr><td><a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection/ongoing-call-detection-android-only?utm_source=github">Ongoing call</a><br/><sub>Active cellular or VoIP call, a common sign of phone scams</sub></td><td align="center">✅</td><td align="center">➖</td></tr>
    <tr><td><a href="https://github.com/talsec/freeMalwareDetection">Malware &amp; suspicious apps</a><br/><sub>Blocklisted packages, hashes and risky permissions (<a href="#freemalwaredetection">freeMalwareDetection</a>)</sub></td><td align="center">✅</td><td align="center">➖</td></tr>
  </tbody>
</table>

<sub>✅ supported · ➖ not applicable or not available on this platform. Details on every check: <a href="https://docs.talsec.app/freerasp/freerasp/wiki/threat-detection?utm_source=github">Threat detection wiki</a>.</sub>

Visit our [wiki](https://docs.talsec.app/freerasp/freerasp/wiki?utm_source=github) to learn more details about the performed checks and their importance for app security.

## :gear: How it works

1. **[Add the SDK](https://docs.talsec.app/freerasp/freerasp/integration?utm_source=github)** and configure your package name or bundle ID, signing certificate and `watcherMail`.
2. **freeRASP runs its checks** at startup and keeps watching while the app runs.
3. **Your callbacks fire** when a threat is found, and your app decides how to respond.

## :book: Documentation

The [freeRASP documentation](https://docs.talsec.app/freerasp/freerasp/introduction?utm_source=github) covers setup, configuration and every detection check. Start here:

- **[Integration guide](https://docs.talsec.app/freerasp/freerasp/integration?utm_source=github)**: step-by-step setup for each supported platform.
- **[What's new and changelog](https://docs.talsec.app/freerasp/freerasp/whats-new-and-changelog?utm_source=github)**: new features, improvements and fixes for every platform.

<p align="center">
  <img src="https://3557356308-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FQ2PxZTOjhquOxcxftTrm%2Fuploads%2FU1V9greYISfKr838T30j%2FFrame%202147223711%20(2).png?alt=media&token=5c4e9507-29b3-4980-868b-ef433c21c9ec" width="100%" alt="freeRASP workflow: the SDK runs checks inside your app, triggers your callbacks and sends diagnostic data to the Talsec Portal" />
</p>

## :bar_chart: See every threat in the Talsec Portal
Every freeRASP app gets a free dashboard at **[my.talsec.app](https://my.talsec.app/?utm_source=github)**. It shows threat counts over time, the most common attacks, device details and an activity log, and compares your app with global benchmarks. You also get a weekly security report by email.

<p align="center">
  <a href="https://docs.talsec.app/freerasp/freerasp/data-visualisation-portal?utm_source=github">
    <img src="visuals/readme/in-action.png" width="100%" alt="Illustration: the Talsec Portal dashboard at my.talsec.app with the last day's top threats, next to a phone running an app with freeRASP that lists detected threats" />
  </a>
</p>

<p align="center">
  <a href="https://docs.talsec.app/freerasp/freerasp/data-visualisation-portal?utm_source=github">
    <img src="visuals/readme/portal-bento.png" width="100%" alt="Talsec Portal views: Security charts compared with the global average, Device Info with OS versions, screen lock, biometrics and keystore, and a real-time Activity Log of detected threats" />
  </a>
</p>

<a id="freemalwaredetection"></a>

## :radioactive: freeMalwareDetection
**freeMalwareDetection** is a powerful feature designed to enhance the security of your Android application by quickly and efficiently scanning for malicious or suspicious applications (e.g. Android malware) based on various blacklists and security policies. It helps to detect apps with suspicious package names, hashes, or potentially dangerous permissions.

After the integration of freeRASP, make sure you visit the [freeMalwareDetection](https://github.com/talsec/freeMalwareDetection) repository to learn more about this feature!

<a id="freeappencryption"></a>

## :lock: freeAppEncryption
**freeAppEncryption** encrypts your app's code before you ship it. When someone reverse engineers your app with tools such as jadx or a Hermes decompiler, they find encrypted data instead of your app logic; your app itself runs as usual. **DEX Encryption** protects the classes of native Android apps (APK and AAB), and **Bundle Encryption** protects the Hermes JavaScript bundle of React Native apps on Android and iOS. The code is decrypted only at runtime, in memory, while freeRASP guards the app.

Read the [freeAppEncryption documentation](https://docs.talsec.app/freerasp/freeappencryption?utm_source=github) to learn more.

## :books: Learn mobile app security
Popular guides from the [Talsec AppSec Articles](https://docs.talsec.app/appsec-articles?utm_source=github):

<table>
  <tr>
    <td align="center" valign="top" width="50%"><a href="https://docs.talsec.app/appsec-articles/articles/talsec-global-threat-report-2025?utm_source=github"><img src="https://1548930415-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FNjTFXsqCLQ3RU2oA2uHC%2Fuploads%2F7tLJqWgudS6tUhouQ1oY%2FHow%20to%20Stop%20Bots%20Without%20CAPTCHA%20(1).png?alt=media&amp;token=d9bd3a53-8018-47d1-ba1c-17cee98ea2a4" width="400" alt="Talsec Global Threat Report 2025" /></a><br /><a href="https://docs.talsec.app/appsec-articles/articles/talsec-global-threat-report-2025?utm_source=github"><b>Talsec Global Threat Report 2025</b></a></td>
    <td align="center" valign="top" width="50%"><a href="https://docs.talsec.app/appsec-articles/articles/how-attackers-exploit-play-integrity-api-and-where-appicrypt-fits-pt.-1-3?utm_source=github"><img src="https://1548930415-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FNjTFXsqCLQ3RU2oA2uHC%2Fuploads%2F6MGakR1RuvipOGrKk9mu%2FHow%20Attackers%20Exploit%20Play%20Integrity%20API%20and%20Where%20AppiCrypt%20Fits.png?alt=media&amp;token=dc674b09-c619-47ff-ae01-25186f58884f" width="400" alt="How Attackers Exploit Play Integrity API and Where AppiCrypt Fits (Pt. 1/3)" /></a><br /><a href="https://docs.talsec.app/appsec-articles/articles/how-attackers-exploit-play-integrity-api-and-where-appicrypt-fits-pt.-1-3?utm_source=github"><b>How Attackers Exploit Play Integrity API and Where AppiCrypt Fits (Pt. 1/3)</b></a></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><a href="https://docs.talsec.app/appsec-articles/articles/frida-hacking-and-protecting-mobile-apps?utm_source=github"><img src="https://1548930415-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FNjTFXsqCLQ3RU2oA2uHC%2Fuploads%2FuvLd7KIzUzB7g1oECeCe%2Fdassad.png?alt=media&amp;token=f5e91bd0-eae7-4f82-b76f-2269fd152838" width="400" alt="Frida: Hacking and Protecting Mobile Apps" /></a><br /><a href="https://docs.talsec.app/appsec-articles/articles/frida-hacking-and-protecting-mobile-apps?utm_source=github"><b>Frida: Hacking and Protecting Mobile Apps</b></a></td>
    <td align="center" valign="top" width="50%"><a href="https://docs.talsec.app/appsec-articles/articles/panel-engineers-vs.-reverse-engineers?utm_source=github"><img src="https://1548930415-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FNjTFXsqCLQ3RU2oA2uHC%2Fuploads%2FiFfjk9mj6IoSJpnvWdBr%2FEngineers%20vs.%20Reverse%20Engineers.png?alt=media" width="400" alt="Panel: Engineers vs. Reverse Engineers" /></a><br /><a href="https://docs.talsec.app/appsec-articles/articles/panel-engineers-vs.-reverse-engineers?utm_source=github"><b>Panel: Engineers vs. Reverse Engineers</b></a></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><a href="https://docs.talsec.app/appsec-articles/articles/obfuscation-of-mobile-apps?utm_source=github"><img src="https://1548930415-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FNjTFXsqCLQ3RU2oA2uHC%2Fuploads%2Fdx9O5NY68ZQJe7lW05xk%2FObfuscation%20of%20Mobile%20Apps.png?alt=media&amp;token=8e43223d-65fe-4a63-9259-e392d4588cfb" width="400" alt="Obfuscation of Mobile Apps" /></a><br /><a href="https://docs.talsec.app/appsec-articles/articles/obfuscation-of-mobile-apps?utm_source=github"><b>Obfuscation of Mobile Apps</b></a></td>
    <td align="center" valign="top" width="50%"><a href="https://docs.talsec.app/appsec-articles/articles/how-to-hack-and-protect-flutter-apps-simple-and-actionable-guide-pt.-1-3?utm_source=github"><img src="https://1548930415-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FNjTFXsqCLQ3RU2oA2uHC%2Fuploads%2FzNYRhCipyvwwhtmzRtnU%2Fimage.png?alt=media&amp;token=8660701b-6476-488a-843c-1c4333cc2278" width="400" alt="How to Hack &amp; Protect Flutter Apps: Simple and Actionable Guide (Pt. 1/3)" /></a><br /><a href="https://docs.talsec.app/appsec-articles/articles/how-to-hack-and-protect-flutter-apps-simple-and-actionable-guide-pt.-1-3?utm_source=github"><b>How to Hack &amp; Protect Flutter Apps: Simple and Actionable Guide (Pt. 1/3)</b></a></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><a href="https://docs.talsec.app/appsec-articles/articles/how-to-block-screenshots-screen-recording-and-remote-access-tools-in-android-and-ios-apps?utm_source=github"><img src="https://1548930415-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FNjTFXsqCLQ3RU2oA2uHC%2Fuploads%2FVo3F07kKjx32t24WY0R7%2FRestrict%20installs%20(1).png?alt=media&amp;token=abfd018d-93f5-47f4-88d9-6c41a1f99d80" width="400" alt="How to Block Screenshots, Screen Recording, and Remote Access Tools in Android and iOS Apps" /></a><br /><a href="https://docs.talsec.app/appsec-articles/articles/how-to-block-screenshots-screen-recording-and-remote-access-tools-in-android-and-ios-apps?utm_source=github"><b>How to Block Screenshots, Screen Recording, and Remote Access Tools in Android and iOS Apps</b></a></td>
    <td align="center" valign="top" width="50%"><a href="https://www.youtube.com/watch?v=fRWj2kEMpcI"><img src="visuals/readme/articles/talk-community-driven-security.jpg" width="400" alt="Watch on YouTube: Community-Driven Security as Collective Defense" /></a><br /><a href="https://www.youtube.com/watch?v=fRWj2kEMpcI"><b>▶ Community-Driven Security as Collective Defense</b></a><br /><sub>Tomáš Soukal, Talsec · Talsec Security Conf 2025</sub></td>
  </tr>
</table>

## :speech_balloon: Community

Follow Talsec for news, research and talks. Have an idea? [Open an issue](https://github.com/talsec/Free-RASP-Community/issues/new?labels=enhancement) with the **enhancement** label.

- [X (Twitter)](https://x.com/TalsecOfficial)
- [LinkedIn](https://www.linkedin.com/company/talsec/)
- [YouTube](https://www.youtube.com/@talsec)

---

<p align="center">
  <a href="https://www.linkedin.com/in/sergiy-yak/"><img src="https://avatars.githubusercontent.com/u/85942457?v=4&s=128" width="64" height="64" alt="Sergiy Yakymchuk" /></a><br />
  <a href="https://www.linkedin.com/in/sergiy-yak/"><b>Sergiy Yakymchuk</b></a><br />
  <sub>CEO of Talsec</sub>
</p>

<!-- contributors:start -->
<p align="center">
<a href="https://github.com/tompsota" title="tompsota"><img src="https://avatars.githubusercontent.com/u/72520867?v=4&s=112" width="56" height="56" alt="tompsota" /></a>
<a href="https://github.com/msikyna" title="msikyna"><img src="https://avatars.githubusercontent.com/u/118438675?v=4&s=112" width="56" height="56" alt="msikyna" /></a>
<a href="https://github.com/yardexx" title="yardexx"><img src="https://avatars.githubusercontent.com/u/62177414?v=4&s=112" width="56" height="56" alt="yardexx" /></a>
<a href="https://github.com/talsec-app" title="talsec-app"><img src="https://avatars.githubusercontent.com/u/85942314?v=4&s=112" width="56" height="56" alt="talsec-app" /></a>
<a href="https://github.com/martinzigrai" title="martinzigrai"><img src="https://avatars.githubusercontent.com/u/102868889?v=4&s=112" width="56" height="56" alt="martinzigrai" /></a>
<a href="https://github.com/SirionRazzer" title="SirionRazzer"><img src="https://avatars.githubusercontent.com/u/12099284?v=4&s=112" width="56" height="56" alt="SirionRazzer" /></a>
<a href="https://github.com/mobilearmor" title="mobilearmor"><img src="https://avatars.githubusercontent.com/u/215639444?v=4&s=112" width="56" height="56" alt="mobilearmor" /></a>
<a href="https://github.com/matussikyna" title="matussikyna"><img src="https://avatars.githubusercontent.com/u/76730604?v=4&s=112" width="56" height="56" alt="matussikyna" /></a>
<a href="https://github.com/xprikryl2" title="xprikryl2"><img src="https://avatars.githubusercontent.com/u/14791624?v=4&s=112" width="56" height="56" alt="xprikryl2" /></a>
<a href="https://github.com/Tomaandr" title="Tomaandr"><img src="https://avatars.githubusercontent.com/u/187758050?v=4&s=112" width="56" height="56" alt="Tomaandr" /></a>
<a href="https://github.com/syakymchuk" title="syakymchuk"><img src="https://avatars.githubusercontent.com/u/85942457?v=4&s=112" width="56" height="56" alt="syakymchuk" /></a>
<a href="https://github.com/oprikryl" title="oprikryl"><img src="https://avatars.githubusercontent.com/u/61005357?v=4&s=112" width="56" height="56" alt="oprikryl" /></a>
<a href="https://github.com/Ahmad-Ayman" title="Ahmad-Ayman"><img src="https://avatars.githubusercontent.com/u/33450003?v=4&s=112" width="56" height="56" alt="Ahmad-Ayman" /></a>
<a href="https://github.com/martinpristas" title="martinpristas"><img src="https://avatars.githubusercontent.com/u/10371182?v=4&s=112" width="56" height="56" alt="martinpristas" /></a>
<a href="https://github.com/waj0" title="waj0"><img src="https://avatars.githubusercontent.com/u/3740527?v=4&s=112" width="56" height="56" alt="waj0" /></a>
<a href="https://github.com/MatejBanas" title="MatejBanas"><img src="https://avatars.githubusercontent.com/u/44605101?v=4&s=112" width="56" height="56" alt="MatejBanas" /></a>
</p>
<!-- contributors:end -->

## :page_facing_up: License
This project is provided as freemium software, i.e. there is a [fair usage policy](https://docs.talsec.app/freerasp/terms-of-service/fair-usage-policy-fup?utm_source=github) that imposes some limitations on the free usage. The SDK software consists of open-source and binary parts, which is the property of Talsec. The open-source part is licensed under the MIT License - see the LICENSE file for details.

<p align="center"><sub>Built by the <a href="https://www.talsec.app/?utm_source=github">Talsec</a> team</sub></p>
