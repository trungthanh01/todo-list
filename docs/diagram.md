# System Design Diagrams — Todo List (Interview Style)

Đây là cách vẽ system design trên whiteboard / interview.
Khác với SDD document (dùng để implement), diagram dùng để **thể hiện tư duy phân tích nhanh**.

---

## Trình tự vẽ trong interview

| Câu hỏi interviewer | Diagram cần vẽ |
|---------------------|----------------|
| "Hệ thống trông như thế nào?" | 1. High-Level Architecture |
| "Data lưu thế nào?" | 2. ERD |
| "Luồng chạy ra sao?" | 3 + 4. Sequence Diagrams |
| "Frontend tổ chức thế nào?" | 5. Component Tree |
| "Bảo mật thế nào?" | 6. Security Layers |

---

## 1. High-Level Architecture

> Vẽ đầu tiên. Trả lời: "Hệ thống gồm những khối nào, kết nối ra sao?"

```
  BROWSER                    NEXT.JS SERVER                  SUPABASE
┌─────────────┐             ┌─────────────────┐            ┌──────────────────┐
│             │  HTTP req   │                 │  SQL query │                  │
│  React UI   │────────────►│   Middleware    │───────────►│   PostgreSQL DB  │
│             │             │  (auth check)   │            │                  │
│  ┌────────┐ │             │        │        │◄───────────│   ┌──────────┐   │
│  │  SC    │ │             │        ▼        │  rows      │   │  todos   │   │
│  │(HTML)  │ │◄────────────│  Server Actions │            │   └──────────┘   │
│  └────────┘ │  HTML/JSON  │  createTodo()   │            │                  │
│  ┌────────┐ │             │  toggleDone()   │            │   ┌──────────┐   │
│  │  CC    │ │────────────►│  deleteTodo()   │            │   │auth.users│   │
│  │(state) │ │  action()   │  login()        │            │   └──────────┘   │
│  └────────┘ │             │                 │            │                  │
└─────────────┘             └─────────────────┘            │   RLS Policies   │
                                                           │  (row-level sec) │
                                                           └──────────────────┘
```

**Giải thích miệng khi vẽ:**
- Browser chứa 2 loại component: SC (render trên server, trả về HTML) và CC (chạy trên browser, có state)
- Server Actions là functions TypeScript chạy trên server, browser gọi như gọi function bình thường
- Supabase = PostgreSQL + Auth + RLS trong một service

---

## 2. Entity-Relationship Diagram (ERD)

> Trả lời: "Data được lưu như thế nào, quan hệ giữa các bảng ra sao?"

```
  auth.users                          todos
┌──────────────────┐         ┌──────────────────────────┐
│ id          uuid │         │ id          uuid  PK      │
│ email       text │         │ user_id     uuid  FK ─────┼──┐
│ created_at  tstz │         │ title       text           │  │
└──────────────────┘         │ is_done     boolean        │  │
          │                  │ due_at      tstz (null ok) │  │
          │                  │ updated_at  tstz           │  │
          │  1               │ created_at  tstz           │  │
          └──────────────────┤                            │  │
                          N  └──────────────────────────┬─┘  │
                                                        │    │
                                                        └────┘
                                                    ON DELETE CASCADE
```

**Ký hiệu cardinality:** `1` ──── `N` = một user có nhiều todos

**Quyết định quan trọng:**
- `user_id` là UUID (không phải email) → email có thể đổi, UUID thì không
- `due_at` nullable → không phải todo nào cũng có deadline
- `ON DELETE CASCADE` → xóa user thì xóa luôn todos của họ

---

## 3. Sequence Diagram — Page Load

> Trả lời: "Data chạy như thế nào khi user mở trang /todos?"

```
  Browser          Middleware        Server Component       Supabase
     │                  │                  │                   │
     │── GET /todos ────►│                  │                   │
     │                  │ check cookie     │                   │
     │                  │ (has session?)   │                   │
     │                  │                  │                   │
     │     [no session] │                  │                   │
     │◄── redirect /login                  │                   │
     │                  │                  │                   │
     │     [has session]│                  │                   │
     │                  │──── render ─────►│                   │
     │                  │                  │── SELECT todos ──►│
     │                  │                  │   WHERE user_id   │
     │                  │                  │   = auth.uid()    │
     │                  │                  │◄── rows ──────────│
     │                  │                  │                   │
     │◄─────────────────────── HTML ───────│                   │
     │   (todos đã có                      │                   │
     │    trong HTML,                      │                   │
     │    không có spinner!)               │                   │
```

**Điểm quan trọng:** HTML trả về đã chứa data → user thấy ngay, không có loading state.

---

## 4. Sequence Diagram — Toggle Checkbox (Optimistic UI)

> Trả lời: "Tại sao checkbox cảm giác instant dù phải gọi server?"

```
  Browser (TodoCard)      Server Action          Supabase
         │                     │                    │
         │  user clicks ✓      │                    │
         │                     │                    │
         ├── setIsDone(true) ──►[UI flips instantly] │
         │   (local state)     │                    │
         │                     │                    │
         │── toggleTodoDone() ─►│                    │
         │                     │── UPDATE todos ────►│
         │                     │   SET is_done=true  │
         │                     │◄── success ─────────│
         │◄── revalidatePath ──│                    │
         │                     │                    │
         │  ┌─── nếu ERROR ──────────────────────┐  │
         │  │  setIsDone(false)  ← revert state  │  │
         │  │  show toast: "Failed to update"    │  │
         │  └────────────────────────────────────┘  │
```

**Pattern Optimistic UI:**
1. Cập nhật local state ngay (UI response < 16ms)
2. Gọi server action ngầm
3. Nếu lỗi → revert state + thông báo

---

## 5. Component Tree Diagram

> Trả lời: "Frontend được tổ chức thế nào? Component nào chạy ở đâu?"

```
                    /todos (route)
                         │
               ┌─────────▼──────────┐
               │     TodosPage      │  ← SERVER (fetches data)
               └──────┬──────┬──────┘
                       │      │
          ┌────────────▼─┐  ┌─▼────────────────┐
          │ AddTodoForm  │  │    TodoList       │  ← SERVER (renders list)
          │   [CLIENT]   │  │    [SERVER]       │
          └──┬───────────┘  └───────┬───────────┘
             │                     │ (×N)
         Input                ┌────▼──────────┐
         DatePicker           │   TodoCard    │  ← CLIENT (interactive)
         Button               │   [CLIENT]    │
                              └──┬────────────┘
                                 │
                          Checkbox  Input  Button
                          (shadcn)  (edit) (delete)
```

**Quy tắc SC vs CC:**
- `SERVER` = chỉ đọc data, không có event handler → render trên server → HTML gửi về browser
- `CLIENT` = có `useState`, `onClick`, form input → bundle JavaScript gửi về browser

**Mục tiêu:** đẩy boundary SC/CC sâu nhất có thể → ít JS chạy trên browser → load nhanh hơn

---

## 6. Security Layers Diagram

> Trả lời: "Làm sao đảm bảo user A không đọc được data của user B?"

```
  Request: GET /todos (user A)
              │
              ▼
  ┌───────────────────────────┐
  │   Layer 1: Middleware     │  Next.js
  │   Has session cookie?     │
  │   NO → redirect /login    │
  └────────────┬──────────────┘
               │ YES
               ▼
  ┌───────────────────────────┐
  │   Layer 2: Server Action  │  Application code
  │   getUser() from session  │
  │   No user → return error  │
  └────────────┬──────────────┘
               │ user found
               ▼
  ┌───────────────────────────┐
  │   Layer 3: RLS Policy     │  Database level
  │   WHERE user_id =         │
  │         auth.uid()        │  ← Postgres tự enforce
  │   Wrong user → 0 rows     │  ← không phải lỗi, chỉ là rỗng
  └───────────────────────────┘

  Kết quả: user A chỉ nhận đúng todos của mình
           dù code có bug ở layer 1 hoặc 2
```

**Tại sao cần 3 layer?**
- Layer 1 đủ cho 99% cases (UX redirect)
- Layer 2 bảo vệ khi middleware bị bypass
- Layer 3 (RLS) là lưới cuối — database tự bảo vệ, không tin tưởng application code

---

## Tool vẽ diagram trong thực tế

| Tool | Dùng khi nào |
|------|-------------|
| **Excalidraw** | Interview online, sketch nhanh, tay vẽ tự nhiên |
| **FigJam** | Team brainstorm, có nhiều người cùng vẽ |
| **draw.io** | Diagram chính thức trong docs công ty |
| **dbdiagram.io** | Chuyên cho ERD, có thể export SQL |
| **Whiteboard tay** | Interview onsite |
