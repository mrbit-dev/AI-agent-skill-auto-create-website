<div align="center">

# 🌐 AI Agent Skill — Tự Động Tạo Website

**Skill dành cho AI Agent (Antigravity / Claude Code) — Chỉ cần một câu lệnh, AI sẽ tạo ra website hoàn chỉnh, đẹp mắt ngay lập tức.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![English](https://img.shields.io/badge/lang-English-blue.svg)](./README.md)

[🇺🇸 Read in English](./README.md) · [⭐ Star nếu thấy hữu ích](https://github.com/mrbit-dev/AI-agent-skill-auto-create-website)

</div>

---

## ✨ Skill này là gì?

Đây là một **skill file** dành cho AI Agent (Antigravity IDE, Claude Code, hoặc bất kỳ agent nào hỗ trợ skill). Khi được kích hoạt, AI sẽ đóng vai một kỹ sư frontend chuyên nghiệp và tự động tạo ra **website hoàn chỉnh, thực sự chạy được** — không phải template, không phải mockup, mà là website thật với code thật.

### 🎯 8 Loại Website Được Hỗ Trợ

| # | Chủ đề | Mô tả |
|---|---|---|
| 1 | 🛍️ Web bán hàng | Cửa hàng online: sản phẩm, giỏ hàng, flash sale |
| 2 | 🏢 Giới thiệu công ty | Dịch vụ, đội ngũ, dự án, liên hệ |
| 3 | 🏠 Bất động sản | Danh sách BĐS, tìm kiếm, đặt lịch xem, bản đồ |
| 4 | 📝 Blog / Tạp chí | Bài viết, chuyên mục, tác giả, tìm kiếm |
| 5 | ✈️ Du lịch & Booking | Tour, điểm đến, đặt chỗ, lịch trình |
| 6 | 🍽️ Nhà hàng | Thực đơn, đặt bàn, gallery |
| 7 | 💼 Portfolio cá nhân | Dự án, kỹ năng, kinh nghiệm, liên hệ |
| 8 | 🎓 Giáo dục | Khóa học, lộ trình, giảng viên, đăng ký |

### ⚡ 2 Chế Độ Hoạt Động

| Chế độ | Mô tả |
|---|---|
| **AUTO** | AI tự động tạo website ngay lập tức với dữ liệu mặc định có sẵn |
| **INTERACTIVE** | AI hỏi từng bước để cá nhân hóa website theo yêu cầu của bạn |

---

## 🛠️ Công Nghệ Được Sử Dụng

Mỗi website được tạo ra bao gồm:

- **PHP** — Include files, data layer, helper functions
- **HTML5** — Semantic markup, cấu trúc chuẩn
- **TailwindCSS CDN** — Utility-first CSS (không cần build)
- **Vanilla JavaScript** — Tương tác, animation, countdown timer
- **Google Fonts** — Be Vietnam Pro, Playfair Display, Space Grotesk
- **Picsum Photos** — Ảnh placeholder trông như thật

---

## 🚀 Hướng Dẫn Cài Đặt & Sử Dụng

### Bước 1 — Tải về skill

```bash
git clone https://github.com/mrbit-dev/AI-agent-skill-auto-create-website.git
```

Hoặc download trực tiếp file: [`skills/create-website/skill.md`](./skills/create-website/skill.md)

---

### Bước 2 — Thêm vào AI Agent của bạn

#### Cách A: Antigravity IDE

1. Mở workspace Antigravity của bạn
2. Tạo thư mục `skills/` ở root project (nếu chưa có)
3. Copy thư mục `skills/create-website/` vào project:
   ```
   your-project/
   └── skills/
       └── create-website/
           └── skill.md   ← đặt vào đây
   ```
4. Antigravity tự động nhận diện skill trong thư mục `skills/`

> 💡 **Mẹo**: Bạn có thể đặt skills ở thư mục global để dùng cho mọi project. Kiểm tra cài đặt Antigravity để biết đường dẫn global skills.

#### Cách B: Claude Code (claude.ai/code)

1. Tạo thư mục `.claude/skills/` trong project
2. Copy `skill.md` vào đó:
   ```
   your-project/
   └── .claude/
       └── skills/
           └── create-website/
               └── skill.md
   ```
3. Hoặc đặt ở `~/.claude/skills/create-website/skill.md` để dùng toàn cục

#### Cách C: Bất kỳ Agent nào khác

Copy toàn bộ nội dung `skill.md` và paste vào system prompt hoặc knowledge base của agent.

---

### Bước 3 — Kích hoạt skill

Trong chat với AI, chỉ cần nói:

```
Dùng skill create-website
```

Hoặc tự nhiên hơn:

```
Tạo website cho tôi
Giúp tôi build website bán hàng
Dùng skill để tạo website nhà hàng
Tạo cho tôi một website portfolio
```

AI sẽ hỏi ngay:

```
🌐 Frontend Website Builder sẵn sàng!

Bước đầu tiên: Bạn muốn xây dựng loại website nào?

1️⃣  🛍️  Web bán hàng / Ecommerce
2️⃣  🏢  Web giới thiệu công ty / Corporate
3️⃣  🏠  Web bất động sản / Real Estate
4️⃣  📝  Web blog / Blog & Magazine
5️⃣  ✈️  Web booking du lịch / Travel & Booking
6️⃣  🍽️  Web nhà hàng / Restaurant
7️⃣  💼  Web portfolio / Personal Portfolio
8️⃣  🎓  Web giáo dục / Education & Course

Nhập số 1-8:
```

---

## 📋 Quy Trình Hoạt Động

```
Kích hoạt skill
      ↓
[BƯỚC 0] Chọn chủ đề website (1-8)
      ↓
[BƯỚC 1] Chọn chế độ: AUTO hay INTERACTIVE
      ↓
┌─────────────┐         ┌──────────────────────┐
│  AUTO MODE  │         │   INTERACTIVE MODE   │
│             │         │                      │
│ Tạo ngay    │         │ Hỏi: Tên website?    │
│ với default │         │ Hỏi: Màu sắc?        │
│ data        │         │ Hỏi: Nội dung thực?  │
│             │         │ Hỏi: Các trang cần?  │
└──────┬──────┘         └──────────┬───────────┘
       └──────────┬────────────────┘
                  ↓
         [EXECUTION PHASE]
         Tạo folder structure
         Tạo config.php + data
         Tạo header.php + footer.php
         Tạo tất cả pages
         Tạo custom.css
         Thêm JavaScript
                  ↓
         Báo cáo hoàn thành
         + Hướng dẫn chạy website
```

---

## 📁 Cấu Trúc Website Được Tạo Ra

Ví dụ với web bán hàng:

```
shopviet/
├── index.php              ← Trang chủ: hero banner, flash sale, sản phẩm
├── products.php           ← Danh sách sản phẩm + bộ lọc
├── product-detail.php     ← Chi tiết: gallery ảnh, đánh giá, giỏ hàng
├── cart.php               ← Giỏ hàng với tính tổng real-time
├── includes/
│   ├── config.php         ← Dữ liệu: sản phẩm, danh mục, banner
│   ├── functions.php      ← format_price(), render_stars()
│   ├── header.php         ← Navbar sticky với mega-menu
│   └── footer.php         ← Footer với icon thanh toán
└── assets/
    └── css/
        └── custom.css     ← Animation, hover card, scroll effect
```

---

## 🎨 Chất Lượng Thiết Kế

Mỗi website được tạo ra đều có:

- ✅ **Sticky header** với backdrop blur khi scroll
- ✅ **Responsive mobile-first** (375px, 768px, 1280px)
- ✅ **Scroll reveal animation** mượt mà (IntersectionObserver)
- ✅ **Card hover effect** (nhấc lên + bóng đổ)
- ✅ **Zoom ảnh khi hover**
- ✅ **Custom scrollbar** theo màu theme
- ✅ **Google Fonts** (Be Vietnam Pro — font tốt nhất cho tiếng Việt)
- ✅ **Tailwind config** với màu sắc theo theme
- ✅ **Skeleton loading** CSS
- ✅ **Mobile slide-out menu**
- ✅ **Tất cả text bằng tiếng Việt** tự nhiên

---

## 🖥️ Chạy Website Sau Khi Tạo

### Với Laragon (Windows — Khuyên dùng)

1. Đặt thư mục vừa được tạo vào `C:/laragon/www/`
2. Khởi động Laragon
3. Mở trình duyệt: `http://localhost/{ten-thu-muc}/`

### Với XAMPP

1. Đặt thư mục vào `C:/xampp/htdocs/`
2. Khởi động Apache
3. Mở: `http://localhost/{ten-thu-muc}/`

### Với PHP Built-in Server

```bash
cd ten-thu-muc-website
php -S localhost:8000
```
Mở: `http://localhost:8000`

---

## ❓ Câu Hỏi Thường Gặp

**Q: Skill này hoạt động với AI nào?**
> A: Hoạt động tốt nhất với **Antigravity IDE** và **Claude Code**. Cũng có thể dùng với bất kỳ AI agent nào hỗ trợ custom skill/system prompt.

**Q: Website tạo ra có dùng được thực tế không?**
> A: Có! Code PHP chạy được ngay. Bạn chỉ cần thay ảnh Picsum bằng ảnh thật và kết nối database nếu cần lưu dữ liệu.

**Q: Có cần cài Node.js hay build TailwindCSS không?**
> A: Không cần! TailwindCSS được load qua CDN, không cần build step nào.

**Q: Tôi muốn thêm loại website mới có được không?**
> A: Hoàn toàn được! Xem phần [Contributing](#-đóng-góp) bên dưới.

**Q: Skill có hỗ trợ tiếng Anh không?**
> A: Skill hiện tạo nội dung tiếng Việt. Bạn có thể yêu cầu AI điều chỉnh ngôn ngữ trong quá trình Interactive Mode.

---

## 🤝 Đóng Góp

Mọi đóng góp đều được chào đón!

- 🐛 **Báo lỗi** — Phát hiện vấn đề? Mở Issue
- 💡 **Thêm theme mới** — Muốn thêm loại website mới? Tạo PR
- 🌍 **Dịch thuật** — Giúp dịch skill sang ngôn ngữ khác
- ⭐ **Star repo** — Giúp người khác tìm thấy dự án

### Cách thêm Theme mới

1. Fork repository này
2. Chỉnh sửa `skills/create-website/skill.md`
3. Thêm theme của bạn theo format `## THEME N` có sẵn:
   - Bảng Auto Defaults
   - Danh sách Interactive Questions
   - Danh sách Pages
   - Danh sách Key Components
   - Block Design System
   - Data requirements
4. Tạo Pull Request

---

## 📄 License

MIT License — Tự do sử dụng, chỉnh sửa và phân phối.

---

## 👨‍💻 Tác Giả

Tạo bởi **mrbit-dev**

- GitHub: [@mrbit-dev](https://github.com/mrbit-dev)

---

<div align="center">

**Nếu skill này hữu ích với bạn, hãy ⭐ star repo để ủng hộ nhé!**

</div>
