  # Day 01 — Kotlin Basics, Null Safety & Smart Casts

## 1. Kotlin vs Java (Key Mindset Shifts)
- **Null safety at compile time:** Types are non-null by default (`String` vs `String?`), eliminating most `NullPointerException`s before runtime.
- **Expression-oriented:** `if`, `when`, and `try` return values—less boilerplate, fewer temporary variables.
- **Concise & interoperable:** Compiles to JVM bytecode and works seamlessly alongside existing Java/XML Android code.
- **No checked exceptions:** You don't have to wrap everything in `try/catch` just to satisfy the compiler (use `Result` / `runCatching` carefully).

## 2. `val` vs `var` (Immutability Trap)
- **`val` (read-only reference):** Can only be assigned **once** (like Java `final`). Does **not** mean the object inside is immutable.
  ```kotlin
  val list = mutableListOf("a")
  list.add("b") // Allowed! Reference didn't change, contents did.
