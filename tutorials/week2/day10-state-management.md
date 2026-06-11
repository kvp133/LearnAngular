# Day 10 — State Management (Service + BehaviorSubject / Signal)

> **Mục tiêu**: Quản lý state chia sẻ giữa nhiều component bằng kỹ thuật gọn nhẹ, không cần thư viện ngoài.

---

## 1. Vấn đề "state chia sẻ"

App có state: user đang đăng nhập, giỏ hàng, theme dark/light, danh sách todo,...

Component cha không phải lúc nào cũng share trực tiếp được với component "anh em" hoặc nằm sâu trong cây.

**Giải pháp 3 cấp**:
1. Nhỏ: dùng `@Input/@Output`.
2. Vừa: **Service + BehaviorSubject** hoặc **Signal**.
3. Lớn: NgRx, NgXS (khi state nhiều entity, nhiều side effect).

Bài này tập trung cấp 2.

---

## 2. Pattern Service + BehaviorSubject

```ts
// services/cart.service.ts
import { Injectable } from '@angular/core';
import { BehaviorSubject, Observable, map } from 'rxjs';

export interface CartItem { id: number; name: string; qty: number; price: number; }

@Injectable({ providedIn: 'root' })
export class CartService {
  private items$ = new BehaviorSubject<CartItem[]>([]);

  // Expose dưới dạng readonly Observable
  readonly items: Observable<CartItem[]> = this.items$.asObservable();

  // Selectors (derived state)
  readonly totalQty: Observable<number> = this.items.pipe(
    map(items => items.reduce((s, i) => s + i.qty, 0))
  );

  readonly totalPrice: Observable<number> = this.items.pipe(
    map(items => items.reduce((s, i) => s + i.qty * i.price, 0))
  );

  // Actions
  add(item: CartItem) {
    const cur = this.items$.value;
    const existed = cur.find(i => i.id === item.id);
    if (existed) {
      existed.qty += item.qty;
      this.items$.next([...cur]);
    } else {
      this.items$.next([...cur, item]);
    }
  }

  remove(id: number) {
    this.items$.next(this.items$.value.filter(i => i.id !== id));
  }

  clear() {
    this.items$.next([]);
  }

  // Truy cập đồng bộ (khi cần kiểm tra ngay)
  snapshot() {
    return this.items$.value;
  }
}
```

### Dùng trong component

```ts
@Component({
  standalone: true,
  imports: [CommonModule],
  template: `
    <div *ngFor="let i of (cart.items | async)">
      {{ i.name }} x {{ i.qty }} = {{ i.qty * i.price }}đ
      <button (click)="cart.remove(i.id)">×</button>
    </div>
    <p>Tổng: {{ cart.totalPrice | async }}đ</p>
    <p>Số lượng: {{ cart.totalQty | async }}</p>
  `
})
export class CartComponent {
  cart = inject(CartService);
}
```

---

## 3. Pattern hiện đại: Signals (Angular 17+)

Signal = giá trị reactive, đơn giản hơn Observable, dùng đồng bộ. **Đây là xu hướng mới của Angular**.

```ts
import { Injectable, computed, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class CartStore {
  // State
  private _items = signal<CartItem[]>([]);

  // Readonly accessor
  readonly items = this._items.asReadonly();

  // Computed - tự tính lại khi items đổi
  readonly totalQty   = computed(() => this._items().reduce((s, i) => s + i.qty, 0));
  readonly totalPrice = computed(() => this._items().reduce((s, i) => s + i.qty * i.price, 0));

  // Actions (mutators)
  add(item: CartItem) {
    this._items.update(items => {
      const idx = items.findIndex(i => i.id === item.id);
      if (idx >= 0) {
        const copy = [...items];
        copy[idx] = { ...copy[idx], qty: copy[idx].qty + item.qty };
        return copy;
      }
      return [...items, item];
    });
  }

  remove(id: number) {
    this._items.update(items => items.filter(i => i.id !== id));
  }

  clear() {
    this._items.set([]);
  }
}
```

### Dùng trong component

```ts
@Component({
  standalone: true,
  template: `
    @for (i of store.items(); track i.id) {
      <div>
        {{ i.name }} x {{ i.qty }} = {{ i.qty * i.price }}đ
        <button (click)="store.remove(i.id)">×</button>
      </div>
    }
    <p>Tổng: {{ store.totalPrice() }}đ</p>
    <p>Số lượng: {{ store.totalQty() }}</p>
  `
})
export class CartComponent {
  store = inject(CartStore);
}
```

> **Lưu ý**: gọi signal như function: `store.items()`. Không cần `async` pipe.

### Signal cơ bản

```ts
import { signal, computed, effect } from '@angular/core';

const count = signal(0);
console.log(count());           // 0 (đọc)
count.set(5);                   // gán
count.update(v => v + 1);       // update

const double = computed(() => count() * 2);
console.log(double());          // 12

// effect tự chạy khi signal thay đổi
effect(() => console.log('Count is', count()));
count.set(10);                  // → log "Count is 10"
```

---

## 4. Khi nào dùng Signal, khi nào dùng BehaviorSubject?

| Tiêu chí | Signal | BehaviorSubject |
|---|---|---|
| Đồng bộ (sync) | ✅ | ⚠️ phải dùng `.value` |
| Async stream (timer, HTTP, debounce) | ❌ phải convert | ✅ |
| Tích hợp template (`{{ x() }}`) | ✅ gọn | Cần `async` pipe |
| Hỗ trợ tools RxJS | hạn chế | full |
| Mức độ phổ biến trong dự án thực | đang lên | rất phổ biến |

**Khuyến nghị 2026**:
- State đơn giản (counter, theme, user info) → **Signal**.
- Stream phức tạp (search, polling, async) → **Observable**.
- Có thể kết hợp: `toSignal(observable$)` và `toObservable(signal)`.

```ts
import { toSignal, toObservable } from '@angular/core/rxjs-interop';

readonly users = toSignal(this.http.get<User[]>('/api/users'), { initialValue: [] });
```

---

## 5. Persist state vào localStorage

```ts
@Injectable({ providedIn: 'root' })
export class ThemeService {
  private storageKey = 'app_theme';
  private _theme = signal<'light' | 'dark'>(
    (localStorage.getItem(this.storageKey) as 'light' | 'dark') || 'light'
  );

  readonly theme = this._theme.asReadonly();

  constructor() {
    effect(() => {
      localStorage.setItem(this.storageKey, this._theme());
    });
  }

  toggle() {
    this._theme.update(t => t === 'light' ? 'dark' : 'light');
  }
}
```

---

## 6. Một số nguyên tắc thiết kế state

1. **Single source of truth**: state ở 1 nơi duy nhất (service).
2. **Immutable update**: tạo array/object mới thay vì mutate (`[...arr]`, `{...obj}`).
3. **State chỉ đổi qua "action"** của service - không cho component sửa trực tiếp.
4. **Derived state tính bằng computed/pipe**: vd `totalPrice` từ `items`.
5. **State nhỏ, dẹt**: hạn chế lồng nhiều cấp.

---

## 7. Khi nào cần NgRx/NgXS?

| Triệu chứng | Cần NgRx? |
|---|---|
| 1-2 service đủ chứa state | Không |
| State < 5 module | Không |
| Cần undo/redo, time-travel debug | Có |
| Side effect phức tạp (chained API, retry policy chung) | Có |
| Team lớn, cần convention chặt | Có |

> Học NgRx sau khi đã nắm chắc Signal/BehaviorSubject. Không cần học ngay.

---

## 8. Bài tập cuối ngày

Xây **CartStore** dùng **Signal**:
- State: `items: signal<CartItem[]>([])`.
- Computed: `totalQty`, `totalPrice`, `isEmpty`.
- Actions: `add`, `remove`, `updateQty(id, qty)`, `clear`.
- Persist vào localStorage qua `effect`.

UI gồm 3 component (cùng truy cập CartStore):
1. `ProductListComponent`: list 5 sản phẩm cứng, mỗi cái có nút "Add to cart".
2. `CartIconComponent`: hiển thị icon + số lượng (`totalQty`).
3. `CartPageComponent`: hiển thị bảng giỏ hàng, tổng tiền, các nút xóa/clear.

Thêm: làm song song phiên bản dùng **BehaviorSubject** để so sánh.

## Tự kiểm tra

- [ ] Hiểu pattern Service + BehaviorSubject.
- [ ] Hiểu Signal: `signal()`, `computed()`, `effect()`, `set/update`.
- [ ] Biết khi nào dùng Signal vs Observable.
- [ ] Persist state vào localStorage.
- [ ] Hiểu nguyên tắc immutable update, single source of truth.

---

⬅️ [Day 09](day09-rxjs-operators.md) | ➡️ [Day 11 — Lifecycle & Change Detection](day11-lifecycle-change-detection.md)
