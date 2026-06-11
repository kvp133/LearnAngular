# Lộ trình học Angular trong 2 tuần

> Dành cho người đã có nền tảng **JavaScript / HTML / CSS** và muốn học Angular một cách bài bản, có sản phẩm thật sau khóa học.

## Mục tiêu

Sau 14 ngày bạn sẽ:

- Hiểu kiến trúc và triết lý của Angular (Component, Module, DI, Reactive Programming).
- Tự xây dựng được một SPA hoàn chỉnh: gọi API, routing, form, guard, state management.
- Đọc hiểu được code Angular trong dự án thực tế và biết best practice.
- Hoàn thành mini project **"Task Manager"** triển khai được lên Netlify/Vercel.

## Yêu cầu tiền đề

| Kỹ năng | Mức cần có |
|---|---|
| HTML/CSS | Biết Flexbox, Grid cơ bản |
| JavaScript ES6+ | `let/const`, arrow function, destructuring, spread, Promise |
| TypeScript | Không bắt buộc - sẽ học song song |
| Node.js | Đã cài Node 18+ và npm |
| Git | Biết clone / commit / push |

## Cài đặt môi trường

```bash
# 1. Cài Node.js LTS từ https://nodejs.org (>= 18.13)
node -v        # kiểm tra
npm -v

# 2. Cài Angular CLI toàn cục
npm install -g @angular/cli

# 3. Kiểm tra
ng version

# 4. IDE khuyến nghị: Visual Studio Code
#    Extensions nên cài:
#      - Angular Language Service
#      - Angular Snippets (John Papa)
#      - Prettier
#      - ESLint
```

## Lộ trình 14 ngày

### Tuần 1 — Nền tảng

| Ngày | Chủ đề | File |
|---|---|---|
| 1 | TypeScript cấp tốc + cấu trúc dự án Angular | [day01-setup-typescript.md](tutorials/week1/day01-setup-typescript.md) |
| 2 | Component & Template | [day02-components-templates.md](tutorials/week1/day02-components-templates.md) |
| 3 | Data Binding & Event Binding | [day03-data-binding.md](tutorials/week1/day03-data-binding.md) |
| 4 | Directives & Pipes | [day04-directives-pipes.md](tutorials/week1/day04-directives-pipes.md) |
| 5 | Services & Dependency Injection | [day05-services-di.md](tutorials/week1/day05-services-di.md) |
| 6 | Routing & Navigation | [day06-routing.md](tutorials/week1/day06-routing.md) |
| 7 | Forms (Template & Reactive) | [day07-forms.md](tutorials/week1/day07-forms.md) |

### Tuần 2 — Nâng cao và thực chiến

| Ngày | Chủ đề | File |
|---|---|---|
| 8 | HttpClient & RxJS căn bản | [day08-http-rxjs.md](tutorials/week2/day08-http-rxjs.md) |
| 9 | Observable nâng cao & các operator hay dùng | [day09-rxjs-operators.md](tutorials/week2/day09-rxjs-operators.md) |
| 10 | State management nhẹ (Service + BehaviorSubject) | [day10-state-management.md](tutorials/week2/day10-state-management.md) |
| 11 | Lifecycle Hooks & Change Detection | [day11-lifecycle-change-detection.md](tutorials/week2/day11-lifecycle-change-detection.md) |
| 12 | Guards, Interceptors, Lazy Loading | [day12-guards-interceptors.md](tutorials/week2/day12-guards-interceptors.md) |
| 13 | Testing cơ bản (Jasmine + Karma) | [day13-testing.md](tutorials/week2/day13-testing.md) |
| 14 | Build, Deploy & Best Practices | [day14-deploy-best-practices.md](tutorials/week2/day14-deploy-best-practices.md) |

## Mini Project

Sau khi học xong, bắt tay làm **[Task Manager App](mini-project/README.md)** - ứng dụng quản lý công việc cá nhân, ứng dụng gần như tất cả kiến thức đã học.

## Tài liệu tham khảo

- [Cheatsheet Angular](resources/cheatsheet.md)
- [Angular Docs (chính thức)](https://angular.dev)
- [RxJS Docs](https://rxjs.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)

## Cách học hiệu quả

1. **Mỗi ngày 2-3 giờ**: 1 giờ đọc lý thuyết, 1-2 giờ code lại ví dụ.
2. **Code lại tay, không copy-paste**: gõ lại để nhớ cú pháp.
3. **Khi gặp lỗi**: đọc kỹ thông báo trước khi search Google.
4. **Cuối mỗi ngày**: tóm tắt 5 ý chính ra giấy/markdown.
5. **Cuối tuần 1**: làm lại Todo list nhỏ để ôn.
6. **Tuần 2**: tập trung mini project, vướng gì học lại phần đó.

---

Happy learning! Bắt đầu với [Day 01](tutorials/week1/day01-setup-typescript.md).
