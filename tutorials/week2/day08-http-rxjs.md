# Day 08 — HttpClient & RxJS căn bản

> **Mục tiêu**: Gọi API REST bằng `HttpClient`, hiểu Observable, biết subscribe đúng cách.

---

## 1. Cài đặt `HttpClient`

Trong `app.config.ts`:

```ts
import { provideHttpClient } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideHttpClient(),     // ⭐
  ]
};
```

---

## 2. Gọi API cơ bản

```ts
// services/post.service.ts
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable } from 'rxjs';

export interface Post {
  id: number;
  title: string;
  body: string;
  userId: number;
}

@Injectable({ providedIn: 'root' })
export class PostService {
  private http = inject(HttpClient);
  private baseUrl = 'https://jsonplaceholder.typicode.com';

  getAll(): Observable<Post[]> {
    return this.http.get<Post[]>(`${this.baseUrl}/posts`);
  }

  getById(id: number): Observable<Post> {
    return this.http.get<Post>(`${this.baseUrl}/posts/${id}`);
  }

  create(post: Omit<Post, 'id'>): Observable<Post> {
    return this.http.post<Post>(`${this.baseUrl}/posts`, post);
  }

  update(id: number, post: Partial<Post>): Observable<Post> {
    return this.http.put<Post>(`${this.baseUrl}/posts/${id}`, post);
  }

  delete(id: number): Observable<void> {
    return this.http.delete<void>(`${this.baseUrl}/posts/${id}`);
  }
}
```

> `Observable` là một "stream" giá trị theo thời gian. Khác Promise (chỉ phát 1 lần), Observable có thể phát nhiều lần.

---

## 3. Dùng trong Component

```ts
// post-list.component.ts
@Component({
  selector: 'app-post-list',
  standalone: true,
  imports: [CommonModule],
  template: `
    <div *ngIf="loading">Loading...</div>
    <div *ngIf="error" class="error">{{ error }}</div>
    <ul>
      <li *ngFor="let p of posts">{{ p.id }} - {{ p.title }}</li>
    </ul>
  `
})
export class PostListComponent implements OnInit, OnDestroy {
  private service = inject(PostService);
  posts: Post[] = [];
  loading = false;
  error = '';
  private sub?: Subscription;

  ngOnInit() {
    this.loading = true;
    this.sub = this.service.getAll().subscribe({
      next:  data => this.posts = data,
      error: e    => this.error = 'Lỗi: ' + e.message,
      complete: () => this.loading = false
    });
  }

  ngOnDestroy() {
    this.sub?.unsubscribe();    // ⚠️ tránh memory leak
  }
}
```

---

## 4. `async` pipe — cách tốt hơn

Thay vì `subscribe`/`unsubscribe` tay, dùng `async` pipe để Angular tự lo:

```ts
@Component({
  template: `
    <ul>
      <li *ngFor="let p of (posts$ | async)">{{ p.title }}</li>
    </ul>
    <div *ngIf="(posts$ | async) === null">Loading...</div>
  `
})
export class PostListComponent {
  private service = inject(PostService);
  posts$ = this.service.getAll();
}
```

> Quy ước đặt tên biến Observable có dấu `$` ở cuối: `posts$`, `user$`.

**Ưu điểm `async`**: tự subscribe khi component init, tự unsubscribe khi destroy, không lo memory leak.

---

## 5. Query params & Headers

```ts
import { HttpParams, HttpHeaders } from '@angular/common/http';

getFiltered(page: number, size: number, q: string) {
  const params = new HttpParams()
    .set('page', page)
    .set('size', size)
    .set('q', q);

  const headers = new HttpHeaders({
    'X-Custom': 'value'
  });

  return this.http.get<Post[]>(this.baseUrl + '/posts', { params, headers });
}
```

Hoặc dạng object (ngắn hơn):

```ts
return this.http.get<Post[]>(this.baseUrl + '/posts', {
  params: { page, size, q }
});
```

---

## 6. Observable vs Promise

| | Promise | Observable |
|---|---|---|
| Phát giá trị | 1 lần | nhiều lần |
| Lazy | ❌ chạy ngay | ✅ chạy khi `subscribe` |
| Hủy | ❌ không | ✅ `unsubscribe()` |
| Operator | ít | nhiều (RxJS) |
| Đồng bộ | luôn async | có thể sync hoặc async |

```ts
const promise = fetch('/api/data');     // chạy luôn
const obs$ = this.http.get('/api/data'); // chưa chạy

obs$.subscribe(d => console.log(d));     // bây giờ mới chạy
```

> Vì lazy nên **không subscribe thì không có gì xảy ra**. Đây là lỗi hay gặp.

---

## 7. RxJS Operators căn bản

Operator = hàm biến đổi/lọc/kết hợp Observable. Dùng qua `.pipe(...)`.

### `map` - biến đổi từng giá trị

```ts
import { map } from 'rxjs/operators';

this.service.getAll().pipe(
  map(posts => posts.filter(p => p.userId === 1))
).subscribe(...)
```

### `filter`

```ts
import { filter } from 'rxjs/operators';

obs$.pipe(filter(x => x > 10)).subscribe(...);
```

### `tap` - side effect (log)

```ts
import { tap } from 'rxjs/operators';

this.service.getAll().pipe(
  tap(d => console.log('Trả về:', d)),
  map(d => d.slice(0, 5))
)
```

### `catchError` - bắt lỗi

```ts
import { catchError, of } from 'rxjs';

this.service.getAll().pipe(
  catchError(err => {
    console.error(err);
    return of([]);       // trả mảng rỗng khi lỗi
  })
)
```

### `finalize` - chạy cuối cùng (success/error đều chạy)

```ts
import { finalize } from 'rxjs/operators';

this.loading = true;
this.service.getAll().pipe(
  finalize(() => this.loading = false)
).subscribe(...)
```

---

## 8. Subject, BehaviorSubject, ReplaySubject

### Subject - vừa là Observable, vừa là Observer

```ts
import { Subject } from 'rxjs';

const sub = new Subject<number>();
sub.subscribe(x => console.log('A:', x));
sub.next(1);   // → A: 1
sub.next(2);   // → A: 2
```

### BehaviorSubject - lưu giá trị hiện tại, subscribe nhận luôn giá trị hiện tại

```ts
import { BehaviorSubject } from 'rxjs';

const counter = new BehaviorSubject(0);
counter.subscribe(x => console.log('A:', x));   // A: 0 (ngay lập tức)
counter.next(1);                                 // A: 1
counter.subscribe(x => console.log('B:', x));   // B: 1 (subscribe muộn vẫn nhận giá trị cuối)

console.log(counter.value);                      // 1 (lấy giá trị đồng bộ)
```

→ Đây là nền tảng của **state management nhẹ** (Day 10).

---

## 9. Lỗi hay gặp

### Quên subscribe

```ts
this.http.get('/api/x');     // ❌ không có chuyện gì xảy ra
this.http.get('/api/x').subscribe();  // ✅
```

### Subscribe lồng nhau (callback hell)

```ts
// ❌
this.userService.getMe().subscribe(user => {
  this.orderService.getByUser(user.id).subscribe(orders => {
    // ...
  });
});

// ✅ dùng switchMap (Day 9)
this.userService.getMe().pipe(
  switchMap(user => this.orderService.getByUser(user.id))
).subscribe(orders => ...);
```

### Không unsubscribe → memory leak

Component bị destroy nhưng subscription vẫn sống → leak. Cách tránh:
1. Dùng `async` pipe (tốt nhất).
2. Lưu Subscription và unsubscribe trong `ngOnDestroy`.
3. Dùng `takeUntilDestroyed()` (Angular 16+).

```ts
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

@Component({...})
export class XComponent {
  private service = inject(PostService);
  posts: Post[] = [];

  constructor() {
    this.service.getAll().pipe(takeUntilDestroyed()).subscribe(d => this.posts = d);
  }
}
```

---

## 10. Bài tập cuối ngày

Dùng API miễn phí `https://jsonplaceholder.typicode.com`:

1. Tạo `PostService` với `getAll`, `getById`, `create`, `delete`.
2. `PostListComponent`:
   - Hiển thị danh sách 100 posts.
   - Loading indicator khi gọi API.
   - Khi lỗi: hiển thị thông báo (dùng `catchError`).
   - Nút "Reload" để fetch lại.
   - Click 1 post → đi `/posts/:id`.
3. `PostDetailComponent`:
   - Lấy `id` từ URL.
   - Gọi `getById` hiển thị chi tiết.
4. Form tạo post mới: nhập title + body → gọi `create()` → log kết quả.
5. Dùng `async` pipe cho ít nhất 1 component.
6. Dùng `BehaviorSubject` để chia sẻ "post được chọn" giữa các component.

## Tự kiểm tra

- [ ] Provide `HttpClient` trong `app.config`.
- [ ] Gọi GET/POST/PUT/DELETE đúng cú pháp.
- [ ] Hiểu Observable lazy, phải subscribe mới chạy.
- [ ] Dùng `async` pipe.
- [ ] Dùng `map`, `filter`, `tap`, `catchError`, `finalize`.
- [ ] Phân biệt `Subject` vs `BehaviorSubject`.
- [ ] Biết 3 cách tránh memory leak.

---

⬅️ [Day 07](../week1/day07-forms.md) | ➡️ [Day 09 — RxJS Operators](day09-rxjs-operators.md)
