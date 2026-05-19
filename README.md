<div align="center">

# Markdown Power Demo

![build](https://img.shields.io/github/actions/workflow/status/example/repo/ci.yml)
![license](https://img.shields.io/github/license/example/repo)
![stars](https://img.shields.io/github/stars/example/repo)

A single README showcasing GitHub-flavored Markdown features with explicit syntax examples.

</div>

---

# Table of Contents

* [Task Lists](#task-lists)
* [Code Highlighting](#code-highlighting)
* [Diff Highlighting](#diff-highlighting)
* [Mermaid Diagrams](#mermaid-diagrams)
* [Math Support](#math-support)
* [Tables](#tables)
* [Callouts](#callouts)
* [Collapsible Sections](#collapsible-sections)
* [HTML in Markdown](#html-in-markdown)
* [Footnotes](#footnotes)
* [Relative Links](#relative-links)
* [Emoji (Syntax Only)](#emoji-syntax-only)
* [Final Notes](#final-notes)

---

# Task Lists

## Syntax

```md
* [x] Create repository
* [ ] Add README
```

## Release Checklist

* [x] Create repository
* [x] Add README
* [x] Add Mermaid diagrams
* [ ] Write documentation
* [ ] Ship v1.0

---

# Code Highlighting

## Syntax

````md
```cpp
code here
```

````

## C++

```cpp
#include <iostream>

constexpr int fib(int n) {
    return n <= 1 ? n : fib(n - 1) + fib(n - 2);
}

int main() {
    std::cout << fib(10) << '\n';
}
````

## Python

```python
def greet(name: str):
    return f"Hello, {name}"

print(greet("GitHub"))
```

## Rust

```rust
fn main() {
    println!("Hello from Rust!");
}
```

---

# Diff Highlighting

## Syntax

````md
```diff
- old line
+ new line
```
````

```diff
- int count = 0;
+ std::atomic<int> count = 0;

- std::vector<int> data;
+ std::pmr::vector<int> data;
````

---

# Mermaid Diagrams

## Syntax

````md
```mermaid
flowchart TD
    A-->B
```
````

```mermaid
flowchart TD
    A-->B
```

## Flowchart

````md
```
flowchart TD
    A[Write README] --> B[Push to GitHub]
    B --> C[GitHub Renders Markdown]
    C --> D[Profit]
```
````

````mermaid
flowchart TD
    A[Write README] --> B[Push to GitHub]
    B --> C[GitHub Renders Markdown]
    C --> D[Profit]
````

## Sequence Diagram

````md
```mermaid
sequenceDiagram
    participant Dev
    participant GitHub

    Dev->>GitHub: Push README
    GitHub-->>Dev: Render Markdown
```
````

```mermaid
sequenceDiagram
    participant Dev
    participant GitHub

    Dev->>GitHub: Push README
    GitHub-->>Dev: Render Markdown
```

## Git Graph

````md
```mermaid
gitGraph
   commit
   branch feature/readme
   checkout feature/readme
   commit
   commit
   checkout main
   merge feature/readme
```
````

```mermaid
gitGraph
   commit
   branch feature/readme
   checkout feature/readme
   commit
   commit
   checkout main
   merge feature/readme
```

## Gantt Chart

````md
```mermaid
gantt
    title Dissertation Timeline
    dateFormat YYYY-MM-DD

    section Research
    Literature Review :done, r1, 2026-01-01, 30d

    section Implementation
    Benchmarks :active, b1, 2026-02-01, 45d

    section Writing
    Final Draft :2026-04-01, 30d
```
````

```mermaid
gantt
    title Dissertation Timeline
    dateFormat YYYY-MM-DD

    section Research
    Literature Review :done, r1, 2026-01-01, 30d

    section Implementation
    Benchmarks :active, b1, 2026-02-01, 45d

    section Writing
    Final Draft :2026-04-01, 30d
```

---

# Math Support

## Inline Syntax

```md
$E = mc^2$
```

Inline math:

$E = mc^2$

## Block Syntax

```md
$$
...equation...
$$
```

Block math:

$$
\text{fib}(n) =
\begin{cases}
n & n \le 1 \
\text{fib}(n-1) + \text{fib}(n-2) & n > 1
\end{cases}
$$

$$
\sum_{i=0}^{n} i = \frac{n(n+1)}{2}
$$

---

# Tables

## Syntax

```md
| A | B |
|---|---|
| 1 | 2 |
```

| Compiler | Compile Time | Runtime |
| -------- | ------------ | ------- |
| GCC 15   | 1.2s         | 4ms     |
| Clang 19 | 0.9s         | 5ms     |
| MSVC     | 1.8s         | 6ms     |

---

# Callouts

## Syntax

```md
> [!NOTE]
> text

> [!TIP]
> text

> [!IMPORTANT]
> text

> [!WARNING]
> text

> [!CAUTION]
> text
```

> [!NOTE]
> GitHub supports callouts.

> [!TIP]
> Use collapsible sections for long READMEs.

> [!IMPORTANT]
> Mermaid diagrams are rendered automatically on GitHub.

> [!WARNING]
> Some Markdown features may not render on all platforms.

> [!CAUTION]
> Excessive badges reduce readability.

---

# Collapsible Sections

## Syntax

```md
<details>
<summary>Title</summary>
Content
</details>
```

<details>
<summary>Click to expand hidden content</summary>

## Hidden Benchmarks

| Algorithm | Time |
| --------- | ---- |
| DFS       | 4ms  |
| BFS       | 5ms  |
| A*        | 2ms  |

### Hidden Code

```cpp
template<typename T>
concept Hashable = requires(T a) {
    { std::hash<T>{}(a) };
};
```

</details>

---

# HTML in Markdown

## Syntax

```md
<div>...</div>
```

<div align="center">

<img src="https://upload.wikimedia.org/wikipedia/commons/4/48/Markdown-mark.svg" width="120" />

<h3>Centered HTML Content</h3>

<p>
GitHub allows a subset of raw HTML inside Markdown files.
</p>

</div>

---

# Footnotes

## Syntax

```md
Text with footnote[^1]

[^1]: reference
```

Markdown is powerful.[^1]

GitHub READMEs are like mini landing pages.[^readme]

[^1]: Especially with Mermaid support.

[^readme]: Some projects generate dashboards.

---

# Relative Links

## Syntax

```md
[Text](./file.md)
```

[Parser Docs](../parser/README.md)
[Benchmarks](./benchmarks/results.md)

[Jump back to top](#markdown-power-demo)

---

# Emoji Syntax Only

## Syntax

```md
:rocket:
:fire:
:eyes:
:white_check_mark:
```

| Meaning | Syntax               |
| ------- | -------------------- |
|   🚀   | `:rocket:`           |
| 🔥     | `:fire:`             |
| 👀     | `:eyes:`             |
| ✅     | `:white_check_mark:` |

---
# Final Notes

GitHub-flavored Markdown supports:

* Mermaid diagrams
* Math rendering
* HTML embedding
* Syntax highlighting
* Callouts
* Tables
* Task lists

It can function as lightweight documentation UI while remaining plain text.

---

<div align="center">

### Thanks for reading

Made with Markdown, Mermaid, and structured documentation patterns.

</div>
