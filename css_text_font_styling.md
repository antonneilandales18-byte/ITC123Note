# CSS Text & Font Styling – Lecture Notes

## 1. What is Text & Font Styling?

Text and font styling in CSS controls **how text looks and behaves** on a webpage.

This includes:
- Font type
- Size
- Weight
- Alignment
- Spacing
- Decoration

---

# 2. font-family

The `font-family` property defines **which font is used**.

```css
p {
  font-family: Arial, Helvetica, sans-serif;
}
```

## Explanation
- The browser tries fonts from left to right
- If Arial is not available → fallback to Helvetica → then sans-serif

## Example

```html
<p class="text">Sample Text</p>
```

```css
.text {
  font-family: "Times New Roman", serif;
}
```

---

# 3. font-size

Controls the **size of the text**.

```css
p {
  font-size: 16px;
}
```

## Example

```css
h1 {
  font-size: 2rem;
}
```

## Common Units
- px (fixed)
- em (relative to parent)
- rem (recommended)

---

# 4. font-weight

Controls how **bold** the text is.

```css
p {
  font-weight: bold;
}
```

## Numeric Values

| Value | Meaning |
|------|--------|
| 100  | Thin |
| 400  | Normal |
| 700  | Bold |

```css
h1 {
  font-weight: 700;
}
```

---

# 5. font-style

Used for italic text.

```css
p {
  font-style: italic;
}
```

## Values
- normal
- italic
- oblique

---

# 6. text-align

Controls horizontal alignment.

```css
p {
  text-align: center;
}
```

## Values
- left
- right
- center
- justify

## Example

```html
<p class="center">Centered text</p>
```

```css
.center {
  text-align: center;
}
```

---

# 7. text-decoration

Controls text decorations like underline.

```css
a {
  text-decoration: none;
}
```

## Values
- none
- underline
- overline
- line-through

## Example

```css
a:hover {
  text-decoration: underline;
}
```

---

# 8. line-height

Controls spacing between lines.

```css
p {
  line-height: 1.5;
}
```

## Example

```html
<p class="paragraph">
  This is a long paragraph text to demonstrate spacing between lines.
</p>
```

```css
.paragraph {
  line-height: 1.8;
}
```

---

# 9. letter-spacing

Controls space between letters.

```css
h1 {
  letter-spacing: 2px;
}
```

---

# 10. word-spacing

Controls space between words.

```css
p {
  word-spacing: 5px;
}
```

---

# 11. text-transform

Controls capitalization.

```css
p {
  text-transform: uppercase;
}
```

## Values
- uppercase
- lowercase
- capitalize

---

# 12. color

Controls text color.

```css
p {
  color: blue;
}
```

## Ways to Define Color
- Named (red, blue)
- Hex (#ff0000)
- RGB (rgb(255,0,0))

---

# 13. Combined Example

## HTML

```html
<div class="card">
  <h1 class="title">Welcome</h1>
  <p class="desc">This is a styled paragraph.</p>
</div>
```

## CSS

```css
.card {
  width: 300px;
  border: 1px solid #ccc;
  padding: 20px;
}

.title {
  font-family: Arial, sans-serif;
  font-size: 24px;
  font-weight: bold;
  text-align: center;
  letter-spacing: 1px;
}

.desc {
  font-size: 16px;
  line-height: 1.6;
  color: #444;
}
```

---

# 14. Best Practices

- Use **rem** for font sizes
- Avoid too many different fonts
- Maintain good contrast for readability
- Use line-height for better reading experience

---

# 15. Quick Summary Table

| Property | Purpose |
|--------|--------|
| font-family | Font type |
| font-size | Text size |
| font-weight | Boldness |
| font-style | Italic |
| text-align | Alignment |
| text-decoration | Underline, etc |
| line-height | Line spacing |
| letter-spacing | Space between letters |
| word-spacing | Space between words |
| text-transform | Capitalization |
| color | Text color |

---

# 16. Practice Question

## HTML

```html
<p class="test">Hello World</p>
```

## CSS

```css
.test {
  font-size: 20px;
  font-weight: bold;
  text-transform: uppercase;
}
```

## Answer

The text will appear:
- Larger (20px)
- Bold
- All uppercase
