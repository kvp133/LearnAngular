# Day 06 — Routing & Navigation

> **Mục tiêu**: Tạo SPA nhiều trang, điều hướng giữa các trang, truyền tham số qua URL.

---

## 1. Khái niệm SPA Routing

Trong SPA (Single Page Application), trình duyệt **không reload trang** khi đổi URL. Angular Router:

1. Lắng nghe sự thay đổi URL (`/home`, `/about`, `/users/5`).
2. Tìm component khớp trong config route.
3. Render component đó vào `<router-outlet>`.

---

## 2. Khai báo route

```ts
// app.routes.ts
import { Routes } from '@angular/router';
import { HomeComponent } from './pages/home/home.component';
import { AboutComponent } from './pages/about/about.component';
import { ProductsComponent } from './pages/products/products.component';
import { ProductDetailComponent } from './pages/product-detail/product-detail.component';
import { NotFoundComponent } from './pages/not-found/not-found.component';

export const routes: Routes = [
  { path: '',           component: HomeComponent },        // /
  { path: 'about',      component: AboutComponent },       // /about
  { path: 'products',   component: ProductsComponent },    // /products
  { path: 'products/:id', component: ProductDetailComponent }, // /products/5
  { path: 'home',       redirectTo: '/',  pathMatch: 'full' }, // chuyển hướng
  { path: '**',         component: NotFoundComponent }     // 404, đặt cuối
];
```

> `:id` là **route parameter**. `**` là wildcard, khớp mọi URL không khớp các route trên.

Trong `app.config.ts`:

```ts
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    // ...
  ]
};
```

Trong `app.component.html`:

```html
<nav>
  <a routerLink="/">Home</a>
  <a routerLink="/about">About</a>
  <a routerLink="/products">Products</a>
</nav>

<router-outlet></router-outlet>
```

---

## 3. `routerLink` & `routerLinkActive`

```html
<!-- Liên kết tĩnh -->
<a routerLink="/about">About</a>

<!-- Liên kết động (truyền array) -->
<a [routerLink]="['/products', product.id]">Xem</a>

<!-- Đánh dấu link đang active -->
<a routerLink="/" routerLinkActive="active" [routerLinkActiveOptions]="{exact: true}">Home</a>
<a routerLink="/about" routerLinkActive="active">About</a>
```

```scss
a.active { font-weight: bold; color: red; }
```

> `routerLinkActiveOptions = {exact: true}` cho route `/` vì `/` khớp với mọi URL bắt đầu bằng `/`.

---

## 4. Điều hướng bằng code

```ts
import { Router } from '@angular/router';

@Component({ ... })
export class LoginComponent {
  private router = inject(Router);

  login() {
    // ... xác thực ...
    this.router.navigate(['/dashboard']);                // → /dashboard
    this.router.navigate(['/products', 5]);              // → /products/5
    this.router.navigate(['/products'], { queryParams: { page: 2 } });
    this.router.navigateByUrl('/profile?tab=info');
  }
}
```

---

## 5. Đọc tham số URL

### Route parameter `:id`

```ts
// product-detail.component.ts
import { ActivatedRoute } from '@angular/router';

@Component({ ... })
export class ProductDetailComponent implements OnInit {
  private route = inject(ActivatedRoute);
  productId!: number;

  ngOnInit() {
    // Snapshot - chỉ lấy 1 lần
    this.productId = Number(this.route.snapshot.paramMap.get('id'));

    // Observable - cập nhật khi id thay đổi
    this.route.paramMap.subscribe(params => {
      this.productId = Number(params.get('id'));
      this.loadProduct();
    });
  }

  loadProduct() { /* ... */ }
}
```

> **Lưu ý**: khi điều hướng giữa `/products/1` → `/products/2`, Angular **tái sử dụng component**, không gọi lại `ngOnInit`. Vì vậy cần subscribe `paramMap` thay vì dùng snapshot.

### Query parameter `?page=2&size=10`

```ts
this.route.queryParamMap.subscribe(qp => {
  const page = Number(qp.get('page') ?? 1);
});
```

---

## 6. Child routes (route lồng)

Vd: `/admin/users`, `/admin/products`

```ts
{
  path: 'admin',
  component: AdminLayoutComponent,
  children: [
    { path: '', redirectTo: 'users', pathMatch: 'full' },
    { path: 'users', component: UsersComponent },
    { path: 'products', component: AdminProductsComponent },
  ]
}
```

Trong `AdminLayoutComponent`:

```html
<aside>
  <a routerLink="users">Users</a>
  <a routerLink="products">Products</a>
</aside>
<router-outlet></router-outlet>     <!-- chỗ chèn UsersComponent / AdminProductsComponent -->
```

> Có **2 router-outlet** trong app: 1 ở `app.component.html`, 1 ở `admin-layout`. Đó là cách layout lồng nhau.

---

## 7. Lazy Loading (tải lười) - tối ưu performance

Thay vì load tất cả module lúc khởi động:

```ts
// app.routes.ts
export const routes: Routes = [
  {
    path: 'admin',
    loadComponent: () =>
      import('./pages/admin/admin.component').then(m => m.AdminComponent)
  },
  {
    path: 'shop',
    loadChildren: () =>
      import('./pages/shop/shop.routes').then(m => m.SHOP_ROUTES)
  }
];
```

```ts
// pages/shop/shop.routes.ts
export const SHOP_ROUTES: Routes = [
  { path: '', component: ShopHomeComponent },
  { path: 'cart', component: CartComponent }
];
```

→ Khi user vào `/admin`, Angular mới tải code của AdminComponent. Trang khởi động nhẹ hơn.

---

## 8. Tổ chức folder hay dùng

```
src/app/
├── pages/                  # mỗi page là 1 component
│   ├── home/
│   ├── about/
│   ├── products/
│   └── product-detail/
├── components/             # component dùng chung (button, card)
├── services/
├── models/                 # interface, type
├── app.component.ts
├── app.config.ts
└── app.routes.ts
```

---

## 9. Phòng chống lỗi hay gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `Cannot match any routes` | Path sai hoặc thiếu route | Kiểm tra `path` chính xác |
| Click `<a routerLink>` reload trang | Quên `RouterLink` trong imports | Component standalone phải import `RouterLink`, `RouterLinkActive` từ `@angular/router` |
| `Component không update khi đổi id` | Dùng `snapshot` | Subscribe `paramMap` |
| 404 khi refresh `/about` trên server thật | Server không config rewrite | Cấu hình server trả `index.html` cho mọi route |

### Import cho standalone component dùng router

```ts
import { RouterOutlet, RouterLink, RouterLinkActive } from '@angular/router';

@Component({
  standalone: true,
  imports: [RouterOutlet, RouterLink, RouterLinkActive],
  ...
})
```

---

## 10. Bài tập cuối ngày

Tạo SPA gồm:

- `/` HomeComponent: header + giới thiệu.
- `/products` ProductsComponent: list 5 sản phẩm cứng. Click vào sản phẩm → đi `/products/:id`.
- `/products/:id` ProductDetailComponent: hiển thị thông tin sản phẩm theo id, có nút "Quay lại".
- `/about` AboutComponent.
- `/admin` lazy-load AdminComponent. AdminComponent có 2 child route:
  - `/admin/users`
  - `/admin/orders`
- `**` NotFoundComponent.

Thanh menu chung trong `AppComponent` có `routerLinkActive`.

Yêu cầu thêm:
- Trang `/products?category=phone` → đọc query param và lọc.
- Khi user đang ở `/products/5` và click "Sản phẩm khác" (cùng route khác id), component vẫn cập nhật.

## Tự kiểm tra

- [ ] Khai báo và provide route.
- [ ] Dùng `routerLink`, `routerLinkActive`.
- [ ] Đọc route param và query param đúng cách (subscribe, không chỉ snapshot).
- [ ] Tạo child route với layout chung.
- [ ] Lazy load 1 component và 1 module routes.
- [ ] Standalone component dùng router cần import `RouterOutlet`, `RouterLink`, `RouterLinkActive`.

---

⬅️ [Day 05](day05-services-di.md) | ➡️ [Day 07 — Forms](day07-forms.md)
