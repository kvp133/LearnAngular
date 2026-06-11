# Day 09 — RxJS Operators nâng cao

> **Mục tiêu**: Nắm các operator quan trọng: `switchMap`, `mergeMap`, `concatMap`, `combineLatest`, `forkJoin`, `debounceTime`, `distinctUntilChanged`.

---

## 1. Higher-order mapping: `switchMap`, `mergeMap`, `concatMap`, `exhaustMap`

Khi bạn cần **gọi 1 Observable bên trong 1 Observable khác** (vd: lấy user xong gọi tiếp lấy đơn hàng của user), dùng các `*Map`.

```ts
import { switchMap, mergeMap, concatMap, exhaustMap } from 'rxjs/operators';

source$.pipe(
  switchMap(value => http.get(`/api/${value}`))
)
```

### So sánh nhanh

| Operator | Khi giá trị mới đến trong khi cái cũ chưa xong | Khi nào dùng |
|---|---|---|
| `switchMap` | **Hủy** cái cũ, dùng cái mới | Search box (cancel request cũ) |
| `mergeMap` | Chạy **song song** cả 2 | Upload nhiều file, không quan trọng thứ tự |
| `concatMap` | Đợi cái cũ xong rồi chạy cái mới | Cần thứ tự nghiêm ngặt |
| `exhaustMap` | **Bỏ qua** cái mới | Login button (tránh double-click) |

### Ví dụ `switchMap` - search có debounce

```ts
import { debounceTime, distinctUntilChanged, switchMap } from 'rxjs/operators';

// Reactive form: ô search
search = new FormControl('');

results$ = this.search.valueChanges.pipe(
  debounceTime(300),                                   // chờ user gõ xong
  distinctUntilChanged(),                              // không emit nếu giá trị trùng
  switchMap(q => q ? this.api.search(q!) : of([]))    // search hoặc trả rỗng
);
```

```html
<input [formControl]="search" placeholder="Tìm..." />
<ul>
  <li *ngFor="let r of results$ | async">{{ r.name }}</li>
</ul>
```

### Ví dụ `exhaustMap` - nút Login

```ts
loginClick$.pipe(
  exhaustMap(() => this.auth.login(form.value))
).subscribe(...)
```
Trong khi đang login, click nhiều lần cũng bị bỏ qua → tránh spam request.

---

## 2. Kết hợp nhiều Observable

### `combineLatest` - mỗi lần 1 trong các source emit → kết hợp giá trị mới nhất

```ts
import { combineLatest } from 'rxjs';

const user$    = this.userService.user$;
const orders$  = this.orderService.orders$;

combineLatest([user$, orders$]).subscribe(([user, orders]) => {
  console.log(user, orders);
});
```

> Cả 2 phải emit ít nhất 1 lần thì mới có output.

### `forkJoin` - đợi tất cả hoàn thành, rồi lấy giá trị cuối của mỗi cái

```ts
import { forkJoin } from 'rxjs';

forkJoin({
  user:    this.userService.getById(1),
  posts:   this.postService.getByUser(1),
  comments: this.commentService.getByUser(1)
}).subscribe(({ user, posts, comments }) => {
  // ...
});
```

> Như `Promise.all`. Phù hợp khi cần load nhiều API rồi mới render.

### `merge` - gộp các Observable, emit khi bất kỳ cái nào emit

```ts
import { merge, fromEvent } from 'rxjs';

const click$  = fromEvent(document, 'click');
const key$    = fromEvent(document, 'keydown');

merge(click$, key$).subscribe(e => console.log(e));
```

### `concat` - lần lượt: cái này xong mới đến cái kia

```ts
concat(this.http.put(...), this.http.put(...)).subscribe();
```

---

## 3. Time-based operators

### `debounceTime` - chờ ổn định

Đã thấy ở trên - delay trước khi emit để chờ user ngừng gõ.

### `throttleTime` - giới hạn tần suất

Vd: button click - chỉ chấp nhận 1 lần / 1 giây dù click 100 lần.

```ts
import { throttleTime } from 'rxjs/operators';

clicks$.pipe(throttleTime(1000)).subscribe(...);
```

### `delay`, `interval`, `timer`

```ts
import { interval, timer } from 'rxjs';

interval(1000).subscribe(n => console.log(n));   // 0, 1, 2, ... mỗi giây

timer(2000).subscribe(() => console.log('Sau 2s'));
timer(0, 5000).subscribe(n => console.log(n));  // 0 ngay, sau đó mỗi 5s
```

---

## 4. Filtering operators

| Operator | Tác dụng |
|---|---|
| `filter(fn)` | Giữ giá trị thỏa fn |
| `take(n)` | Lấy n giá trị đầu rồi complete |
| `first()` | Lấy giá trị đầu rồi complete |
| `last()` | Lấy giá trị cuối |
| `skip(n)` | Bỏ qua n giá trị đầu |
| `distinctUntilChanged()` | Bỏ qua nếu giá trị trùng giá trị trước |
| `takeUntil(notifier$)` | Lấy cho đến khi notifier emit |

### `takeUntil` - cách unsubscribe sạch

```ts
import { Subject } from 'rxjs';
import { takeUntil } from 'rxjs/operators';

export class XComponent implements OnDestroy {
  private destroy$ = new Subject<void>();

  ngOnInit() {
    this.service.data$.pipe(takeUntil(this.destroy$)).subscribe(...);
    this.service.other$.pipe(takeUntil(this.destroy$)).subscribe(...);
  }

  ngOnDestroy() {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

> Hoặc dùng `takeUntilDestroyed()` (Angular 16+, ngắn gọn hơn).

---

## 5. Error handling

### `catchError` + retry

```ts
import { catchError, retry, throwError } from 'rxjs';

this.http.get('/api/x').pipe(
  retry(3),                              // thử lại 3 lần
  catchError(err => {
    console.error(err);
    return throwError(() => new Error('Lỗi mạng'));
  })
)
```

### `retryWhen` (cũ) hoặc `retry({ delay, count })` (mới)

```ts
retry({ count: 3, delay: 1000 })   // 3 lần, mỗi lần cách 1s
```

---

## 6. Cold vs Hot Observable

- **Cold**: mỗi subscriber kích hoạt 1 producer riêng. Ví dụ: `http.get()` - mỗi subscribe → 1 request mới.
- **Hot**: producer chung. Ví dụ: `Subject`, `fromEvent('click')`.

```ts
const cold$ = this.http.get('/api/x');
cold$.subscribe(...);   // gọi API lần 1
cold$.subscribe(...);   // gọi API lần 2! (sai nếu không muốn)
```

Cách chuyển cold → hot (cache 1 request): `shareReplay`.

```ts
import { shareReplay } from 'rxjs/operators';

this.posts$ = this.http.get<Post[]>('/api/posts').pipe(
  shareReplay({ bufferSize: 1, refCount: true })
);
```

→ subscribe nhiều lần chỉ gọi API 1 lần.

---

## 7. Pattern hay dùng

### Auto-complete

```ts
results$ = this.input.valueChanges.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  filter(q => !!q && q.length >= 2),
  switchMap(q => this.api.search(q).pipe(
    catchError(() => of([]))
  ))
);
```

### Polling (gọi API liên tục mỗi N giây)

```ts
import { interval, switchMap } from 'rxjs';

this.status$ = interval(5000).pipe(
  switchMap(() => this.api.getStatus())
);
```

### Tải nhiều thứ song song rồi render

```ts
this.data$ = forkJoin({
  user: this.userService.getMe(),
  notifs: this.notifService.getAll()
});
```
```html
<div *ngIf="data$ | async as data">
  <h1>{{ data.user.name }}</h1>
  <p>{{ data.notifs.length }} notification</p>
</div>
```

> Cú pháp `as data` rất hữu ích để dùng nhiều lần mà không subscribe nhiều lần.

---

## 8. Tools

### `tap` debug

```ts
src$.pipe(
  tap(x => console.log('[1]', x)),
  map(x => x * 2),
  tap(x => console.log('[2]', x))
)
```

### Marble diagram - đọc trong RxJS docs

Khi học operator mới, vào https://rxjs.dev xem **marble diagram** để hiểu trực quan.

---

## 9. Bài tập cuối ngày

Tạo trang **GitHub User Search**:

- Input ô search → gọi API `https://api.github.com/users/{username}`.
- Yêu cầu:
  - Dùng `debounceTime(400)` + `distinctUntilChanged` + `switchMap` để chỉ gọi API khi user ngừng gõ và không lặp lại.
  - Khi user input empty → không gọi API, hiện rỗng.
  - `catchError` trả về `null` khi user không tồn tại; hiển thị "Không tìm thấy".
  - Hiển thị avatar, name, bio, số followers.
- Thêm: load song song repos của user (`/users/{u}/repos`) bằng `forkJoin` và hiển thị 5 repo top.
- Bật polling refresh thông tin mỗi 30 giây bằng `interval`.
- Dùng `shareReplay` để tránh request lại khi nhiều component subscribe.

## Tự kiểm tra

- [ ] Phân biệt `switchMap` / `mergeMap` / `concatMap` / `exhaustMap`.
- [ ] Dùng `combineLatest` và `forkJoin`.
- [ ] Pattern search box: `debounceTime` + `distinctUntilChanged` + `switchMap`.
- [ ] Bắt lỗi với `catchError`, retry.
- [ ] Hiểu Cold vs Hot, dùng `shareReplay` để cache.
- [ ] Unsubscribe sạch bằng `takeUntil` / `takeUntilDestroyed`.

---

⬅️ [Day 08](day08-http-rxjs.md) | ➡️ [Day 10 — State Management](day10-state-management.md)
