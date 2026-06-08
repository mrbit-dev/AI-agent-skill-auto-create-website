<div align="center">

# 🌐 AI Agent Skill — Auto Create Website

**Một skill dành cho AI Agent (Antigravity / Claude Code) có thể tự động tạo ra website hoàn chỉnh, đẹp mắt chỉ từ một câu lệnh.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![Vietnamese](https://img.shields.io/badge/lang-Vietnamese-red.svg)](./README.vi.md)

[🇻🇳 Đọc hướng dẫn tiếng Việt](./README.vi.md) · [⭐ Star nếu hữu ích](https://github.com/mrbit-dev/AI-agent-skill-auto-create-website)

</div>

---

## ✨ What is this?

This repository contains a **skill file** for AI agents (Antigravity IDE, Claude Code, or any agent that supports skill/slash command files). When activated, the AI becomes an expert Vietnamese frontend engineer and can build a **complete, production-quality website from scratch** — not a template, but a real working website.

### 🎯 Supported Website Types (8 Themes)

| # | Theme | Description |
|---|---|---|
| 1 | 🛍️ Ecommerce | Online store with products, cart, flash sales |
| 2 | 🏢 Corporate | Company website with services, team, portfolio |
| 3 | 🏠 Real Estate | Property listings, search, booking, map |
| 4 | 📝 Blog / Magazine | Articles, categories, authors, reading UX |
| 5 | ✈️ Travel & Booking | Tours, destinations, booking system |
| 6 | 🍽️ Restaurant | Menu, table reservation, gallery |
| 7 | 💼 Portfolio | Personal showcase with projects, skills |
| 8 | 🎓 Education | Courses, curriculum, enrollment |

### ⚡ Two Operating Modes

| Mode | Description |
|---|---|
| **AUTO** | AI generates a complete website instantly using smart defaults |
| **INTERACTIVE** | AI asks step-by-step questions to personalize the output |

---

## 🛠️ Tech Stack Generated

Every website is built with:

- **PHP** — Server-side includes, data layer, helper functions
- **HTML5** — Semantic markup, accessible structure
- **TailwindCSS CDN** — Utility-first styling (no build step required)
- **Vanilla JavaScript** — Interactions, animations, countdown timers
- **Google Fonts** — Be Vietnam Pro, Playfair Display, Space Grotesk
- **Picsum Photos** — Placeholder images that look real

---

## 🚀 Installation & Usage

### Step 1 — Download the skill

```bash
git clone https://github.com/mrbit-dev/AI-agent-skill-auto-create-website.git
```

Or download the file directly: [`skills/create-website/skill.md`](./skills/create-website/skill.md)

---

### Step 2 — Add to your AI Agent

#### Option A: Antigravity IDE

1. Open your Antigravity workspace
2. Create a `skills/` folder at your project root (if it doesn't exist)
3. Copy `skills/create-website/` into your project's `skills/` folder:
   ```
   your-project/
   └── skills/
       └── create-website/
           └── skill.md   ← paste here
   ```
4. Antigravity auto-discovers skills in the `skills/` directory

#### Option B: Claude Code (claude.ai/code)

1. Create a `.claude/skills/` folder in your project
2. Copy `skill.md` there:
   ```
   your-project/
   └── .claude/
       └── skills/
           └── create-website/
               └── skill.md
   ```
3. Or place at `~/.claude/skills/create-website/skill.md` for global access

#### Option C: Any Agent with Custom System Prompt

Copy the contents of `skill.md` and paste into your agent's system prompt or knowledge base.

---

### Step 3 — Activate the skill

In your AI chat, simply say:

```
Use skill: create-website
```

Or more naturally:

```
Tạo website cho tôi
Giúp tôi build một ecommerce website
Dùng skill create website để tạo website nhà hàng
```

The AI will immediately ask:

```
🌐 Frontend Website Builder ready!

Step 1: What type of website do you want to build?

1️⃣  🛍️  Ecommerce / Online Store
2️⃣  🏢  Corporate / Company Website
3️⃣  🏠  Real Estate
4️⃣  📝  Blog / Magazine
5️⃣  ✈️  Travel & Booking
6️⃣  🍽️  Restaurant
7️⃣  💼  Personal Portfolio
8️⃣  🎓  Education & Courses

Enter 1-8:
```

---

## 📁 What Gets Generated

For an ecommerce website, for example:

```
shopviet/
├── index.php              ← Homepage: hero, flash sale, categories, products
├── products.php           ← Product listing with filters
├── product-detail.php     ← Detail: gallery, specs, reviews, cart
├── cart.php               ← Cart with real-time totals
├── includes/
│   ├── config.php         ← All data: products, categories, banners
│   ├── functions.php      ← format_price(), render_stars()
│   ├── header.php         ← Sticky navbar with mega-menu
│   └── footer.php         ← Footer with payment icons
└── assets/
    └── css/
        └── custom.css     ← Animations, card hover, scroll effects
```

---

## 🎨 Design Quality

Every generated website includes:

- ✅ **Sticky header** with backdrop blur on scroll
- ✅ **Mobile-first responsive** (375px, 768px, 1280px)
- ✅ **Smooth scroll reveal** animations (IntersectionObserver)
- ✅ **Card hover effects** (lift + shadow)
- ✅ **Image zoom on hover**
- ✅ **Custom scrollbar** styling
- ✅ **Google Fonts** (Be Vietnam Pro — optimal for Vietnamese)
- ✅ **Tailwind config** with theme-matched colors
- ✅ **Skeleton loading** CSS
- ✅ **Mobile slide-out menu**

---

## 🖥️ Running the Generated Website

### With Laragon (Windows — Recommended)

1. Place the generated folder in `C:/laragon/www/`
2. Start Laragon
3. Open: `http://localhost/{folder-name}/`

### With XAMPP

1. Place folder in `C:/xampp/htdocs/`
2. Start Apache
3. Open: `http://localhost/{folder-name}/`

### With PHP Built-in Server

```bash
cd generated-website-folder
php -S localhost:8000
```
Open: `http://localhost:8000`

---

## 📸 Examples

| Theme | Preview Description |
|---|---|
| 🛍️ Ecommerce | Hero banner slider → Flash sale countdown → 5-col product grid → Mega menu |
| 🏢 Corporate | Fullscreen hero → Animated stats → Portfolio filter → Team cards |
| 🏠 Real Estate | Search hero form → Property card grid → Map + booking form |
| ✈️ Travel | Destination cards → Tour listing → Day-by-day itinerary |

---

## 🤝 Contributing

Contributions are welcome! Here are some ways to help:

- 🐛 **Bug reports** — Found an issue with generated code? Open an issue
- 💡 **New themes** — Want to add a new website type? Submit a PR
- 🌍 **Translations** — Help translate the skill to other languages
- ⭐ **Star the repo** — Helps others discover this project

### Adding a New Theme

1. Fork this repository
2. Edit `skills/create-website/skill.md`
3. Add your theme following the existing `## THEME N` format:
   - Auto Defaults table
   - Interactive Questions list
   - Pages list
   - Key Components list
   - Design System block
   - Data requirements
4. Submit a Pull Request

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

## 👨‍💻 Author

Created by **mrbit-dev**

- GitHub: [@mrbit-dev](https://github.com/mrbit-dev)

---

<div align="center">

**If this skill saved you time, please ⭐ star the repo!**

</div>
