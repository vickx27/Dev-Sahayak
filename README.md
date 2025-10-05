## Dev Sahayak — Baseline Web Feature Compatibility Checker

Dev Sahayak is a  website that helps developers instantly check whether a web platform feature (CSS/JS/HTML/API) is production‑ready across major browsers using Baseline-style status and simple browser support summaries. It’s designed for quick lookups, clear status signals, and links to documentation so you can make fast, confident decisions while building.

## 🎯 The Problem We Solve

Web developers waste countless hours researching browser compatibility across multiple sites like MDN, Can I Use, and Baseline. This context switching kills productivity and creates uncertainty about which features are truly production-ready.

**Dev Sahayak provides instant, authoritative answers** in a single interface, powered by Baseline data and designed for developer workflows.

---

## ✨ Features

- **🔍 Instant Compatibility Checks** - Get immediate answers about any web feature
- **📊 500+ Features Database** - Comprehensive coverage of CSS, JavaScript, HTML, and APIs
- **🌐 Browser Support Data** - Detailed Chrome, Firefox, Safari, Edge compatibility
- **📱 Mobile Responsive** - Works perfectly on all devices
- **⚡ Fast Search** - Intelligent search with real-time results
- **🔗 MDN Integration** - Direct links to official documentation

---


### Innovation Highlights
- **🔍 Search-First Design**: Unlike existing tools that require navigation, we put search front and center
- **🎯 Smart Result Display**: Single feature vs category detection with optimized layouts
- **⚡ Zero Build Process**: Pure client-side implementation for instant deployment
- **📱 Progressive Enhancement**: Works without JavaScript with enhanced experience with it

## 🎮 How It Works

### For Developers
1. **Search Any Feature** → Type "CSS Grid", "fetch API", or "web components"
2. **Get Instant Status** → See ✅ Widely Available, ⚠️ Limited Support, or ❌ Not Supported
3. **Check Browser Details** → View specific version requirements per browser
4. **Access Documentation** → One-click access to MDN and official specs



---

## Project structure


baseline_src/
├── 🏠 Presentation Layer
│   ├── Home.html              # Landing with value proposition
│   ├── checker.html           # Core compatibility checker
│   └── About.html             # Team, mission, and technology
│
├── 🎨 Styling Module
│   ├── home.css               # Homepage aesthetics and layout
│   ├── cheacker.css           # Checker UI and result cards
│   ├── about.css              # About page styling
│   └── Responsive_Fixes.css   # Mobile optimization
│
├── ⚙️ Logic & Data Layer
│   ├── script.js              # FeatureCompatManager class
│   ├── feature_compat.json    # 500+ feature database
│   └── robots.txt             # Search engine directives
│
├── 🔍 SEO & Discovery
│   ├── sitemap.xml            # Search engine sitemap
│   └── _redirects             # Netlify routing rules
│
└── 🎯 Project Assets
    ├── logo.ico               # Site favicon
    ├── README.md              # This documentation
   


---

## Data
- The checker expects a JSON dataset of features containing:
  - id, name, description, category (one of css, javascript, html, api)
  - support_status per browser with category (e.g., widely_available), version, and optional notes

Dataset location:
- Provided in this repo as SCRIPT_MODULE/Features.JSON.

Loader path in SCRIPT_MODULE/script.js:
- The script fetches feature_compat.json by default. If you’re using Features.JSON from this repo, either:
  - rename Features.JSON to feature_compat.json, or
  - change the fetch path in script.js to point to SCRIPT_MODULE/Features.JSON and serve that path correctly.

---



## 🎯 How to Use

1. **Visit the website**
2. **Enter a feature name** (like "CSS Grid" or "fetch API")
3. **Get instant results** showing browser compatibility
4. **View detailed information** in modal popups
5. **Access MDN documentation** with one click

---

## 🏃 Run Locally

- ```bash
# Clone the repository
- git clone https://github.com/your-username/dev-sahayak.git
# Navigate to project directory
- cd dev-sahayak
# Open in browser (no build process needed!)
- open Home.html

---

## Technology stack
- **HTML5** (semantic structure, SEO meta, Open Graph, JSON‑LD)
- **CSS3** (responsive layout, grid‑based results, animation hooks)
- **JavaScript** (search, filtering, rendering, modal, notifications)
- **JSON dataset** for feature compatibility
- **Hosting:** Netlify

---

## SEO and accessibility highlights
- Descriptive titles, meta descriptions, canonical links, Open Graph tags
- JSON‑LD WebApplication metadata on the Home page
- Keyboard‑friendly UI elements and focusable buttons
- Clear status labels and emojis to improve scannability

---


## Hackathon Project
- Built for the Baseline Tooling Hackathon to demonstrate how Baseline data can be integrated into developer tools to accelerate modern web feature adoption.

---

## Future Roadmap
- Real-time Baseline API integration
- Browser extension for development workflows
- IDE plugins (VS Code, WebStorm)
- CI/CD integration for automated compatibility checks
- Advanced filtering by browser, usage, and complexity

---

## Contributing
- We welcome contributions! Areas of interest:
- Expand feature database with more precise metadata
- Add deep linking with URL search parameters
- Implement service worker for offline functionality
- Enhance accessibility with screen reader optimization

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.