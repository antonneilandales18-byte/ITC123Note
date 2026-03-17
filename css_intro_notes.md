# What is CSS? – Lecture Notes

## 1. Definition of CSS

**CSS (Cascading Style Sheets)** is a stylesheet language used to **control the appearance and layout of web pages**.

- HTML = structure (content)
- CSS = design (style)

---

## 2. Basic Example

### HTML

```html
<h1>Hello World</h1>
<p>This is a paragraph.</p>
```

### Without CSS
The browser shows default styling.

### With CSS

```css
h1 {
  color: blue;
}

p {
  font-size: 18px;
}
```

### Result
- Heading becomes blue
- Paragraph becomes larger

---

## 3. Purpose of CSS

CSS is used to:

### 3.1 Add Design
- Colors
- Fonts
- Spacing
- Borders

### 3.2 Control Layout
- Position elements
- Align content
- Create grids and flexible layouts

### 3.3 Improve User Experience
- Hover effects
- Animations
- Responsive design

### 3.4 Separate Content from Design
- HTML handles structure
- CSS handles appearance

This makes code easier to maintain.

---

## 4. Why CSS is Important

### 4.1 Consistency
You can style multiple pages with one CSS file.

### 4.2 Efficiency
Write styles once and reuse them.

### 4.3 Maintainability
Easier to update design without changing HTML.

### 4.4 Responsive Design
CSS allows websites to adapt to:
- Mobile phones
- Tablets
- Desktop screens

---

## 5. Types of CSS

### 5.1 Inline CSS

```html
<p style="color: red;">Text</p>
```

- Applied directly to an element
- Not recommended for large projects

---

### 5.2 Internal CSS

```html
<style>
  p {
    color: blue;
  }
</style>
```

- Written inside `<style>` tag
- Affects one page only

---

### 5.3 External CSS (Recommended)

```html
<link rel="stylesheet" href="styles.css">
```

```css
p {
  color: green;
}
```

- Stored in a separate file
- Best practice

---

## 6. How CSS Works

CSS works by:

1. Selecting elements
2. Applying styles

Example:

```css
p {
  color: red;
}
```

- `p` = selector
- `color` = property
- `red` = value

---

## 7. CSS Syntax

```css
selector {
  property: value;
}
```

Example:

```css
h1 {
  color: blue;
  font-size: 24px;
}
```

---

## 8. What Does "Cascading" Mean?

"Cascading" means styles are applied based on:

1. Priority
2. Specificity
3. Order

Example:

```css
p {
  color: blue;
}

p {
  color: red;
}
```

The paragraph will be **red** because the last rule overrides the previous one.

---

## 9. Simple Layout Example

### HTML

```html
<div class="box">
  <h2>Title</h2>
  <p>Content here</p>
</div>
```

### CSS

```css
.box {
  border: 1px solid black;
  padding: 20px;
  width: 200px;
}

.box h2 {
  color: navy;
}
```

---

## 10. Summary

- CSS stands for **Cascading Style Sheets**
- It is used to **design and layout web pages**
- It separates **content (HTML)** from **design (CSS)**
- It improves:
  - readability
  - maintainability
  - user experience

---

## 11. Key Takeaways

1. HTML = structure  
2. CSS = design  
3. CSS controls how a website looks  
4. Use **external CSS** for best practice  
5. Learn selectors first before advanced topics  

---