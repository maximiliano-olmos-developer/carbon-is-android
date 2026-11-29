<div align="center">

<p><a href="README.md"><img src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-161B22?style=for-the-badge&labelColor=07132D" alt="English"></a> <a href="README.es.md"><img src="https://img.shields.io/badge/%F0%9F%87%AA%F0%9F%87%B8%20Espa%C3%B1ol-161B22?style=for-the-badge&labelColor=07132D" alt="Español"></a> <a href="README.de.md"><img src="https://img.shields.io/badge/%F0%9F%87%A9%F0%9F%87%AA%20Deutsch-00D9FF?style=for-the-badge&labelColor=07132D" alt="Deutsch"></a> <a href="README.pt.md"><img src="https://img.shields.io/badge/%F0%9F%87%B5%F0%9F%87%B9%20Portugu%C3%AAs-161B22?style=for-the-badge&labelColor=07132D" alt="Português"></a> <a href="README.zh.md"><img src="https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3%20%E4%B8%AD%E6%96%87-161B22?style=for-the-badge&labelColor=07132D" alt="中文"></a> <a href="README.pl.md"><img src="https://img.shields.io/badge/%F0%9F%87%B5%F0%9F%87%B1%20Polski-161B22?style=for-the-badge&labelColor=07132D" alt="Polski"></a> <a href="README.ru.md"><img src="https://img.shields.io/badge/%F0%9F%87%B7%F0%9F%87%BA%20%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-161B22?style=for-the-badge&labelColor=07132D" alt="Русский"></a></p>

<img src="docs/assets/ui/hero-de.svg" alt="CARBONUXIS ANDROID" width="100%">
<!-- contador:inicio -->
<p align="center"><img src="https://komarev.com/ghpvc/?username=MAXIMILIANOGROSS-carbon-is-android&label=%F0%9F%91%81%20AUFRUFE&color=00d4ff&style=for-the-badge" alt="AUFRUFE"></p>
<!-- contador:fin -->

<a href="#a-what"><img src="docs/assets/ui/nav-de-what.svg" alt="WAS ES IST" height="44"></a> <a href="#a-feat"><img src="docs/assets/ui/nav-de-feat.svg" alt="FUNKTIONEN" height="44"></a> <a href="#a-how"><img src="docs/assets/ui/nav-de-how.svg" alt="SO FUNKTIONIERT ES" height="44"></a> <a href="#a-gal"><img src="docs/assets/ui/nav-de-gal.svg" alt="GALERIE" height="44"></a> <a href="#a-stack"><img src="docs/assets/ui/nav-de-stack.svg" alt="TECHNOLOGIE" height="44"></a> <a href="#a-lic"><img src="docs/assets/ui/nav-de-lic.svg" alt="LIZENZ" height="44"></a>

<h3>Carbonuxis für Android: CO₂-, Wasser- und Abfall-Fußabdruck für Menschen und Unternehmen, mit prüfbarem PDF-Bericht.</h3>

<a href="https://enodeus.ch"><img src="https://img.shields.io/badge/Web-enodeus.ch-FFB52E?style=for-the-badge&labelColor=07132D" alt="Web"></a> <a href="https://enodeus.ch/verify.html"><img src="https://img.shields.io/badge/Dokument%20pr%C3%BCfen-verify-2BFF88?style=for-the-badge&labelColor=07132D" alt="Dokument prüfen"></a> <a href="https://github.com/maximiliano-olmos-developer/carbonuxis-ios"><img src="https://img.shields.io/badge/Carbonuxis%20f%C3%BCr%20iOS-iOS-0D96F6?style=for-the-badge&labelColor=07132D&logo=apple&logoColor=white" alt="Carbonuxis für iOS"></a>

<img src="docs/assets/ui/ticker-de.svg" alt="status" width="100%">
<img src="docs/assets/ui/pulse.svg" alt="" width="100%">

</div>

<a id="a-what"></a>

<img src="docs/assets/ui/section-de-1.svg" alt="WAS ES IST" width="100%">

## ✨ Was es ist

Die Android-Version von **Carbonuxis**, der Nachhaltigkeits-App der ENODEUS-Suite, nativ gebaut mit **Kotlin und Jetpack Compose**. Menschen und Unternehmen beantworten geführte Fragebögen (Modi **Privat** und **Unternehmen**) und erhalten ihren **CO₂-Fußabdruck** (GHG-Protocol-Scopes 1–3 für Unternehmen), **Wasser-Fußabdruck** und **Abfall-Fußabdruck**, mit Dashboards und einem **PDF-Bericht**, der im selben Firebase-Backend wie die iOS-App registriert wird und auf enodeus.ch geprüft werden kann. Veröffentlicht im Kanal **Interne Tests** von Google Play.

> ℹ️ Dieses öffentliche Repository stellt das Projekt vor. Der Android-Quellcode liegt in einem privaten Repository.

<img src="docs/assets/ui/stats-de.svg" alt="stats" width="100%">

<a id="a-feat"></a>

<img src="docs/assets/ui/section-de-2.svg" alt="FUNKTIONEN" width="100%">

## ⚡ Funktionen

<table>
<tr><td width="50%"><img src="docs/assets/ui/feature-de-1.svg" width="100%"></td><td width="50%"><img src="docs/assets/ui/feature-de-2.svg" width="100%"></td></tr>
<tr><td width="50%"><img src="docs/assets/ui/feature-de-3.svg" width="100%"></td><td width="50%"><img src="docs/assets/ui/feature-de-4.svg" width="100%"></td></tr>
</table>

<a id="a-how"></a>

<img src="docs/assets/ui/section-de-3.svg" alt="SO FUNKTIONIERT ES" width="100%">

## 🔁 So funktioniert es

<img src="docs/assets/ui/pipeline-de.svg" alt="pipeline" width="100%">

```mermaid
flowchart LR
  N0["📱 Android-App"]
  N1["👤 Privat / 🏢 Unternehmen"]
  N2["📝 Fragebogen"]
  N3["🧮 Rechner"]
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

<img src="docs/assets/ui/section-de-4.svg" alt="GALERIE" width="100%">

## 📸 Galerie

<table>
<tr><td width="50%"><img src="docs/assets/carbonuxis-web.jpg" alt="Die Produktseite von Carbonuxis auf enodeus.ch"><br><sub><b>Die Produktseite von Carbonuxis auf enodeus.ch</b></sub></td><td width="50%"><img src="docs/assets/enodeus-verify.jpg" alt="Dokumentprüfungsportal von ENODEUS"><br><sub><b>Dokumentprüfungsportal von ENODEUS</b></sub></td></tr>
</table>

<a id="a-stack"></a>

<img src="docs/assets/ui/section-de-5.svg" alt="TECHNOLOGIE" width="100%">

## 🛠️ Technologie

<p align="center">
<img src="https://img.shields.io/badge/Kotlin-2-7F52FF?style=for-the-badge&labelColor=07132D&logo=kotlin&logoColor=white" alt="Kotlin">
<img src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&labelColor=07132D&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
<img src="https://img.shields.io/badge/Android-8.0%2B%20%C2%B7%20SDK%2036-3DDC84?style=for-the-badge&labelColor=07132D&logo=android&logoColor=white" alt="Android">
<img src="https://img.shields.io/badge/Firebase-Auth%20%C2%B7%20Firestore-FFCA28?style=for-the-badge&labelColor=07132D&logo=firebase&logoColor=white" alt="Firebase">
<img src="https://img.shields.io/badge/Gradle-Kotlin%20DSL-02303A?style=for-the-badge&labelColor=07132D&logo=gradle&logoColor=white" alt="Gradle">
<img src="https://img.shields.io/badge/PDF-verifiable%20report-D52B1E?style=for-the-badge&labelColor=07132D" alt="PDF">
</p>

<img src="docs/assets/ui/section-de-6.svg" alt="LOSLEGEN" width="100%">

## 🚀 Loslegen

1. Ordner in Android Studio öffnen (oder <code>./gradlew assembleDebug</code> ausführen).
2. Eigene <code>google-services.json</code> von Firebase in <code>app/</code> ablegen.
3. Emulator oder Handy wählen und auf Run tippen.
4. Privat- oder Unternehmensprofil anlegen und den Fragebogen beantworten.

<img src="docs/assets/ui/section-de-7.svg" alt="LINKS" width="100%">

## 🔗 Links

- [Web](https://enodeus.ch)
- [Dokument prüfen](https://enodeus.ch/verify.html)
- [Carbonuxis für iOS](https://github.com/maximiliano-olmos-developer/carbonuxis-ios)

<a id="a-lic"></a>

<img src="docs/assets/ui/section-de-8.svg" alt="LIZENZ" width="100%">

## 📜 Lizenz

Proprietäre Software von [Maximiliano Olmos Sánchez](https://www.linkedin.com/in/maximiliano-olmos-sanchez/) für ENODEUS. **Alle Rechte vorbehalten.** Für Lizenzen oder Zusammenarbeit schreib an **hola@islandcrew.es**.

<img src="docs/assets/ui/pulse.svg" alt="" width="100%">

<div align="center">

<img src="docs/assets/carbonuxis-icon.png" width="110" alt="CARBONUXIS ANDROID">

Erstellt von **[Maximiliano Olmos Sánchez](https://www.linkedin.com/in/maximiliano-olmos-sanchez/)** · ENODEUS<br>
**hola@islandcrew.es** · <b>Made in den Kanaren 🌴</b>

</div>
