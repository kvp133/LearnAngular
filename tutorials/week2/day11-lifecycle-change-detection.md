# Day 11 — Lifecycle Hooks & Change Detection

> **Mục tiêu**: Hiểu vòng đời component, các hook hay dùng, cơ chế Change Detection (CD), cách tối ưu bằng OnPush.

---

## 1. Lifecycle Hooks - Vòng đời component

Khi 1 component được render → cập nhật → bị xóa, Angular phát các hook để bạn móc logic vào.

```
   constructor
       ↓
   ngOnChanges        ← khi @Input thay đổi (gọi trước OnInit lần đầu)
       ↓
   ngOnInit           ← khởi tạo, gọi 1 lần
       ↓
   ngDoCheck          ← mỗi lần CD chạy (cẩn thận, tốn perf)
       ↓
   ngAfterContentInit/Checked    ← liên quan ng-content (projection)
       ↓
   ngAfterViewInit/Checked       ← view + child view đã render
       ↓
   ... lặp lại OnChanges / DoCheck / AfterViewChecked ...
       ↓
   ngOnDestroy        ← component bị hủy
```

### Hook hay dùng nhất

```ts
import { Component, OnInit, OnDestroy, OnChanges, SimpleChanges } from '@angular/core';

@Component({...})
export class XComponent implements OnInit, OnDestroy, OnChanges {
  @Input() id!: number;

  constructor() {
    // ❌ Không nên gọi API ở đây vì @Input chưa được gán
    console.log('1. constructor', this.id); // undefined
  }

  ngOnChanges(changes: SimpleChanges) {
    // Khi @Input đổi: load lại data
    if (changes['id']) {
      console.log('2. ngOnChanges', changes['id'].previousValue, '->', changes['id'].currentValue);
      this.load();
    }
  }

  ngOnInit() {
    // ✅ Tốt nhất: gọi API, init logic. Lúc này @Input đã có giá trị.
    console.log('3. ngOnInit', this.id);
  }

  ngOnDestroy() {
    // Cleanup: unsubscribe, clearInterval, ...
    console.log('Goodbye');
  }

  load() { /* gọi API ... */ }
}
```

### Khác biệt `constructor` vs `ngOnInit`

| | constructor | ngOnInit |
|---|---|---|
| Khi nào chạy | Khi `new` class | Sau khi `@Input` được gán |
| Truy cập `@Input` | undefined | OK |
| Nên làm gì | inject dep | gọi API, init logic |

---

## 2. ngOnDestroy - không thể bỏ qua

Bất kỳ subscription, setInterval, event listener tạo trong component đều phải cleanup ở đây.

```ts
ngOnDestroy() {
  this.sub?.unsubscribe();
  clearInterval(this.timerId);
  window.removeEventListener('scroll', this.onScroll);
}
```

Hoặc dùng `takeUntilDestroyed()` cho Observable (Angular 16+):

```ts
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

constructor() {
  this.service.data$.pipe(takeUntilDestroyed()).subscribe(...);
}
```

> `takeUntilDestroyed()` chỉ gọi được trong **injection context** (constructor, field initializer).

---

## 3. Change Detection (CD) - "Khi nào Angular cập nhật UI?"

Khái niệm: CD là quá trình Angular **kiểm tra các binding** và **cập nhật DOM**.

CD chạy khi:
1. Click chuột, gõ phím, sự kiện DOM.
2. `setTimeout`, `setInterval` hoàn thành.
3. Promise resolve, HTTP response trả về.
4. Bất kỳ async API nào (qua Zone.js).

Mỗi lần CD chạy, Angular **đi qua toàn bộ cây component** kiểm tra từng binding `{{ ... }}`, `[prop]`. Với app lớn, đây có thể chậm.

---

## 4. Tối ưu: `ChangeDetectionStrategy.OnPush`

Mặc định component dùng strategy `Default` - kiểm tra mỗi lần CD chạy.

`OnPush` bảo Angular: **"Chỉ kiểm tra component này khi có lý do rõ ràng"**:
- `@Input` thay đổi (reference khác, không phải mutate trong cùng object).
- Event trong template (click,...).
- `async` pipe emit giá trị mới.
- Gọi `cdRef.markForCheck()` thủ công.

```ts
import { Component, ChangeDetectionStrategy } from '@angular/core';

@Component({
  selector: 'app-product-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `...`
})
export class ProductCardComponent {
  @Input() product!: Product;
}
```

> Nếu bạn `this.product.name = 'X'` ở component cha, OnPush component sẽ **không** thấy thay đổi. Phải làm `this.product = { ...this.product, name: 'X' }` (immutable).

### Khi nào nên dùng OnPush?

- Component pure (chỉ render theo `@Input`).
- Component trong list lớn.
- Project lớn cần tối ưu.

→ Là **best practice** chung trong dự án Angular hiện đại.

---

## 5. Signals và Change Detection (Angular 17+)

Một trong các lý do Signal được giới thiệu: **CD chính xác hơn**. Khi 1 signal thay đổi, Angular chỉ cập nhật phần template dùng signal đó - không scan cả cây.

```ts
@Component({
  selector: 'app-counter',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <p>Count: {{ count() }}</p>
    <button (click)="inc()">+</button>
  `
})
export class CounterComponent {
  count = signal(0);
  inc() { this.count.update(v => v + 1); }
}
```

OnPush + Signal là combo hiệu năng cao của Angular hiện đại.

---

## 6. Khi cần can thiệp tay: ChangeDetectorRef

```ts
import { ChangeDetectorRef, inject } from '@angular/core';

@Component({...})
export class X {
  cdr = inject(ChangeDetectorRef);

  someCallback() {
    // Sau khi cập nhật data ngoài Angular zone, cần báo CD chạy
    this.cdr.markForCheck();    // (OnPush) đánh dấu để CD kiểm tra lần sau
    this.cdr.detectChanges();   // chạy CD ngay (cẩn thận)
    this.cdr.detach();          // ngắt khỏi CD tree (rất hiếm dùng)
  }
}
```

> 99% trường hợp bạn không cần can thiệp, để Angular tự lo.

---

## 7. Component vs View Children

### `@ViewChild` - truy cập child component / element trong template

```ts
import { ViewChild, ElementRef, AfterViewInit } from '@angular/core';

@Component({
  template: `
    <input #search />
    <app-child></app-child>
  `
})
export class X implements AfterViewInit {
  @ViewChild('search') searchInput!: ElementRef<HTMLInputElement>;
  @ViewChild(ChildComponent) child!: ChildComponent;

  ngAfterViewInit() {
    this.searchInput.nativeElement.focus();
    this.child.someMethod();
  }
}
```

> `ViewChild` chỉ có giá trị từ `ngAfterViewInit`. Trước đó nó là undefined.

### `@ViewChildren` - lấy nhiều

```ts
@ViewChildren(ChildComponent) children!: QueryList<ChildComponent>;
```

### Phiên bản signal (Angular 17.2+)

```ts
import { viewChild, viewChildren } from '@angular/core';

searchInput = viewChild<ElementRef<HTMLInputElement>>('search');
child = viewChild(ChildComponent);
children = viewChildren(ChildComponent);

ngAfterViewInit() {
  this.searchInput()?.nativeElement.focus();
}
```

---

## 8. Content Projection - `<ng-content>`

Truyền HTML từ cha vào component con (như `children` trong React/Vue).

```ts
// card.component.ts
@Component({
  selector: 'app-card',
  template: `
    <div class="card">
      <header><ng-content select="[card-title]"></ng-content></header>
      <main><ng-content></ng-content></main>
      <footer><ng-content select="[card-actions]"></ng-content></footer>
    </div>
  `
})
export class CardComponent {}
```

Dùng:
```html
<app-card>
  <h2 card-title>Tiêu đề</h2>
  <p>Nội dung chính được chèn vào main</p>
  <div card-actions><button>OK</button></div>
</app-card>
```

---

## 9. Lỗi `ExpressionChangedAfterItHasBeenCheckedError` - hay gặp

Lỗi này nghĩa: sau khi Angular kiểm tra template xong, có gì đó **đổi giá trị binding lần nữa** trong cùng 1 cycle.

Ví dụ thường gặp:
```ts
ngAfterViewInit() {
  this.title = 'Mới';   // ❌ đã render xong, giờ đổi → lỗi
}
```

Cách sửa:
- Di chuyển logic vào `ngOnInit` nếu được.
- Hoặc bọc trong `setTimeout` (lùi sang cycle sau).
- Hoặc dùng `cdr.detectChanges()` rồi mới đổi.

---

## 10. Bài tập cuối ngày

1. Tạo `LifecycleDemoComponent`:
   - Có `@Input() id!: number`.
   - Log mỗi hook khi chạy. Quan sát thứ tự.
   - Thử đổi `id` từ component cha → thấy `ngOnChanges` chạy, `ngOnInit` không.

2. Tạo `BigListComponent`:
   - Render danh sách 1000 item.
   - Phiên bản A: Default CD.
   - Phiên bản B: OnPush + `trackBy`.
   - Mở DevTools Performance đo thử khác biệt.

3. Tạo `ModalComponent` dùng `<ng-content>`:
   - Có vùng `header`, `body`, `footer` projection.
   - Có `@Input() open` + `@Output() close`.
   - Khi open thay đổi, hiện/ẩn modal.

4. Tạo `AutoFocusInputComponent` dùng `viewChild()` + `ngAfterViewInit` để focus input lúc render.

## Tự kiểm tra

- [ ] Thứ tự lifecycle: constructor → OnChanges → OnInit → ... → OnDestroy.
- [ ] Khác biệt `constructor` và `ngOnInit`.
- [ ] Cleanup trong `ngOnDestroy`.
- [ ] Hiểu CD và 3 lý do nó chạy.
- [ ] Dùng được `OnPush` và biết yêu cầu immutable.
- [ ] Truy cập `viewChild` / `@ViewChild`.
- [ ] Hiểu content projection với `<ng-content>`.
- [ ] Biết lỗi `ExpressionChangedAfterItHasBeenCheckedError`.

---

⬅️ [Day 10](day10-state-management.md) | ➡️ [Day 12 — Guards & Interceptors](day12-guards-interceptors.md)
