# Day 01 — TypeScript cấp tốc & cấu trúc dự án Angular

> **Mục tiêu hôm nay**: Hiểu TypeScript đủ dùng cho Angular, tạo được project Angular đầu tiên, đọc hiểu được cấu trúc thư mục.

---

## 1. Vì sao Angular bắt buộc dùng TypeScript?

JavaScript là ngôn ngữ **động** (dynamic typed) - rất linh hoạt nhưng dễ sinh bug khi project lớn lên:

```js
function tinhTong(a, b) { return a + b; }
tinhTong(2, "3");   // → "23" (sai mà không báo lỗi)
```

TypeScript là **JavaScript + hệ thống kiểu (type system)**. Khi compile, TS sẽ phát hiện lỗi ngay trong IDE:

```ts
function tinhTong(a: number, b: number): number { return a + b; }
tinhTong(2, "3"); // ❌ Báo lỗi ngay khi gõ
```

Angular framework **được viết bằng TypeScript** và bắt người dùng cũng phải dùng TS. Đó là lý do bạn phải nắm TS trước.

---

## 2. TypeScript đủ dùng cho Angular

### 2.1. Kiểu cơ bản

```ts
let ten: string = "An";
let tuoi: number = 25;
let daKetHon: boolean = false;
let diemSo: number[] = [9, 8, 7];
let mang2: Array<string> = ["a", "b"];   // cách khác
let batKy: any = "có thể là bất cứ gì";  // hạn chế dùng
let khongBietTruoc: unknown = 10;        // an toàn hơn `any`
let khongCoGiaTri: null = null;
let chuaGanGiaTri: undefined = undefined;
```

> **Quy tắc nhớ**: dùng `any` là tự bỏ TypeScript. Hãy thay bằng `unknown` rồi `as` về kiểu cụ thể sau.

### 2.2. Object & Interface

```ts
// Cách 1: type alias
type User = {
  id: number;
  name: string;
  email?: string;       // dấu ? = optional
};

// Cách 2: interface (Angular hay dùng cách này)
interface Product {
  readonly id: number;  // không cho sửa sau khi gán
  name: string;
  price: number;
}

const p: Product = { id: 1, name: "iPhone", price: 1000 };
// p.id = 2; ❌ readonly
```

### 2.3. Union & Literal types

```ts
let status: "loading" | "success" | "error" = "loading";
let id: string | number = 10;
```

### 2.4. Function

```ts
function chao(ten: string): string {
  return `Xin chào ${ten}`;
}

// Arrow function có kiểu
const cong = (a: number, b: number): number => a + b;

// Function nhận callback
function xuLy(data: number, cb: (x: number) => void): void {
  cb(data * 2);
}
```

### 2.5. Class (rất quan trọng vì Component là class)

```ts
class Animal {
  // access modifier: public (mặc định), private, protected
  private name: string;
  protected age: number;

  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }

  // shorthand: gán constructor params trực tiếp vào field
  // constructor(private name: string, protected age: number) {}

  sayHi(): void {
    console.log(`Tôi tên ${this.name}, ${this.age} tuổi`);
  }
}

class Dog extends Animal {
  bark() { console.log("Gâu gâu"); }
}

const d = new Dog("Tom", 3);
d.sayHi();
d.bark();
```

### 2.6. Generic (sẽ gặp ở `Observable<T>`, `EventEmitter<T>`)

```ts
function lay<T>(item: T): T { return item; }
lay<string>("hi");
lay<number>(10);

interface ApiResponse<T> {
  data: T;
  status: number;
}

const res: ApiResponse<User> = { data: { id: 1, name: "An" }, status: 200 };
```

### 2.7. Decorator (cú pháp `@`) — đặc trưng của Angular

```ts
@Component({ selector: 'app-hello' })
class HelloComponent { }
```

Decorator là **hàm "đánh dấu"** class/method/property để Angular biết phải xử lý đặc biệt. Bạn không cần viết decorator riêng, chỉ cần biết các decorator có sẵn của Angular: `@Component`, `@Injectable`, `@Input`, `@Output`, `@NgModule`, ...

---

## 3. Tạo project Angular đầu tiên

```bash
# Cú pháp
ng new ten-project

# Khuyến nghị các tham số
ng new my-first-app --routing --style=scss --strict --standalone
```

Hệ thống sẽ hỏi:
- `Which stylesheet format would you like to use?` → SCSS
- `Do you want to enable Server-Side Rendering (SSR)?` → No (chưa cần)

Cờ giải thích:
- `--routing`: tạo sẵn module routing.
- `--style=scss`: dùng SCSS thay vì CSS.
- `--strict`: bật strict mode TypeScript (nên).
- `--standalone`: dùng kiến trúc Standalone Components (mặc định từ Angular 17+).

Vào thư mục và chạy:

```bash
cd my-first-app
ng serve --open
# Mặc định mở http://localhost:4200
```

Lệnh `ng serve` bật **dev server** kèm hot-reload: sửa file là trình duyệt tự refresh.

---

## 4. Cấu trúc thư mục — đọc hiểu từng phần

```
my-first-app/
├── node_modules/         # thư viện đã cài, không sửa
├── src/
│   ├── app/              # ⭐ thư mục bạn làm việc nhiều nhất
│   │   ├── app.component.ts        # class component gốc
│   │   ├── app.component.html      # template HTML
│   │   ├── app.component.scss      # CSS riêng cho component
│   │   ├── app.component.spec.ts   # file test
│   │   ├── app.config.ts           # cấu hình app (provider, route, ...)
│   │   └── app.routes.ts           # định nghĩa route
│   ├── assets/           # ảnh, font, file tĩnh
│   ├── environments/     # cấu hình theo môi trường (dev/prod)
│   ├── index.html        # file HTML duy nhất (SPA)
│   ├── main.ts           # điểm khởi chạy ứng dụng
│   └── styles.scss       # CSS toàn cục
├── angular.json          # cấu hình Angular CLI
├── package.json          # dependencies & scripts
├── tsconfig.json         # cấu hình TypeScript
└── README.md
```

### File `main.ts` - điểm khởi chạy

```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app/app.component';
import { appConfig } from './app/app.config';

bootstrapApplication(AppComponent, appConfig)
  .catch(err => console.error(err));
```

Angular tìm `AppComponent`, render nó vào `index.html` (cụ thể là tag `<app-root>`).

### File `index.html`

```html
<body>
  <app-root></app-root>     <!-- ⭐ Angular sẽ chèn UI vào đây -->
</body>
```

### File `app.component.ts` (Angular 17+ standalone)

```ts
import { Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',           // tên tag dùng trong HTML
  standalone: true,               // không cần khai báo trong NgModule
  imports: [RouterOutlet],        // import directive/component khác
  templateUrl: './app.component.html',
  styleUrl: './app.component.scss'
})
export class AppComponent {
  title = 'my-first-app';
}
```

---

## 5. Hai mô hình kiến trúc: NgModule vs Standalone

Trước Angular 14: mọi component phải khai báo trong **NgModule**.

```ts
// Cũ
@NgModule({
  declarations: [AppComponent, HeaderComponent],
  imports: [BrowserModule, FormsModule],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

Từ Angular 17+: khuyến nghị **Standalone Components** - bỏ NgModule, mỗi component tự khai báo dependency:

```ts
// Mới
@Component({
  standalone: true,
  imports: [CommonModule, FormsModule],   // nhập thẳng vào component
  ...
})
export class HeaderComponent { }
```

> **Lời khuyên**: Học theo cách mới (standalone). Khi đi làm gặp dự án cũ dùng NgModule, đọc thêm sau cũng không khó.

---

## 6. Lệnh `ng` thường dùng (Angular CLI)

| Lệnh | Tác dụng |
|---|---|
| `ng new <name>` | Tạo project mới |
| `ng serve` | Chạy dev server |
| `ng build` | Build production vào `dist/` |
| `ng generate component <name>` (hoặc `ng g c`) | Tạo component |
| `ng g s <name>` | Tạo service |
| `ng g d <name>` | Tạo directive |
| `ng g p <name>` | Tạo pipe |
| `ng g m <name>` | Tạo module |
| `ng test` | Chạy unit test |
| `ng lint` | Kiểm tra code style |

Ví dụ:
```bash
ng g c components/header     # tạo HeaderComponent trong src/app/components/header
ng g s services/user         # tạo UserService trong src/app/services/user.service.ts
```

---

## 7. Bài tập cuối ngày

1. Cài Node 18+, cài `@angular/cli`.
2. Tạo project `learn-angular-day1` (`--routing --style=scss --standalone`).
3. Mở `app.component.html`, xóa hết code mẫu, thay bằng:
   ```html
   <h1>{{ title }}</h1>
   <p>Hôm nay tôi bắt đầu học Angular.</p>
   ```
4. Sửa `title` trong `app.component.ts` thành tên bạn, lưu file, xem trình duyệt tự reload.
5. Viết một file `practice.ts` tách rời, code lại tất cả ví dụ TS ở phần 2 (interface, class, generic). Chạy bằng:
   ```bash
   npx ts-node practice.ts
   ```

## Tự kiểm tra

- [ ] Hiểu vì sao Angular dùng TypeScript.
- [ ] Khai báo được biến với type, viết được interface và class.
- [ ] Tạo và chạy được project Angular.
- [ ] Biết file `main.ts`, `app.component.ts`, `index.html` làm gì.
- [ ] Phân biệt NgModule và Standalone.

---

➡️ Sang [Day 02 — Component & Template](day02-components-templates.md)
