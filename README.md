<div align="center">

# 🔖 Link Library

### A modern, local-first browser extension for organizing bookmarks into folders

<p>
  <img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-Build-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-Styling-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
</p>

<p>
  <img src="https://img.shields.io/badge/Dexie.js-IndexedDB-FF6B35?style=for-the-badge" alt="Dexie" />
  <img src="https://img.shields.io/badge/Zustand-State-443E38?style=for-the-badge" alt="Zustand" />
  <img src="https://img.shields.io/badge/Manifest-V3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Manifest V3" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

<p>
  <img src="https://img.shields.io/badge/Chrome-✔-4285F4?style=flat-square&logo=googlechrome&logoColor=white" alt="Chrome" />
  <img src="https://img.shields.io/badge/Firefox-✔-FF7139?style=flat-square&logo=firefoxbrowser&logoColor=white" alt="Firefox" />
  <img src="https://img.shields.io/badge/Edge-✔-0078D7?style=flat-square&logo=microsoftedge&logoColor=white" alt="Edge" />
  <img src="https://img.shields.io/badge/Brave-✔-FB542B?style=flat-square&logo=brave&logoColor=white" alt="Brave" />
  <img src="https://img.shields.io/badge/Privacy-Local--First-success?style=flat-square&logo=shield&logoColor=white" alt="Local-first" />
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome" />
</p>



**Fast ⚡ · Private 🔒 · Organized 📁 · Searchable 🔍**

</div>

---

## 📑 Table of Contents

- [✨ Overview](#-overview)
- [🏗 Architecture](#-architecture)
- [🌟 Features](#-features)
- [🚀 Tech Stack](#-tech-stack)
- [📦 Installation](#-installation)
- [🛠 Development](#-development)
- [📖 Usage](#-usage)
- [💾 Database Schema](#-database-schema)
- [🌐 Browser Support](#-browser-support)
- [🔒 Privacy](#-privacy)
- [📝 Roadmap](#-roadmap)
- [🤝 Contributing](#-contributing)
- [🐞 Reporting Issues](#-reporting-issues)
- [📜 License](#-license)
- [⭐ Support](#-support)

---

## ✨ Overview

**Link Library** is a lightweight bookmark manager built with **React**, **TypeScript**, **Vite**, **Dexie (IndexedDB)**, and **Zustand**. It gives you a fast, local-first way to save, organize, and search your favorite websites directly inside your browser.

| 🎯 Goal | 💡 How Link Library delivers |
|---------|------------------------------|
| **Organize** | Unlimited nested folders with a tree view |
| **Find fast** | Instant search across title, URL, and tags |
| **Stay private** | 100% local storage — no accounts, no servers |
| **Save quickly** | One-click "Add current tab" from the popup |
| **Work everywhere** | Chrome, Chromium, Brave, Edge, and Firefox |

---

## 🏗 Architecture

<div align="center">

<img src="Assets/link-library-live-architecture.svg" alt="Link Library live architecture diagram" width="100%" />

<sub>🧭 Live architecture of Link Library</sub>

</div>

### 🧩 How the pieces fit together

| Layer | 📂 Location | 🎯 Responsibility |
|-------|-------------|-------------------|
| 🪟 **Popup** | `src/popup` | Quick access: recent, favorites, search, add current tab |
| 🗂 **Options page** | `src/options` | Full library: folder tree, bookmark grid, details panel |
| ⚙️ **Background** | `src/background` | Extension background logic (Manifest V3) |
| 🧱 **Components** | `src/components` | Shared UI: `common`, `folders`, `layout`, `links` |
| 🧠 **Store** | `src/store` | Zustand state management |
| 💽 **Database** | `src/db` | Dexie wrapper over IndexedDB |
| 🪝 **Hooks** | `src/hooks` | Reusable React hooks |
| 🧰 **Utils / Types** | `src/utils`, `src/types` | Helpers and shared TypeScript types |

---

## 🌟 Features

### 📁 Folder Management

- ➕ Create unlimited folders
- 🌲 Nested folder hierarchy
- ✏️ Rename folders
- 🗑 Delete folders
- 🖱 Folder context menu
- 🧭 Tree view navigation

---

### 🔗 Bookmark Management

- 💾 Save website links
- ✏️ Edit existing links
- 🗑 Delete links
- ⭐ Favorite bookmarks
- 🖼 Automatic favicon support
- ✅ URL validation
- 📝 Descriptions
- 🏷 Tags

---

### 🔍 Search

- ⚡ Instant search
- 🔤 Search by title
- 🌐 Search by URL
- 🏷 Search by tags

---

### ⭐ Favorites

- 💛 Mark bookmarks as favorites
- 🚀 Quickly access favorite websites
- 🔁 Toggle favorite status

---

### 🖥 Popup

The popup provides quick access to your library.

- 🕒 Recent bookmarks
- ⭐ Favorite bookmarks
- 🔍 Quick search
- ➕ Add current tab
- 📚 Open full library
- ⚙️ Open settings

---

### 📂 Full Library (Options Page)

The options page provides the complete management interface.

- 🗂 Folder sidebar
- 🌲 Folder tree
- 🧱 Bookmark grid
- 📋 Bookmark details panel
- 🔧 CRUD operations
- 🔍 Search
- 🖱 Context menus
- 📱 Responsive layout

---

### 💾 Local Storage

Everything is stored locally using **IndexedDB**.

- 🙅 No account required
- ☁️❌ No cloud synchronization
- 🖥❌ No external server

---

## 🚀 Tech Stack

| Technology | Badge | Purpose |
|------------|-------|---------|
| **React** | ![React](https://img.shields.io/badge/-React-61DAFB?logo=react&logoColor=black&style=flat-square) | UI |
| **TypeScript** | ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square) | Type safety |
| **Vite** | ![Vite](https://img.shields.io/badge/-Vite-646CFF?logo=vite&logoColor=white&style=flat-square) | Build tool |
| **Tailwind CSS** | ![Tailwind](https://img.shields.io/badge/-Tailwind-06B6D4?logo=tailwindcss&logoColor=white&style=flat-square) | Styling |
| **Dexie.js** | ![Dexie](https://img.shields.io/badge/-Dexie-FF6B35?style=flat-square) | IndexedDB wrapper |
| **Zustand** | ![Zustand](https://img.shields.io/badge/-Zustand-443E38?style=flat-square) | State management |
| **Lucide** | ![Lucide](https://img.shields.io/badge/-Lucide-F56565?style=flat-square) | Icons |
| **Manifest V3** | ![MV3](https://img.shields.io/badge/-Manifest_V3-4285F4?logo=googlechrome&logoColor=white&style=flat-square) | Extension platform |

---

# 📦 Installation

## 🟦 Chrome / Chromium

1. ⬇️ Download the latest release.
2. 📦 Extract `dist-chrome.zip`.
3. 🌐 Open

```
chrome://extensions
```

4. 🔧 Enable

```
Developer Mode
```

5. 📂 Click

```
Load unpacked
```

6. ✅ Select

```
dist-chrome
```

🎉 The extension is now installed.

---

## 🟧 Firefox

1. ⬇️ Download the latest release.
2. 📦 Extract `dist-firefox.zip`.
3. 🌐 Open

```
about:debugging
```

4. 🦊 Select

```
This Firefox
```

5. 🧩 Click

```
Load Temporary Add-on
```

6. 📄 Choose

```
manifest.json
```

inside

```
dist-firefox
```

---

# 🛠 Development

## 📥 Clone

```bash
git clone https://github.com/AdityaKarippadathUdai/Link-Library.git

cd Link-Library
```

---

## 📦 Install

```bash
npm install
```

---

## ▶️ Start Development Server

```bash
npm run dev
```

---

## 🧪 Type Check

```bash
npx tsc --noEmit
```

---

## 🏗 Build

```bash
npm run build
```

---

## 🗂 Project Structure

```
src
├── background
├── components
│   ├── common
│   ├── folders
│   ├── layout
│   └── links
├── db
├── hooks
├── options
├── popup
├── store
├── types
└── utils
```

---

# 📁 Folder Structure Example

```
Folder
├── Programming
│   ├── React
│   ├── TypeScript
│   └── Node.js
│
├── AI
│   ├── LLMs
│   └── Papers
│
└── Linux
```

---

# 📖 Usage

| ⚡ Action | 🪜 Steps |
|-----------|----------|
| 📁 **Create folder** | Click **New Folder** → enter a name → save |
| 🔗 **Save link** | Select a folder → click **Add Link** → fill the form → save |
| ✏️ **Edit link** | Select a bookmark → click **Edit** → save changes |
| 🗑 **Delete link** | Select bookmark → click **Delete** → confirm |
| ⭐ **Favorite link** | Click the ⭐ icon |
| 🔍 **Search** | Use the search bar at the top (title, URL, tags) |

---

# 💾 Database Schema

The extension uses IndexedDB through Dexie.

## 📁 `folders`

| Field | Type |
|--------|------|
| id | number |
| parentId | number \| null |
| name | string |
| createdAt | Date |
| updatedAt | Date |

---

## 🔗 `links`

| Field | Type |
|--------|------|
| id | number |
| folderId | number |
| title | string |
| url | string |
| description | string |
| favicon | string |
| tags | string[] |
| favorite | boolean |
| createdAt | Date |
| updatedAt | Date |

---

# 🌐 Browser Support

| Browser | Status |
|---------|--------|
| 🟦 Google Chrome | ✅ Supported |
| 🔵 Chromium | ✅ Supported |
| 🦁 Brave | ✅ Supported |
| 🌊 Microsoft Edge | ✅ Supported |
| 🦊 Firefox | ✅ Supported |

---

# 🔒 Privacy

Link Library is completely local-first. 🛡️

- 🚫 No analytics
- 🚫 No tracking
- 🚫 No advertisements
- 🚫 No user accounts
- 🚫 No cloud storage
- 🚫 No external servers

> 🔐 **Your data never leaves your browser.**

---

# 📝 Roadmap

- [ ] 🖱 Drag and drop folders
- [ ] 📥 Import bookmarks
- [ ] 📤 Export bookmarks
- [ ] ⌨️ Keyboard shortcuts
- [ ] 👁 Bookmark preview
- [ ] 🎨 Multiple themes
- [ ] 🌙 Dark mode
- [ ] 🌐 Browser bookmark import
- [ ] 🔁 Duplicate detection
- [ ] ↕️ Sort options
- [ ] 🌈 Folder color customization
- [ ] ☁️ Sync support
- [ ] 📦 Bulk operations

---

# 🤝 Contributing

Contributions are welcome! 💙

1. 🍴 Fork the repository
2. 🌿 Create a feature branch

```bash
git checkout -b feature/my-feature
```

3. 💬 Commit your changes

```bash
git commit -m "Add my feature"
```

4. 🚀 Push

```bash
git push origin feature/my-feature
```

5. 🔀 Open a Pull Request

---

# 🐞 Reporting Issues

If you find a bug or have a feature request, please open an issue on GitHub.

When reporting bugs, include:

- 🌐 Browser
- 🔢 Browser version
- 💻 Operating system
- 🪜 Steps to reproduce
- ✅ Expected behavior
- ❌ Actual behavior

---

# 📜 License

This project is licensed under the **MIT License**. 📄

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub. It helps others discover the project and supports future development.

<div align="center">

**Made with ❤️ by [Aditya](https://github.com/AdityaKarippadathUdai)**

<img src="https://img.shields.io/badge/Built_with-React_+_TypeScript-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="Built with React and TypeScript" />

</div>
