<div align="center">

<p><a href="README.md"><img src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-161B22?style=for-the-badge&labelColor=07132D" alt="English"></a> <a href="README.es.md"><img src="https://img.shields.io/badge/%F0%9F%87%AA%F0%9F%87%B8%20Espa%C3%B1ol-161B22?style=for-the-badge&labelColor=07132D" alt="Español"></a> <a href="README.de.md"><img src="https://img.shields.io/badge/%F0%9F%87%A9%F0%9F%87%AA%20Deutsch-161B22?style=for-the-badge&labelColor=07132D" alt="Deutsch"></a> <a href="README.pt.md"><img src="https://img.shields.io/badge/%F0%9F%87%B5%F0%9F%87%B9%20Portugu%C3%AAs-161B22?style=for-the-badge&labelColor=07132D" alt="Português"></a> <a href="README.zh.md"><img src="https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3%20%E4%B8%AD%E6%96%87-161B22?style=for-the-badge&labelColor=07132D" alt="中文"></a> <a href="README.pl.md"><img src="https://img.shields.io/badge/%F0%9F%87%B5%F0%9F%87%B1%20Polski-00D9FF?style=for-the-badge&labelColor=07132D" alt="Polski"></a> <a href="README.ru.md"><img src="https://img.shields.io/badge/%F0%9F%87%B7%F0%9F%87%BA%20%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-161B22?style=for-the-badge&labelColor=07132D" alt="Русский"></a></p>

<img src="docs/assets/ui/hero-pl.svg" alt="CARBONUXIS ANDROID" width="100%">
<!-- contador:inicio -->
<p align="center"><img src="https://komarev.com/ghpvc/?username=MAXIMILIANOGROSS-carbon-is-android&label=%F0%9F%91%81%20WY%C5%9AWIETLENIA&color=00d4ff&style=for-the-badge" alt="WYŚWIETLENIA"></p>
<!-- contador:fin -->

<a href="#a-what"><img src="docs/assets/ui/nav-pl-what.svg" alt="CO TO JEST" height="44"></a> <a href="#a-feat"><img src="docs/assets/ui/nav-pl-feat.svg" alt="FUNKCJE" height="44"></a> <a href="#a-how"><img src="docs/assets/ui/nav-pl-how.svg" alt="JAK DZIAŁA" height="44"></a> <a href="#a-gal"><img src="docs/assets/ui/nav-pl-gal.svg" alt="GALERIA" height="44"></a> <a href="#a-stack"><img src="docs/assets/ui/nav-pl-stack.svg" alt="TECHNOLOGIA" height="44"></a> <a href="#a-lic"><img src="docs/assets/ui/nav-pl-lic.svg" alt="LICENCJA" height="44"></a>

<h3>Carbonuxis na Androida: ślad węglowy, wodny i odpadowy dla osób i firm, z weryfikowalnym raportem PDF.</h3>

<a href="https://enodeus.ch"><img src="https://img.shields.io/badge/Strona-enodeus.ch-FFB52E?style=for-the-badge&labelColor=07132D" alt="Strona"></a> <a href="https://enodeus.ch/verify.html"><img src="https://img.shields.io/badge/Zweryfikuj%20dokument-verify-2BFF88?style=for-the-badge&labelColor=07132D" alt="Zweryfikuj dokument"></a> <a href="https://github.com/maximiliano-olmos-developer/carbonuxis-ios"><img src="https://img.shields.io/badge/Carbonuxis%20na%20iOS-iOS-0D96F6?style=for-the-badge&labelColor=07132D&logo=apple&logoColor=white" alt="Carbonuxis na iOS"></a>

<img src="docs/assets/ui/ticker-pl.svg" alt="status" width="100%">
<img src="docs/assets/ui/pulse.svg" alt="" width="100%">

</div>

<a id="a-what"></a>

<img src="docs/assets/ui/section-pl-1.svg" alt="CO TO JEST" width="100%">

## ✨ Co to jest

Wersja na Androida aplikacji **Carbonuxis**, aplikacji o zrównoważonym rozwoju z pakietu ENODEUS, napisana natywnie w **Kotlinie i Jetpack Compose**. Osoby i firmy odpowiadają na prowadzone kwestionariusze (tryby **Osobisty** i **Firma**) i otrzymują swój **ślad węglowy** (zakresy 1–3 GHG Protocol w firmach), **ślad wodny** i **ślad odpadowy**, z panelami i **raportem PDF** rejestrowanym w tym samym backendzie Firebase co aplikacja iOS, dzięki czemu można go sprawdzić na enodeus.ch. Opublikowana na ścieżce **testów wewnętrznych** w Google Play.

> ℹ️ To publiczne repozytorium przedstawia projekt. Kod źródłowy na Androida jest w prywatnym repozytorium.

<img src="docs/assets/ui/stats-pl.svg" alt="stats" width="100%">

<a id="a-feat"></a>

<img src="docs/assets/ui/section-pl-2.svg" alt="FUNKCJE" width="100%">

## ⚡ Funkcje

<table>
<tr><td width="50%"><img src="docs/assets/ui/feature-pl-1.svg" width="100%"></td><td width="50%"><img src="docs/assets/ui/feature-pl-2.svg" width="100%"></td></tr>
<tr><td width="50%"><img src="docs/assets/ui/feature-pl-3.svg" width="100%"></td><td width="50%"><img src="docs/assets/ui/feature-pl-4.svg" width="100%"></td></tr>
</table>

<a id="a-how"></a>

<img src="docs/assets/ui/section-pl-3.svg" alt="JAK DZIAŁA" width="100%">

## 🔁 Jak działa

<img src="docs/assets/ui/pipeline-pl.svg" alt="pipeline" width="100%">

```mermaid
flowchart LR
  N0["📱 Aplikacja Android"]
  N1["👤 Osobisty / 🏢 Firma"]
  N2["📝 Kwestionariusz"]
  N3["🧮 Kalkulatory"]
  N4["📊 Panel"]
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

<img src="docs/assets/ui/section-pl-4.svg" alt="GALERIA" width="100%">

## 📸 Galeria

<table>
<tr><td width="50%"><img src="docs/assets/carbonuxis-web.jpg" alt="Strona produktu Carbonuxis na enodeus.ch"><br><sub><b>Strona produktu Carbonuxis na enodeus.ch</b></sub></td><td width="50%"><img src="docs/assets/enodeus-verify.jpg" alt="Portal weryfikacji dokumentów ENODEUS"><br><sub><b>Portal weryfikacji dokumentów ENODEUS</b></sub></td></tr>
</table>

<a id="a-stack"></a>

<img src="docs/assets/ui/section-pl-5.svg" alt="TECHNOLOGIA" width="100%">

## 🛠️ Technologia

<p align="center">
<img src="https://img.shields.io/badge/Kotlin-2-7F52FF?style=for-the-badge&labelColor=07132D&logo=kotlin&logoColor=white" alt="Kotlin">
<img src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&labelColor=07132D&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
<img src="https://img.shields.io/badge/Android-8.0%2B%20%C2%B7%20SDK%2036-3DDC84?style=for-the-badge&labelColor=07132D&logo=android&logoColor=white" alt="Android">
<img src="https://img.shields.io/badge/Firebase-Auth%20%C2%B7%20Firestore-FFCA28?style=for-the-badge&labelColor=07132D&logo=firebase&logoColor=white" alt="Firebase">
<img src="https://img.shields.io/badge/Gradle-Kotlin%20DSL-02303A?style=for-the-badge&labelColor=07132D&logo=gradle&logoColor=white" alt="Gradle">
<img src="https://img.shields.io/badge/PDF-verifiable%20report-D52B1E?style=for-the-badge&labelColor=07132D" alt="PDF">
</p>

<img src="docs/assets/ui/section-pl-6.svg" alt="START" width="100%">

## 🚀 Start

1. Otwórz folder w Android Studio (lub uruchom <code>./gradlew assembleDebug</code>).
2. Dodaj własny plik <code>google-services.json</code> z Firebase w <code>app/</code>.
3. Wybierz emulator lub telefon i naciśnij Run.
4. Utwórz profil osobisty lub firmowy i odpowiedz na kwestionariusz.

<img src="docs/assets/ui/section-pl-7.svg" alt="LINKI" width="100%">

## 🔗 Linki

- [Strona](https://enodeus.ch)
- [Zweryfikuj dokument](https://enodeus.ch/verify.html)
- [Carbonuxis na iOS](https://github.com/maximiliano-olmos-developer/carbonuxis-ios)

<a id="a-lic"></a>

<img src="docs/assets/ui/section-pl-8.svg" alt="LICENCJA" width="100%">

## 📜 Licencja

Oprogramowanie własnościowe autorstwa [Maximiliano Olmos Sánchez](https://www.linkedin.com/in/maximiliano-olmos-sanchez/) dla ENODEUS. **Wszelkie prawa zastrzeżone.** W sprawie licencji lub współpracy napisz na **hola@islandcrew.es**.

<img src="docs/assets/ui/pulse.svg" alt="" width="100%">

<div align="center">

<img src="docs/assets/carbonuxis-icon.png" width="110" alt="CARBONUXIS ANDROID">

Autor **[Maximiliano Olmos Sánchez](https://www.linkedin.com/in/maximiliano-olmos-sanchez/)** · ENODEUS<br>
**hola@islandcrew.es** · <b>Stworzone na Wyspach Kanaryjskich 🌴</b>

</div>
