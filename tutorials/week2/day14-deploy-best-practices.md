# Day 14 — Build, Deploy & Best Practices

> **Mục tiêu**: Build production, deploy lên Netlify/Vercel/GitHub Pages, nắm best practice triển khai dự án thực.

---

## 1. Build production

```bash
ng build
# Output: dist/<app-name>/browser/
```

Mặc định build production:
- Minify JS/CSS
- Tree-shake (loại code không dùng)
- AOT (ahead-of-time compile template)
- Source map tách riêng (tùy config)

```bash
ng build --configuration=development   # build dev
ng build --stats-json                  # sinh bundle stats
npx webpack-bundle-analyzer dist/.../stats.json   # phân tích bundle size
```

---

## 2. Environment configuration

Tạo file môi trường:

```
src/environments/
├── environment.ts          # dev
└── environment.prod.ts     # production
```

```ts
// environment.ts
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api'
};
```

```ts
// environment.prod.ts
export const environment = {
  production: true,
  apiUrl: 'https://api.myapp.com'
};
```

Khai báo trong `angular.json` → `configurations` → `fileReplacements`:

```json
"production": {
  "fileReplacements": [
    {
      "replace": "src/environments/environment.ts",
      "with":    "src/environments/environment.prod.ts"
    }
  ]
}
```

Sử dụng:
```ts
import { environment } from '../environments/environment';
this.http.get(environment.apiUrl + '/users');
```

---

## 3. Deploy

### A. Netlify (đơn giản nhất)

```bash
ng build
# Vào https://app.netlify.com/drop → kéo thả thư mục dist/<app>/browser
```

Hoặc kết nối GitHub: push → Netlify tự build:

`netlify.toml`:
```toml
[build]
  command = "ng build"
  publish = "dist/my-app/browser"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

> `redirects` quan trọng: khi user refresh `/about`, server fallback về `index.html` để Angular Router xử lý.

### B. Vercel

`vercel.json`:
```json
{
  "buildCommand": "ng build",
  "outputDirectory": "dist/my-app/browser",
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

`vercel` command line: `npx vercel deploy`.

### C. GitHub Pages

```bash
npm i -D angular-cli-ghpages
ng build --base-href "/repo-name/"
npx angular-cli-ghpages --dir=dist/my-app/browser
```

### D. Docker (Nginx)

```dockerfile
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist/my-app/browser /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
```

```nginx
# nginx.conf
server {
  listen 80;
  root /usr/share/nginx/html;
  index index.html;

  location / {
    try_files $uri $uri/ /index.html;   # SPA fallback
  }

  location ~* \.(js|css|png|jpg|svg)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
  }
}
```

```bash
docker build -t my-app .
docker run -p 8080:80 my-app
```

---

## 4. Best Practices tổng kết

### Cấu trúc thư mục

```
src/app/
├── core/                # service singleton (auth, http, logger)
│   ├── services/
│   ├── guards/
│   ├── interceptors/
│   └── models/
├── shared/              # component/pipe/directive dùng chung
│   ├── components/
│   ├── pipes/
│   └── directives/
├── features/            # mỗi tính năng lớn 1 folder
│   ├── auth/
│   ├── product/
│   └── order/
├── layouts/             # layout chung (main, admin)
├── pages/               # nếu nhỏ thì page thẳng (thay cho features)
└── app.config.ts
```

### Coding style

- **OnPush** mặc định cho mọi component có thể.
- **Standalone component**, không dùng NgModule cho code mới.
- **Inject hàm `inject()`** thay constructor inject.
- **Signal cho local state**, RxJS cho async stream.
- **Immutable update** state.
- **trackBy/track** cho mọi `*ngFor`/`@for`.
- **async pipe** thay vì subscribe tay.
- **Lazy load** route nặng.
- Tách logic API ra **Service**, component chỉ orchestration.
- Tên file kebab-case: `user-list.component.ts`.
- Component selector có prefix: `app-`, `feat-`.

### Performance

- `ChangeDetectionStrategy.OnPush`.
- Lazy load + preload chiến lược.
- Virtual scrolling cho list dài: `@angular/cdk/scrolling`.
- `trackBy` cho ngFor.
- `defer` block (Angular 17+) - tải part chậm khi cần:
  ```html
  @defer (on viewport) {
    <expensive-chart />
  } @loading {
    <p>Loading...</p>
  }
  ```
- Preload image quan trọng với `NgOptimizedImage`:
  ```html
  <img ngSrc="hero.jpg" width="800" height="400" priority />
  ```

### Bảo mật

- Đừng tin client: validate cả client + server.
- Token KHÔNG lưu vào localStorage nếu xử lý dữ liệu nhạy cảm (XSS có thể đọc). Tốt nhất dùng **cookie HttpOnly + SameSite**.
- Bật CSP header trên server.
- Tránh `[innerHTML]` với nội dung user.
- Angular tự escape `{{ }}` - chỉ rủi ro khi bạn dùng `DomSanitizer.bypassSecurityTrustHtml`.

### Quy ước Git

- Mỗi feature 1 branch: `feature/cart`, `fix/login-bug`.
- Commit message: `feat: thêm cart`, `fix: validate email rỗng`.
- PR nhỏ, dễ review.

---

## 5. Công cụ cần biết

| Tool | Mục đích |
|---|---|
| `ng update` | Nâng cấp Angular & dependencies |
| `ng lint` | Lint code |
| `ng test --watch=false --code-coverage` | Test + coverage |
| Prettier | Format code |
| ESLint | Phát hiện lỗi/style |
| Husky + lint-staged | Chặn commit code bẩn |
| Storybook | Catalog component UI |
| Cypress / Playwright | E2E test |

---

## 6. Lộ trình học tiếp sau 14 ngày

Bạn đã có nền vững. Bước tiếp:

1. **Mini project** đầy đủ (xem [mini-project/](../../mini-project/README.md)).
2. **NgRx** hoặc **NGXS** nếu dự án có state phức tạp.
3. **Angular Material** hoặc **PrimeNG** - UI library production.
4. **SSR với Angular Universal** - SEO + performance.
5. **PWA** (`ng add @angular/pwa`).
6. **Micro frontends** (Module Federation).
7. **Testing nâng cao**: E2E (Cypress), visual regression.

---

## 7. Bài tập cuối ngày

1. Build production project bất kỳ đã làm.
2. Deploy lên Netlify/Vercel (chọn 1).
3. Cấu hình `environment.prod.ts` với API URL thật.
4. Đo bundle size, áp dụng lazy load nếu chưa có.
5. Kiểm tra Lighthouse score (DevTools → Lighthouse) - mục tiêu Performance > 90.

## Tự kiểm tra

- [ ] Build production.
- [ ] Phân biệt `environment.ts` và `environment.prod.ts`.
- [ ] Deploy được lên 1 platform (Netlify/Vercel/GH Pages).
- [ ] Cấu hình SPA fallback (rewrite all → index.html).
- [ ] Biết các best practice: OnPush, standalone, signal, lazy load.
- [ ] Biết các bước tiếp theo nên học.

---

🎉 **CHÚC MỪNG**! Bạn đã hoàn thành 14 ngày học Angular.

Bây giờ làm Mini Project: [Task Manager App](../../mini-project/README.md).

⬅️ [Day 13](day13-testing.md) | 🏠 [Trang chủ](../../README.md)
