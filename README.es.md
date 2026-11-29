<div align="center">

<p><a href="README.md"><img src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-161B22?style=for-the-badge&labelColor=07132D" alt="English"></a> <a href="README.es.md"><img src="https://img.shields.io/badge/%F0%9F%87%AA%F0%9F%87%B8%20Espa%C3%B1ol-00D9FF?style=for-the-badge&labelColor=07132D" alt="Español"></a> <a href="README.de.md"><img src="https://img.shields.io/badge/%F0%9F%87%A9%F0%9F%87%AA%20Deutsch-161B22?style=for-the-badge&labelColor=07132D" alt="Deutsch"></a> <a href="README.pt.md"><img src="https://img.shields.io/badge/%F0%9F%87%B5%F0%9F%87%B9%20Portugu%C3%AAs-161B22?style=for-the-badge&labelColor=07132D" alt="Português"></a> <a href="README.zh.md"><img src="https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3%20%E4%B8%AD%E6%96%87-161B22?style=for-the-badge&labelColor=07132D" alt="中文"></a> <a href="README.pl.md"><img src="https://img.shields.io/badge/%F0%9F%87%B5%F0%9F%87%B1%20Polski-161B22?style=for-the-badge&labelColor=07132D" alt="Polski"></a> <a href="README.ru.md"><img src="https://img.shields.io/badge/%F0%9F%87%B7%F0%9F%87%BA%20%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-161B22?style=for-the-badge&labelColor=07132D" alt="Русский"></a></p>

<img src="docs/assets/ui/hero-es.svg" alt="CARBONUXIS ANDROID" width="100%">
<!-- contador:inicio -->
<p align="center"><img src="https://komarev.com/ghpvc/?username=MAXIMILIANOGROSS-carbon-is-android&label=%F0%9F%91%81%20VISITAS&color=00d4ff&style=for-the-badge" alt="VISITAS"></p>
<!-- contador:fin -->

<a href="#a-what"><img src="docs/assets/ui/nav-es-what.svg" alt="QUÉ ES" height="44"></a> <a href="#a-feat"><img src="docs/assets/ui/nav-es-feat.svg" alt="FUNCIONES" height="44"></a> <a href="#a-how"><img src="docs/assets/ui/nav-es-how.svg" alt="CÓMO FUNCIONA" height="44"></a> <a href="#a-gal"><img src="docs/assets/ui/nav-es-gal.svg" alt="GALERÍA" height="44"></a> <a href="#a-stack"><img src="docs/assets/ui/nav-es-stack.svg" alt="TECNOLOGÍA" height="44"></a> <a href="#a-lic"><img src="docs/assets/ui/nav-es-lic.svg" alt="LICENCIA" height="44"></a>

<h3>Carbonuxis para Android: huella de carbono, agua y residuos para personas y empresas, con informe PDF verificable.</h3>

<a href="https://enodeus.ch"><img src="https://img.shields.io/badge/Web-enodeus.ch-FFB52E?style=for-the-badge&labelColor=07132D" alt="Web"></a> <a href="https://enodeus.ch/verify.html"><img src="https://img.shields.io/badge/Verificar%20un%20documento-verify-2BFF88?style=for-the-badge&labelColor=07132D" alt="Verificar un documento"></a> <a href="https://github.com/maximiliano-olmos-developer/carbonuxis-ios"><img src="https://img.shields.io/badge/Carbonuxis%20para%20iOS-iOS-0D96F6?style=for-the-badge&labelColor=07132D&logo=apple&logoColor=white" alt="Carbonuxis para iOS"></a>

<img src="docs/assets/ui/ticker-es.svg" alt="status" width="100%">
<img src="docs/assets/ui/pulse.svg" alt="" width="100%">

</div>

<a id="a-what"></a>

<img src="docs/assets/ui/section-es-1.svg" alt="QUÉ ES" width="100%">

## ✨ Qué es

La versión Android de **Carbonuxis**, la app de sostenibilidad de la suite ENODEUS, hecha en nativo con **Kotlin y Jetpack Compose**. Personas y empresas responden cuestionarios guiados (modos **Personal** y **Empresa**) y obtienen su **huella de carbono** (alcances 1–3 del GHG Protocol en empresas), **huella hídrica** y **huella de residuos**, con paneles y un **informe PDF** registrado en el mismo backend de Firebase que la app de iOS, para poder comprobarlo en enodeus.ch. Publicada en el canal de **pruebas internas** de Google Play.

> ℹ️ Este repositorio público presenta el proyecto. El código fuente de Android está en un repositorio privado.

<img src="docs/assets/ui/stats-es.svg" alt="stats" width="100%">

<a id="a-feat"></a>

<img src="docs/assets/ui/section-es-2.svg" alt="FUNCIONES" width="100%">

## ⚡ Funciones

<table>
<tr><td width="50%"><img src="docs/assets/ui/feature-es-1.svg" width="100%"></td><td width="50%"><img src="docs/assets/ui/feature-es-2.svg" width="100%"></td></tr>
<tr><td width="50%"><img src="docs/assets/ui/feature-es-3.svg" width="100%"></td><td width="50%"><img src="docs/assets/ui/feature-es-4.svg" width="100%"></td></tr>
</table>

<a id="a-how"></a>

<img src="docs/assets/ui/section-es-3.svg" alt="CÓMO FUNCIONA" width="100%">

## 🔁 Cómo funciona

<img src="docs/assets/ui/pipeline-es.svg" alt="pipeline" width="100%">

```mermaid
flowchart LR
  N0["📱 App Android"]
  N1["👤 Personal / 🏢 Empresa"]
  N2["📝 Cuestionario"]
  N3["🧮 Calculadoras"]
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

<img src="docs/assets/ui/section-es-4.svg" alt="GALERÍA" width="100%">

## 📸 Galería

<table>
<tr><td width="50%"><img src="docs/assets/carbonuxis-web.jpg" alt="La página de producto de Carbonuxis en enodeus.ch"><br><sub><b>La página de producto de Carbonuxis en enodeus.ch</b></sub></td><td width="50%"><img src="docs/assets/enodeus-verify.jpg" alt="Portal de verificación de documentos de ENODEUS"><br><sub><b>Portal de verificación de documentos de ENODEUS</b></sub></td></tr>
</table>

<a id="a-stack"></a>

<img src="docs/assets/ui/section-es-5.svg" alt="TECNOLOGÍA" width="100%">

## 🛠️ Tecnología

<p align="center">
<img src="https://img.shields.io/badge/Kotlin-2-7F52FF?style=for-the-badge&labelColor=07132D&logo=kotlin&logoColor=white" alt="Kotlin">
<img src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&labelColor=07132D&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
<img src="https://img.shields.io/badge/Android-8.0%2B%20%C2%B7%20SDK%2036-3DDC84?style=for-the-badge&labelColor=07132D&logo=android&logoColor=white" alt="Android">
<img src="https://img.shields.io/badge/Firebase-Auth%20%C2%B7%20Firestore-FFCA28?style=for-the-badge&labelColor=07132D&logo=firebase&logoColor=white" alt="Firebase">
<img src="https://img.shields.io/badge/Gradle-Kotlin%20DSL-02303A?style=for-the-badge&labelColor=07132D&logo=gradle&logoColor=white" alt="Gradle">
<img src="https://img.shields.io/badge/PDF-verifiable%20report-D52B1E?style=for-the-badge&labelColor=07132D" alt="PDF">
</p>

<img src="docs/assets/ui/section-es-6.svg" alt="EMPEZAR" width="100%">

## 🚀 Empezar

1. Abre la carpeta en Android Studio (o ejecuta <code>./gradlew assembleDebug</code>).
2. Añade tu propio <code>google-services.json</code> de Firebase en <code>app/</code>.
3. Elige un emulador o un móvil y pulsa Run.
4. Crea un perfil personal o de empresa y responde el cuestionario.

<img src="docs/assets/ui/section-es-7.svg" alt="ENLACES" width="100%">

## 🔗 Enlaces

- [Web](https://enodeus.ch)
- [Verificar un documento](https://enodeus.ch/verify.html)
- [Carbonuxis para iOS](https://github.com/maximiliano-olmos-developer/carbonuxis-ios)

<a id="a-lic"></a>

<img src="docs/assets/ui/section-es-8.svg" alt="LICENCIA" width="100%">

## 📜 Licencia

Software propietario de [Maximiliano Olmos Sánchez](https://www.linkedin.com/in/maximiliano-olmos-sanchez/) para ENODEUS. **Todos los derechos reservados.** Para licencias o colaboraciones, escribe a **hola@islandcrew.es**.

<img src="docs/assets/ui/pulse.svg" alt="" width="100%">

<div align="center">

<img src="docs/assets/carbonuxis-icon.png" width="110" alt="CARBONUXIS ANDROID">

Creado por **[Maximiliano Olmos Sánchez](https://www.linkedin.com/in/maximiliano-olmos-sanchez/)** · ENODEUS<br>
**hola@islandcrew.es** · <b>Hecho en Canarias 🌴</b>

</div>
