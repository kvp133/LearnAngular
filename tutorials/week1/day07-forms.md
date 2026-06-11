# Day 07 — Forms: Template-driven & Reactive

> **Mục tiêu**: Xây dựng form, validate, hiển thị lỗi, hiểu khi nào dùng Template-driven vs Reactive Forms.

---

## 1. Tổng quan 2 loại form

| | Template-driven | Reactive |
|---|---|---|
| Import | `FormsModule` | `ReactiveFormsModule` |
| Logic nằm ở | Template (HTML) | Class (TS) |
| Phù hợp | Form đơn giản (login) | Form phức tạp, validate động |
| Test | Khó hơn | Dễ |

> **Trong dự án thật, Reactive Forms được dùng nhiều hơn** vì kiểm soát tốt, dễ test.

---

## 2. Template-driven Forms

```ts
// login.component.ts
import { FormsModule } from '@angular/forms';

@Component({
  standalone: true,
  imports: [FormsModule],
  template: `
    <form #f="ngForm" (ngSubmit)="login(f)">
      <input name="email" [(ngModel)]="data.email" required email />
      <input name="password" type="password" [(ngModel)]="data.password" required minlength="6" />
      <button [disabled]="f.invalid">Login</button>
    </form>
  `
})
export class LoginComponent {
  data = { email: '', password: '' };
  login(f: NgForm) {
    if (f.valid) console.log(this.data);
  }
}
```

### Hiển thị lỗi

```html
<form #f="ngForm">
  <input name="email" [(ngModel)]="data.email" required email #emailRef="ngModel" />

  <div *ngIf="emailRef.invalid && emailRef.touched">
    <small *ngIf="emailRef.errors?.['required']">Email bắt buộc</small>
    <small *ngIf="emailRef.errors?.['email']">Email không hợp lệ</small>
  </div>
</form>
```

State chính của control:
- `valid` / `invalid`
- `pristine` (chưa sửa) / `dirty` (đã sửa)
- `untouched` / `touched` (đã blur)

---

## 3. Reactive Forms

```bash
ng g c pages/register
```

```ts
// register.component.ts
import { Component, inject } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';

@Component({
  standalone: true,
  imports: [ReactiveFormsModule],
  templateUrl: './register.component.html'
})
export class RegisterComponent {
  private fb = inject(FormBuilder);

  form = this.fb.group({
    name:     ['', [Validators.required, Validators.minLength(2)]],
    email:    ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(6)]],
    age:      [18, [Validators.min(18), Validators.max(100)]],
    agree:    [false, [Validators.requiredTrue]]
  });

  submit() {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }
    console.log(this.form.value);    // { name, email, ... }
  }

  get name()     { return this.form.controls.name; }
  get email()    { return this.form.controls.email; }
  get password() { return this.form.controls.password; }
}
```

```html
<!-- register.component.html -->
<form [formGroup]="form" (ngSubmit)="submit()">
  <label>
    Tên:
    <input formControlName="name" />
  </label>
  <small *ngIf="name.invalid && name.touched">
    <ng-container *ngIf="name.errors?.['required']">Bắt buộc nhập tên</ng-container>
    <ng-container *ngIf="name.errors?.['minlength']">Tối thiểu 2 ký tự</ng-container>
  </small>

  <label>
    Email:
    <input formControlName="email" />
  </label>
  <small *ngIf="email.invalid && email.touched">
    <ng-container *ngIf="email.errors?.['required']">Bắt buộc</ng-container>
    <ng-container *ngIf="email.errors?.['email']">Email không đúng</ng-container>
  </small>

  <label>
    Password:
    <input type="password" formControlName="password" />
  </label>
  <small *ngIf="password.invalid && password.touched">Mật khẩu tối thiểu 6 ký tự</small>

  <label>
    <input type="checkbox" formControlName="agree" />
    Tôi đồng ý điều khoản
  </label>

  <button [disabled]="form.invalid">Đăng ký</button>
</form>

<pre>{{ form.value | json }}</pre>
<pre>Valid: {{ form.valid }}</pre>
```

### Lấy giá trị / Đặt giá trị

```ts
this.form.value;                    // { name, email, ... }
this.form.getRawValue();            // bao gồm cả disabled control

this.form.patchValue({ name: 'An' });            // gán 1 phần
this.form.setValue({ name: 'An', email: '...', password: '...', age: 25, agree: true });
this.form.reset();
```

### Validator có sẵn (`Validators`)

```ts
Validators.required
Validators.requiredTrue          // dùng cho checkbox bắt buộc
Validators.email
Validators.min(0)
Validators.max(100)
Validators.minLength(6)
Validators.maxLength(20)
Validators.pattern(/^[0-9]+$/)
Validators.nullValidator         // không làm gì
```

---

## 4. FormGroup, FormControl, FormArray

```ts
import { FormGroup, FormControl, FormArray, Validators } from '@angular/forms';

// FormControl: 1 ô input
const ctrl = new FormControl('', Validators.required);

// FormGroup: nhóm các control
const group = new FormGroup({
  name:  new FormControl(''),
  email: new FormControl('')
});

// FormArray: mảng động (vd: danh sách số điện thoại)
const arr = new FormArray([
  new FormControl('0901111111'),
  new FormControl('0902222222'),
]);
```

### `FormArray` ví dụ

```ts
import { FormBuilder, FormArray, FormControl } from '@angular/forms';

form = this.fb.group({
  name: [''],
  phones: this.fb.array([
    this.fb.control('')
  ])
});

get phones() { return this.form.get('phones') as FormArray; }

addPhone() { this.phones.push(this.fb.control('')); }
removePhone(i: number) { this.phones.removeAt(i); }
```

```html
<form [formGroup]="form">
  <input formControlName="name" />

  <div formArrayName="phones">
    <div *ngFor="let p of phones.controls; let i = index">
      <input [formControlName]="i" />
      <button type="button" (click)="removePhone(i)">×</button>
    </div>
  </div>

  <button type="button" (click)="addPhone()">+ Thêm SĐT</button>
</form>
```

---

## 5. Custom Validator

### Sync validator

```ts
// validators/no-spaces.validator.ts
import { AbstractControl, ValidationErrors } from '@angular/forms';

export function noSpaces(control: AbstractControl): ValidationErrors | null {
  const v = control.value as string;
  return v && v.includes(' ') ? { noSpaces: true } : null;
}
```

Dùng:
```ts
username: ['', [Validators.required, noSpaces]]
```
```html
<small *ngIf="form.controls.username.errors?.['noSpaces']">Không được có khoảng trắng</small>
```

### Validator có tham số (factory)

```ts
export function minWords(min: number) {
  return (c: AbstractControl): ValidationErrors | null => {
    const words = (c.value || '').trim().split(/\s+/).filter(Boolean).length;
    return words < min ? { minWords: { required: min, actual: words } } : null;
  };
}
```

Dùng: `Validators.required, minWords(5)`.

### Async validator (vd kiểm tra email tồn tại)

```ts
import { AsyncValidatorFn } from '@angular/forms';
import { of } from 'rxjs';
import { map, debounceTime, switchMap } from 'rxjs/operators';

export function emailTakenValidator(http: HttpClient): AsyncValidatorFn {
  return c => of(c.value).pipe(
    debounceTime(400),
    switchMap(email =>
      http.get<{exists: boolean}>(`/api/email-exists?e=${email}`)
        .pipe(map(r => r.exists ? { emailTaken: true } : null))
    )
  );
}
```

Dùng:
```ts
email: ['', [Validators.email], [emailTakenValidator(this.http)]]
//          ↑ sync                ↑ async
```

---

## 6. Cross-field validator (so sánh 2 field)

Ví dụ: password và confirmPassword phải giống nhau.

```ts
import { AbstractControl, ValidationErrors } from '@angular/forms';

export function matchPassword(group: AbstractControl): ValidationErrors | null {
  const p = group.get('password')?.value;
  const c = group.get('confirm')?.value;
  return p === c ? null : { mismatch: true };
}
```

```ts
form = this.fb.group({
  password: ['', Validators.required],
  confirm:  ['', Validators.required]
}, { validators: matchPassword });
```

```html
<small *ngIf="form.errors?.['mismatch']">Mật khẩu không khớp</small>
```

---

## 7. valueChanges & statusChanges

Theo dõi sự thay đổi của form như Observable:

```ts
ngOnInit() {
  this.form.valueChanges.subscribe(v => console.log('Đổi:', v));
  this.form.controls.email.valueChanges.subscribe(e => console.log('Email:', e));
  this.form.statusChanges.subscribe(s => console.log('Status:', s));  // VALID/INVALID
}
```

> Cực kỳ hay dùng để: auto-save, lọc danh sách theo input, v.v.

---

## 8. Typed Forms (Angular 14+)

Reactive form giờ có type, không còn `any`:

```ts
form = this.fb.group({
  name:  this.fb.control('', { nonNullable: true }),
  age:   this.fb.control<number | null>(null)
});

this.form.value.name; // type: string (vì nonNullable)
```

---

## 9. Best practices

- Ưu tiên **Reactive Form** cho mọi form thực tế.
- Tách logic validator ra file riêng để tái sử dụng.
- Disable nút submit khi `form.invalid`.
- Khi submit fail, gọi `form.markAllAsTouched()` để highlight tất cả lỗi.
- Đặt validator vào FormGroup chung khi cần so sánh nhiều field.
- Type form bằng `nonNullable` để TS giúp bạn.

---

## 10. Bài tập cuối ngày

Tạo form đăng ký tài khoản:

- `fullName` (required, min 2 chars).
- `email` (required, email format, kiểm tra trùng giả lập bằng async validator: nếu email chứa "test" → trả lỗi `emailTaken` sau 500ms).
- `password` (required, min 8, pattern: phải có chữ + số).
- `confirmPassword` (giống password).
- `age` (number, 18-65).
- `phones` (FormArray, ít nhất 1 SĐT).
- Checkbox đồng ý điều khoản (`requiredTrue`).

UI:
- Hiển thị lỗi cụ thể cho từng case.
- Khi đang validate async → hiện chữ "Đang kiểm tra...".
- Submit → log object ra console.

## Tự kiểm tra

- [ ] Phân biệt Template-driven và Reactive Forms.
- [ ] Tạo form với `FormBuilder`.
- [ ] Hiểu `FormGroup`, `FormControl`, `FormArray`.
- [ ] Validate sync, async, cross-field.
- [ ] Truy cập state: `valid`, `touched`, `errors`.
- [ ] Theo dõi `valueChanges`.

---

⬅️ [Day 06](day06-routing.md) | ➡️ [Day 08 — HTTP & RxJS](../week2/day08-http-rxjs.md)
