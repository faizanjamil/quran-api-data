📖 Quran API Data (`quran-api-data`)
A comprehensive, lightweight, and structured JSON dataset of the Holy Quran designed for modern web and mobile applications. This repository serves as a static REST-like API via jsDelivr CDN or GitHub Raw, providing instant access to Arabic scripts, Urdu/English translations, Tafsir Ibn Kathir, audio recitations, and Nastaleeq web fonts without needing a backend server.
---
✨ Key Features
Multiple Arabic Scripts: Indopak Nastaleeq, Uthmani, and Simple Arabic text.
Authentic Translations: Urdu (Kanzul Iman, Irfan-ul-Quran) and English (Kanzul Iman - Shah Faridul Haque).
Tafsir Included: Complete Urdu Tafsir Ibn Kathir structured by Surahs.
Audio Recitation: Verse-by-verse audio mapping for Mishary Rashid Alafasy.
Bundled Web Fonts: Ready-to-use `.ttf`, `.woff`, and `.woff2` files for Indopak Nastaleeq and Jameel Noori Nastaleeq.
Zero Backend Required: Fast, reliable delivery via jsDelivr CDN.
---
📂 Directory Structure
```text
quran-api-data/
├── arabic/                  # Quranic text (Indopak Nastaleeq, Uthmani, Simple)
├── audio/                   # Audio recitation JSON mappings (e.g., ar-alafasy.json)
├── fonts/                   # Nastaleeq web fonts (.ttf, .woff, .woff2)
├── meta/                    # Quran metadata & Juz index (quran-meta.json, juz-index.json)
├── tafsirs/
│   └── ibn-kathir/          # Urdu Tafsir Ibn Kathir JSON files
├── translations/            # Urdu & English translations (Kanzul Iman, Irfan-ul-Quran, etc.)
├── Index.json               # Master manifest file (v1.3) indexing all resources
└── index.html               # Web preview / explorer
```
---
🚀 API Endpoints (jsDelivr CDN)
Use the base CDN URL below to fetch any resource directly in your frontend or mobile app:
Base URL:
```text
https://cdn.jsdelivr.net/gh/faizanjamil/quran-api-data@main/
```
1. Master Index (Manifest)
Fetch the entry point containing paths to all available scripts, translations, audio, and fonts:
```http
GET https://cdn.jsdelivr.net/gh/faizanjamil/quran-api-data@main/Index.json
```
2. Metadata & Juz Index
```http
GET https://cdn.jsdelivr.net/gh/faizanjamil/quran-api-data@main/meta/quran-meta.json
GET https://cdn.jsdelivr.net/gh/faizanjamil/quran-api-data@main/meta/juz-index.json
```
3. Arabic Quran Text
Indopak Nastaleeq: `GET .../arabic/quran-indopak-nastaleeq.json`
Uthmani Script: `GET .../arabic/quran-uthmani.json`
Simple Arabic: `GET .../arabic/quran-simple.json`
4. Translations
Kanzul Iman (Urdu): `GET .../translations/ur-kanzuliman.json`
Irfan-ul-Quran (Urdu): `GET .../translations/ur-qadri.json`
Kanzul Iman (English): `GET .../translations/en-ahmedraza.json`
5. Audio & Tafsir
Mishary Alafasy Audio: `GET .../audio/ar-alafasy.json`
Tafsir Ibn Kathir (Urdu): `GET .../tafsirs/ibn-kathir/{surah_number}.json`
---
🔤 Using Bundled Nastaleeq Fonts (CSS)
You can directly load the Indopak Nastaleeq font in your web project using `@font-face`:
```css
@font-face {
  font-family: 'IndopakNastaleeq';
  src: url('https://cdn.jsdelivr.net/gh/faizanjamil/quran-api-data@main/fonts/indopak-nastaleeq.woff2') format('woff2'),
       url('https://cdn.jsdelivr.net/gh/faizanjamil/quran-api-data@main/fonts/indopak-nastaleeq.ttf') format('truetype');
  font-weight: normal;
  font-style: normal;
  font-display: swap;
}

.quran-text {
  font-family: 'IndopakNastaleeq', serif;
  direction: rtl;
  font-size: 28px;
  line-height: 2.2;
}
```
---
💻 Quick Start (JavaScript Example)
```javascript
const BASE_URL = "https://cdn.jsdelivr.net/gh/faizanjamil/quran-api-data@main";

async function loadQuranManifest() {
  try {
    const response = await fetch(`${BASE_URL}/Index.json`);
    const manifest = await response.json();
    console.log("API Version:", manifest.version);
    console.log("Available Translations:", manifest.translations);
  } catch (error) {
    console.error("Failed to fetch Quran API data:", error);
  }
}

loadQuranManifest();
```
---
🤝 Contributing
Contributions, typo corrections, and additional translations or reciters are welcome! Feel free to open an Issue or submit a Pull Request.
📄 License
This project is open-source and available for Islamic educational and non-commercial/commercial app development.