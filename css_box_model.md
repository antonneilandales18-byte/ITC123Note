# CSS Box Model – Lecture Notes

## 1. What is the CSS Box Model?

The **CSS Box Model** describes how every HTML element is structured and spaced.

Every element is treated as a **rectangular box** composed of:

1. Content  
2. Padding  
3. Border  
4. Margin  

---

## 2. Visual Structure

```
+-----------------------------+
|           Margin            |
|  +-----------------------+  |
|  |        Border         |  |
|  |  +-----------------+  |  |
|  |  |    Padding      |  |  |
|  |  |  +-----------+  |  |  |
|  |  |  | Content   |  |  |  |
|  |  |  +-----------+  |  |  |
|  |  +-----------------+  |  |
|  +-----------------------+  |
+-----------------------------+
```

---

# 3. The Four Parts

## 3.1 Content

The **content** is the actual text or element inside the box.

```css
.box {
  width: 200px;
  height: 100px;
}
```

This defines the size of the **content area only**.

---

## 3.2 Padding

Padding is the space **inside the border**, around the content.

```css
.box {
  padding: 20px;
}
```

### Example

```html
<div class="box">Hello</div>
```

```css
.box {
  background: lightblue;
  padding: 20px;
}
```

### Effect
- Adds space between text and border
- Background color fills padding

---

## 3.3 Border

The border wraps around padding and content.

```css
.box {
  border: 2px solid black;
}
```

### Border Properties

```css
border-width: 2px;
border-style: solid;
border-color: black;
```

---

## 3.4 Margin

Margin is the space **outside the border**.

```css
.box {
  margin: 20px;
}
```

### Effect
- Creates space between elements
- Does NOT have background color

---

# 4. Complete Example

## HTML

```html
<div class="box">Box Model</div>
```

## CSS

```css
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid black;
  margin: 30px;
  background-color: lightblue;
}
```

---

# 5. Total Size Calculation

By default:

```
Total Width = width + padding + border + margin
```

### Example

```css
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid black;
}
```

### Computation

- Content = 200px  
- Padding = 20px × 2 = 40px  
- Border = 5px × 2 = 10px  

**Total width = 250px**

---

# 6. box-sizing Property

Controls how width and height are calculated.

---

## 6.1 content-box (default)

```css
box-sizing: content-box;
```

- Width applies to content only
- Padding and border are added outside

---

## 6.2 border-box (recommended)

```css
box-sizing: border-box;
```

- Width includes padding and border
- Easier to control layout

---

## Example

```css
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid black;
  box-sizing: border-box;
}
```

### Result
Total width stays **200px**

---

# 7. Individual Sides

You can control each side separately.

```css
padding-top: 10px;
padding-right: 20px;
padding-bottom: 30px;
padding-left: 40px;
```

### Shortcut

```css
padding: 10px 20px 30px 40px;
```

Order:
Top → Right → Bottom → Left

---

# 8. Margin Collapsing

Vertical margins can collapse.

```html
<div class="box1"></div>
<div class="box2"></div>
```

```css
.box1 {
  margin-bottom: 20px;
}

.box2 {
  margin-top: 30px;
}
```

### Result
Total space = **30px (not 50px)**

---

# 9. Practical Example

## HTML

```html
<div class="card">
  <h2>Title</h2>
  <p>Description here</p>
</div>
```

## CSS

```css
.card {
  width: 250px;
  padding: 20px;
  border: 1px solid #ccc;
  margin: 20px;
  box-sizing: border-box;
}

.card h2 {
  margin-bottom: 10px;
}
```

---

# 10. Common Mistakes

❌ Forgetting padding affects size  
❌ Using width without box-sizing  
❌ Confusing margin vs padding  

---

# 11. Quick Summary Table

| Part | Location | Affects Size? |
|------|--------|--------------|
| Content | Inside | Yes |
| Padding | Inside border | Yes |
| Border | Around padding | Yes |
| Margin | Outside border | No |

---

# 12. Key Takeaways

1. Every element is a box  
2. Box model = Content + Padding + Border + Margin  
3. Use `box-sizing: border-box` for easier layout  
4. Margin controls spacing outside  
5. Padding controls spacing inside  

---

# 13. Practice Question

## HTML

```html
<div class="box">Test</div>
```

## CSS

```css
.box {
  width: 100px;
  padding: 10px;
  border: 5px solid black;
}
```

## Question
What is the total width?

## Answer

100 + 20 + 10 = **130px**
