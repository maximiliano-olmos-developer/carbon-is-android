<div align="center">

<p><a href="README.md"><img src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-161B22?style=for-the-badge&labelColor=07132D" alt="English"></a> <a href="README.es.md"><img src="https://img.shields.io/badge/%F0%9F%87%AA%F0%9F%87%B8%20Espa%C3%B1ol-161B22?style=for-the-badge&labelColor=07132D" alt="Español"></a> <a href="README.de.md"><img src="https://img.shields.io/badge/%F0%9F%87%A9%F0%9F%87%AA%20Deutsch-161B22?style=for-the-badge&labelColor=07132D" alt="Deutsch"></a> <a href="README.pt.md"><img src="https://img.shields.io/badge/%F0%9F%87%B5%F0%9F%87%B9%20Portugu%C3%AAs-00D9FF?style=for-the-badge&labelColor=07132D" alt="Português"></a> <a href="README.zh.md"><img src="https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3%20%E4%B8%AD%E6%96%87-161B22?style=for-the-badge&labelColor=07132D" alt="中文"></a> <a href="README.pl.md"><img src="https://img.shields.io/badge/%F0%9F%87%B5%F0%9F%87%B1%20Polski-161B22?style=for-the-badge&labelColor=07132D" alt="Polski"></a> <a href="README.ru.md"><img src="https://img.shields.io/badge/%F0%9F%87%B7%F0%9F%87%BA%20%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-161B22?style=for-the-badge&labelColor=07132D" alt="Русский"></a></p>

<img src="docs/assets/ui/hero-pt.svg" alt="CARBONUXIS ANDROID" width="100%">
<!-- contador:inicio -->
<p align="center"><img src="https://komarev.com/ghpvc/?username=MAXIMILIANOGROSS-carbon-is-android&label=%F0%9F%91%81%20VISITAS&color=00d4ff&style=for-the-badge" alt="VISITAS"></p>
<!-- contador:fin -->

<a href="#a-what"><img src="docs/assets/ui/nav-pt-what.svg" alt="O QUE É" height="44"></a> <a href="#a-feat"><img src="docs/assets/ui/nav-pt-feat.svg" alt="FUNÇÕES" height="44"></a> <a href="#a-how"><img src="docs/assets/ui/nav-pt-how.svg" alt="COMO FUNCIONA" height="44"></a> <a href="#a-gal"><img src="docs/assets/ui/nav-pt-gal.svg" alt="GALERIA" height="44"></a> <a href="#a-stack"><img src="docs/assets/ui/nav-pt-stack.svg" alt="TECNOLOGIA" height="44"></a> <a href="#a-lic"><img src="docs/assets/ui/nav-pt-lic.svg" alt="LICENÇA" height="44"></a>

<h3>Carbonuxis para Android: pegada de carbono, água e resíduos para pessoas e empresas, com relatório PDF verificável.</h3>

<a href="https://enodeus.ch"><img src="https://img.shields.io/badge/Web-enodeus.ch-FFB52E?style=for-the-badge&labelColor=07132D" alt="Web"></a> <a href="https://enodeus.ch/verify.html"><img src="https://img.shields.io/badge/Verificar%20um%20documento-verify-2BFF88?style=for-the-badge&labelColor=07132D" alt="Verificar um documento"></a> <a href="https://github.com/maximiliano-olmos-developer/carbonuxis-ios"><img src="https://img.shields.io/badge/Carbonuxis%20para%20iOS-iOS-0D96F6?style=for-the-badge&labelColor=07132D&logo=apple&logoColor=white" alt="Carbonuxis para iOS"></a>

<img src="docs/assets/ui/ticker-pt.svg" alt="status" width="100%">
<img src="docs/assets/ui/pulse.svg" alt="" width="100%">

</div>

<a id="a-what"></a>

<img src="docs/assets/ui/section-pt-1.svg" alt="O QUE É" width="100%">

## ✨ O que é

A versão Android da **Carbonuxis**, a app de sustentabilidade da suite ENODEUS, feita de forma nativa com **Kotlin e Jetpack Compose**. Pessoas e empresas respondem a questionários guiados (modos **Pessoal** e **Empresa**) e obtêm a sua **pegada de carbono** (âmbitos 1–3 do GHG Protocol nas empresas), **pegada hídrica** e **pegada de resíduos**, com painéis e um **relatório PDF** registado no mesmo backend Firebase da app iOS, para poder ser verificado em enodeus.ch. Publicada no canal de **testes internos** do Google Play.

> ℹ️ Este repositório público apresenta o projeto. O código-fonte Android está num repositório privado.

<img src="docs/assets/ui/stats-pt.svg" alt="stats" width="100%">

<a id="a-feat"></a>

<img src="docs/assets/ui/section-pt-2.svg" alt="FUNÇÕES" width="100%">

## ⚡ Funções

<table>
<tr><td width="50%"><img src="docs/assets/ui/feature-pt-1.svg" width="100%"></td><td width="50%"><img src="docs/assets/ui/feature-pt-2.svg" width="100%"></td></tr>
<tr><td width="50%"><img src="docs/assets/ui/feature-pt-3.svg" width="100%"></td><td width="50%"><img src="docs/assets/ui/feature-pt-4.svg" width="100%"></td></tr>
</table>

<a id="a-how"></a>

<img src="docs/assets/ui/section-pt-3.svg" alt="COMO FUNCIONA" width="100%">

## 🔁 Como funciona

<img src="docs/assets/ui/pipeline-pt.svg" alt="pipeline" width="100%">

```mermaid
flowchart LR
  N0["📱 App Android"]
  N1["👤 Pessoal / 🏢 Empresa"]
  N2["📝 Questionário"]
  N3["🧮 Calculadoras"]
  N4["📊 Painel"]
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

<img src="docs/assets/ui/section-pt-4.svg" alt="GALERIA" width="100%">

## 📸 Galeria

<table>
<tr><td width="50%"><img src="docs/assets/carbonuxis-web.jpg" alt="A página de produto da Carbonuxis em enodeus.ch"><br><sub><b>A página de produto da Carbonuxis em enodeus.ch</b></sub></td><td width="50%"><img src="docs/assets/enodeus-verify.jpg" alt="Portal de verificação de documentos da ENODEUS"><br><sub><b>Portal de verificação de documentos da ENODEUS</b></sub></td></tr>
</table>

<a id="a-stack"></a>

<img src="docs/assets/ui/section-pt-5.svg" alt="TECNOLOGIA" width="100%">

## 🛠️ Tecnologia

<p align="center">
<img src="https://img.shields.io/badge/Kotlin-2-7F52FF?style=for-the-badge&labelColor=07132D&logo=kotlin&logoColor=white" alt="Kotlin">
<img src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&labelColor=07132D&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
<img src="https://img.shields.io/badge/Android-8.0%2B%20%C2%B7%20SDK%2036-3DDC84?style=for-the-badge&labelColor=07132D&logo=android&logoColor=white" alt="Android">
<img src="https://img.shields.io/badge/Firebase-Auth%20%C2%B7%20Firestore-FFCA28?style=for-the-badge&labelColor=07132D&logo=firebase&logoColor=white" alt="Firebase">
<img src="https://img.shields.io/badge/Gradle-Kotlin%20DSL-02303A?style=for-the-badge&labelColor=07132D&logo=gradle&logoColor=white" alt="Gradle">
<img src="https://img.shields.io/badge/PDF-verifiable%20report-D52B1E?style=for-the-badge&labelColor=07132D" alt="PDF">
</p>

<img src="docs/assets/ui/section-pt-6.svg" alt="COMEÇAR" width="100%">

## 🚀 Começar

1. Abre a pasta no Android Studio (ou executa <code>./gradlew assembleDebug</code>).
2. Adiciona o teu próprio <code>google-services.json</code> do Firebase em <code>app/</code>.
3. Escolhe um emulador ou um telemóvel e carrega em Run.
4. Cria um perfil pessoal ou de empresa e responde ao questionário.

<img src="docs/assets/ui/section-pt-7.svg" alt="LINKS" width="100%">

## 🔗 Links

- [Web](https://enodeus.ch)
- [Verificar um documento](https://enodeus.ch/verify.html)
- [Carbonuxis para iOS](https://github.com/maximiliano-olmos-developer/carbonuxis-ios)

<a id="a-lic"></a>

<img src="docs/assets/ui/section-pt-8.svg" alt="LICENÇA" width="100%">

## 📜 Licença

Software proprietário de [Maximiliano Olmos Sánchez](https://www.linkedin.com/in/maximiliano-olmos-sanchez/) para ENODEUS. **Todos os direitos reservados.** Para licenças ou colaborações, escreve para **hola@islandcrew.es**.

<img src="docs/assets/ui/pulse.svg" alt="" width="100%">

<div align="center">

<img src="docs/assets/carbonuxis-icon.png" width="110" alt="CARBONUXIS ANDROID">

Criado por **[Maximiliano Olmos Sánchez](https://www.linkedin.com/in/maximiliano-olmos-sanchez/)** · ENODEUS<br>
**hola@islandcrew.es** · <b>Feito nas Ilhas Canárias 🌴</b>

</div>
