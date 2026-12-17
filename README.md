# 💗 Babe Betu — A Little World of Memories

<p align="center">
  <img src="https://img.shields.io/badge/Project-Personal%20Website-ff4d8d?style=for-the-badge" />
  <img src="https://img.shields.io/badge/HTML5-Website-orange?style=for-the-badge&logo=html5" />
  <img src="https://img.shields.io/badge/CSS3-Styling-1572B6?style=for-the-badge&logo=css3" />
  <img src="https://img.shields.io/badge/JavaScript-Interactive-F7DF1E?style=for-the-badge&logo=javascript" />
  <img src="https://img.shields.io/badge/PWA-Enabled-5A0FC8?style=for-the-badge" />
</p>

<p align="center">
  <b>A personalized digital space built to collect memories, celebrate special moments, and share a little happiness.</b>
</p>

---

## 🌸 About The Project

**Babe Betu** is a personalized surprise website featuring a collection of memories, photographs, interactive animations, music, and a timeline.

The website combines a romantic visual design with interactive frontend features to create a personal experience that works across desktop and mobile devices.

Its interface uses a dark cosmic background, glowing gradients, glass-style elements, and soft animations.

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 Password Screen | A password-based welcome screen |
| ⏳ Relationship Counter | Displays days, hours, minutes, and seconds |
| 📸 Photo Gallery | A collection of personal photographs |
| 🖼️ Slideshow | Interactive photo slideshow with navigation |
| 📖 Memory Timeline | Highlights important moments |
| 🎵 Music Player | Playlist with playback, shuffle, repeat, and volume controls |
| 🌗 Theme Switcher | Dark and light themes |
| 💬 Chat Interface | Frontend chat interface with quick replies |
| 🔔 Notifications | Browser notification and sound support |
| 📊 Dashboard Logic | Utilities for calculating message-based statistics |
| 📱 PWA Support | Web app manifest and service worker integration |
| 🎨 Visual Effects | Floating hearts, animated cursor, glowing backgrounds, and transitions |
| 🤗 Interactive Elements | Virtual hug overlay and other interactive effects |

## 🎨 Design Highlights

- Responsive page layout
- Cosmic-inspired background
- Rose and violet gradient palette
- Glassmorphism-style components
- Playfair Display, DM Sans, and Dancing Script typography
- Animated buttons and interactive elements
- Image zoom and lightbox interface

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling, animations, and responsive layout |
| JavaScript | Interactive functionality |
| Firebase SDK | Firebase integration references |
| Font Awesome | Icons |
| Google Fonts | Typography |
| Web Notifications API | Browser notifications |
| Service Worker | PWA and caching functionality |
| Web App Manifest | Installable app configuration |

## 📂 Project Structure

```text
babe-betu/
│
├── index.html
├── style.css
├── script.js
├── dashboard.js
├── notifications.js
├── pwa-init.js
├── service-worker.js
│
├── manifest.json
├── package.json
├── package-lock.json
│
├── images1/
│   ├── naincy.png
│   ├── photo1.jpeg
│   ├── photo2.jpeg
│   ├── photo3.jpeg
│   ├── photo4.jpeg
│   ├── photo5.jpeg
│   ├── photo6.jpeg
│   └── photo7.jpeg
│
└── .gitignore
```

## 🚀 Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/eddiebrock911/babe-betu.git
```

### 2. Open the project folder

```bash
cd babe-betu
```

### 3. Start a local server

Using Python:

```bash
python -m http.server 8000
```

### 4. Open in your browser

```text
http://localhost:8000
```

You can also use the **Live Server** extension in VS Code.

## 📱 Progressive Web App

The project includes:

- `manifest.json` for app metadata
- `service-worker.js` for caching and offline-related functionality
- `pwa-init.js` for service worker registration
- Install prompt handling

Some PWA capabilities, including service workers and notifications, require localhost or a secure HTTPS connection.

## 🔒 Security & Privacy

- A password check implemented in frontend JavaScript should not be treated as secure authentication.
- Never store private credentials or sensitive information directly in frontend files.
- Configure Firebase Database Security Rules before storing private messages or personal information.
- Use personal photos and media only with appropriate permission.
- Review notification and data permissions before deployment.

## ⚠️ Repository Notes

A few references need verification before considering every feature deployment-ready:

- `index.html` references `live-chat.js`, but that file is not present in the current repository file tree.
- The HTML references assets under `images/`, while the current repository contains an `images1/` folder. Verify and align these paths so photographs and icons load correctly.
- Firebase chat functionality should be tested after the missing script and Firebase configuration are checked.

## 🗺️ Future Improvements

- [ ] Verify and complete the live chat integration
- [ ] Fix image and icon asset paths
- [ ] Improve accessibility and keyboard navigation
- [ ] Add better loading and error states
- [ ] Test PWA installation and offline behavior
- [ ] Review Firebase security and notification configuration
- [ ] Add a project preview screenshot

## 👨‍💻 Developer

**Ankit Kumar**

AI Developer | Web Developer | ML Enthusiast

<p>
  <a href="https://github.com/eddiebrock911">
    <img src="https://img.shields.io/badge/GitHub-eddiebrock911-181717?style=for-the-badge&logo=github" />
  </a>
  <a href="https://ankitai.onrender.com/">
    <img src="https://img.shields.io/badge/Portfolio-Visit-ff4d8d?style=for-the-badge&logo=googlechrome&logoColor=white" />
  </a>
</p>

---

<p align="center">
  <b>Made with creativity, memories, and lots of code.</b>
  <br/>
  <sub>© Ankit Kumar</sub>
</p>
