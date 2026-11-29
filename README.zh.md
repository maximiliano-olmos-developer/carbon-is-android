<div align="center">

<p><a href="README.md"><img src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-161B22?style=for-the-badge&labelColor=07132D" alt="English"></a> <a href="README.es.md"><img src="https://img.shields.io/badge/%F0%9F%87%AA%F0%9F%87%B8%20Espa%C3%B1ol-161B22?style=for-the-badge&labelColor=07132D" alt="Español"></a> <a href="README.de.md"><img src="https://img.shields.io/badge/%F0%9F%87%A9%F0%9F%87%AA%20Deutsch-161B22?style=for-the-badge&labelColor=07132D" alt="Deutsch"></a> <a href="README.pt.md"><img src="https://img.shields.io/badge/%F0%9F%87%B5%F0%9F%87%B9%20Portugu%C3%AAs-161B22?style=for-the-badge&labelColor=07132D" alt="Português"></a> <a href="README.zh.md"><img src="https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3%20%E4%B8%AD%E6%96%87-00D9FF?style=for-the-badge&labelColor=07132D" alt="中文"></a> <a href="README.pl.md"><img src="https://img.shields.io/badge/%F0%9F%87%B5%F0%9F%87%B1%20Polski-161B22?style=for-the-badge&labelColor=07132D" alt="Polski"></a> <a href="README.ru.md"><img src="https://img.shields.io/badge/%F0%9F%87%B7%F0%9F%87%BA%20%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-161B22?style=for-the-badge&labelColor=07132D" alt="Русский"></a></p>

<img src="docs/assets/ui/hero-zh.svg" alt="CARBONUXIS ANDROID" width="100%">
<!-- contador:inicio -->
<p align="center"><img src="https://komarev.com/ghpvc/?username=MAXIMILIANOGROSS-carbon-is-android&label=%F0%9F%91%81%20%E8%AE%BF%E9%97%AE%E9%87%8F&color=00d4ff&style=for-the-badge" alt="访问量"></p>
<!-- contador:fin -->

<a href="#a-what"><img src="docs/assets/ui/nav-zh-what.svg" alt="简介" height="44"></a> <a href="#a-feat"><img src="docs/assets/ui/nav-zh-feat.svg" alt="功能" height="44"></a> <a href="#a-how"><img src="docs/assets/ui/nav-zh-how.svg" alt="工作原理" height="44"></a> <a href="#a-gal"><img src="docs/assets/ui/nav-zh-gal.svg" alt="图库" height="44"></a> <a href="#a-stack"><img src="docs/assets/ui/nav-zh-stack.svg" alt="技术栈" height="44"></a> <a href="#a-lic"><img src="docs/assets/ui/nav-zh-lic.svg" alt="许可" height="44"></a>

<h3>Carbonuxis Android 版：面向个人和企业的碳、水和废弃物足迹，并生成可验证的 PDF 报告。</h3>

<a href="https://enodeus.ch"><img src="https://img.shields.io/badge/%E7%BD%91%E7%AB%99-enodeus.ch-FFB52E?style=for-the-badge&labelColor=07132D" alt="网站"></a> <a href="https://enodeus.ch/verify.html"><img src="https://img.shields.io/badge/%E9%AA%8C%E8%AF%81%E6%96%87%E6%A1%A3-verify-2BFF88?style=for-the-badge&labelColor=07132D" alt="验证文档"></a> <a href="https://github.com/maximiliano-olmos-developer/carbonuxis-ios"><img src="https://img.shields.io/badge/Carbonuxis%20iOS%20%E7%89%88-iOS-0D96F6?style=for-the-badge&labelColor=07132D&logo=apple&logoColor=white" alt="Carbonuxis iOS 版"></a>

<img src="docs/assets/ui/ticker-zh.svg" alt="status" width="100%">
<img src="docs/assets/ui/pulse.svg" alt="" width="100%">

</div>

<a id="a-what"></a>

<img src="docs/assets/ui/section-zh-1.svg" alt="简介" width="100%">

## ✨ 简介

**Carbonuxis** 的 Android 版本——ENODEUS 套件中的可持续发展应用，使用 **Kotlin 和 Jetpack Compose** 原生开发。个人和企业回答引导式问卷（**个人**和**企业**两种模式），得到自己的**碳足迹**（企业按 GHG Protocol 范围 1–3）、**水足迹**和**废弃物足迹**，配有面板和一份 **PDF 报告**。报告登记在与 iOS 应用相同的 Firebase 后端，可在 enodeus.ch 上验证。已发布到 Google Play **内部测试**渠道。

> ℹ️ 这个公开仓库用于介绍项目。Android 源代码存放在私有仓库中。

<img src="docs/assets/ui/stats-zh.svg" alt="stats" width="100%">

<a id="a-feat"></a>

<img src="docs/assets/ui/section-zh-2.svg" alt="功能" width="100%">

## ⚡ 功能

<table>
<tr><td width="50%"><img src="docs/assets/ui/feature-zh-1.svg" width="100%"></td><td width="50%"><img src="docs/assets/ui/feature-zh-2.svg" width="100%"></td></tr>
<tr><td width="50%"><img src="docs/assets/ui/feature-zh-3.svg" width="100%"></td><td width="50%"><img src="docs/assets/ui/feature-zh-4.svg" width="100%"></td></tr>
</table>

<a id="a-how"></a>

<img src="docs/assets/ui/section-zh-3.svg" alt="工作原理" width="100%">

## 🔁 工作原理

<img src="docs/assets/ui/pipeline-zh.svg" alt="pipeline" width="100%">

```mermaid
flowchart LR
  N0["📱 Android 应用"]
  N1["👤 个人 / 🏢 企业"]
  N2["📝 问卷"]
  N3["🧮 计算器"]
  N4["📊 面板"]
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

<img src="docs/assets/ui/section-zh-4.svg" alt="图库" width="100%">

## 📸 图库

<table>
<tr><td width="50%"><img src="docs/assets/carbonuxis-web.jpg" alt="enodeus.ch 上的 Carbonuxis 产品页"><br><sub><b>enodeus.ch 上的 Carbonuxis 产品页</b></sub></td><td width="50%"><img src="docs/assets/enodeus-verify.jpg" alt="ENODEUS 文档验证门户"><br><sub><b>ENODEUS 文档验证门户</b></sub></td></tr>
</table>

<a id="a-stack"></a>

<img src="docs/assets/ui/section-zh-5.svg" alt="技术栈" width="100%">

## 🛠️ 技术栈

<p align="center">
<img src="https://img.shields.io/badge/Kotlin-2-7F52FF?style=for-the-badge&labelColor=07132D&logo=kotlin&logoColor=white" alt="Kotlin">
<img src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&labelColor=07132D&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
<img src="https://img.shields.io/badge/Android-8.0%2B%20%C2%B7%20SDK%2036-3DDC84?style=for-the-badge&labelColor=07132D&logo=android&logoColor=white" alt="Android">
<img src="https://img.shields.io/badge/Firebase-Auth%20%C2%B7%20Firestore-FFCA28?style=for-the-badge&labelColor=07132D&logo=firebase&logoColor=white" alt="Firebase">
<img src="https://img.shields.io/badge/Gradle-Kotlin%20DSL-02303A?style=for-the-badge&labelColor=07132D&logo=gradle&logoColor=white" alt="Gradle">
<img src="https://img.shields.io/badge/PDF-verifiable%20report-D52B1E?style=for-the-badge&labelColor=07132D" alt="PDF">
</p>

<img src="docs/assets/ui/section-zh-6.svg" alt="快速开始" width="100%">

## 🚀 快速开始

1. 在 Android Studio 中打开文件夹（或运行 <code>./gradlew assembleDebug</code>）。
2. 把你自己的 Firebase <code>google-services.json</code> 放到 <code>app/</code>。
3. 选择模拟器或手机并点击 Run。
4. 创建个人或企业资料并回答问卷。

<img src="docs/assets/ui/section-zh-7.svg" alt="链接" width="100%">

## 🔗 链接

- [网站](https://enodeus.ch)
- [验证文档](https://enodeus.ch/verify.html)
- [Carbonuxis iOS 版](https://github.com/maximiliano-olmos-developer/carbonuxis-ios)

<a id="a-lic"></a>

<img src="docs/assets/ui/section-zh-8.svg" alt="许可" width="100%">

## 📜 许可

[Maximiliano Olmos Sánchez](https://www.linkedin.com/in/maximiliano-olmos-sanchez/) 为 ENODEUS 开发的专有软件。**保留所有权利。** 如需授权或合作，请联系 **hola@islandcrew.es**。

<img src="docs/assets/ui/pulse.svg" alt="" width="100%">

<div align="center">

<img src="docs/assets/carbonuxis-icon.png" width="110" alt="CARBONUXIS ANDROID">

作者 **[Maximiliano Olmos Sánchez](https://www.linkedin.com/in/maximiliano-olmos-sanchez/)** · ENODEUS<br>
**hola@islandcrew.es** · <b>产自加那利群岛 🌴</b>

</div>
