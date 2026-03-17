# CSS Color – Lecture Notes

## 1. What is CSS Color?

The `color` property in CSS is used to **set the color of text**, while other properties like `background-color`, `border-color`, etc., control other parts of an element.

```css
p {
  color: blue;
}
```

---

# 2. Ways to Define Colors in CSS

There are several ways to define colors in CSS:

1. Named Colors  
2. HEX (Hexadecimal)  
3. RGB / RGBA  
4. HSL / HSLA  

---

# 3. Named Colors

CSS provides **predefined color names**.

```css
p {
  color: red;
}
```

## Common Named Colors

- red
- blue
- green
- black
- white
- gray
- yellow

## Example

```html
<p class="named">Named color example</p>
```

```css
.named {
  color: purple;
}
```

### Pros
- Easy to read
- Good for beginners

### Cons
- Limited choices

---

# 4. HEX Colors

HEX stands for **Hexadecimal** and is one of the most common formats.

## Format

```css
#RRGGBB
```

- RR = Red
- GG = Green
- BB = Blue

Each value ranges from **00 to FF** (0–255 in decimal)

## Example

```css
p {
  color: #ff0000;
}
```

This means:
- Red = 255
- Green = 0
- Blue = 0

→ Pure red

---

## Short HEX

```css
#RGB
```

Example:

```css
color: #f00;
```

Equivalent to:

```css
color: #ff0000;
```

---

## More Examples

```css
color: #000000; /* black */
color: #ffffff; /* white */
color: #00ff00; /* green */
color: #0000ff; /* blue */
```

---

# 5. RGB Colors

RGB stands for **Red, Green, Blue**.

## Format

```css
rgb(red, green, blue)
```

Values range from **0 to 255**

## Example

```css
p {
  color: rgb(255, 0, 0);
}
```

→ Red

---

## Example HTML + CSS

```html
<p class="rgb">RGB Color</p>
```

```css
.rgb {
  color: rgb(0, 0, 255);
}
```

---

# 6. RGBA Colors (with Transparency)

RGBA adds **alpha (opacity)**.

## Format

```css
rgba(red, green, blue, alpha)
```

- Alpha ranges from 0 to 1
- 0 = fully transparent
- 1 = fully visible

## Example

```css
p {
  color: rgba(255, 0, 0, 0.5);
}
```

→ Semi-transparent red

---

## Example with Background

```html
<div class="box">Transparent Box</div>
```

```css
.box {
  background-color: rgba(0, 0, 255, 0.3);
  padding: 20px;
}
```

---

# 7. HSL Colors

HSL stands for:
- Hue
- Saturation
- Lightness

## Format

```css
hsl(hue, saturation, lightness)
```

---

## 7.1 Hue

- Value from **0 to 360**
- Represents color on a wheel

| Value | Color |
|------|------|
| 0    | Red |
| 120  | Green |
| 240  | Blue |

---

## 7.2 Saturation

- Percentage (0% to 100%)
- 0% = gray
- 100% = full color

---

## 7.3 Lightness

- Percentage (0% to 100%)
- 0% = black
- 50% = normal
- 100% = white

---

## Example

```css
p {
  color: hsl(0, 100%, 50%);
}
```

→ Red

---

## Example HTML + CSS

```html
<p class="hsl">HSL Color</p>
```

```css
.hsl {
  color: hsl(200, 100%, 50%);
}
```

---

# 8. HSLA (HSL with Transparency)

```css
hsla(hue, saturation, lightness, alpha)
```

## Example

```css
p {
  color: hsla(120, 100%, 50%, 0.5);
}
```

→ Semi-transparent green

---

# 9. Comparison Example

## HTML

```html
<p class="named">Named</p>
<p class="hex">HEX</p>
<p class="rgb">RGB</p>
<p class="hsl">HSL</p>
```

## CSS

```css
.named {
  color: red;
}

.hex {
  color: #ff0000;
}

.rgb {
  color: rgb(255, 0, 0);
}

.hsl {
  color: hsl(0, 100%, 50%);
}
```

All produce the **same red color**.

---

# 10. When to Use Each

## Named
- Simple projects
- Quick testing

## HEX
- Most common in design
- Used in UI/UX tools

## RGB / RGBA
- Useful for transparency
- Dynamic color changes

## HSL / HSLA
- Easier to adjust brightness and saturation
- Great for design systems

---

# 11. Quick Summary Table

| Format | Example | Notes |
|------|--------|------|
| Named | red | Easy but limited |
| HEX | #ff0000 | Most common |
| RGB | rgb(255,0,0) | Numeric control |
| RGBA | rgba(255,0,0,0.5) | With transparency |
| HSL | hsl(0,100%,50%) | Easy color tuning |
| HSLA | hsla(0,100%,50%,0.5) | With transparency |

---

# 12. Practice Question

## HTML

```html
<p class="test">Hello</p>
```

## CSS

```css
.test {
  color: rgba(0, 255, 0, 0.5);
}
```

## Answer

The text will be:
- Green
- Semi-transparent
