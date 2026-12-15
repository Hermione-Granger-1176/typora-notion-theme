---
title: Theme test
tags: [typora, notion]
---

# Theme test

A paragraph with **bold**, *italic*, ~~strike~~, ==highlight==, `inline code`, <kbd>Ctrl</kbd>+<kbd>S</kbd>, a [link](https://typora.io) and a footnote[^1].

## Alerts

> [!NOTE]
> A note alert.

> [!TIP]
> A tip alert.

> [!IMPORTANT]
> An important alert.

> [!WARNING]
> A warning alert.

> [!CAUTION]
> A caution alert.

> A plain blockquote.

## Lists and tasks

- Bullet one
  - Nested bullet
    - Third level
1. Numbered one
   1. Nested numbered
- [ ] Open task
- [x] Done task

## Table

| Feature | Status | Notes |
| :------ | :----: | ----: |
| Alerts  |   ok   | right |
| Tables  |   ok   | 123   |

## Code and math

```js
function greet(name) {
  return `Hello, ${name}`;
}
```

$$
\int_0^1 x^2 \, dx = \frac{1}{3}
$$

<details>
<summary>Details block</summary>

Hidden content.

</details>

---

## Mermaid: flowchart

```mermaid
flowchart LR
  subgraph G[Group]
    A[Start] -->|yes| B{Choice}
  end
  B --> C(Round)
  B -.-> D[(Database)]
```

## Mermaid: sequence

```mermaid
sequenceDiagram
  participant A as Alice
  actor B as Bob
  A->>B: Hello
  activate B
  B-->>A: Hi
  deactivate B
  Note over A,B: A note
  loop Every minute
    A->>B: Ping
  end
```

## Mermaid: class

```mermaid
classDiagram
  class Animal {
    +int age
    +eat()
  }
  Animal <|-- Duck : inherits
```

## Mermaid: state

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Busy : start
  state Busy {
    Working --> Waiting
  }
  Busy --> [*]
```

## Mermaid: ER

```mermaid
erDiagram
  CUSTOMER ||--o{ ORDER : places
  CUSTOMER { string name PK }
```

## Mermaid: gantt

```mermaid
gantt
  dateFormat YYYY-MM-DD
  section Build
  Done task   :done, a1, 2026-12-01, 5d
  Active task :active, a2, after a1, 10d
  section Ship
  Critical    :crit, b1, 2026-12-10, 4d
  Normal      :b2, 2026-12-14, 3d
```

## Mermaid: pie

```mermaid
pie title Pets
  "Dogs" : 40
  "Cats" : 60
```

## Mermaid: git graph

```mermaid
gitGraph
  commit id: "one"
  branch dev
  commit
  checkout main
  merge dev tag: "v1"
```

## Mermaid: mindmap

```mermaid
mindmap
  root((Theme))
    Light
    Dark
      Enhanced
```

## Mermaid: journey

```mermaid
journey
  title A day
  section Work
    Code: 5: Me
    Review: 3: Me, You
```

## Mermaid: timeline

```mermaid
timeline
  title Typora
  2025 : 1.10 : 1.12
  2026 : 1.13 : 1.14
```

[^1]: The footnote text.
