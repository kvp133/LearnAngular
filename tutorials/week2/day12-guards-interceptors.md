# Day 12 — Guards, Interceptors & Lazy Loading

> **Mục tiêu**: Bảo vệ route bằng Guard, chặn HTTP request bằng Interceptor, tối ưu bundle bằng Lazy Loading.

---

## 1. Route Guard - chặn truy cập route

Vd: trang `/admin` chỉ cho user đã login truy cập.

### Guard hiện đại (function form, Angular 14+)

```ts
// guards/auth.guard.ts
import { CanActivateFn, Router } from '@angular/router';
import { inject } from '@angular/core';
import { AuthService } from '../services/auth.service';

export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (auth.isLoggedIn()) return true;

  // Lưu URL muốn vào để sau login redirect về
  router.navigate(['/login'], { queryParams: { redirect: state.url } });
  return false;
};
```

Áp dụng vào route:

```ts
{
  path: 'admin',
  canActivate: [authGuard],
  loadComponent: () => import('./admin/admin.component').then(m => m.AdminComponent)
}
```

### Các loại guard

| Guard | Trigger | Use case |
|---|---|---|
| `CanActivateFn` | Trước khi vào route | Auth check |
| `CanActivateChildFn` | Trước khi vào child route | Auth check toàn bộ section |
| `CanDeactivateFn` | Trước khi rời route | "Bạn có chắc muốn rời? Form chưa lưu" |
| `CanMatchFn` | Trước khi route được match (lazy) | Feature flag, không tải code |
| `ResolveFn` | Trước khi vào, đợi data | Preload data trước khi render |

### Ví dụ `CanDeactivate`

```ts
export interface CanLeave { canLeave(): boolean | Promise<boolean>; }

export const canLeaveGuard: CanDeactivateFn<CanLeave> = (component) => {
  return component.canLeave?.() ?? true;
};
```

```ts
// edit-form.component.ts
export class EditFormComponent implements CanLeave {
  formDirty = false;
  canLeave() {
    if (!this.formDirty) return true;
    return confirm('Form chưa lưu. Rời trang?');
  }
}
```

```ts
{ path: 'edit', component: EditFormComponent, canDeactivate: [canLeaveGuard] }
```

### Ví dụ `Resolve` - preload data

```ts
export const productResolver: ResolveFn<Product> = (route) => {
  const id = Number(route.paramMap.get('id'));
  return inject(ProductService).getById(id);
};
```

```ts
{
  path: 'products/:id',
  component: ProductDetailComponent,
  resolve: { product: productResolver }
}
```

```ts
// product-detail.component.ts
ngOnInit() {
  const product = this.route.snapshot.data['product'] as Product;
  // không phải gọi API ở đây nữa - resolver đã làm
}
```

---

## 2. HTTP Interceptor - chặn/sửa request response

Use case:
- Thêm `Authorization` header vào mọi request.
- Hiển thị loading global.
- Bắt lỗi 401 → redirect login.
- Log/trace request.

### Interceptor function (Angular 15+)

```ts
// interceptors/auth.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { AuthService } from '../services/auth.service';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).getToken();
  if (token) {
    req = req.clone({
      setHeaders: { Authorization: `Bearer ${token}` }
    });
  }
  return next(req);
};
```

Đăng ký trong `app.config.ts`:

```ts
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { authInterceptor } from './interceptors/auth.interceptor';

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(withInterceptors([authInterceptor]))
  ]
};
```

### Interceptor xử lý lỗi global

```ts
import { catchError, throwError } from 'rxjs';

export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const router = inject(Router);
  const toast = inject(ToastService);

  return next(req).pipe(
    catchError(err => {
      if (err.status === 401) {
        router.navigate(['/login']);
      } else if (err.status >= 500) {
        toast.show('Lỗi server, vui lòng thử lại');
      }
      return throwError(() => err);
    })
  );
};
```

### Interceptor loading indicator

```ts
export const loadingInterceptor: HttpInterceptorFn = (req, next) => {
  const loadingService = inject(LoadingService);
  loadingService.show();

  return next(req).pipe(
    finalize(() => loadingService.hide())
  );
};
```

```ts
// loading.service.ts
@Injectable({ providedIn: 'root' })
export class LoadingService {
  private count = signal(0);
  readonly isLoading = computed(() => this.count() > 0);

  show() { this.count.update(v => v + 1); }
  hide() { this.count.update(v => v - 1); }
}
```

### Thứ tự interceptor

Đăng ký nhiều, chạy theo thứ tự:

```ts
provideHttpClient(withInterceptors([
  loadingInterceptor,
  authInterceptor,
  errorInterceptor
]))
```

---

## 3. Lazy Loading - tải code khi cần

Đã thấy ở Day 06. Lý do dùng:
- Giảm bundle khởi động.
- Tải module nặng (admin, charts) chỉ khi user vào.

### Lazy load standalone component

```ts
{
  path: 'admin',
  loadComponent: () => import('./pages/admin/admin.component').then(m => m.AdminComponent)
}
```

### Lazy load 1 nhóm routes

```ts
{
  path: 'shop',
  loadChildren: () => import('./shop/shop.routes').then(m => m.SHOP_ROUTES)
}
```

```ts
// shop/shop.routes.ts
export const SHOP_ROUTES: Routes = [
  { path: '', component: ShopHomeComponent },
  { path: 'cart', component: CartComponent }
];
```

### Preload chiến lược (preload sau khi khởi động)

```ts
import { PreloadAllModules, withPreloading } from '@angular/router';

provideRouter(routes, withPreloading(PreloadAllModules))
```

- `PreloadAllModules`: preload tất cả lazy module sau khi app load xong.
- Tự viết strategy để preload có chọn lọc.

---

## 4. CanMatch - kết hợp lazy + permission

Khi user không có quyền vào `/admin`, ta **không cần tải code admin** xuống browser.

```ts
export const adminMatchGuard: CanMatchFn = () => {
  return inject(AuthService).isAdmin();
};

{
  path: 'admin',
  canMatch: [adminMatchGuard],
  loadComponent: () => import('./admin/admin.component').then(m => m.AdminComponent)
}
```

Khác `canActivate`: `canMatch` chạy trước cả khi tải lazy chunk.

---

## 5. Auth flow đầy đủ - ví dụ ngắn

```ts
// auth.service.ts
@Injectable({ providedIn: 'root' })
export class AuthService {
  private http = inject(HttpClient);
  private router = inject(Router);

  private _user = signal<User | null>(this.loadUser());
  readonly user = this._user.asReadonly();
  readonly isLoggedIn = computed(() => !!this._user());

  login(email: string, password: string) {
    return this.http.post<{user: User, token: string}>('/api/login', { email, password }).pipe(
      tap(res => {
        localStorage.setItem('token', res.token);
        localStorage.setItem('user', JSON.stringify(res.user));
        this._user.set(res.user);
      })
    );
  }

  logout() {
    localStorage.removeItem('token');
    localStorage.removeItem('user');
    this._user.set(null);
    this.router.navigate(['/login']);
  }

  getToken() { return localStorage.getItem('token'); }
  isAdmin() { return this._user()?.role === 'admin'; }

  private loadUser(): User | null {
    const raw = localStorage.getItem('user');
    return raw ? JSON.parse(raw) : null;
  }
}
```

---

## 6. Bài tập cuối ngày

Áp dụng vào app:

1. `AuthService` với login (fake), logout, lưu token localStorage.
2. `authGuard` cho route `/dashboard`, `/profile`.
3. `roleGuard` (canMatch) cho `/admin` (lazy load + chỉ admin được vào).
4. `canLeaveGuard` cho trang edit profile: hỏi confirm khi rời nếu form dirty.
5. `authInterceptor`: tự thêm `Authorization: Bearer ...`.
6. `errorInterceptor`: 401 → logout + redirect /login. 500+ → toast lỗi.
7. `loadingInterceptor` + 1 component spinner global.
8. Lazy load `/admin`, `/shop`. Bật `PreloadAllModules`.

Test:
- Vào `/dashboard` khi chưa login → bị đẩy về `/login`.
- Login → vào lại `/dashboard` được.
- Mở DevTools Network: thấy bundle `admin.js` chỉ tải khi click vào `/admin`.

## Tự kiểm tra

- [ ] Viết được `CanActivateFn`, `CanDeactivateFn`, `CanMatchFn`, `ResolveFn`.
- [ ] Đăng ký interceptor bằng `withInterceptors([...])`.
- [ ] Interceptor `req.clone({ setHeaders })` để thêm header.
- [ ] Lazy load component và routes.
- [ ] Hiểu `PreloadAllModules`.
- [ ] Phân biệt `canActivate` và `canMatch`.

---

⬅️ [Day 11](day11-lifecycle-change-detection.md) | ➡️ [Day 13 — Testing](day13-testing.md)
