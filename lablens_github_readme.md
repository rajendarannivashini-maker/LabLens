# LabLens — AI-Powered Medical Lab Report Interpreter

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)

> **Live Demo:** [https://lablensbynivashini.netlify.app/](https://lablensbynivashini.netlify.app/)

**LabLens** is a mobile-responsive, single-file web application that helps patients understand medical lab reports in plain language. It extracts test values, normalizes abbreviations (such as `Hb`, `TSH`, `HbA1c`, `LDL`, `SGPT`), compares them against age- and gender-adjusted reference ranges, and presents color-coded explanations.

---

## ✨ Features

- **Glassmorphism Healthcare UI** — Clean frosted-glass cards, animated splash screen, custom SVG logo, and Light/Dark mode toggle.
- **Mobile-First Design** — Built with a thumb-friendly bottom navigation bar for phones and a pill navigation bar for desktop.
- **Flexible Input Options**
  - Tap-to-upload / drag-and-drop for PDF, JPG, PNG, or TXT reports (with a visual OCR pipeline animation).
  - Direct raw text paste with regex extraction and synonym normalization.
  - 3 ready-to-load sample lab panels (`Routine Wellness`, `Metabolic & Lipid`, `Anemia, Thyroid & Liver`).
- **Dynamic Patient Context** — Adjusts reference ranges in real time based on Age and Gender.
- **Interactive Results Dashboard** — KPI summary cards, category filters, "Flagged Only" toggle, visual gradient range bars, expandable plain-language explanations, manual Add/Edit modal, and downloadable/printable summary reports.
- **Verified Knowledge Base** — Searchable database of 24 common blood tests across CBC, Blood Sugar, Lipid Profile, Thyroid, Liver Function (LFT), and Kidney Function (KFT).
- **100% Local & Private** — Runs completely in the browser; no patient data is stored or sent to any server.

---

## 🔄 System Architecture

```text
Upload Report (PDF / Image / Text)
        ↓
Image Preprocessing (Deskew & Denoise)
        ↓
OCR Text Extraction
        ↓
Information Extraction (Regex & Rules)
        ↓
Normalization (Map "Hb", "HGB", "Hemoglobin" → "Haemoglobin")
        ↓
Range Comparison (Low / Normal / High, adjusted for Age & Gender)
        ↓
Plain-Language Explanation (Verified Knowledge Base)
        ↓
Color-Coded Dashboard + Downloadable Summary + Disclaimer
```

---

## 📁 Repository Structure

```text
lablens/
├── index.html          # Complete single-file LabLens web app
└── README.md           # Project documentation
```

---

## 🚀 How to Run Locally

1. Clone or download this repository.
2. Double-click `index.html` to open it in any modern web browser.
3. Try loading one of the sample reports or pasting raw text like:
   ```text
   Hb: 10.6 g/dL
   FBS - 134 mg/dL
   HbA1c 7.1%
   TSH: 6.4 uIU/mL
   ```

---

## ⚠️ Medical Disclaimer

**This tool is for informational purposes only and is not a medical diagnosis. Please consult a qualified doctor or healthcare professional regarding any medical concerns or lab results.**

---

## 🔮 Future Enhancements

- Real client-side OCR integration (Tesseract.js) for scanned photos
- Multi-language explanations (e.g., Tamil, Hindi, Telugu) and voice output
- Trend tracking across multiple reports over time
- Diet and lifestyle guidance for abnormal values

---

## 👤 Author

**Nivashini**
- Live App: [https://lablensbynivashini.netlify.app/](https://lablensbynivashini.netlify.app/)