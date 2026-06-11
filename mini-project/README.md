# Mini Project — Task Manager App

> Ứng dụng quản lý công việc cá nhân, áp dụng tất cả kiến thức trong 14 ngày.

## Demo các tính năng

- Đăng ký / Đăng nhập (fake auth bằng localStorage).
- Trang Dashboard với thống kê.
- CRUD task: thêm/sửa/xoá/đánh dấu hoàn thành.
- Phân loại theo Project, gán deadline.
- Lọc, tìm kiếm, sắp xếp.
- Theme dark/light persist localStorage.
- Lazy loading routes.
- Validate form.
- Loading & error UX.
- Responsive.

## Stack

- Angular 17+ (standalone)
- TypeScript strict
- SCSS
- Reactive Forms
- Signals + Service for state
- Mock REST API: [`json-server`](https://github.com/typicode/json-server) (local) hoặc dùng `localStorage` thuần.

## Bước 1: Khởi tạo dự án

```bash
ng new task-manager --routing --style=scss --strict --standalone
cd task-manager
```

Cài extra:
```bash
npm i -D json-server concurrently
```

## Bước 2: Mock backend với json-server

Tạo `db.json` ở root:

```json
{
  "tasks": [],
  "projects": [
    { "id": 1, "name": "Work", "color": "#3b82f6" },
    { "id": 2, "name": "Personal", "color": "#10b981" }
  ],
  "users": [
    { "id": 1, "email": "test@gmail.com", "password": "123456", "name": "Test User" }
  ]
}
```

Thêm script vào `package.json`:
```json
"scripts": {
  "api": "json-server --watch db.json --port 3001",
  "start:dev": "concurrently \"npm run api\" \"ng serve\""
}
```

Chạy: `npm run start:dev` → app + API cùng lúc.

## Bước 3: Cấu trúc thư mục đề xuất

```
src/app/
├── core/
│   ├── services/
│   │   ├── auth.service.ts
│   │   ├── task.service.ts
│   │   └── project.service.ts
│   ├── guards/
│   │   └── auth.guard.ts
│   ├── interceptors/
│   │   ├── auth.interceptor.ts
│   │   └── error.interceptor.ts
│   ├── models/
│   │   ├── task.model.ts
│   │   ├── project.model.ts
│   │   └── user.model.ts
│   └── stores/
│       ├── task.store.ts
│       └── theme.store.ts
├── shared/
│   ├── components/
│   │   ├── header/
│   │   ├── empty-state/
│   │   ├── confirm-dialog/
│   │   └── loading-spinner/
│   ├── pipes/
│   │   └── time-ago.pipe.ts
│   └── directives/
│       └── auto-focus.directive.ts
├── features/
│   ├── auth/
│   │   ├── login/
│   │   └── register/
│   ├── dashboard/
│   ├── tasks/
│   │   ├── task-list/
│   │   ├── task-form/
│   │   └── task-detail/
│   └── projects/
├── layouts/
│   ├── auth-layout/
│   └── main-layout/
├── app.config.ts
├── app.routes.ts
└── app.component.ts
```

## Bước 4: Lộ trình build (đề xuất 3-4 ngày)

### Ngày 1: Setup & Auth
- Init project, structure folders.
- `AuthService` + `User` model.
- `LoginComponent`, `RegisterComponent` (Reactive Forms).
- `authGuard` cho route `/dashboard`.
- `authInterceptor`.
- `MainLayoutComponent` với header (avatar, logout) + `<router-outlet>`.
- `AuthLayoutComponent` không có header.

### Ngày 2: Task CRUD
- `Task` model: `id, title, description, status, priority, dueDate, projectId, createdAt`.
- `TaskService` gọi API: `getAll`, `getById`, `create`, `update`, `delete`.
- `TaskStore` (signal): cache + actions.
- `TaskListComponent`: hiển thị list, lọc, search.
- `TaskFormComponent`: tạo/sửa (modal hoặc trang riêng).
- `TaskDetailComponent`: xem chi tiết.

### Ngày 3: Projects, Dashboard, Polish
- `ProjectService`.
- `ProjectListComponent`: list projects, mỗi project click vào lọc task.
- `DashboardComponent`:
  - Số task hôm nay, tuần này.
  - % hoàn thành.
  - Task gần deadline.
- Theme toggle (dark/light) - dùng `ThemeStore`.
- Pipe `timeAgo`.
- Empty state cho list rỗng.
- Loading spinner global qua interceptor.

### Ngày 4: Test & Deploy
- Viết test cho `TaskStore`, `TaskService`, `LoginComponent`.
- Lazy load tất cả feature route.
- Bật OnPush mọi component.
- Build production, deploy Netlify.
- Đo Lighthouse, sửa các issue.

## Bước 5: Yêu cầu chi tiết từng chức năng

### 5.1. Auth

Login:
- Validate email + password (min 6).
- Click "Đăng nhập":
  - Tìm user trong `db.json` (`/users?email=...&password=...`).
  - Nếu khớp → lưu user vào localStorage, set state.
  - Sai → toast error.
- Khi đã login, vào `/login` → redirect `/dashboard`.

Register:
- Validate fullName, email, password, confirmPassword.
- POST `/users`.

Logout:
- Xoá localStorage, đẩy về `/login`.

### 5.2. Task List

UI:
- Bảng (web) / cards (mobile).
- Cột: checkbox done, title, project (chip màu), priority badge, dueDate, actions (sửa/xoá).
- Search box (debounce 300ms, switchMap).
- Filter:
  - Status: All / Active / Done.
  - Project: All / từng project.
  - Priority: All / Low / Med / High.
- Sort: tạo mới nhất, deadline gần nhất, priority cao.

State:
- `tasks` signal trong store.
- Computed: `filteredTasks` dựa vào filter signals.

### 5.3. Task Form (Reactive)

Fields:
- `title` (required, max 100).
- `description` (max 500).
- `status` (select: todo/doing/done).
- `priority` (select: low/medium/high).
- `dueDate` (date picker, optional, ≥ hôm nay).
- `projectId` (select từ ProjectService).

Submit:
- Tạo mới hoặc update.
- Success → toast, đóng modal, refresh list.

### 5.4. Dashboard

Cards:
- Tổng task / Đã làm / % hoàn thành (signal computed).
- Số task quá hạn (dueDate < today, status != done).
- Task hôm nay (dueDate = today).

Section:
- 5 task gần deadline nhất.
- Tiến độ theo project (progress bar mỗi project).

### 5.5. Theme

```ts
@Injectable({ providedIn: 'root' })
export class ThemeStore {
  private key = 'theme';
  private _theme = signal<'light' | 'dark'>(
    (localStorage.getItem(this.key) as any) || 'light'
  );
  readonly theme = this._theme.asReadonly();

  constructor() {
    effect(() => {
      document.documentElement.setAttribute('data-theme', this._theme());
      localStorage.setItem(this.key, this._theme());
    });
  }

  toggle() {
    this._theme.update(t => t === 'light' ? 'dark' : 'light');
  }
}
```

```scss
:root[data-theme="light"] {
  --bg: #ffffff;
  --text: #111111;
  --primary: #3b82f6;
}
:root[data-theme="dark"] {
  --bg: #111111;
  --text: #f5f5f5;
  --primary: #60a5fa;
}
body { background: var(--bg); color: var(--text); }
```

## Bước 6: Đánh giá hoàn thành

Coi như xong khi:
- [ ] Có thể đăng ký, đăng nhập, đăng xuất.
- [ ] CRUD đầy đủ task.
- [ ] Form validate ổn, có error message rõ ràng.
- [ ] Search + filter chạy mượt (debounce).
- [ ] Dark/light theme persist.
- [ ] Responsive trên mobile (Chrome DevTools, kiểm 360px).
- [ ] Không có lỗi console trong production build.
- [ ] Lazy load chạy đúng (DevTools Network tab thấy chunk tải khi cần).
- [ ] Lighthouse Performance ≥ 85.
- [ ] Đã viết ít nhất 5 unit test (1 service + 1 component + 1 pipe + 1 store + 1 validator).
- [ ] Deploy thành công + share link cho bạn bè.

## Mở rộng (optional)

- Drag & drop reorder task (Angular CDK).
- Calendar view (Angular Material Datepicker hoặc FullCalendar).
- Notification trong app khi task gần deadline (`@angular/service-worker`).
- Export task ra CSV/PDF.
- Multi-user collaboration (cần backend thật).
- I18n (`@angular/localize`).

---

Sau khi xong, viết lại bằng tay 1 lần nữa từ đầu (không nhìn) - cách học sâu nhất.

Chúc bạn hoàn thành! 🚀
