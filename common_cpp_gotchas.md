# C++ Gotchas

---

## Declarations — read right-to-left

```cpp
int **p;             // pointer to pointer to int
int *&r;             // reference to pointer to int
const int *p;        // pointer to const int
int *const p;        // const pointer to int
const int *const p;  // const pointer to const int
const int *&r;       // reference to (pointer to const int)
const int &&r;       // rvalue reference to const int
```

---

## Special member functions

| Function | Signature | Trigger |
| --- | --- | --- |
| Default ctor | `T()` | `T x;` / `T x{};` |
| Destructor | `~T()` | scope exit |
| Copy ctor | `T(const T&)` | new object from lvalue |
| Move ctor | `T(T&&)` | new object from rvalue |
| Copy assign | `T& operator=(const T&)` | overwrite from lvalue |
| Move assign | `T& operator=(T&&)` | overwrite from rvalue |

Type name on LHS = construction. Bare name = assignment.

```cpp
T b = a;     // copy ctor
T c = T();   // move ctor
b = a;       // copy assignment
b = T();     // move assignment
```

---

## Initialization forms

| Form | Syntax | Notes |
| --- | --- | --- |
| Default | `T x;` | class: default ctor; built-in: **garbage** |
| Value | `T x{};` | always safe; zero-fills built-ins |
| Direct | `T x(args);` | allows `explicit` ctors |
| Copy | `T x = expr;` | excludes `explicit` ctors |
| Direct-list | `T x{args};` | narrowing checks; prefers `initializer_list` |
| Copy-list | `T x = {args};` | same, with `=` rules |
| Aggregate | `T x{a,b,c};` | for ctor-less struct types |
| Reference | `T& r = x;` | own binding rules |

### Key discriminators

- **Construction vs assignment** → type name on LHS or not.
- **Copy vs direct** (`=` vs `()`) → same except `=` excludes `explicit` ctors.
- **Default vs value** (`T x;` vs `T x{};`) → identical for classes with user-defined default ctor. `int x;` is garbage; `int x{};` is 0.
- **Direct-list vs copy-list** → both prefer `initializer_list`. Classic trap:

```cpp
std::vector<int> v{10, 20};   // 2 elements: 10, 20
std::vector<int> v(10, 20);   // 10 elements of value 20   `
```

---

## Most vexing parse

If it can be a function declaration, it is.

```cpp
T x();           // declares a function, NOT a default-constructed T
T x(Y(z));       // function taking Y named z, NOT construction
T x{};           // braces fix it
```

## Member initializer list order

Members init in **declaration order**, not init-list order.

```cpp
struct Foo {
    int a, b;
    Foo(int x) : b(x), a(b) {}   // a runs first, reads garbage
};
```

## `std::move` is a cast

The cast selects the move ctor; the ctor does the work.

- `std::move` on `const T` → `const T&&` → silently selects **copy** ctor.
- `return std::move(x);` **disables NRVO**. Just `return x;`.
- Moved-from objects: valid but unspecified. Destroy or assign, don't read.

## Reference lifetime extension — one level deep

```cpp
const string& a = string("hi");           // OK
const string& b = makeStruct().name;      // OK (value member)
const string& c = makeStruct().getName(); // DANGLING (returns ref)
```

Same with `string_view`. C++23 fixed range-for; nothing else.

## Type deduction

```cpp
const int& f();
auto x   = f();          // int          (ref + cv stripped)
auto& y  = f();          // const int&
auto&& z = f();          // const int&   (forwarding ref)
decltype(f()) a = f();   // const int&   (type as written)

int n = 0;
decltype(n)   b;         // int
decltype((n)) c = n;     // int&  — parens make it an lvalue expression
```

## Reference collapsing

| Written | Result |
| --- | --- |
| `T& &` | `T&` |
| `T& &&` | `T&` |
| `T&& &` | `T&` |
| `T&& &&` | `T&&` |

Only `&& &&` stays `&&`. This is the whole forwarding-reference mechanism.

## Virtual calls in ctor/dtor

Dispatch to the **currently-constructing** class, not the most-derived. The vtable isn't fully set up.

```cpp
struct Base { Base() { init(); } virtual void init() {} };
struct Derived : Base { void init() override {} };  // never called from Base()
```

## Slicing

Pass-by-value to a base copies only the base subobject.

```cpp
void f(Base b);
Derived d;
f(d);   // sliced — Derived part lost
```

Same with `vector<Base>` of derived. Use pointers, references, or `variant`.

## Virtual destructor for polymorphic delete

```cpp
struct Base { ~Base() {} };          // NOT virtual
Base* p = new Derived;
delete p;                             // UB
```

Any virtual function → virtual destructor.

## `vector<bool>`

Bit-packed. `operator[]` returns a proxy. No `bool&`, no `bool*`. Use `vector<char>` or `bitset`/`dynamic_bitset`.

## Signed/unsigned

```cpp
for (size_t i = v.size() - 1; i >= 0; --i) {}    // infinite loop if empty
if (-1 < v.size()) {}                            // false (-1 → huge unsigned)
```

Mixed types: signed converts to unsigned. Use ranged-for or `std::ssize`.

---

## Others

- **ADL swap:** `using std::swap; swap(a, b);` — picks user overload, falls back to std.
- **`enum`** leaks into scope and converts to int. Use `enum class`.
- **`nullptr`** over `0` / `NULL` — only `nullptr` resolves to pointer overloads.
- **Two-phase lookup:** dependent names need `typename` (types) or `template` (member templates).
- **Lambda `[=]`** captures `this` by pointer, not value. Use `[*this]` for value. `[=]` capturing `this` deprecated in C++20.
- **`volatile`** is not atomic. Use `std::atomic`.