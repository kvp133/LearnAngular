# Day 03 — Data Binding & Event Binding

> **Mục tiêu**: Nắm 4 dạng binding của Angular, biết khi nào dùng cái nào.

---

## 1. Bốn dạng binding

| Loại | Cú pháp | Hướng dữ liệu | Ví dụ |
|---|---|---|---|
| Interpolation | `{{ value }}` | Class → Template | `{{ name }}` |
| Property binding | `[prop]="expr"` | Class → Template | `[src]="imgUrl"` |
| Event binding | `(event)="handler()"` | Template → Class | `(click)="onClick()"` |
| Two-way binding | `[(ngModel)]="value"` | Cả 2 chiều | `[(ngModel)]="name"` |

Nhớ nhanh: **dấu ngoặc vuông `[ ]` = data in**, **ngoặc tròn `( )` = event out**, **banana box `[( )]` = cả 2**.

---

## 2. Interpolation `{{ }}`

Đã học ở Day 2. Quy tắc:

```ts
title = "Học Angular";
count = 5;
user = { name: "An", age: 25 };
```
```html
<h1>{{ title }}</h1>
<p>Số: {{ count + 1 }}</p>
<p>Tên user: {{ user.name }}</p>
<p>{{ "Tổng: " + (count * 2) }}</p>
```

❌ Không được dùng:
- `{{ count = 10 }}` (gán giá trị)
- `{{ if (...) }}` (statement)
- `{{ new User() }}` (toán tử `new`)

---

## 3. Property Binding `[prop]`

Khác gì với attribute HTML thường? **Attribute là string, property là giá trị thật**.

```ts
imgUrl = "/assets/avatar.png";
isDisabled = true;
maxItems = 10;
user = { name: "An" };
```

```html
<!-- Property binding (đúng) -->
<img [src]="imgUrl" />
<button [disabled]="isDisabled">Click</button>
<input [maxLength]="maxItems" />

<!-- Sai: gán string literal -->
<img src="imgUrl" />   <!-- src = chuỗi "imgUrl" -->

<!-- Nếu muốn dùng string literal trong [ ], thêm '' -->
<img [src]="'/assets/logo.png'" />
```

### Bind vào attribute thật (vd `aria-*`, `colspan`)

Một số "attribute" không phải property của DOM (như `aria-label`, `colspan`). Dùng `attr.`:

```html
<td [attr.colspan]="2"></td>
<button [attr.aria-label]="label">×</button>
```

### Bind class & style

```ts
isActive = true;
color = 'red';
fontSize = 16;
classes = { active: true, disabled: false };
styles = { color: 'blue', 'font-size': '20px' };
```

```html
<!-- Bind 1 class -->
<div [class.active]="isActive">...</div>

<!-- Bind nhiều class qua object -->
<div [ngClass]="classes">...</div>

<!-- Bind 1 style -->
<p [style.color]="color">Hello</p>
<p [style.font-size.px]="fontSize">Hello</p>

<!-- Bind nhiều style qua object -->
<p [ngStyle]="styles">Hello</p>
```

---

## 4. Event Binding `(event)`

```ts
count = 0;

tang() { this.count++; }
xuLyClick(event: MouseEvent) {
  console.log('Click tại x =', event.clientX);
}
```

```html
<button (click)="tang()">+</button>
<p>Count: {{ count }}</p>

<button (click)="xuLyClick($event)">Lấy event object</button>
```

> `$event` là biến đặc biệt chứa **event object DOM**.

### Các event hay dùng

```html
<input (input)="onInput($event)" />
<input (keyup.enter)="onEnter()" />     <!-- modifier: enter, escape, ... -->
<form (submit)="save()"></form>
<div (mouseover)="hover = true" (mouseleave)="hover = false"></div>
```

### Lấy giá trị từ input

```html
<input #nameInput (input)="onChange(nameInput.value)" />
```

`#nameInput` là **template reference variable** - tham chiếu đến element. Bạn có thể truy cập `.value`, `.focus()`, etc.

Hoặc:

```html
<input (input)="onChange($event)" />
```
```ts
onChange(e: Event) {
  const target = e.target as HTMLInputElement;
  console.log(target.value);
}
```

---

## 5. Two-way binding `[( )]` với `ngModel`

`ngModel` là directive trong `FormsModule`. Phải import trước khi dùng.

```ts
// app.component.ts
import { FormsModule } from '@angular/forms';

@Component({
  standalone: true,
  imports: [FormsModule],   // ⭐
  template: `
    <input [(ngModel)]="name" />
    <p>Xin chào {{ name }}</p>
  `
})
export class AppComponent {
  name = '';
}
```

> Gõ vào input → `name` thay đổi → `<p>` cập nhật. Đó là two-way.

Two-way binding thực chất là **đường tắt** của:

```html
<input [value]="name" (input)="name = $event.target.value" />
```

---

## 6. Truyền dữ liệu giữa Component: `@Input` & `@Output`

### `@Input` — cha truyền xuống con

```ts
// child.component.ts
import { Component, Input } from '@angular/core';

@Component({
  selector: 'app-child',
  standalone: true,
  template: `<p>Xin chào {{ name }}, {{ age }} tuổi</p>`
})
export class ChildComponent {
  @Input() name = '';
  @Input() age = 0;
}
```

```html
<!-- parent.component.html -->
<app-child [name]="'An'" [age]="25"></app-child>
<app-child name="Bình" [age]="30"></app-child>     <!-- name string literal -->
```

### `@Output` — con báo ngược lên cha

```ts
// child.component.ts
import { Component, Output, EventEmitter } from '@angular/core';

@Component({
  selector: 'app-counter',
  standalone: true,
  template: `<button (click)="bam()">+</button>`
})
export class CounterComponent {
  @Output() tang = new EventEmitter<number>();
  count = 0;

  bam() {
    this.count++;
    this.tang.emit(this.count);    // gửi event ra ngoài
  }
}
```

```html
<!-- parent.component.html -->
<app-counter (tang)="onTang($event)"></app-counter>
<p>Cha nhận được: {{ giaTri }}</p>
```

```ts
// parent.component.ts
giaTri = 0;
onTang(n: number) { this.giaTri = n; }
```

### Signal-based input/output (Angular 17.3+, khuyến nghị 18+)

Angular đang chuyển sang **Signals**. Cú pháp ngắn hơn:

```ts
import { Component, input, output } from '@angular/core';

@Component({ ... })
export class ChildComponent {
  name = input<string>('');           // tương đương @Input
  age  = input.required<number>();    // bắt buộc truyền vào

  changed = output<number>();         // tương đương @Output

  bam() { this.changed.emit(42); }
}
```

Trong template dùng `name()` như gọi function:
```html
<p>{{ name() }} - {{ age() }}</p>
```

Sẽ học sâu hơn ở Day 11.

---

## 7. Template reference variable `#var`

Biến tham chiếu DOM element hoặc component:

```html
<input #ipt type="text" />
<button (click)="alert(ipt.value)">Hiển thị</button>

<!-- Tham chiếu component -->
<app-counter #c></app-counter>
<button (click)="c.bam()">Tăng từ ngoài</button>
```

---

## 8. Bài tập cuối ngày

Tạo component `temperature-converter`:

- 1 input nhập độ C (dùng `[(ngModel)]`).
- Hiển thị độ F tương ứng (`F = C * 9/5 + 32`).
- Khi độ C > 30 → background đỏ (dùng `[class.hot]`).
- Khi độ C < 10 → background xanh (`[class.cold]`).
- Nút "Reset" về 0 (event binding).
- Nút "+1" và "-1" để tăng/giảm.
- Component cha hiển thị: số lần người dùng reset (dùng `@Output`).

Yêu cầu:
- Phải dùng đủ 4 loại binding.
- Phải dùng `@Input` (vd: truyền tiêu đề từ cha).
- Phải dùng `@Output` (số lần reset).

## Tự kiểm tra

- [ ] Phân biệt 4 loại binding và cú pháp.
- [ ] Hiểu `$event` và cách lấy giá trị input.
- [ ] Import `FormsModule` để dùng `ngModel`.
- [ ] Dùng `@Input` truyền từ cha → con.
- [ ] Dùng `@Output` + `EventEmitter` để bắn event lên cha.
- [ ] Biết khi nào cần `[class.x]` vs `[ngClass]`.

---

⬅️ [Day 02](day02-components-templates.md) | ➡️ [Day 04 — Directives & Pipes](day04-directives-pipes.md)
