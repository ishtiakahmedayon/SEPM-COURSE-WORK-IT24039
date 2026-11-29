# UML Tutorial Website

Single-page tutorial for **ICT 3108 – Software Engineering and Project Management** (MBSTU), topic: **Software Modeling – UML**. Based on the lecture slides by Lethbridge & Laganière.

## Files

| File | Purpose |
|---|---|
| `uml-tutorial.html` | Whole site: HTML, CSS, JS, SVG diagrams |

No build step, no dependencies, no network requests.

## Run

Open `uml-tutorial.html` in any modern browser.

## Contents

| Tab | Content |
|---|---|
| Basics | Theory with examples: use case, package, class, sequence, state, activity diagrams; consistency checks |
| Example 1 · Class | Class diagram, use case `ViewCourseSections`, Java classes |
| Example 2 · Sequence | Sequence diagram, use case `RegisterForCourse`, Java `requestToRegister` |
| Example 3 · State | State diagram, use case `CancelRegistration`, Java state machine |

Running example: Course Registration (Course, CourseSection, Registration, Student).

## Run the Java examples

Copy a code block into `Main.java`, then:

```
javac Main.java && java Main
```

| Example | Expected output |
|---|---|
| 1 | `Java I section, capacity 30` / `Java I section, capacity 25` |
| 2 | `A registered: true` / `B registered: false` |
| 3 | `REQUESTED` / `CONFIRMED` / `CANCELLED` / `CANCELLED` |

Each example is a standalone file; requires JDK 8+.

## Customise

- Colours: CSS variables in `:root` (`--bg`, `--acc`, `--acc2`, `--ink`); dark values are under `prefers-color-scheme: dark`.
- Header and footer text: edit the `<header>` and `<footer>` elements.
- Diagrams: inline `<svg>` blocks inside each tab's `<section>`.

## Credits

Course teacher: Dr. Ziaur Rahman. Prepared by: Ishtiak Ahmed Ayon. Built for educational purposes.
