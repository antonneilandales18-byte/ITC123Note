# CSS Units of Measure – Lecture Notes

## 1. What are CSS Units?

CSS units define the **size of elements, text, spacing, and layout**.

Example:

```css
p {
  font-size: 16px;
}
```

Units tell the browser **how big or small something should be**.

---

# 2. Two Main Types of Units

## 2.1 Absolute Units

Fixed values that **do not change based on screen size**.

### Common Absolute Units

| Unit | Meaning |
|------|--------|
| px   | Pixels (most commonly used) |
| pt   | Points (used in printing) |
| cm   | Centimeters |
| mm   | Millimeters |
| in   | Inches |

### Example

```css
h1 {
  font-size: 24px;
}
```

### Key Idea
- 1px = 1 screen pixel
- Does NOT scale automatically

---

## 2.2 Relative Units

Relative units depend on **screen size, parent elements, or root size**.

These are important for **responsive design**.

---

# 3. Common Relative Units

## 3.1 Percentage (%)

Relative to the **parent element**.

```html
<div class="container">
  <div class="box"></div>
</div>
```

```css
.container {
  width: 200px;
}

.box {
  width: 50%;
}
```

### Result
The box will be **100px** (50% of 200px).

---

## 3.2 em

Relative to the **font-size of the parent element**.

```css
.container {
  font-size: 20px;
}

.box {
  font-size: 2em;
}
```

### Result
2em = 40px (2 × 20px)

### Important
`em` compounds (can stack if nested).

---

## 3.3 rem

Relative to the **root element (`html`) font-size**.

```css
html {
  font-size: 16px;
}

p {
  font-size: 2rem;
}
```

### Result
2rem = 32px

### Why use rem?
- More predictable than `em`
- Recommended for most layouts

---

## 3.4 vw (Viewport Width)

1vw = 1% of the **viewport width**

```css
h1 {
  font-size: 5vw;
}
```

### Example
If screen width = 1000px  
→ 5vw = 50px

---

## 3.5 vh (Viewport Height)

1vh = 1% of the **viewport height**

```css
section {
  height: 100vh;
}
```

### Result
The section takes **full screen height**

---

## 3.6 vmin and vmax

| Unit | Meaning |
|------|--------|
| vmin | smaller of width/height |
| vmax | larger of width/height |

```css
.box {
  width: 10vmin;
}
```

---

# 4. Practical Comparison

## HTML

```html
<div class="container">
  <p class="px">Pixel Text</p>
  <p class="rem">REM Text</p>
  <p class="em">EM Text</p>
</div>
```

## CSS

```css
.container {
  font-size: 16px;
}

.px {
  font-size: 20px;
}

.rem {
  font-size: 2rem;
}

.em {
  font-size: 2em;
}
```

---

# 5. When to Use Each Unit

## Use px when:
- Fixed sizes are needed
- Borders and small UI elements

## Use % when:
- Layout depends on parent size

## Use rem when:
- Consistent scaling across the page
- Font sizes (recommended)

## Use em when:
- Scaling inside components

## Use vw / vh when:
- Full-screen layouts
- Responsive typography

---

# 6. Common Mistakes

### Mixing em too deeply

```css
.parent {
  font-size: 20px;
}

.child {
  font-size: 2em;
}
```

Nested `em` values can become unpredictable.

---

### Using only px for everything

This makes layouts:
- Not responsive
- Harder to scale

---

# 7. Quick Summary Table

| Unit | Type | Based On |
|------|------|--------|
| px | Absolute | Screen pixel |
| % | Relative | Parent |
| em | Relative | Parent font-size |
| rem | Relative | Root font-size |
| vw | Relative | Viewport width |
| vh | Relative | Viewport height |

---

# 8. Key Takeaways

1. Absolute units = fixed sizes  
2. Relative units = flexible sizes  
3. Use **rem for fonts**  
4. Use **% and vw/vh for layout**  
5. Avoid overusing `em` in deep nesting  

---

# 9. Practice Question

## HTML

```html
<div style="font-size: 20px;">
  <p style="font-size: 2em;">Text</p>
</div>
```

## Question
What is the font size?

## Answer
2em × 20px = **40px**
