# Markdown Notes — Syntax + Example (Learn by Seeing)

> Format: for every element → **Syntax** (what you type) → **Renders as** (what you see).
> Use this as a quick-reference while writing README files, docs, or notes for your project.

---

## 1. Headings

**Syntax**
```markdown
# H1 heading
## H2 heading
### H3 heading
#### H4 heading
```
**Renders as:** progressively smaller, bold headings (H1 biggest → H4 smallest).

> Tip: GitHub auto-generates a Table of Contents when a file has 2+ headings.

---

## 2. Text styling

| Style | Syntax | Renders as |
|---|---|---|
| Bold | `**bold text**` | **bold text** |
| Italic | `_italic text_` | *italic text* |
| Bold + italic | `***important***` | ***important*** |
| Strikethrough | `~~old text~~` | ~~old text~~ |
| Inline code | `` `code` `` | `code` |
| Subscript | `H<sub>2</sub>O` | H<sub>2</sub>O |
| Superscript | `x<sup>2</sup>` | x<sup>2</sup> |

---

## 3. Quoting text

**Syntax**
```markdown
> This is a quoted line.
> It can span multiple lines.
```
**Renders as:** an indented block with a vertical bar on the left, grey text.

---

## 4. Code

**Inline code** — wrap in single backticks:
```markdown
Run `npm install` before starting the server.
```

**Code block** — wrap in triple backticks, optionally name the language for syntax highlighting:
````markdown
```javascript
function greet(name) {
  console.log(`Hello, ${name}!`);
}
```
````
**Renders as:** a highlighted, monospaced code box.

---

## 5. Links

**Syntax**
```markdown
[GitHub Pages](https://pages.github.com/)
```
**Renders as:** GitHub Pages (clickable blue link)

**Relative link** (link to a file in your own repo):
```markdown
[Contributing guide](docs/CONTRIBUTING.md)
```

---

## 6. Images

**Syntax**
```markdown
![Alt text describing the image](https://example.com/logo.png)
```
**Renders as:** the image itself, with `Alt text` shown if the image fails to load.

---

## 7. Lists

**Unordered list**
```markdown
- Item one
- Item two
  - Nested item
```

**Ordered list**
```markdown
1. First step
2. Second step
3. Third step
```

**Task list (checkboxes)**
```markdown
- [x] Set up repo
- [ ] Write README
- [ ] Push first commit
```
**Renders as:** clickable checkboxes — `[x]` = checked, `[ ]` = unchecked.

---

## 8. Tables

**Syntax**
```markdown
| Name | Role | Status |
|------|------|--------|
| Abhishek | Developer | Active |
| Bot | Assistant | Active |
```
**Renders as:** an aligned table with header row.

---

## 9. Line breaks & paragraphs

- Leave a **blank line** between lines → creates a new paragraph.
- To force a line break *within* the same paragraph (in `.md` files), end the line with **two trailing spaces** or a backslash `\`.

```markdown
Line one\
Line two (same paragraph, forced break)
```

---

## 10. Horizontal rule (divider)

A horizontal rule renders as a solid horizontal line, used to visually separate sections of content.

**Syntax — any of these three work identically:**
```markdown
---

***

___
```
**Renders as:** a horizontal line separating sections (all three produce the same output).

**Rules to get it right:**
- Use **3 or more** of the same character (`-`, `*`, or `_`) on their own line.
- Leave a **blank line before and after** it — otherwise Markdown may treat it as part of a paragraph or heading underline instead.
- Don't mix characters on the same line (e.g. `--*` won't work).

**Common mistake:**
```markdown
Some text
---
```
This is risky — directly under a line of text, `---` can be read as an "underline heading" (turns `Some text` into an H2) instead of a divider. Always add a blank line first:
```markdown
Some text

---
```

---

## 11. Alerts / Callouts (GitHub-flavored)

**Syntax**
```markdown
> [!NOTE]
> Useful info readers should know.

> [!TIP]
> A helpful shortcut or best practice.

> [!IMPORTANT]
> Key info needed to succeed.

> [!WARNING]
> Something that could break things.

> [!CAUTION]
> Risk of a negative outcome.
```
**Renders as:** color-coded boxes with icons (blue Note, green Tip, purple Important, yellow Warning, red Caution) — GitHub only.

---

## 12. Escaping Markdown characters

If you want a literal `*` or `_` instead of triggering formatting, escape it with a backslash:
```markdown
Let's rename \*old-project\* to \*new-project\*.
```

---

## 13. Footnotes

```markdown
Here is a claim that needs a source[^1].

[^1]: This is the footnote explaining the claim.
```
**Renders as:** a small superscript number linking to the note at the bottom of the page.

---

## Quick cheat-sheet (all in one glance)

```markdown
# Heading
**bold** _italic_ ~~strike~~ `code`
> quote
- list item
1. numbered item
- [ ] todo
[link](https://url.com)
![image](https://url.com/img.png)
| a | b |
|---|---|
| 1 | 2 |

---
(or *** or ___)
```

---

## Where to practice
- Any GitHub repo → create a file ending in `.md` and preview it.
- [GitHub Flavored Markdown Spec](https://github.github.com/gfm/) — full formal reference.