# Angular Cheatsheet

Tra cứu nhanh cú pháp hay quên.

## CLI

| Lệnh | Tác dụng |
|---|---|
| `ng new <app>` | Tạo project |
| `ng serve` | Dev server |
| `ng serve --port 4300` | Đổi port |
| `ng build` | Build production |
| `ng test` | Unit test |
| `ng g c name` | Generate component |
| `ng g s name` | Service |
| `ng g d name` | Directive |
| `ng g p name` | Pipe |
| `ng g g name` | Guard |
| `ng g interface name` | Interface |
| `ng update` | Cập nhật |
| `ng add @angular/material` | Cài Material |
| `ng g c name --skip-tests --inline-template --inline-style` | Component gọn |

## Template syntax

```html
<!-- Interpolation -->
{{ value }}
{{ value | json }}

<!-- Property binding -->
<img [src]="url" />
<button [disabled]="!ready">OK</button>

<!-- Event binding -->
<button (click)="onClick()">Click</button>
<input (keyup.enter)="submit()" />

<!-- Two-way -->
<input [(ngModel)]="name" />

<!-- Class / Style -->
<div [class.active]="isActive"></div>
<div [ngClass]="{ active: a, error: e }"></div>
<div [ngStyle]="{ color: 'red', 'font-size.px': 16 }"></div>

<!-- Structural (cũ) -->
<div *ngIf="cond; else other">Yes</div>
<ng-template #other>No</ng-template>

<div *ngFor="let x of list; let i = index; trackBy: trackFn">
  {{ i }}: {{ x }}
</div>

<!-- Structural (Angular 17+) -->
@if (cond) { ... } @else { ... }

@for (x of list; track x.id; let i = $index) {
  {{ i }}: {{ x.name }}
} @empty {
  <p>Empty</p>
}

@switch (status) {
  @case ('a') { ... }
  @case ('b') { ... }
  @default   { ... }
}

@defer (on viewport) {
  <expensive />
} @loading {
  loading...
}
```

## Component

```ts
@Component({
  selector: 'app-x',
  standalone: true,
  imports: [CommonModule, FormsModule],
  templateUrl: './x.component.html',
  styleUrl: './x.component.scss',
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class XComponent implements OnInit, OnDestroy {
  @Input() id!: number;
  @Output() changed = new EventEmitter<string>();

  // Signal-based (Angular 17.3+)
  id2 = input.required<number>();
  changed2 = output<string>();

  ngOnInit() { }
  ngOnDestroy() { }
}
```

## Service & DI

```ts
@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);
}

// Constructor-style
constructor(private http: HttpClient) {}
```

## Routing

```ts
export const routes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'users/:id', component: UserComponent },
  {
    path: 'admin',
    canActivate: [authGuard],
    loadComponent: () => import('./admin.component').then(m => m.AdminComponent)
  },
  { path: '**', component: NotFoundComponent }
];

// app.config.ts
providers: [provideRouter(routes)]
```

```html
<a routerLink="/users/1" routerLinkActive="active">Link</a>
<router-outlet></router-outlet>
```

```ts
// Navigate by code
this.router.navigate(['/users', id]);
this.router.navigateByUrl('/path?q=1');

// Read params
this.route.snapshot.paramMap.get('id');
this.route.paramMap.subscribe(p => ...);
this.route.queryParamMap.subscribe(qp => ...);
```

## Forms

### Reactive

```ts
form = this.fb.group({
  name: ['', [Validators.required, Validators.minLength(2)]],
  emails: this.fb.array([this.fb.control('')])
});

get name() { return this.form.controls.name; }
get emails() { return this.form.controls.emails as FormArray; }
addEmail() { this.emails.push(this.fb.control('')); }
```

```html
<form [formGroup]="form" (ngSubmit)="save()">
  <input formControlName="name" />
  <small *ngIf="name.invalid && name.touched">Lỗi</small>

  <div formArrayName="emails">
    <div *ngFor="let e of emails.controls; let i = index">
      <input [formControlName]="i" />
    </div>
  </div>

  <button [disabled]="form.invalid">Save</button>
</form>
```

### Template-driven

```html
<form #f="ngForm" (ngSubmit)="save(f)">
  <input name="name" [(ngModel)]="data.name" required #n="ngModel" />
  <small *ngIf="n.invalid && n.touched">required</small>
</form>
```

## HTTP

```ts
import { provideHttpClient, withInterceptors } from '@angular/common/http';

providers: [
  provideHttpClient(withInterceptors([authInterceptor]))
]

this.http.get<User[]>(url, { params: { page: 1 } });
this.http.post<User>(url, body);
this.http.put<User>(url, body);
this.http.delete<void>(url);
```

## RxJS - các operator hay dùng

```ts
import { map, filter, tap, catchError, switchMap, mergeMap, concatMap,
         exhaustMap, debounceTime, distinctUntilChanged, takeUntil,
         finalize, shareReplay } from 'rxjs/operators';
import { of, EMPTY, throwError, forkJoin, combineLatest, merge,
         BehaviorSubject, Subject, interval, timer } from 'rxjs';

source$.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(q => http.get('/api?q=' + q)),
  catchError(() => of([])),
  finalize(() => loading = false)
)
```

## Signal (Angular 17+)

```ts
import { signal, computed, effect } from '@angular/core';

const count = signal(0);
count();              // read
count.set(5);         // write
count.update(v => v + 1);

const doubled = computed(() => count() * 2);

effect(() => console.log('count:', count()));

// Interop với RxJS
import { toSignal, toObservable } from '@angular/core/rxjs-interop';
const users = toSignal(http.get<User[]>('/api'), { initialValue: [] });
```

## Guard / Interceptor

```ts
export const authGuard: CanActivateFn = (route, state) => {
  return inject(AuthService).isLoggedIn();
};

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).getToken();
  if (token) req = req.clone({ setHeaders: { Authorization: `Bearer ${token}` } });
  return next(req);
};
```

## Lifecycle

```
constructor → ngOnChanges → ngOnInit → ngDoCheck
            → ngAfterContentInit/Checked
            → ngAfterViewInit/Checked
            → ngOnDestroy
```

## Pipes built-in

```html
{{ date | date:'dd/MM/yyyy' }}
{{ price | currency:'VND':'symbol':'1.0-0' }}
{{ 0.5 | percent }}
{{ 1234.5 | number:'1.0-2' }}
{{ name | uppercase | slice:0:5 }}
{{ json | json }}
{{ obs$ | async }}
```

## Test

```ts
import { TestBed } from '@angular/core/testing';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';

beforeEach(() => {
  TestBed.configureTestingModule({
    providers: [provideHttpClient(), provideHttpClientTesting()]
  });
});

it('test http', () => {
  service.getAll().subscribe(d => expect(d).toEqual(fake));
  const req = httpMock.expectOne('/api/x');
  expect(req.request.method).toBe('GET');
  req.flush(fake);
});
```

## Đặt tên file

| Loại | Pattern |
|---|---|
| Component | `kebab.component.ts` |
| Service | `kebab.service.ts` |
| Pipe | `kebab.pipe.ts` |
| Directive | `kebab.directive.ts` |
| Guard | `kebab.guard.ts` |
| Interceptor | `kebab.interceptor.ts` |
| Model/Interface | `kebab.model.ts` hoặc `.ts` |
| Routes | `kebab.routes.ts` |
