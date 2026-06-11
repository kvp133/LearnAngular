# Day 13 — Testing cơ bản (Jasmine + Karma)

> **Mục tiêu**: Viết được unit test cho component, service, pipe. Hiểu TestBed, mock dependency.

---

## 1. Tổng quan testing trong Angular

Angular CLI sinh sẵn:
- **Jasmine**: framework viết test (`describe`, `it`, `expect`).
- **Karma**: chạy test trên browser thật.
- Mỗi component/service/pipe có file `*.spec.ts` cùng tên.

Chạy:
```bash
ng test                    # mở browser, chạy test, watch mode
ng test --watch=false      # chạy 1 lần (CI)
ng test --code-coverage    # sinh coverage report
```

> **Trong dự án mới**, nhiều team chuyển sang **Jest** (nhanh hơn, không cần browser). Vẫn cú pháp Jasmine-like.

---

## 2. Cú pháp Jasmine cơ bản

```ts
describe('Phép cộng', () => {
  it('1 + 1 = 2', () => {
    expect(1 + 1).toBe(2);
  });

  it('đúng giá trị', () => {
    expect({ a: 1 }).toEqual({ a: 1 });
    expect([1, 2]).toContain(2);
    expect(true).toBeTrue();
    expect(null).toBeNull();
    expect('').toBeFalsy();
    expect(() => { throw new Error(); }).toThrow();
  });

  // Hooks
  beforeEach(() => { /* chạy trước mỗi `it` */ });
  afterEach(() => { /* sau mỗi `it` */ });
  beforeAll(() => { /* trước cả block */ });
  afterAll(() => {});
});
```

Matchers hay dùng: `toBe`, `toEqual`, `toContain`, `toBeTrue`, `toBeFalse`, `toBeNull`, `toBeGreaterThan`, `toBeLessThan`, `toThrow`, `toHaveBeenCalled`, `toHaveBeenCalledWith`.

---

## 3. Test một Service đơn thuần

```ts
// counter.service.ts
@Injectable({ providedIn: 'root' })
export class CounterService {
  private count = 0;
  get() { return this.count; }
  increment() { this.count++; }
  reset() { this.count = 0; }
}
```

```ts
// counter.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { CounterService } from './counter.service';

describe('CounterService', () => {
  let service: CounterService;

  beforeEach(() => {
    TestBed.configureTestingModule({});       // setup DI cho test
    service = TestBed.inject(CounterService);
  });

  it('count khởi đầu = 0', () => {
    expect(service.get()).toBe(0);
  });

  it('increment tăng count', () => {
    service.increment();
    service.increment();
    expect(service.get()).toBe(2);
  });

  it('reset đưa về 0', () => {
    service.increment();
    service.reset();
    expect(service.get()).toBe(0);
  });
});
```

---

## 4. Test Service gọi HTTP với `HttpTestingController`

```ts
// post.service.ts
@Injectable({ providedIn: 'root' })
export class PostService {
  private http = inject(HttpClient);
  getAll() { return this.http.get<Post[]>('/api/posts'); }
}
```

```ts
// post.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { provideHttpClient } from '@angular/common/http';
import { PostService } from './post.service';

describe('PostService', () => {
  let service: PostService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideHttpClient(),
        provideHttpClientTesting()
      ]
    });
    service = TestBed.inject(PostService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => httpMock.verify());   // đảm bảo không có request thừa

  it('getAll gọi GET /api/posts và trả dữ liệu', () => {
    const fake: Post[] = [{ id: 1, title: 'A', body: 'b', userId: 1 }];

    service.getAll().subscribe(data => {
      expect(data).toEqual(fake);
    });

    const req = httpMock.expectOne('/api/posts');
    expect(req.request.method).toBe('GET');
    req.flush(fake);   // giả lập server trả về `fake`
  });
});
```

---

## 5. Test Component

```ts
// counter.component.ts
@Component({
  selector: 'app-counter',
  standalone: true,
  template: `
    <p data-testid="value">{{ count }}</p>
    <button data-testid="inc" (click)="inc()">+</button>
  `
})
export class CounterComponent {
  count = 0;
  inc() { this.count++; }
}
```

```ts
// counter.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { CounterComponent } from './counter.component';
import { By } from '@angular/platform-browser';

describe('CounterComponent', () => {
  let fixture: ComponentFixture<CounterComponent>;
  let component: CounterComponent;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [CounterComponent]      // standalone → import vào
    }).compileComponents();

    fixture = TestBed.createComponent(CounterComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();           // chạy CD lần đầu
  });

  it('mặc định count = 0 và hiển thị', () => {
    const p = fixture.debugElement.query(By.css('[data-testid=value]'));
    expect(p.nativeElement.textContent).toBe('0');
  });

  it('click button thì count + 1 và update UI', () => {
    const btn = fixture.debugElement.query(By.css('[data-testid=inc]'));
    btn.triggerEventHandler('click', null);
    fixture.detectChanges();

    expect(component.count).toBe(1);
    const p = fixture.debugElement.query(By.css('[data-testid=value]'));
    expect(p.nativeElement.textContent).toBe('1');
  });
});
```

> **Quy tắc**: nhớ gọi `fixture.detectChanges()` mỗi lần thay đổi state để CD chạy.

---

## 6. Test Pipe

```ts
// short-text.pipe.ts (đã viết Day 4)
```

```ts
import { ShortTextPipe } from './short-text.pipe';

describe('ShortTextPipe', () => {
  let pipe: ShortTextPipe;
  beforeEach(() => pipe = new ShortTextPipe());

  it('cắt khi dài hơn limit', () => {
    expect(pipe.transform('Hello world', 5)).toBe('Hello...');
  });

  it('không cắt khi ngắn hơn limit', () => {
    expect(pipe.transform('hi', 5)).toBe('hi');
  });

  it('chuỗi rỗng', () => {
    expect(pipe.transform('')).toBe('');
  });
});
```

Pipe không có DOM → test cực nhanh, không cần TestBed.

---

## 7. Mock dependency

Khi service A phụ thuộc service B, có thể mock B:

```ts
// notification.service.ts
@Injectable({ providedIn: 'root' })
export class NotificationService {
  constructor(private logger: LoggerService) {}
  notify(msg: string) {
    this.logger.log('notify:' + msg);
    return msg.toUpperCase();
  }
}
```

```ts
// notification.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { NotificationService } from './notification.service';
import { LoggerService } from './logger.service';

describe('NotificationService', () => {
  let service: NotificationService;
  let logger: jasmine.SpyObj<LoggerService>;

  beforeEach(() => {
    const loggerSpy = jasmine.createSpyObj<LoggerService>('LoggerService', ['log']);

    TestBed.configureTestingModule({
      providers: [
        NotificationService,
        { provide: LoggerService, useValue: loggerSpy }
      ]
    });

    service = TestBed.inject(NotificationService);
    logger = TestBed.inject(LoggerService) as jasmine.SpyObj<LoggerService>;
  });

  it('notify gọi logger.log và uppercase msg', () => {
    const r = service.notify('hi');
    expect(logger.log).toHaveBeenCalledWith('notify:hi');
    expect(r).toBe('HI');
  });
});
```

---

## 8. Test component có inject service

```ts
// user-list.component.ts
@Component({...})
export class UserListComponent {
  private service = inject(UserService);
  users = this.service.getAll();
}
```

```ts
beforeEach(async () => {
  const mockService = jasmine.createSpyObj<UserService>('UserService', ['getAll']);
  mockService.getAll.and.returnValue(of([{ id: 1, name: 'An' }]));

  await TestBed.configureTestingModule({
    imports: [UserListComponent],
    providers: [{ provide: UserService, useValue: mockService }]
  }).compileComponents();

  fixture = TestBed.createComponent(UserListComponent);
  fixture.detectChanges();
});
```

---

## 9. Test async code

```ts
import { fakeAsync, tick } from '@angular/core/testing';

it('debounce search', fakeAsync(() => {
  let result: string[] = [];
  component.search('an');
  tick(300);                        // tua thời gian 300ms
  expect(result).toEqual(['An']);
}));
```

Hoặc `waitForAsync`/`flush` cho timer khác.

---

## 10. Best practices

- Test theo "AAA": **Arrange** (setup), **Act** (thực hiện), **Assert** (kiểm tra).
- Mỗi `it` test 1 hành vi cụ thể; tên `it` mô tả rõ ràng.
- Dùng `data-testid` để query DOM thay vì class CSS (class có thể đổi).
- Đừng test framework: không cần test `*ngFor` chạy đúng.
- Test logic kinh doanh (service, validator) - đây là phần dễ bug nhất.
- Coverage không quan trọng bằng test đúng case.

---

## 11. Bài tập cuối ngày

Quay lại các bài bạn đã làm và viết test:

1. `CounterService` (Day 5): test increment, reset.
2. `ShortTextPipe` (Day 4): test edge cases.
3. `PostService` (Day 8): test `getAll`, `create` với `HttpTestingController`.
4. `TodoListComponent`: test render đúng số item, click toggle thì class đổi.
5. `noSpaces` validator: test trả null khi không có space, trả error khi có.
6. `CartStore` (Day 10): test add, remove, totalPrice.

Mở `ng test --code-coverage`, xem report ở `coverage/index.html`.

## Tự kiểm tra

- [ ] Hiểu `describe`, `it`, `expect`.
- [ ] Dùng `TestBed.configureTestingModule` và `TestBed.inject`.
- [ ] Test service HTTP với `HttpTestingController`.
- [ ] Test component: `ComponentFixture`, `detectChanges`, `By.css`.
- [ ] Mock service bằng `jasmine.createSpyObj` + `useValue`.
- [ ] Test async với `fakeAsync` + `tick`.

---

⬅️ [Day 12](day12-guards-interceptors.md) | ➡️ [Day 14 — Deploy & Best Practices](day14-deploy-best-practices.md)
