<p align="center">
  <img src="docs/logo_translator.png" alt="contextual-translate-extension" width="150"/>


<h1 align="center">My Extension</h1>

<h3 align="center">Advanced Contextual Translation Browser Extension</h3>

[![Chrome Web Store](https://img.shields.io/badge/Chrome-Extension-4285F4?style=for-the-badge&logo=google-chrome&logoColor=white)](https://chrome.google.com/webstore)
[![Edge Add-ons](https://img.shields.io/badge/Edge-Extension-0078D4?style=for-the-badge&logo=microsoft-edge&logoColor=white)](https://microsoftedge.microsoft.com/addons)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)
[![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow?style=for-the-badge)]()

> **Translation that thinks with you.** Don't just translate words — understand technical concepts with real contextual depth, directly in your browser.
</p>
</div>

---

## 📋 Index

- [About the Project](#-sobre-o-projeto)
- [Features](#-funcionalidades)
- [Architecture & Technologies](#-arquitetura--tecnologias)
- [Prerequisites](#-pré-requisitos)
- [Installation](#-instalação)
- [How to Use](#-como-usar)
- [User Profiles](#-perfis-de-usuário)
- [Roadmap](#-roadmap)
- [Contributing](#-contribuindo)
- [License](#-licença)

---

## 🎯 About the Project

**Contextual-Translate-Extension** is a browser extension for Chrome and Edge that redefines what it means to "translate" technical content on the web. While traditional tools convert word for word, this extension acts as a **linguistic intelligence orchestrator** — understanding domain, context, and technical level to deliver not just a translation, but a **real understanding** of what is being read

### The problem we solved

| Conventional Translation | My Extension |
|---|---|
| `hook` → "gancho" | `hook` → "Padrão do React para usar estado em componentes funcionais" |
| `payload` → "carga útil" | `payload` → "Dados transmitidos no corpo de uma requisição HTTP" |
| Traduz. | Explica, contextualiza e ensina. |

---

## ✨ Features

### 🧠 1. Semantic Translation with Explanation Layer
> *Core Feature — the heart of the extension*

More than just translating, the extension **explains the meaning in the context** in which the term appears.

**How ​​it works:**
1. Select or hover over any term on the page.
2. A smart panel appears with:

- ✅ **Translation** — accurate language conversion
- 💡 **Contextual explanation** — what the term means *in this* specific context
- 🔬 **Applied example** — real-world use in code, phrase, or scenario
- 📊 **Technical level** — `Beginner` / `Intermediate` / `Advanced` 

```
Selected term: "debounce"

┌───────────────────────────────────────────────────┐
│ 🔤 Translation: "debounce" (no direct translation)
│ 💡 Context: JS optimization technique that
│ delays the execution of a function until the
│ user stops firing events.
│ 🔬 Example: useDebounce(search, 500ms) 
│ 📊 Level: Intermediate 
└────────────────────────────────────────────────────┘
```

---

### 📚 2. Smart Adaptive Glossary
> *Personalized Learning Memory*

The extension **learns from you** over time, adapting translations based on your history and preferences.

**Capabilities:**
- 💾 **Save terms** with your own notes and preferred definitions
- 🏷️ **Glossaries by domain** — organize your vocabulary by area (e.g., Programming, Medicine, Finance, Law)
- 🔁 **Preferred translations** — define how *you* want a term to be translated
- 🤖 **Automatic suggestions** — the extension suggests relevant terms based on the websites you browse
- 📤 **Export** — export your glossary in `.JSON` or `.CSV` for external use

> **Insight estratégico:** Quanto mais você usa, mais a extensão se torna sua. O glossário personalizado é seu diferencial permanente.

---

**Strategic insight:** The more you use it, the more the extension becomes yours. The personalized glossary is your permanent differentiator.

The extension integrates multiple translation engines and automatically decides which one to use — balancing speed, cost, and depth.

| Engine | Ideal Use | When it's Triggered |

|---|---|---|

| 🟦 **Google Translate** | Simple and fast texts | General content, high speed |

| 🟪 **DeepL** | High linguistic accuracy | Formal texts, documentation |

| 🟩 **OpenAI (GPT)** | Technical context and explanation | Specialized terms, code, jargon |

**Automatic Behavior:**
```
Text Detected
│

├── Simple / everyday ──→ Google (speed)
├── Formal / literary ──→ DeepL (quality)
└── Technical / code ──→ OpenAI (intelligence)
```

The user can also **manually switch** their preferred engine at any time in the settings.

---

## 🏗️ Architecture & Technologies

> *The final technologies will be defined during the technical specification phase. The suggestions below reflect the recommended stack for the project scope.*

### Suggested Stack

```
📦 Extension (Frontend)
├── TypeScript — safe typing and maintainability
├── React + Vite — Translation panel UI
├── Tailwind CSS — fast and consistent styling
└── Chrome Extensions Manifest V3

🔌 API Integrations
├── OpenAI API — contextual translation and explanations
├── DeepL API — high-quality translation
└── Google Cloud Translation API — high-speed translation

🗄️ Storage
├── chrome.storage.sync — glossary synchronized across devices
└── IndexedDB — history and local cache

🔧 Tooling
├── ESLint + Prettier — code quality
├── Vitest — unit testing
└── Webpack / Vite — extension bundling


---

## 📦 Prerequisites

Before installing or contributing to the project, make sure you have:

- **Compatible Browser:**

- Google Chrome version `114+`

- Microsoft Edge version `114+` (Chromium-based)
- **For development:**

- [Node.js](https://nodejs.org/) `v18+`

- [npm](https://www.npmjs.com/) `v9+` or [pnpm](https://pnpm.io/) `v8+`

- **API Keys** of the services used (OpenAI, DeepL, Google Cloud)

---

## 🚀 Installation

### Option A — Installation for End Users (coming soon)

> The extension will be published on the Chrome Web Store and Microsoft Edge Add-ons. When available:

1. Access the extension store via the link at the top of this README
2. Click on **"Add to Chrome"** or **"Get"** in Edge
3. Confirm the requested permissions
4. The extension icon will appear in the toolbar

---

Option B — Local Build (for developers)

```bash
# 1. Clone the repository
git clone https://github.com/your-username/murilo-ferrari-menezes.git
cd murilo-ferrari-menezes

# 2. Install the dependencies
npm install

# 3. Configure the environment variables
cp .env.example .env

# Edit the .env file with your API keys

# 4. Development build
npm run dev

# 5. Production build
npm run build
```

**Loading in the browser (developer mode):**

```
Chrome / Edge:
1. Go to chrome://extensions (or edge://extensions)
2. Enable "Developer mode" (top right corner)
3. Click "Load uncompressed"
4. Select the /dist folder generated by the build
```

---

## 🧭 How to Use

### Quick translation of a term

1. Navigate to any page in a foreign language
2. **Select** the text or **hover your mouse** over a term
3. The translation panel will appear automatically
4. Explore the tabs: **Translation**, **Context**, **Examples**

### Saving a Term in the Glossary

1. In the translation panel, click on **"Save to Glossary"**
2. Choose the domain (e.g., `Programming`)
3. Add optional annotations
4. The term will be available in **Extension → My Glossary**

### Configuring the Translation Engine

1. Click on the extension icon in the toolbar
2. Access **Settings → Translation Engines**
3. Set the default engine or enable **Automatic Routing**

---

## 👥 User Profiles

The extension is designed for three main profiles:

### 👨‍💻 Software Developer
**Pain Point:** Technical documentation in English with jargon related to frameworks, libraries, and architectural patterns.
**Use Case:** Reading React documentation, selecting `useCallback` results in receiving not only a translation but also an explanation of when and why to use the hook, along with code examples.

### 🎓 Student / Researcher
**Pain Point:** Academic articles in English with dense scientific terminology.

**Use Case:** Reading a Machine Learning paper, selecting `gradient descent` results in receiving a contextualized explanation at the level of the text read (basic vs. advanced).

### 🏢 Business Professional
**Pain Point:** Corporate reports, contracts, and international communications with legal and financial terms.

**Use Case:** Reviewing a contract in English, selecting `indemnification clause` results in receiving an accurate legal translation with a note on practical implications.

---

## 🗺️ Roadmap

```
v0.1 — MVP

✅ Basic translation via text selection

✅ Integration with an engine (OpenAI)

✅ Popup panel with translation + explanation

v0.2 — Glossary

🔲 Save and organize terms by domain
🔲 Glossary export (JSON/CSV)

🔲 Synchronization between devices

v0.3 — Multi-Engine

🔲 DeepL and Google Translate integration

🔲 Automatic routing by content type
🔲 Manual engine selection per user

v1.0 — Public Release

🔲 Publication on the Chrome Web Store

🔲 Publication on the Edge Add-ons Store

🔲 Interactive onboarding for new users

🔲 Support for multiple target languages


---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. **Fork** the project
2. Create a branch for your feature: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m 'feat: adds my feature'`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a **Pull Request**

> Please read the [CONTRIBUTING.md](./CONTRIBUTING.md) file before contributing.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

---

<div align="center">

Made with 🧠 and ☕ by **Murilo Ferrari Menezes**

*"We don't translate words. We translate understanding."*

</div>
