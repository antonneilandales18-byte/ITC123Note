# CSS Selectors – Detailed Lecture Notes

## What is a CSS Selector?

A **CSS selector** tells the browser **which HTML element or elements should receive a style**.

In other words:

- **HTML** provides the structure
- **CSS** provides the design
- **Selectors** connect the CSS to the HTML

Example:

```html
<p>Hello World</p>
<p>Welcome to CSS</p>
```

```css
p {
  color: blue;
}
```

**Explanation:**  
The selector `p` targets **all `<p>` elements**, so both paragraphs become blue.

---

# 1. Basic Selectors

## 1.1 Element Selector

An **element selector** targets all HTML elements of a given type.

```html
<h1>Main Title</h1>
<h1>Another Title</h1>
<p>This is a paragraph.</p>
```

```css
h1 {
  color: red;
}
```

### What happens?
- All `<h1>` elements become red.
- The `<p>` is not affected.

### When to use it
Use element selectors when you want to style **all elements of the same kind**.

### Common examples
- `p`
- `h1`
- `button`
- `img`
- `div`

---

## 1.2 Class Selector

A **class selector** targets elements that have a specific `class` attribute.  
A class starts with a **dot (`.`)** in CSS.

```html
<p class="highlight">Important note</p>
<p>This is normal text.</p>
<div class="highlight">This box is also highlighted.</div>
```

```css
.highlight {
  background-color: yellow;
}
```

### What happens?
- Any element with `class="highlight"` gets a yellow background.
- This works on different element types such as `<p>`, `<div>`, `<span>`, and more.

### Why classes are important
Classes are one of the **most commonly used selectors in real projects** because:
- they are reusable
- many elements can share the same class
- they are good for component-based styling

### One element can have multiple classes

```html
<p class="highlight large-text">Styled text</p>
```

```css
.highlight {
  background-color: yellow;
}

.large-text {
  font-size: 24px;
}
```

The paragraph receives **both styles**.

---

## 1.3 ID Selector

An **ID selector** targets one specific element using its `id` attribute.  
An ID starts with a **hash (`#`)** in CSS.

```html
<div id="header">Website Header</div>
<div>Another div</div>
```

```css
#header {
  background-color: black;
  color: white;
  padding: 20px;
}
```

### What happens?
- Only the element with `id="header"` is styled.
- The second `<div>` is unaffected.

### Important rule
An ID should be **unique** on the page.

### When to use it
Use IDs for:
- unique page sections
- JavaScript hooks
- special one-time styling

### Reminder
In modern CSS, developers often prefer **classes** over IDs for styling because classes are more reusable.

---

## 1.4 Universal Selector

The **universal selector** is written as `*` and targets **all elements**.

```html
<h1>Title</h1>
<p>Paragraph</p>
<div>Box</div>
```

```css
* {
  margin: 0;
  padding: 0;
}
```

### What happens?
All elements have their default margin and padding removed.

### Common use
This is often used in a **CSS reset** or **base styling**.

### Be careful
Since it affects everything, overusing it may lead to styles being too broad.

---

# 2. Group Selector

A **group selector** lets you apply the same style to several selectors at once by separating them with commas.

```html
<h1>Main Heading</h1>
<h2>Subheading</h2>
<h3>Smaller Heading</h3>
<p>Paragraph text</p>
```

```css
h1, h2, h3 {
  font-family: Arial, sans-serif;
  color: navy;
}
```

### What happens?
- All headings from `h1` to `h3` receive the same font and color.
- The paragraph is not affected.

### Why it is useful
It reduces repetition.

Instead of writing:

```css
h1 {
  color: navy;
}

h2 {
  color: navy;
}

h3 {
  color: navy;
}
```

you can write one grouped rule.

---

# 3. Combinator Selectors

Combinators describe the **relationship between elements**.

---

## 3.1 Descendant Selector

A **descendant selector** targets elements inside another element, even if they are nested deeply.

```html
<div>
  <p>Paragraph inside div</p>
  <section>
    <p>Nested paragraph inside section inside div</p>
  </section>
</div>

<p>Paragraph outside div</p>
```

```css
div p {
  color: green;
}
```

### What happens?
- Any `<p>` inside a `<div>` becomes green.
- The paragraph outside the `<div>` stays unchanged.

### Why?
Because `div p` means:
> select all paragraphs that are descendants of a div

That includes:
- direct children
- grandchildren
- deeper nested elements

---

## 3.2 Child Selector

A **child selector** targets only **direct children**.

```html
<div class="box">
  <p>Direct child paragraph</p>
  <section>
    <p>Nested paragraph</p>
  </section>
</div>
```

```css
.box > p {
  color: blue;
}
```

### What happens?
- Only the first paragraph is blue.
- The paragraph inside `<section>` is not selected.

### Why?
Because `>` means:
> select only direct children

### Descendant vs Child
- `div p` = all paragraphs inside div
- `div > p` = only direct paragraph children of div

---

## 3.3 Adjacent Sibling Selector

An **adjacent sibling selector** targets the element that comes **immediately after** another element.

```html
<h1>Main Title</h1>
<p>First paragraph after h1</p>
<p>Second paragraph after h1</p>
```

```css
h1 + p {
  color: orange;
}
```

### What happens?
- Only the **first** paragraph after the `<h1>` becomes orange.
- The second paragraph is not affected.

### Why?
Because `+` means:
> select the next immediate sibling only

---

## 3.4 General Sibling Selector

A **general sibling selector** targets **all sibling elements that come after** another element.

```html
<h1>Main Title</h1>
<p>First paragraph</p>
<p>Second paragraph</p>
<div>Box</div>
<p>Third paragraph</p>
```

```css
h1 ~ p {
  color: purple;
}
```

### What happens?
- All `<p>` elements after the `<h1>` become purple.
- The `<div>` is ignored because the selector only targets paragraphs.

### Why?
Because `~` means:
> select all matching siblings that follow the first element

---

# 4. Attribute Selectors

Attribute selectors target elements based on their HTML attributes.

---

## 4.1 Exact Attribute Match

```html
<input type="text" placeholder="Enter name">
<input type="password" placeholder="Enter password">
```

```css
input[type="text"] {
  border: 2px solid blue;
}
```

### What happens?
Only the text input gets the blue border.

---

## 4.2 Attribute Contains a Value

```html
<a href="https://www.google.com">Google</a>
<a href="https://www.yahoo.com">Yahoo</a>
```

```css
a[href*="google"] {
  color: red;
}
```

### What happens?
Any link whose `href` contains the word `"google"` turns red.

### Meaning of `*=`
> contains this text anywhere in the value

---

## 4.3 Attribute Starts With a Value

```html
<a href="https://example.com">Secure Link</a>
<a href="http://example.com">Non-secure Link</a>
```

```css
a[href^="https"] {
  color: green;
}
```

### Meaning of `^=`
> starts with this text

Only the secure link is green.

---

## 4.4 Attribute Ends With a Value

```html
<img src="photo.png" alt="PNG image">
<img src="logo.jpg" alt="JPG image">
```

```css
img[src$=".png"] {
  border: 3px solid black;
}
```

### Meaning of `$=`
> ends with this text

Only the PNG image gets the border.

---

# 5. Pseudo-Class Selectors

A **pseudo-class** targets an element based on its **state**, **position**, or **condition**.

---

## 5.1 `:hover`

```html
<button>Click Me</button>
```

```css
button:hover {
  background-color: black;
  color: white;
}
```

### What happens?
When the mouse pointer is placed over the button, the style changes.

---

## 5.2 `:focus`

```html
<input type="text" placeholder="Type here">
```

```css
input:focus {
  outline: 2px solid blue;
  background-color: #f0f8ff;
}
```

### What happens?
When the input is selected or active, it gets a blue outline.

### Why this matters
Useful for:
- forms
- accessibility
- user feedback

---

## 5.3 `:active`

```html
<a href="#">Press me</a>
```

```css
a:active {
  color: red;
}
```

### What happens?
The link turns red while it is being clicked.

---

## 5.4 `:first-child`

```html
<ul>
  <li>Apple</li>
  <li>Banana</li>
  <li>Orange</li>
</ul>
```

```css
li:first-child {
  font-weight: bold;
}
```

### What happens?
Only the first list item becomes bold.

---

## 5.5 `:last-child`

```css
li:last-child {
  color: blue;
}
```

### What happens?
Only the last list item becomes blue.

---

## 5.6 `:nth-child()`

This selector targets an element based on its position.

```html
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
  <li>Item 4</li>
</ul>
```

```css
li:nth-child(2) {
  color: red;
}
```

### What happens?
Only the second list item becomes red.

### More examples

```css
li:nth-child(odd) {
  background-color: #f2f2f2;
}

li:nth-child(even) {
  background-color: #dddddd;
}
```

This is useful for striped tables or alternating lists.

---

# 6. Pseudo-Element Selectors

A **pseudo-element** targets a specific part of an element.

---

## 6.1 `::before`

```html
<p class="note">Bring your notebook.</p>
```

```css
.note::before {
  content: "Note: ";
  font-weight: bold;
  color: red;
}
```

### What happens?
The text `Note:` appears before the paragraph content.

---

## 6.2 `::after`

```html
<p class="required">Name</p>
```

```css
.required::after {
  content: " *";
  color: red;
}
```

### What happens?
A red asterisk appears after the word “Name”.

---

## 6.3 `::first-letter`

```html
<p>Lorem ipsum dolor sit amet.</p>
```

```css
p::first-letter {
  font-size: 32px;
  font-weight: bold;
}
```

### What happens?
The first letter of the paragraph becomes larger.

---

## 6.4 `::first-line`

```html
<p>
  This is a long paragraph that spans multiple lines when displayed in a narrow container.
</p>
```

```css
p::first-line {
  color: blue;
}
```

### What happens?
Only the first visible line of the paragraph is styled.

---

## 6.5 `::selection`

```css
p::selection {
  background-color: yellow;
}
```

### What happens?
When the user highlights the paragraph text, the selection becomes yellow.

---

# 7. Modern Selectors

Modern CSS includes selectors that make styling more flexible and readable.

---

## 7.1 `:is()`

The `:is()` selector allows you to group multiple selectors more cleanly.

```html
<h1>Main Title</h1>
<h2>Sub Title</h2>
<h3>Small Title</h3>
<p>Paragraph</p>
```

```css
:is(h1, h2, h3) {
  color: blue;
  font-family: Arial, sans-serif;
}
```

### What happens?
All `h1`, `h2`, and `h3` elements receive the same style.

### Why use `:is()`?
It makes long selectors easier to write and read.

Example without `:is()`:

```css
section h1,
section h2,
section h3 {
  margin-bottom: 10px;
}
```

Example with `:is()`:

```css
section :is(h1, h2, h3) {
  margin-bottom: 10px;
}
```

---

## 7.2 `:where()`

The `:where()` selector works like `:is()`, but it has **zero specificity**.

```html
<section class="content">
  <h1>Heading</h1>
  <h2>Subheading</h2>
</section>
```

```css
:where(h1, h2, h3) {
  margin-top: 0;
}
```

### Why is that important?
Because styles written with `:where()` are easier to override later.

### Best use
Use `:where()` for:
- base styles
- resets
- framework defaults

---

## 7.3 `:has()`

The `:has()` selector targets an element **based on what is inside it** or **what is related to it**.

It is often called a **parent-like selector**.

### Example 1: Select a card that contains an image

```html
<div class="card">
  <img src="photo.jpg" alt="Photo">
  <p>Card with image</p>
</div>

<div class="card">
  <p>Card without image</p>
</div>
```

```css
.card:has(img) {
  border: 2px solid green;
  padding: 10px;
}
```

### What happens?
Only the `.card` that contains an `<img>` gets the green border.

---

### Example 2: Style a form group if it contains an invalid input

```html
<div class="form-group">
  <input type="text" required>
</div>
```

```css
.form-group:has(input:invalid) {
  border: 2px solid red;
}
```

### What happens?
If the input inside `.form-group` is invalid, the whole container gets a red border.

This is very useful for:
- forms
- validation
- interactive UI design

---

### Example 3: Select a heading if it is followed by a paragraph

```html
<h2>Section Title</h2>
<p>This paragraph comes right after the heading.</p>
```

```css
h2:has(+ p) {
  margin-bottom: 0;
}
```

### What happens?
The `<h2>` is styled only if it is immediately followed by a paragraph.

---

# 8. Combined Selectors

Selectors can be combined to become more specific.

```html
<div class="content">
  <p class="highlight">Hovered paragraph</p>
  <p>Normal paragraph</p>
</div>
```

```css
div.content p.highlight:hover {
  color: red;
}
```

### How to read it
This selector means:

- target a `div`
- that has the class `content`
- then find a `p`
- with class `highlight`
- and apply the style only when it is hovered

### Why combined selectors matter
They allow precise targeting without needing to create too many classes.

---

# 9. Sample Mini Demo

Here is one complete HTML example with matching CSS.

## HTML

```html
<div class="card">
  <h2 class="card-title">Profile</h2>
  <p class="description">This is a short description.</p>
  <a href="https://example.com" class="btn">Read More</a>
</div>
```

## CSS

```css
.card {
  border: 1px solid #ccc;
  padding: 20px;
  width: 250px;
}

.card-title {
  color: navy;
}

.card .description {
  color: #444;
}

.card .btn {
  color: white;
  background-color: teal;
  padding: 8px 12px;
  text-decoration: none;
}

.card .btn:hover {
  background-color: black;
}
```

## Explanation

- `.card` styles the outer container
- `.card-title` styles the heading
- `.card .description` targets the paragraph inside the card
- `.card .btn` styles the link like a button
- `.card .btn:hover` changes the button color on hover

---

# 10. Quick Comparison Table

| Selector Type | Symbol | Example | Purpose |
|---|---|---|---|
| Element | none | `p` | Targets all elements of that type |
| Class | `.` | `.box` | Targets reusable styles |
| ID | `#` | `#header` | Targets one unique element |
| Universal | `*` | `*` | Targets all elements |
| Descendant | space | `div p` | Targets nested elements |
| Child | `>` | `div > p` | Targets direct children |
| Adjacent sibling | `+` | `h1 + p` | Targets next sibling |
| General sibling | `~` | `h1 ~ p` | Targets all following siblings |
| Attribute | `[]` | `input[type="text"]` | Targets by attribute |
| Pseudo-class | `:` | `a:hover` | Targets states/conditions |
| Pseudo-element | `::` | `p::before` | Targets part of an element |

---

# 11. Most Important Things to Remember

1. **Element selector** styles all tags of the same type.
2. **Class selector** is the most commonly used selector in real projects.
3. **ID selector** should usually be unique.
4. **Descendant** and **child** selectors are not the same.
5. **Pseudo-classes** style states like hover and focus.
6. **Pseudo-elements** style parts of elements like the first letter or inserted content.
7. **`:is()`**, **`:where()`**, and **`:has()`** are modern selectors worth learning.

---

# 12. Practice Activity

Try predicting which elements will be styled.

## HTML

```html
<div class="container">
  <p class="intro">Hello</p>
  <p>World</p>
  <section>
    <p>Nested text</p>
  </section>
</div>
```

## CSS

```css
.container > p {
  color: blue;
}

.container p.intro {
  font-weight: bold;
}
```

## Answer

- `color: blue;` applies to the first two paragraphs because they are direct children of `.container`
- `font-weight: bold;` applies only to the paragraph with class `intro`
- The nested paragraph inside `<section>` is **not** a direct child, so it does not get the blue color

---

# 13. Final Summary

CSS selectors are the foundation of styling web pages.  
Before you can master layouts, animations, or responsive design, they need to understand how CSS chooses elements.

A good order for learning selectors is:

1. Element
2. Class
3. ID
4. Universal
5. Group
6. Descendant
7. Child
8. Sibling selectors
9. Attribute selectors
10. Pseudo-classes
11. Pseudo-elements
12. Modern selectors like `:is()`, `:where()`, and `:has()`

Mastering these selectors gives you much better control over their HTML and prepares them for more advanced CSS topics.
