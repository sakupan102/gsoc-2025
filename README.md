# GSoC 2025 (GCC) Final Report

**Organization:**  [The GNU Compiler Collection](https://gcc.gnu.org/)
**Contributor:** [Ryutaro Okada](https://github.com/sakupan102)
**Project:** [Rewrite Rust lints to operate on the frontend’s HIR](https://summerofcode.withgoogle.com/programs/2025/projects/mYnazxTu)
**Mentors**: [Arthur Cohen](https://github.com/CohenArthur), [Pierre-Emmanuel Patry](https://github.com/P-E-P)


## Introduction

This project migrated Rust lint checks in `gccrs` from the GCC middle end (GENERIC trees) to the frontend’s High-Level Intermediate Representation (HIR). Moving lints earlier in the pipeline enables more precise diagnostics, supports items that are not yet monomorphized, and makes debugging and maintenance easier.

## Results

All lint checks now run on HIR instead of the middle end (GENERIC). This brings several benefits:

* **Pre-monomorphization coverage:** Lints can analyze generic and trait functions even before they are instantiated.

  ```rust
  fn test<T>(x: T) -> T {
      let x = 123;
      x = 456; // error (assignment to an immutable binding)
      x
  }
  ```
* **Closer to source:** Running lints at a source-adjacent layer simplifies debugging and allows handling more complex language constructs.

## What Was Done

### Refactoring the HIR Visitor Pattern

Before migrating lints, I refactored the visitor infrastructure used over HIR. In the legacy design, a new visitor subclass had to implement `visit` for every node kind, leading to boilerplate and duplication. I introduced a **default HIR visitor** that factors traversal logic into `walk` (prefix-order traversal of children) and keeps node-specific logic in overridable `visit` methods. By default, `visit` simply calls `walk`, so subclasses only override the nodes they care about.

```cpp
class DefaultHIRVisitor {
public:
    virtual void visit(HIR::TupleExpr &expr) {
        walk(expr);
    }

protected:
    void
    DefaultHIRVisitor::walk (TupleExpr &expr)
    {
      for (auto &elem : expr.get_tuple_elems ())
        elem->accept_vis (*this);
    }
};
```

This design reduces boilerplate and makes specialized visitors (linters) concise and maintainable.

### Implementing Read-Only Check on HIR

As the first migrated lint, I implemented a **read-only (immutability) checker** on HIR. A `ReadonlyChecker` derived from `DefaultHIRVisitor` detects assignments, uses the name resolver to locate the variable’s declaration, and then:

* **Allows** the write if the binding is `mut`.
* **Otherwise** reports an error, considering initialization state where relevant.

### Implementing Unused Variable Check on HIR

Next, I migrated the **unused variable** lint. I introduced:

* **`UnusedVarCollector`** — gathers usage information across HIR.
* **`UnusedVarChecker`** — consumes that information to warn on unused bindings.

Both components subclass `DefaultHIRVisitor`, reusing the refactored traversal.

## Remaining Tasks

* **Report unused assignments (value never read):**
  Not only unused variables, but also values written and then overwritten without being read should be flagged.

  ```rust
  pub fn example() {
      let mut x = 0;
      x = 2;   // the initial 0 is never used
      x
  }
  ```

  `rustc` emits an “unused assignment” warning in cases like this.

* **Support allow attributes for unused warnings:**
  Implement handling of attributes such as `#[allow(unused)]`:

  ```rust
  #![allow(unused)]

  pub fn test() {
      let x = 1;
  }
  ```

## Pull Requests and Issues

### Default HIR visitor

* [https://github.com/Rust-GCC/gccrs/pull/3854](https://github.com/Rust-GCC/gccrs/pull/3854)

### Read-only checker on HIR

* [https://github.com/Rust-GCC/gccrs/pull/3881](https://github.com/Rust-GCC/gccrs/pull/3881)
* [https://github.com/Rust-GCC/gccrs/pull/4069](https://github.com/Rust-GCC/gccrs/pull/4069)

### Unused variable checker on HIR

* [https://github.com/Rust-GCC/gccrs/pull/4024/files](https://github.com/Rust-GCC/gccrs/pull/4024/files)
* [https://github.com/Rust-GCC/gccrs/pull/4055](https://github.com/Rust-GCC/gccrs/pull/4055)
* [https://github.com/Rust-GCC/gccrs/pull/4047](https://github.com/Rust-GCC/gccrs/pull/4047)

### Bug fixes and related work

* [https://github.com/Rust-GCC/gccrs/pull/4038](https://github.com/Rust-GCC/gccrs/pull/4038)
* [https://github.com/Rust-GCC/gccrs/pull/3858](https://github.com/Rust-GCC/gccrs/pull/3858)
* [https://github.com/Rust-GCC/gccrs/pull/3857](https://github.com/Rust-GCC/gccrs/pull/3857)
* [https://github.com/Rust-GCC/gccrs/pull/3681](https://github.com/Rust-GCC/gccrs/pull/3681)
* [https://github.com/Rust-GCC/gccrs/pull/3637](https://github.com/Rust-GCC/gccrs/pull/3637)
* [https://github.com/Rust-GCC/gccrs/pull/3503](https://github.com/Rust-GCC/gccrs/pull/3503)
* [https://github.com/Rust-GCC/gccrs/pull/3496](https://github.com/Rust-GCC/gccrs/pull/3496)

## My Learnings

* How to conduct technical discussions about compilers in English.
* Strategies for navigating and auditing a large C++ codebase to locate relevant components and latent issues.
* Deeper knowledge of compiler internals (e.g., AST → HIR lowering, name resolution).
* How to reference `rustc`’s implementation to guide design choices and ensure behavioral parity.

## Acknowledgements
I would like to express my sincere gratitude to my mentors, **Arthur Cohen**, **Pierre-Emmanuel Patry**, for their continuous guidance, valuable feedback, and insightful discussions throughout this project. Their support was crucial in helping me navigate technical challenges and grow my understanding of compiler design.

I am also grateful to the **GCC Rust community** for thoughtful reviews, constructive discussion, and a welcoming, collaborative environment.

Finally, I would like to thank **Google Summer of Code** for providing the opportunity to contribute to open-source software and gain invaluable experience in real-world compiler development.

