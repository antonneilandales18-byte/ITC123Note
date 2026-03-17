# CSS @media (Media Queries) – Lecture Notes

## 1. What is @media?

`@media` is used in CSS to create **responsive designs**.

It allows your website to **adapt to different screen sizes and devices**, such as:
- mobile phones
- tablets
- laptops
- desktops

---

## 2. Why Use Media Queries?

Without media queries:
- layouts may break on small screens
- text may be too large or too small
- elements may overflow

With media queries:
- layouts adjust automatically
- content remains readable
- user experience improves

---

## 3. Basic Syntax

```css
@media (condition) {
  /* CSS rules */
}
```

---

## 4. Example: Simple Responsive Text

```css
body {
  font-size: 18px;
}

@media (max-width: 600px) {
  body {
    font-size: 14px;
  }
}
```

### Explanation
- Default font size = 18px
- If screen is **600px or smaller**, font becomes 14px

---

## 5. Common Media Features

### 5.1 max-width

Applies styles when screen is **below a certain width**

```css
@media (max-width: 768px) {
  /* mobile styles */
}
```

---

### 5.2 min-width

Applies styles when screen is **above a certain width**

```css
@media (min-width: 1024px) {
  /* desktop styles */
}
```

---

### 5.3 Combining Conditions

```css
@media (min-width: 600px) and (max-width: 1024px) {
  /* tablet styles */
}
```

---

## 6. Breakpoints (Common Screen Sizes)

| Device | Width |
|--------|------|
| Mobile | up to 600px |
| Tablet | 601px – 1024px |
| Desktop | 1025px and above |

---

## 7. Example: Responsive Layout

### HTML

```html
<div class="container">
  <div class="box">1</div>
  <div class="box">2</div>
  <div class="box">3</div>
</div>
```

### CSS

```css
.container {
  display: flex;
  gap: 10px;
}

.box {
  flex: 1;
  background: teal;
  color: white;
  padding: 20px;
}

/* Mobile */
@media (max-width: 600px) {
  .container {
    flex-direction: column;
  }
}
```

### Explanation
- Desktop: boxes are in a row
- Mobile: boxes stack vertically

---

## 8. Mobile-First Approach (Recommended)

Write CSS for **small screens first**, then expand.

```css
/* Default (mobile) */
.container {
  display: flex;
  flex-direction: column;
}

/* Larger screens */
@media (min-width: 768px) {
  .container {
    flex-direction: row;
  }
}
```

### Why this is better
- easier to scale up
- better performance
- cleaner code

---

## 9. Responsive Grid Example

```css
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 10px;
}

@media (min-width: 768px) {
  .grid {
    grid-template-columns: 1fr 1fr;
  }
}

@media (min-width: 1024px) {
  .grid {
    grid-template-columns: 1fr 1fr 1fr;
  }
}
```

### Result
- Mobile: 1 column
- Tablet: 2 columns
- Desktop: 3 columns

---

## 10. Orientation Query

```css
@media (orientation: landscape) {
  body {
    background: lightgray;
  }
}
```

### Values
- portrait
- landscape

---

## 11. Other Useful Media Features

| Feature | Description |
|--------|------------|
| width | viewport width |
| height | viewport height |
| orientation | screen direction |
| resolution | screen density |

---

## 12. Common Mistakes

❌ Using only fixed sizes (px)  
❌ Not testing on mobile  
❌ Overlapping breakpoints  
❌ Writing desktop-first poorly  

---

## 13. Best Practices

- Use **mobile-first design**
- Use **rem, %, fr** units
- Keep breakpoints consistent
- Test on real devices

---

## 14. Practice Question

### CSS

```css
.container {
  display: flex;
}

@media (max-width: 600px) {
  .container {
    flex-direction: column;
  }
}
```