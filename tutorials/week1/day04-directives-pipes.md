# Day 04 — Directives & Pipes

> **Mục tiêu**: Sử dụng thành thạo directive có sẵn (`*ngIf`, `*ngFor`, `ngClass`, `ngStyle`), tự viết directive, dùng pipe và viết pipe tùy chỉnh.

---

## 1. Directive là gì?

Directive = **lệnh** gắn vào DOM element để **thay đổi** hành vi/giao diện của nó. Có 3 loại:

| Loại | Đặc điểm | Ví dụ |
|---|---|---|
| **Component** | Có template | `<app-header>` |
| **Structural** | Thêm/xóa element, có `*` | `*ngIf`, `*ngFor` |
| **Attribute** | Chỉnh thuộc tính/style element | `ngClass`, `ngStyle` |

> Component là **directive có template**. Cả 3 đều dùng `@Component` hoặc `@Directive`.

---

## 2. `*ngIf` — render có điều kiện

```ts
isLoggedIn = false;
user = { name: 'An' };
```

```html
<p *ngIf="isLoggedIn">Đã đăng nhập</p>
<p *ngIf="!isLoggedIn">Vui lòng đăng nhập</p>

<!-- if-else -->
<div *ngIf="isLoggedIn; else loginTpl">
  Xin chào {{ user.name }}
</div>
<ng-template #loginTpl>
  <p>Bạn chưa đăng nhập</p>
</ng-template>
```

> **Quan trọng**: `*ngIf="false"` sẽ **xóa hoàn toàn** element khỏi DOM (khác `[hidden]` chỉ ẩn bằng CSS).

### Cú pháp mới `@if` (Angular 17+, khuyến nghị)

```html
@if (isLoggedIn) {
  <p>Xin chào {{ user.name }}</p>
} @else {
  <p>Chưa đăng nhập</p>
}
```

Nhanh hơn, không cần import `CommonModule`. Khuyến khích dùng cú pháp mới.

---

## 3. `*ngFor` — lặp danh sách

```ts
products = [
  { id: 1, name: 'iPhone', price: 1000 },
  { id: 2, name: 'iPad',   price: 800 },
];
```

```html
<ul>
  <li *ngFor="let p of products; let i = index; let isFirst = first; let isLast = last">
    {{ i + 1 }}. {{ p.name }} - {{ p.price }}$
    <span *ngIf="isFirst">(đầu)</span>
    <span *ngIf="isLast">(cuối)</span>
  </li>
</ul>
```

Biến local có sẵn:
| Biến | Ý nghĩa |
|---|---|
| `index` | Vị trí (0-based) |
| `first` | Là phần tử đầu? |
| `last` | Là cuối? |
| `even`/`odd` | Vị trí chẵn/lẻ? |

### `trackBy` — tối ưu performance

Khi danh sách lớn, Angular render lại toàn bộ khi data thay đổi. `trackBy` giúp Angular biết item nào thay đổi:

```html
<li *ngFor="let p of products; trackBy: trackById">{{ p.name }}</li>
```
```ts
trackById(index: number, p: { id: number }) { return p.id; }
```

### Cú pháp mới `@for` (Angular 17+)

```html
@for (p of products; track p.id; let i = $index) {
  <li>{{ i + 1 }}. {{ p.name }}</li>
} @empty {
  <li>Không có sản phẩm</li>
}
```

Bắt buộc có `track` (bằng id hoặc `$index`).

---

## 4. `*ngSwitch` & `@switch`

```html
<div [ngSwitch]="role">
  <p *ngSwitchCase="'admin'">Admin</p>
  <p *ngSwitchCase="'user'">User</p>
  <p *ngSwitchDefault>Khách</p>
</div>
```

Cú pháp mới:
```html
@switch (role) {
  @case ('admin') { <p>Admin</p> }
  @case ('user')  { <p>User</p> }
  @default        { <p>Khách</p> }
}
```

---

## 5. `ngClass` & `ngStyle` (attribute directive)

```ts
isActive = true;
hasError = false;
fontSize = 18;
```

```html
<!-- ngClass: 3 cách -->
<div [ngClass]="'active disabled'"></div>          <!-- string -->
<div [ngClass]="['active', 'big']"></div>           <!-- array -->
<div [ngClass]="{ active: isActive, error: hasError }"></div>  <!-- object -->

<!-- ngStyle -->
<p [ngStyle]="{ 'font-size': fontSize + 'px', color: hasError ? 'red' : 'black' }">
  Hello
</p>
```

---

## 6. Tự viết Directive tùy chỉnh

```bash
ng g d directives/highlight
```

```ts
// highlight.directive.ts
import { Directive, ElementRef, HostListener, Input } from '@angular/core';

@Directive({
  selector: '[appHighlight]',     // dùng như attribute
  standalone: true
})
export class HighlightDirective {
  @Input('appHighlight') color = 'yellow';

  constructor(private el: ElementRef<HTMLElement>) { }

  @HostListener('mouseenter') onEnter() {
    this.el.nativeElement.style.background = this.color;
  }

  @HostListener('mouseleave') onLeave() {
    this.el.nativeElement.style.background = '';
  }
}
```

Dùng:
```ts
// component dùng nó
imports: [HighlightDirective],
template: `
  <p appHighlight>Di chuột vào tôi</p>
  <p [appHighlight]="'lightblue'">Tôi nền xanh khi hover</p>
`
```

> `ElementRef` cho phép truy cập DOM element. `HostListener` lắng nghe event của host element.

---

## 7. Pipe — biến đổi dữ liệu trong template

Cú pháp: `{{ value | pipeName : arg1 : arg2 }}`

### Pipe có sẵn (built-in)

```ts
ngay = new Date();
gia = 1500000;
ten = 'an nguyen';
mang = [3, 1, 2];
```

```html
<!-- Date -->
{{ ngay | date }}                            <!-- Jun 10, 2026 -->
{{ ngay | date:'dd/MM/yyyy' }}               <!-- 10/06/2026 -->
{{ ngay | date:'shortTime' }}                <!-- 9:30 PM -->

<!-- Currency / Number -->
{{ gia | currency:'VND' }}                   <!-- VND1,500,000.00 -->
{{ gia | currency:'VND':'symbol':'1.0-0' }}  <!-- VND1,500,000 -->
{{ 0.1234 | percent }}                       <!-- 12% -->
{{ 1234.567 | number:'1.0-2' }}              <!-- 1,234.57 -->

<!-- String -->
{{ ten | uppercase }}                        <!-- AN NGUYEN -->
{{ ten | titlecase }}                        <!-- An Nguyen -->

<!-- JSON (debug) -->
{{ { a: 1, b: 2 } | json }}

<!-- Slice -->
{{ ten | slice:0:2 }}                        <!-- "an" -->

<!-- Async pipe - unwrap Observable/Promise -->
{{ user$ | async | json }}
```

> **Tip**: `| async` cực kỳ quan trọng, học kỹ ở Day 8-9.

### Chain pipe

```html
{{ ngay | date:'fullDate' | uppercase }}
```

---

## 8. Tự viết Pipe tùy chỉnh

```bash
ng g p pipes/short-text
```

```ts
// short-text.pipe.ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'shortText', standalone: true })
export class ShortTextPipe implements PipeTransform {
  transform(value: string, limit = 20, suffix = '...'): string {
    if (!value) return '';
    return value.length > limit ? value.slice(0, limit) + suffix : value;
  }
}
```

Dùng:
```ts
imports: [ShortTextPipe],
template: `{{ 'Đây là chuỗi rất dài cần cắt' | shortText:10 }}`
// → "Đây là chu..."
```

### Pure vs Impure pipe

Mặc định pipe là **pure**: chỉ chạy lại khi input thay đổi. Pipe impure chạy lại mọi change detection cycle (tốn performance, hạn chế dùng):

```ts
@Pipe({ name: 'foo', pure: false })
```

---

## 9. Bảng so sánh nhanh

| Tình huống | Dùng gì |
|---|---|
| Hiển thị nếu | `*ngIf` / `@if` |
| Lặp danh sách | `*ngFor` / `@for` |
| Chọn 1 trong nhiều | `[ngSwitch]` / `@switch` |
| Đổi class theo điều kiện | `[class.x]` (1 class) hoặc `[ngClass]` (nhiều) |
| Format ngày, tiền, chuỗi | Pipe (`date`, `currency`, `uppercase`) |
| Unwrap Observable | Pipe `async` |

---

## 10. Bài tập cuối ngày

Tạo trang quản lý sinh viên:

```ts
students = [
  { id: 1, name: 'An', score: 8.5, gender: 'M' },
  { id: 2, name: 'Bình', score: 4.2, gender: 'F' },
  { id: 3, name: 'Cường', score: 6.0, gender: 'M' },
];
```

Yêu cầu:
- Hiển thị danh sách bằng `@for` + `track`.
- Sinh viên có điểm < 5 → row đỏ (`[class.fail]`).
- Sinh viên đầu tiên có badge "Lớp trưởng".
- Có ô input lọc theo tên (`[(ngModel)]`), tự cập nhật danh sách.
- Viết pipe `genderLabel` đổi `'M'` → `'Nam'`, `'F'` → `'Nữ'`.
- Viết directive `[appBigOnHover]` phóng to font-size 1.2x khi hover.
- Nút "Sắp xếp theo điểm" - dùng method trong class (KHÔNG nên viết pipe cho việc này vì pipe sort sẽ tốn perf).

## Tự kiểm tra

- [ ] Phân biệt 3 loại directive.
- [ ] Dùng được `*ngIf`, `*ngFor`, `*ngSwitch` (cú pháp cũ và `@`).
- [ ] Hiểu vì sao cần `trackBy` / `track`.
- [ ] Dùng được `[ngClass]` và `[ngStyle]`.
- [ ] Tự viết được attribute directive.
- [ ] Dùng được pipe built-in: `date`, `currency`, `uppercase`, `json`, `async`.
- [ ] Tự viết được pipe tùy chỉnh.

---

⬅️ [Day 03](day03-data-binding.md) | ➡️ [Day 05 — Services & DI](day05-services-di.md)
