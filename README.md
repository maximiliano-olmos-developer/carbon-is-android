<div align="center">

<p><a href="README.md"><img src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-00D9FF?style=for-the-badge&labelColor=07132D" alt="English"></a> <a href="README.es.md"><img src="https://img.shields.io/badge/%F0%9F%87%AA%F0%9F%87%B8%20Espa%C3%B1ol-161B22?style=for-the-badge&labelColor=07132D" alt="Español"></a> <a href="README.de.md"><img src="https://img.shields.io/badge/%F0%9F%87%A9%F0%9F%87%AA%20Deutsch-161B22?style=for-the-badge&labelColor=07132D" alt="Deutsch"></a> <a href="README.pt.md"><img src="https://img.shields.io/badge/%F0%9F%87%B5%F0%9F%87%B9%20Portugu%C3%AAs-161B22?style=for-the-badge&labelColor=07132D" alt="Português"></a> <a href="README.zh.md"><img src="https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3%20%E4%B8%AD%E6%96%87-161B22?style=for-the-badge&labelColor=07132D" alt="中文"></a> <a href="README.pl.md"><img src="https://img.shields.io/badge/%F0%9F%87%B5%F0%9F%87%B1%20Polski-161B22?style=for-the-badge&labelColor=07132D" alt="Polski"></a> <a href="README.ru.md"><img src="https://img.shields.io/badge/%F0%9F%87%B7%F0%9F%87%BA%20%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-161B22?style=for-the-badge&labelColor=07132D" alt="Русский"></a></p>

<img src="docs/assets/ui/hero-en.svg" alt="CARBONUXIS ANDROID" width="100%">
<!-- contador:inicio -->
<p align="center"><img src="https://komarev.com/ghpvc/?username=MAXIMILIANOGROSS-carbon-is-android&label=%F0%9F%91%81%20VIEWS&color=00d4ff&style=for-the-badge" alt="VIEWS"></p>
<!-- contador:fin -->

<a href="#a-what"><img src="docs/assets/ui/nav-en-what.svg" alt="WHAT IT IS" height="44"></a> <a href="#a-feat"><img src="docs/assets/ui/nav-en-feat.svg" alt="FEATURES" height="44"></a> <a href="#a-how"><img src="docs/assets/ui/nav-en-how.svg" alt="HOW IT WORKS" height="44"></a> <a href="#a-gal"><img src="docs/assets/ui/nav-en-gal.svg" alt="GALLERY" height="44"></a> <a href="#a-stack"><img src="docs/assets/ui/nav-en-stack.svg" alt="TECH STACK" height="44"></a> <a href="#a-lic"><img src="docs/assets/ui/nav-en-lic.svg" alt="LICENSE" height="44"></a>

<h3>Carbonuxis for Android: carbon, water and waste footprints for people and companies, with a verifiable PDF report.</h3>

<a href="https://enodeus.ch"><img src="https://img.shields.io/badge/Web-enodeus.ch-FFB52E?style=for-the-badge&labelColor=07132D" alt="Web"></a> <a href="https://enodeus.ch/verify.html"><img src="https://img.shields.io/badge/Verify%20a%20document-verify-2BFF88?style=for-the-badge&labelColor=07132D" alt="Verify a document"></a> <a href="https://github.com/maximiliano-olmos-developer/carbonuxis-ios"><img src="https://img.shields.io/badge/Carbonuxis%20for%20iOS-iOS-0D96F6?style=for-the-badge&labelColor=07132D&logo=apple&logoColor=white" alt="Carbonuxis for iOS"></a>

<img src="docs/assets/ui/ticker-en.svg" alt="status" width="100%">
<img src="docs/assets/ui/pulse.svg" alt="" width="100%">

</div>

<a id="a-what"></a>

<img src="docs/assets/ui/section-en-1.svg" alt="WHAT IT IS" width="100%">

## ✨ What it is

The Android version of **Carbonuxis**, the sustainability app of the ENODEUS suite, built natively in **Kotlin and Jetpack Compose**. People and companies answer guided questionnaires (**Personal** and **Business** modes) and get their **carbon footprint** (GHG Protocol scopes 1–3 for companies), **water footprint** and **waste footprint**, with dashboards and a **PDF report** registered in the same Firebase backend as the iOS app, so it can be checked on enodeus.ch. Published on the Google Play **internal testing** track.

> ℹ️ This public repository presents the project. The Android source code lives in a private repository.

<img src="docs/assets/ui/stats-en.svg" alt="stats" width="100%">

<a id="a-feat"></a>

<img src="docs/assets/ui/section-en-2.svg" alt="FEATURES" width="100%">

## ⚡ Features

<table>
<tr><td width="50%"><img src="docs/assets/ui/feature-en-1.svg" width="100%"></td><td width="50%"><img src="docs/assets/ui/feature-en-2.svg" width="100%"></td></tr>
<tr><td width="50%"><img src="docs/assets/ui/feature-en-3.svg" width="100%"></td><td width="50%"><img src="docs/assets/ui/feature-en-4.svg" width="100%"></td></tr>
</table>

<a id="a-how"></a>

<img src="docs/assets/ui/section-en-3.svg" alt="HOW IT WORKS" width="100%">

## 🔁 How it works

<img src="docs/assets/ui/pipeline-en.svg" alt="pipeline" width="100%">

```mermaid
flowchart LR
  N0["📱 Android app"]
  N1["👤 Personal / 🏢 Business"]
  N2["📝 Questionnaire"]
  N3["🧮 Calculators"]
  N4["📊 Dashboard"]
  N5["📄 PDF + ✅ enodeus.ch"]
  N0 --> N1 --> N2 --> N3 --> N4 --> N5
  style N0 fill:#0B1B3F,color:#fff,stroke:#00D9FF
  style N1 fill:#0B1B3F,color:#fff,stroke:#873DFF
  style N2 fill:#0B1B3F,color:#fff,stroke:#FFB52E
  style N3 fill:#0B1B3F,color:#fff,stroke:#FF6B47
  style N4 fill:#0B1B3F,color:#fff,stroke:#2BFF88
  style N5 fill:#0B1B3F,color:#fff,stroke:#00D9FF
```

<div align="center"><img src="docs/assets/video.webp" alt="CARBONUXIS ANDROID" width="100%"></div>

<a id="a-gal"></a>

<img src="docs/assets/ui/section-en-4.svg" alt="GALLERY" width="100%">

## 📸 Gallery

<table>
<tr><td width="50%"><img src="docs/assets/carbonuxis-web.jpg" alt="The Carbonuxis product page on enodeus.ch"><br><sub><b>The Carbonuxis product page on enodeus.ch</b></sub></td><td width="50%"><img src="docs/assets/enodeus-verify.jpg" alt="ENODEUS document verification portal"><br><sub><b>ENODEUS document verification portal</b></sub></td></tr>
</table>

<a id="a-stack"></a>

<img src="docs/assets/ui/section-en-5.svg" alt="TECH STACK" width="100%">

## 🛠️ Tech stack

<p align="center">
<img src="https://img.shields.io/badge/Kotlin-2-7F52FF?style=for-the-badge&labelColor=07132D&logo=kotlin&logoColor=white" alt="Kotlin">
<img src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&labelColor=07132D&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
<img src="https://img.shields.io/badge/Android-8.0%2B%20%C2%B7%20SDK%2036-3DDC84?style=for-the-badge&labelColor=07132D&logo=android&logoColor=white" alt="Android">
<img src="https://img.shields.io/badge/Firebase-Auth%20%C2%B7%20Firestore-FFCA28?style=for-the-badge&labelColor=07132D&logo=firebase&logoColor=white" alt="Firebase">
<img src="https://img.shields.io/badge/Gradle-Kotlin%20DSL-02303A?style=for-the-badge&labelColor=07132D&logo=gradle&logoColor=white" alt="Gradle">
<img src="https://img.shields.io/badge/PDF-verifiable%20report-D52B1E?style=for-the-badge&labelColor=07132D" alt="PDF">
</p>

<img src="docs/assets/ui/section-en-6.svg" alt="GET STARTED" width="100%">

## 🚀 Get started

1. Open the folder in Android Studio (or run <code>./gradlew assembleDebug</code>).
2. Add your own <code>google-services.json</code> from Firebase in <code>app/</code>.
3. Choose an emulator or a phone and press Run.
4. Create a personal or business profile and answer the questionnaire.

<img src="docs/assets/ui/section-en-7.svg" alt="LINKS" width="100%">

## 🔗 Links

- [Web](https://enodeus.ch)
- [Verify a document](https://enodeus.ch/verify.html)
- [Carbonuxis for iOS](https://github.com/maximiliano-olmos-developer/carbonuxis-ios)

<a id="a-lic"></a>

<img src="docs/assets/ui/section-en-8.svg" alt="LICENSE" width="100%">

## 📜 License

Proprietary software by [Maximiliano Olmos Sánchez](https://www.linkedin.com/in/maximiliano-olmos-sanchez/) for ENODEUS. **All rights reserved.** For licensing or collaboration, write to **hola@islandcrew.es**.

<img src="docs/assets/ui/pulse.svg" alt="" width="100%">

<div align="center">

<img src="docs/assets/carbonuxis-icon.png" width="110" alt="CARBONUXIS ANDROID">

Created by **[Maximiliano Olmos Sánchez](https://www.linkedin.com/in/maximiliano-olmos-sanchez/)** · ENODEUS<br>
**hola@islandcrew.es** · <b>Made in the Canary Islands 🌴</b>

</div>
