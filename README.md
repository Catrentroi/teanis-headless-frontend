# Teanis Technologies — Headless WordPress + Nuxt 4 Landing Page

Website giới thiệu doanh nghiệp và trang liên hệ cho **Teanis Technologies**, xây dựng theo kiến trúc **Headless WordPress (WPGraphQL + ACF Pro)** kết hợp **Nuxt 4 (Vue 3, Tailwind CSS, GSAP, Lenis)**.

---

## 1. Tech Stack

- **Frontend**: Nuxt 4 (`^4.6.4`), Vue 3, Tailwind CSS (`@nuxtjs/tailwindcss`), GSAP (`^3.15.1`), Lenis (`^1.3.28`), `@nuxt/image`, `@nuxt/icon`, `@nuxt/fonts` (Lexend), `@nuxtjs/sitemap`, `@nuxtjs/robots`.
- **Backend / CMS**: WordPress Headless với **WPGraphQL**, **ACF Pro**, **WPGraphQL for ACF**, **Yoast SEO**, **Add WPGraphQL SEO**.
- **API & Bảo mật (Nuxt Nitro)**:
  - `server/api/graphql.post.ts`: Proxy GraphQL chống CORS, chặn introspection (`__schema`, `__type`) và truy vấn `users`.
  - `server/api/media.get.ts`: Server-side image proxy tránh lỗi `NotSameOrigin`/CORS khi tải media từ CMS.
  - `server/api/contact.post.ts`: Lưu lead từ trang `/contact` vào WordPress REST API và gửi email thông báo qua SMTP (`nodemailer`).

---

## 2. Yêu cầu môi trường

- **Node.js**: `>= 20.x` (khuyên dùng LTS) và `npm`.
- **WordPress CMS**: Local by Flywheel (local: `http://headless-landing.local`) hoặc hosting Cloud (ví dụ Pantheon.io).

---

## 3. Setup Backend (WordPress)

1. **Cài & kích hoạt plugins**:
   - `WPGraphQL`
   - `Advanced Custom Fields Pro (ACF)`
   - `WPGraphQL for ACF`
   - `Yoast SEO` (`wordpress-seo`) & `Add WPGraphQL SEO`
2. **Đồng bộ cấu trúc ACF Pro**:
   - Đảm bảo đã có `mu-plugins/headless-config.php` và file JSON ACF (`group_about_page_fields.json`, UTF-8 không BOM).
   - Gọi URL sau để sync trường ACF vào database:
     ```text
     http://headless-landing.local/?sync_acf=secret123
     ```
3. **Đăng ký Menu cho Footer (nếu dùng theme blank / Block Theme)**:
   - Thêm đoạn sau vào `functions.php` của theme (hoặc `mu-plugins/headless-config.php`):
     ```php
     add_action('after_setup_theme', function () {
         add_theme_support('menus');
         register_nav_menus([
             'footer-company'  => 'Footer - Công ty',
             'footer-services' => 'Footer - Dịch vụ',
             'footer-social'   => 'Footer - Social',
         ]);
     });
     ```
   - Vào **WP-Admin → Appearance → Menus**, tạo 3 menu có slug lần lượt là `footer-company`, `footer-services`, `footer-social` (tick **Display location** tương ứng).
   - Với `footer-social`, thêm các Custom Links có tên/URL chứa `Facebook`, `LinkedIn`, `YouTube` để giao diện tự gắn đúng icon SVG.

---

## 4. Setup Frontend (Nuxt 4)

1. **Cài đặt dependencies**:
   ```bash
   npm install
   ```

2. **Cấu hình biến môi trường**:
   Copy file mẫu `.env.example` thành `.env.development` (cho môi trường dev) hoặc `.env` (cho production):
   ```bash
   cp .env.example .env.development
   ```
   Các biến quan trọng trong `.env.example`:
   - `SITE_URL`: URL frontend (`http://localhost:3000` ở local, `####` ở production).
   - `WP_DOMAIN`, `WP_GRAPHQL_URL`, `WP_API_URL`: Địa chỉ WordPress CMS.
   - `WP_HEADLESS_SECRET`: Secret key dùng để Nuxt Nitro xác thực server-to-server khi đẩy dữ liệu form `/contact` sang WordPress.
   - `CONTACT_RECEIVE_EMAIL`: Email **nhận** thông báo khi có khách gửi form liên hệ.
   - `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`: Tài khoản SMTP **gửi đi** (nếu dùng Gmail, tạo **App Password** 16 ký tự và điền viết liền không dấu cách vào `SMTP_PASS`).

3. **Chạy Development Server**:
   ```bash
   npm run dev
   ```
   Truy cập `http://localhost:3000`. *(Lưu ý: mỗi lần sửa file `.env*`, cần tắt và chạy lại `npm run dev` để Nuxt nạp lại biến môi trường).*

4. **Build & Preview Production**:
   ```bash
   npm run build
   npm run preview
   ```

---

## 5. Cấu trúc thư mục chính

```text
landing-nuxt/
├── app/
│   ├── assets/css/          # Global CSS & cursor rules (figma-tokens.css)
│   ├── components/
│   │   ├── layout/          # TheHeader.vue, TheFooter.vue
│   │   ├── sections/        # IntroOverlay & các section trang About/Home
│   │   └── ui/              # CustomCursor.vue, VideoModal.vue, InlineSvg.vue
│   ├── composables/         # useAboutPage.ts, usePageSeo.ts, useStoryMotion.ts, useWpApi.ts, useMediaProxy.ts
│   ├── layouts/             # default.vue
│   ├── pages/               # index.vue, about.vue, contact.vue
│   ├── plugins/             # gsap.client.ts (GSAP ScrollTrigger + Lenis)
│   ├── queries/             # aboutPage.ts (WPGraphQL queries)
│   └── utils/               # wpClean.ts (ACF data cleaner)
├── docs/
│   ├── PROJECT_CONTEXT.md   # Kiến trúc tổng thể & nhật ký công việc
│   └── DESIGN_PATTERNS.md   # Quy chuẩn code & GSAP SSR-safe
├── public/images/           # Hình ảnh & SVG minh họa đã tối ưu WebP
├── server/api/              # graphql.post.ts, media.get.ts, contact.post.ts
└── nuxt.config.ts
```

---

## 6. Tài liệu kỹ thuật liên quan

- Kiến trúc, schema ACF & work log: [docs/PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md)
- Quy chuẩn code & GSAP: [docs/DESIGN_PATTERNS.md](docs/DESIGN_PATTERNS.md)
