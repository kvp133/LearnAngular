# Day 05 — Services & Dependency Injection

> **Mục tiêu**: Hiểu Service và Dependency Injection (DI), biết khi nào tách logic ra service, biết các scope của service.

---

## 1. Vì sao cần Service?

Đặt câu hỏi: Bạn có 3 component cùng cần đọc/ghi danh sách `users`. Sẽ làm sao?

❌ Cách dở: copy logic vào 3 nơi → khó bảo trì, dữ liệu không nhất quán.

✅ Cách Angular: viết 1 **Service** chứa logic + dữ liệu, các component dùng chung.

**Service** = một class JavaScript thường, nhưng được Angular quản lý vòng đời (singleton mặc định).

---

## 2. Tạo Service

```bash
ng g s services/user
```

Sinh ra file:

```ts
// user.service.ts
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'    // ⭐ singleton toàn app
})
export class UserService {
  private users = [
    { id: 1, name: 'An' },
    { id: 2, name: 'Bình' }
  ];

  getAll() { return this.users; }

  getById(id: number) {
    return this.users.find(u => u.id === id);
  }

  add(name: string) {
    const newUser = { id: Date.now(), name };
    this.users.push(newUser);
    return newUser;
  }

  delete(id: number) {
    this.users = this.users.filter(u => u.id !== id);
  }
}
```

> Decorator `@Injectable()` đánh dấu class có thể được **inject** vào nơi khác.

---

## 3. Dependency Injection (DI) — tiêm phụ thuộc

Thay vì:
```ts
class ProductListComponent {
  service = new UserService();   // ❌ tự tạo, khó test, khó share
}
```

Angular dùng DI - **tự động đưa instance vào constructor**:

```ts
import { Component, inject } from '@angular/core';
import { UserService } from '../services/user.service';

@Component({ ... })
export class UserListComponent {
  // Cách 1 - dùng constructor (kiểu cũ)
  constructor(private userService: UserService) {
    this.users = this.userService.getAll();
  }

  users: any[] = [];
}
```

Hoặc cú pháp mới hơn (Angular 14+):

```ts
@Component({ ... })
export class UserListComponent {
  // Cách 2 - dùng inject() (mới, gọn hơn)
  private userService = inject(UserService);
  users = this.userService.getAll();
}
```

> Khuyến nghị dùng `inject()` cho code mới - ngắn gọn và thuận tiện hơn cho composition.

---

## 4. Scope của service - `providedIn`

```ts
@Injectable({ providedIn: 'root' })       // singleton toàn ứng dụng (hay dùng)
@Injectable({ providedIn: 'any' })        // mỗi lazy module 1 instance
@Injectable({ providedIn: 'platform' })   // share giữa nhiều Angular app
```

Hoặc khai báo trong component để **mỗi instance component có 1 service riêng**:

```ts
@Component({
  selector: 'app-cart',
  providers: [CartService]    // mỗi <app-cart> có CartService riêng
})
```

> Mặc định 99% dùng `'root'`. Chỉ dùng `providers: [...]` khi thật sự muốn không share.

---

## 5. Service inject service khác

Service có thể nhận service khác qua constructor:

```ts
@Injectable({ providedIn: 'root' })
export class OrderService {
  private userService = inject(UserService);
  private logger = inject(LoggerService);

  createOrder(userId: number) {
    const user = this.userService.getById(userId);
    this.logger.log('Tạo order cho ' + user?.name);
    // ...
  }
}
```

---

## 6. Ví dụ thực tế: chia sẻ state giữa các component

```ts
// counter.service.ts
@Injectable({ providedIn: 'root' })
export class CounterService {
  private value = 0;
  get() { return this.value; }
  increment() { return ++this.value; }
  reset() { this.value = 0; }
}
```

```ts
// counter-a.component.ts
@Component({
  selector: 'app-counter-a',
  standalone: true,
  template: `
    <button (click)="tang()">A: +1</button>
    <p>A: {{ counter.get() }}</p>
  `
})
export class CounterAComponent {
  counter = inject(CounterService);
  tang() { this.counter.increment(); }
}
```

```ts
// counter-b.component.ts
@Component({
  selector: 'app-counter-b',
  standalone: true,
  template: `<p>B đọc: {{ counter.get() }}</p>`
})
export class CounterBComponent {
  counter = inject(CounterService);
}
```

Cả A và B chia sẻ **cùng 1 instance** CounterService → bấm A thì B cũng thấy.

> Nhưng có vấn đề: B chỉ cập nhật khi change detection chạy. Sẽ giải quyết bằng **BehaviorSubject** hoặc **Signal** ở Day 10.

---

## 7. Injection Token cho giá trị không phải class

Khi muốn inject **config string/number/object**, dùng `InjectionToken`:

```ts
// app.tokens.ts
import { InjectionToken } from '@angular/core';

export const API_URL = new InjectionToken<string>('API_URL');
```

```ts
// app.config.ts
import { API_URL } from './app.tokens';

export const appConfig: ApplicationConfig = {
  providers: [
    { provide: API_URL, useValue: 'https://api.example.com' }
  ]
};
```

```ts
// service nào đó
private apiUrl = inject(API_URL);
```

---

## 8. `useClass`, `useValue`, `useFactory`, `useExisting`

```ts
providers: [
  // 1. Class - mặc định
  UserService,

  // 2. Thay class này bằng class khác
  { provide: UserService, useClass: MockUserService },

  // 3. Cung cấp giá trị có sẵn
  { provide: API_URL, useValue: 'https://...' },

  // 4. Tạo bằng factory function (có thể inject dep khác)
  {
    provide: LoggerService,
    useFactory: (cfg: ConfigService) => new LoggerService(cfg.env),
    deps: [ConfigService]
  },

  // 5. Alias - dùng class A nhưng inject ra B
  { provide: AbstractLogger, useExisting: ConsoleLogger }
]
```

---

## 9. Khi nào tạo service vs để trong component?

| Đặt vào Service | Đặt trong Component |
|---|---|
| Logic gọi API | UI state tạm (mở/đóng menu) |
| Chia sẻ giữa nhiều component | Chỉ component đó dùng |
| Format/tính toán phức tạp | Xử lý event đơn giản |
| State cần persist khi điều hướng | State chỉ tồn tại khi component sống |

**Nguyên tắc**: Component chịu trách nhiệm UI, Service chịu trách nhiệm dữ liệu/logic.

---

## 10. Bài tập cuối ngày

Tạo app **Quản lý todo** đơn giản:

1. `TodoService` (`providedIn: 'root'`) gồm:
   - `getAll(): Todo[]`
   - `add(title: string): void`
   - `remove(id: number): void`
   - `toggle(id: number): void`
   - Lưu danh sách trong array nội bộ.

2. Component `TodoFormComponent`:
   - Có ô input + nút "Thêm" → gọi `service.add()`.

3. Component `TodoListComponent`:
   - Hiển thị `service.getAll()` bằng `@for`.
   - Click vào item → toggle done.
   - Có nút Xóa.

4. Component `TodoStatsComponent`:
   - Hiển thị: tổng số todo, số todo done.

**Đặt cả 3 component vào AppComponent**. Tất cả đều inject TodoService - thấy được data chia sẻ.

Mở rộng:
- Lưu vào localStorage trong service (`setItem` mỗi khi đổi, `getItem` khi khởi tạo).
- Tạo `LoggerService` ghi log mỗi action; inject vào `TodoService`.

## Tự kiểm tra

- [ ] Hiểu DI và `providedIn: 'root'`.
- [ ] Biết 2 cách inject: constructor và `inject()`.
- [ ] Tạo và share được service giữa nhiều component.
- [ ] Service inject được service khác.
- [ ] Biết `InjectionToken` và 4 cách `useXxx`.

---

⬅️ [Day 04](day04-directives-pipes.md) | ➡️ [Day 06 — Routing](day06-routing.md)
