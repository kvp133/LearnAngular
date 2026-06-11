# Day 02 — Component & Template

> **Mục tiêu**: Hiểu Component là gì, tự tạo và lồng được component, viết template cơ bản.

---

## 1. Component là gì?

Component = **một mảnh giao diện độc lập** gồm 3 thứ:
1. **Class TypeScript** (`*.ts`) — chứa dữ liệu và logic.
2. **Template HTML** (`*.html`) — chứa giao diện.
3. **Style** (`*.scss`/`*.css`) — chứa CSS chỉ áp dụng cho component này.

Bạn có thể hình dung như một **Custom HTML Element**: viết một lần, dùng nhiều nơi.

```
┌─────── HeaderComponent ───────┐
│  <header>... navigation ...</header> │
└────────────────────────────────┘
┌─────── ProductListComponent ──┐
│  <ul>... danh sách SP ...</ul> │
└────────────────────────────────┘
┌─────── FooterComponent ───────┐
│  <footer>...</footer>         │
└────────────────────────────────┘
```

Trang web là **cây component** bắt đầu từ `AppComponent` (gốc).

---

## 2. Cấu trúc một component

```ts
// header.component.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-header',          // tag dùng trong HTML
  standalone: true,
  imports: [],                     // các component/directive cần import
  templateUrl: './header.component.html',
  styleUrl: './header.component.scss'
})
export class HeaderComponent {
  brand = 'My Shop';
  links = ['Home', 'Product', 'About'];
}
```

```html
<!-- header.component.html -->
<header>
  <h1>{{ brand }}</h1>
  <nav>
    <a *ngFor="let l of links">{{ l }}</a>
  </nav>
</header>
```

```scss
/* header.component.scss - CSS chỉ ảnh hưởng component này */
header { background: #222; color: #fff; padding: 12px; }
nav a   { margin-right: 10px; cursor: pointer; }
```

---

## 3. Tạo component bằng CLI

```bash
ng g c components/header
```

Tạo ra:
```
src/app/components/header/
├── header.component.ts
├── header.component.html
├── header.component.scss
└── header.component.spec.ts
```

CLI tự cập nhật `imports` nếu bạn dùng tham số đúng. Khi dùng standalone, cần **import HeaderComponent** vào component nào muốn dùng nó.

---

## 4. Dùng (nhúng) component vào component khác

```ts
// app.component.ts
import { Component } from '@angular/core';
import { HeaderComponent } from './components/header/header.component';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [HeaderComponent],   // ⭐ import vào đây
  template: `
    <app-header></app-header>
    <main>
      <h2>Nội dung</h2>
    </main>
  `,
  styles: [`main { padding: 16px; }`]
})
export class AppComponent { }
```

> Có 2 cách viết template/style:
> - `templateUrl` + `styleUrl` → file riêng.
> - `template` + `styles` → viết inline với backtick. Dùng cho component nhỏ.

---

## 5. Selector — 3 cách dùng

```ts
selector: 'app-header'              // <app-header>...</app-header>
selector: '[app-header]'            // <div app-header></div>
selector: '.app-header'             // <div class="app-header"></div>
```

Trong thực tế gần như chỉ dùng cách 1 (element selector).

---

## 6. View Encapsulation - CSS có "rò" ra ngoài không?

Angular đóng gói CSS theo component bằng cách thêm attribute đặc biệt:

```html
<!-- Đầu ra thực tế trong DevTools -->
<header _ngcontent-abc-123>...</header>
```

Trong file `header.component.scss`, `header { ... }` thực tế bị Angular biến thành `header[_ngcontent-abc-123] { ... }` → không ảnh hưởng component khác.

Có 3 chế độ:

```ts
import { ViewEncapsulation } from '@angular/core';

@Component({
  encapsulation: ViewEncapsulation.Emulated,  // mặc định
  // ViewEncapsulation.None      → CSS ảnh hưởng toàn app
  // ViewEncapsulation.ShadowDom → dùng Shadow DOM thật
})
```

> 99% các trường hợp dùng mặc định.

---

## 7. Template syntax cơ bản

### Interpolation `{{ }}` - in giá trị ra HTML

```ts
export class DemoComponent {
  ten = "An";
  tuoi = 25;
  capChao() { return "Xin chào " + this.ten; }
}
```
```html
<p>Tên: {{ ten }}</p>
<p>Năm sau: {{ tuoi + 1 }}</p>
<p>{{ capChao() }}</p>      <!-- gọi method được -->
<p>{{ ten.toUpperCase() }}</p>
```

> **Lưu ý**: bên trong `{{ }}` chỉ chấp nhận biểu thức (expression), không nhận statement (không có `if`, `for`, `=`).

### HTML escape - an toàn

Angular tự escape HTML, tránh XSS:

```ts
htmlContent = "<script>alert(1)</script>";
```
```html
<div>{{ htmlContent }}</div>     <!-- in ra ký tự, không thực thi -->
```

Muốn render HTML thật, dùng `[innerHTML]` (chỉ với nội dung tin cậy).

---

## 8. Comment trong template

```html
<!-- Đây là comment HTML bình thường, sẽ bị strip khỏi DOM cuối -->
<p>Hi</p>
```

---

## 9. Cấu trúc file `app.routes.ts`

Khi tạo project với `--routing`, bạn có:
```ts
// app.routes.ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  // { path: 'home', component: HomeComponent }
];
```

Trong `app.component.html` sẽ có:
```html
<router-outlet></router-outlet>
```

`<router-outlet>` là **chỗ để Angular chèn component theo URL hiện tại**. Sẽ học kỹ ở Day 06.

---

## 10. Bài tập cuối ngày

Yêu cầu: Tạo trang giới thiệu cá nhân gồm 3 component.

```bash
ng g c components/header
ng g c components/about
ng g c components/footer
```

1. `HeaderComponent`: hiển thị tên bạn, menu fake (Home/About/Contact).
2. `AboutComponent`: hiển thị một đoạn giới thiệu, 1 ảnh (đặt trong `src/assets/`), danh sách sở thích.
3. `FooterComponent`: copyright + năm hiện tại.

Trong `AppComponent`, nhúng cả 3:

```html
<app-header></app-header>
<app-about></app-about>
<app-footer></app-footer>
```

Yêu cầu:
- Mỗi component có CSS riêng, không bị "rò" sang nhau (thử đặt cùng class `.title` ở cả 2 file SCSS với màu khác - chứng minh CSS bị cô lập).
- Trong `FooterComponent`, dùng `{{ new Date().getFullYear() }}` ❌ (sai!) - bạn cần gán biến class trước rồi mới gọi:
  ```ts
  year = new Date().getFullYear();
  ```

## Tự kiểm tra

- [ ] Hiểu Component gồm 3 phần class/template/style.
- [ ] Tạo component bằng CLI và nhúng vào component cha.
- [ ] Phân biệt `template` inline và `templateUrl`.
- [ ] Hiểu View Encapsulation cô lập CSS theo component.
- [ ] Dùng được `{{ }}` để in giá trị từ class ra template.

---

⬅️ Quay lại [Day 01](day01-setup-typescript.md) | ➡️ [Day 03 — Data Binding](day03-data-binding.md)
