````markdown
# HTML — Revision Notes

## 1. What is HTML?

**HTML = HyperText Markup Language**

HTML defines the **structure and content** of a webpage.

```text
HTML       → structure/content
CSS        → styling/layout
JavaScript → behaviour/interactivity
```

Example:

```html
<h1>Trading Dashboard</h1>
<p>Welcome to the dashboard.</p>
<button>Buy</button>
```

HTML uses **elements/tags** that the browser reads and turns into a webpage.

---

## 2. HTML Boilerplate

In VS Code, create a file ending in:

```text
.html
```

Example:

```text
index.html
```

Then type:

```text
!
```

and press **Enter/Tab** to generate the HTML boilerplate using Emmet.

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Website</title>
</head>

<body>

</body>

</html>
```

### What each part means

```text
<!DOCTYPE html>
→ tells the browser to use modern HTML

<html>
→ root of the HTML document

lang="en"
→ page language is English

<head>
→ information about the webpage

<meta charset="UTF-8">
→ supports a wide range of characters/symbols

<meta name="viewport" ...>
→ helps webpage display correctly on phones/tablets

<title>
→ text shown on the browser tab

<body>
→ visible webpage content
```

---

# Basic HTML Elements

## 3. HTML Element Structure

Most elements have:

```html
<tag>content</tag>
```

Example:

```html
<p>Hello World</p>
```

```text
<p>       → opening tag
Hello     → content
</p>      → closing tag
```

Some elements do not need closing tags:

```html
<br>
<hr>
<img>
<input>
```

---

## 4. Headings

HTML provides six heading levels:

```html
<h1>Main Heading</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>
```

```text
<h1> → highest / most important
<h6> → lowest
```

Use headings based on the structure of the page, not only because of their size.

---

## 5. Paragraph

Use `<p>` for paragraphs.

```html
<p>This is a paragraph.</p>
```

---

## 6. Line Break

`<br>` creates a line break.

```html
<p>
    Hello<br>
    World
</p>
```

Output:

```text
Hello
World
```

---

## 7. Horizontal Rule

`<hr>` creates a thematic break / horizontal separator.

```html
<h2>Portfolio</h2>

<hr>

<h2>Research</h2>
```

---

## 8. Bold, Italic and Underline

```html
<b>Bold</b>

<i>Italic</i>

<u>Underline</u>
```

Semantic alternatives:

```html
<strong>Important</strong>

<em>Emphasised</em>
```

`<strong>` and `<em>` also describe the meaning/importance of the text.

---

## 9. Superscript

Use `<sup>` for superscript.

```html
a<sup>2</sup>
```

Displays:

```text
a²
```

Example:

```html
a<sup>2</sup> + b<sup>2</sup>
```

---

## 10. Subscript

Use `<sub>` for subscript.

```html
H<sub>2</sub>O
```

Displays:

```text
H₂O
```

---

## 11. HTML Comments

Comments are ignored by the browser.

```html
<!-- This is a comment -->
```

Example:

```html
<!-- Navigation section -->

<nav>
    ...
</nav>
```

Useful for:

- explaining sections
- notes to yourself
- temporarily commenting out code

Do not put passwords or sensitive information inside HTML comments because users can inspect the HTML.

---

# HTML Attributes

## 12. What is an Attribute?

Attributes provide additional information about an HTML element.

General syntax:

```html
<tag attribute="value">
```

Example:

```html
<html lang="en">
```

```text
lang → attribute
en   → value
```

Another example:

```html
<a href="https://google.com">Google</a>
```

Here:

```text
href → attribute
https://google.com → value
```

---

# Links

## 13. Anchor Element

Use `<a>` to create links.

```html
<a href="https://google.com">
    Google
</a>
```

```text
<a>  → anchor element
href → destination
```

Example:

```html
<a href="https://github.com">
    Visit GitHub
</a>
```

### Open Link in New Tab

```html
<a
    href="https://github.com"
    target="_blank"
>
    GitHub
</a>
```

---

# Images

## 14. Image Element

Use `<img>` to display an image.

```html
<img
    src="image.png"
    alt="Description of image"
>
```

Important attributes:

```text
src → location/source of image
alt → text description of image
```

`alt` is useful for:

- accessibility
- screen readers
- when the image cannot load

---

## 15. Local Image Path

Suppose your project is:

```text
project/
├── index.html
└── chart.png
```

Use:

```html
<img
    src="chart.png"
    alt="Chart"
>
```

If the image is inside a folder:

```text
project/
├── index.html
└── images/
    └── chart.png
```

Use:

```html
<img
    src="images/chart.png"
    alt="Chart"
>
```

---

## 16. External Image Source

`src` can also contain an online URL.

```html
<img
    src="https://example.com/chart.png"
    alt="Market chart"
>
```

---

# Lists

## 17. Unordered List

Use `<ul>` when order does not matter.

```html
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

```text
<ul> → unordered list
<li> → list item
```

Usually displayed with bullet points.

---

## 18. Ordered List

Use `<ol>` when order matters.

```html
<ol>
    <li>Learn HTML</li>
    <li>Learn CSS</li>
    <li>Learn JavaScript</li>
</ol>
```

Usually displayed with numbers.

---

## 19. Nested Lists

Lists can contain other lists.

```html
<ul>
    <li>
        Frontend

        <ul>
            <li>HTML</li>
            <li>CSS</li>
        </ul>
    </li>

    <li>Backend</li>
</ul>
```

---

# Block and Inline Elements

## 20. Block Elements

Block elements usually:

- start on a new line
- take the available width

Examples:

```html
<h1>
<p>
<div>
<section>
```

Example:

```html
<p>First paragraph</p>
<p>Second paragraph</p>
```

Each paragraph appears on a separate line.

---

## 21. Inline Elements

Inline elements usually:

- remain on the same line
- only use the space they need

Examples:

```html
<a>
<span>
<img>
<strong>
<em>
```

Example:

```html
<a href="#">Google</a>
<a href="#">YouTube</a>
```

The links can appear beside each other.

---

# div and span

## 22. div

`<div>` is a generic **block container**.

It is used to group elements together.

```html
<div>
    <h2>Portfolio</h2>
    <p>Current positions</p>
</div>
```

Later CSS can style the entire group.

Example:

```html
<div style="background-color: lightblue;">
    <p>Hello</p>
</div>
```

The `background-color` here is an inline CSS style.

Later, styling should normally be placed in CSS rather than directly in HTML.

---

## 23. span

`<span>` is a generic **inline container**.

Useful when targeting part of a line.

```html
<p>
    Portfolio Return:
    <span style="color: green;">+8%</span>
</p>
```

Main difference:

```text
<div>  → block container
<span> → inline container
```

---

# Semantic HTML

## 24. What is Semantic HTML?

Semantic elements describe the **meaning/purpose** of the content.

Examples:

```html
<header>
<nav>
<main>
<section>
<article>
<aside>
<footer>
```

These are more descriptive than using `<div>` everywhere.

Benefits:

- easier code to understand
- better accessibility
- clearer webpage structure
- helps search engines understand content

---

## 25. Common Semantic Elements

### header

Header/introduction of a page or section.

```html
<header>
    <h1>Quant Research Dashboard</h1>
</header>
```

### nav

Navigation links.

```html
<nav>
    <a href="/">Home</a>
    <a href="/research">Research</a>
</nav>
```

### main

Main content of the webpage.

```html
<main>
    <h2>Market Overview</h2>
</main>
```

### section

Groups related content.

```html
<section>
    <h2>Portfolio</h2>
    <p>Portfolio information...</p>
</section>
```

### article

Self-contained content.

Examples:

- blog post
- news article
- research note

```html
<article>
    <h2>Momentum Strategy</h2>
    <p>Research findings...</p>
</article>
```

### aside

Secondary or related content.

```html
<aside>
    Related research
</aside>
```

### footer

Footer information.

```html
<footer>
    Copyright 2026
</footer>
```

---

## 26. Semantic vs Non-Semantic

Semantic:

```html
<header>
<main>
<section>
<footer>
```

Non-semantic:

```html
<div>
<span>
```

`div` and `span` group content but do not explain what the content represents.

---

# HTML Entities

## 27. HTML Entities

HTML entities represent reserved/special characters.

They usually:

```text
start with &
end with ;
```

Examples:

```html
&lt;
&gt;
&amp;
&nbsp;
```

Meaning:

```text
&lt;   → <
&gt;   → >
&amp;  → &
&nbsp; → non-breaking space
```

Example:

```html
<p>5 &lt; 10</p>
```

Displays:

```text
5 < 10
```

---

## 28. Non-Breaking Space

`&nbsp;` creates a space that the browser preserves.

```html
Hello&nbsp;&nbsp;&nbsp;World
```

Do not use lots of `&nbsp;` for webpage layout.

CSS should normally handle spacing.

---

# Emmet

## 29. Emmet in VS Code

Emmet helps generate HTML quickly.

Example:

```text
p
```

can expand to:

```html
<p></p>
```

Parent-child syntax:

```text
ul>li
```

generates:

```html
<ul>
    <li></li>
</ul>
```

Multiple elements:

```text
ul>li*3
```

generates:

```html
<ul>
    <li></li>
    <li></li>
    <li></li>
</ul>
```

---

# HTML Tables

## 30. Basic Table

Tables are used for tabular data.

```html
<table>

    <tr>
        <th>Asset</th>
        <th>Price</th>
    </tr>

    <tr>
        <td>BTC</td>
        <td>65000</td>
    </tr>

</table>
```

Main tags:

```text
<table> → entire table
<tr>    → table row
<th>    → table header cell
<td>    → table data cell
```

---

## 31. Table Caption

Use `<caption>` to give the table a title.

```html
<table>

    <caption>Portfolio</caption>

    <tr>
        <th>Asset</th>
        <th>Weight</th>
    </tr>

</table>
```

---

## 32. thead, tbody and tfoot

Tables can have semantic sections:

```html
<table>

    <thead>
        ...
    </thead>

    <tbody>
        ...
    </tbody>

    <tfoot>
        ...
    </tfoot>

</table>
```

Meaning:

```text
<thead> → table header section
<tbody> → main table data
<tfoot> → footer/summary
```

Example:

```html
<table>

    <thead>
        <tr>
            <th>Asset</th>
            <th>Return</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>BTC</td>
            <td>8%</td>
        </tr>

        <tr>
            <td>ETH</td>
            <td>5%</td>
        </tr>
    </tbody>

</table>
```

---

## 33. colspan

`colspan` makes one cell occupy multiple columns.

```html
<th colspan="2">
    Price
</th>
```

This cell spans **2 columns**.

---

## 34. rowspan

`rowspan` makes one cell occupy multiple rows.

```html
<th rowspan="2">
    Asset
</th>
```

This cell spans **2 rows**.

---

## 35. rowspan + colspan Example

```html
<table>

    <tr>
        <th rowspan="2">Asset</th>
        <th colspan="2">Price</th>
    </tr>

    <tr>
        <th>USD</th>
        <th>EUR</th>
    </tr>

</table>
```

---

# HTML Forms

## 36. What is a Form?

Forms collect data from users.

```html
<form>
    ...
</form>
```

Common examples:

- login
- signup
- search
- feedback
- filters
- questionnaires

---

## 37. action Attribute

`action` tells the browser **where the form data should be sent**.

```html
<form action="/server">
    ...
</form>
```

Think:

```text
action → destination
```

---

# Input Elements

## 38. input

`<input>` creates a form control.

```html
<input type="text">
```

The `type` attribute controls what kind of input appears.

Common types:

```html
<input type="text">
<input type="password">
<input type="number">
<input type="time">
<input type="color">
<input type="checkbox">
<input type="radio">
<input type="range">
<input type="submit">
```

---

## 39. Text Input

```html
<input type="text">
```

Example:

```html
<input
    type="text"
    placeholder="Enter username"
>
```

---

## 40. Password Input

```html
<input type="password">
```

Example:

```html
<input
    type="password"
    placeholder="Enter password"
>
```

The characters typed are visually hidden.

---

## 41. Number Input

```html
<input type="number">
```

Example:

```html
<input
    type="number"
    placeholder="Enter age"
>
```

---

## 42. Time Input

```html
<input type="time">
```

Displays a time selector.

---

## 43. Color Input

```html
<input type="color">
```

Displays a colour picker.

---

# Form Attributes

## 44. placeholder

`placeholder` shows temporary hint text inside an input.

```html
<input
    type="text"
    placeholder="Enter username"
>
```

The placeholder disappears when the user types.

A proper `<label>` should still normally be used.

---

## 45. id

`id` uniquely identifies an element on the webpage.

```html
<input id="username">
```

An `id` should normally be unique.

It is used by:

- labels
- CSS
- JavaScript
- links

---

## 46. label

A `<label>` describes an input.

```html
<label for="username">
    Username:
</label>

<input
    type="text"
    id="username"
>
```

The connection is:

```text
label for="username"
        ↓
input id="username"
```

Clicking the label focuses the input.

---

## 47. name

`name` determines the **key used when form data is submitted**.

```html
<input
    type="text"
    name="username"
>
```

If the user types:

```text
riya
```

the submitted data is:

```text
username=riya
```

Think:

```text
name=value
```

---

## 48. id vs name

Important distinction:

```text
id
→ identifies an element inside the webpage

name
→ identifies the data sent to the server
```

Example:

```html
<input
    id="username"
    name="user"
>
```

Inside the webpage:

```text
id = username
```

Submitted:

```text
user=value
```

---

## 49. value

`value` specifies the value associated with an input.

Example:

```html
<input
    type="radio"
    name="language"
    value="python"
>
```

If selected:

```text
language=python
```

is submitted.

---

# Form Submission

## 50. Query Parameters

Example form:

```html
<form action="/server">

    <input
        type="text"
        name="username"
    >

    <button type="submit">
        Submit
    </button>

</form>
```

If user enters:

```text
riya
```

the browser may request:

```text
/server?username=riya
```

With multiple values:

```text
/server?username=riya&age=26
```

Meaning:

```text
? → begins query parameters

& → separates parameters

username=riya
→ name=value
```

---

## 51. Search Form Example

A form can submit data to another website.

```html
<form action="https://www.youtube.com/results">

    <input
        type="text"
        name="search_query"
        placeholder="Search YouTube"
    >

    <button type="submit">
        Search
    </button>

</form>
```

If user types:

```text
javascript
```

the resulting URL may be:

```text
youtube.com/results?search_query=javascript
```

Think:

```text
action → destination

name → parameter/key

value → what the user entered
```

---

# Buttons

## 52. button

```html
<button>
    Click Me
</button>
```

Inside a form:

```html
<button type="submit">
    Submit
</button>
```

`type="submit"` submits the form.

---

## 53. Submit Input

You can also use:

```html
<input type="submit">
```

To change the button text:

```html
<input
    type="submit"
    value="Login"
>
```

`<button>` is normally more flexible.

---

# Checkboxes

## 54. Checkbox

Checkboxes allow independent/multiple selections.

```html
<input
    type="checkbox"
    id="math"
    name="subject"
    value="math"
>

<label for="math">
    Math
</label>
```

---

## 55. checked

`checked` makes a checkbox selected by default.

```html
<input
    type="checkbox"
    checked
>
```

`checked` is a **Boolean attribute**.

You do not need:

```html
checked="true"
```

---

## 56. Multiple Checkboxes

```html
<input
    type="checkbox"
    id="math"
    name="subject"
    value="math"
>
<label for="math">Math</label>

<input
    type="checkbox"
    id="stats"
    name="subject"
    value="statistics"
>
<label for="stats">Statistics</label>
```

Both can be selected.

Checkboxes are useful when the user may choose **multiple options**.

---

# Radio Buttons

## 57. Radio Input

Radio buttons are used when the user should choose **one option from a group**.

```html
<input
    type="radio"
    id="python"
    name="language"
    value="python"
>

<label for="python">
    Python
</label>
```

---

## 58. Radio Groups

Radio buttons belong to the same group when they use the same `name`.

```html
<input
    type="radio"
    id="python"
    name="language"
    value="python"
>
<label for="python">Python</label>

<input
    type="radio"
    id="cpp"
    name="language"
    value="cpp"
>
<label for="cpp">C++</label>

<input
    type="radio"
    id="javascript"
    name="language"
    value="javascript"
>
<label for="javascript">JavaScript</label>
```

Because every input uses:

```html
name="language"
```

only one can be selected.

---

## 59. Checkbox vs Radio

```text
Checkbox
→ multiple selections allowed

Radio
→ one selection from a group
```

---

# Dropdowns

## 60. select

`<select>` creates a dropdown.

```html
<select
    id="profession"
    name="profession"
>

    <option value="student">
        Student
    </option>

    <option value="developer">
        Developer
    </option>

</select>
```

```text
<select> → dropdown
<option> → one option
```

---

## 61. option value

Example:

```html
<option value="dev">
    Developer
</option>
```

The user sees:

```text
Developer
```

but the browser submits:

```text
dev
```

For:

```html
<select name="profession">
```

the submitted data becomes:

```text
profession=dev
```

---

## 62. selected

`selected` makes an option selected by default.

```html
<option
    value="developer"
    selected
>
    Developer
</option>
```

---

# Range Input

## 63. Range Slider

```html
<label for="volume">
    Volume
</label>

<input
    type="range"
    id="volume"
    name="volume"
    min="0"
    max="100"
>
```

---

## 64. Range Attributes

```html
<input
    type="range"
    min="0"
    max="100"
    step="10"
    value="70"
>
```

Meaning:

```text
min
→ minimum allowed value

max
→ maximum allowed value

step
→ increment size

value
→ starting/default value
```

Possible values:

```text
0
10
20
30
...
100
```

---

# Textarea

## 65. textarea

Use `<textarea>` for multi-line text input.

```html
<label for="feedback">
    Feedback:
</label>

<textarea
    id="feedback"
    name="feedback"
></textarea>
```

Useful for:

- comments
- messages
- descriptions
- feedback

Unlike `<input>`, `<textarea>` has an opening and closing tag.

---

## 66. rows and cols

```html
<textarea
    name="feedback"
    rows="5"
    cols="50"
></textarea>
```

```text
rows → visible number of lines
cols → approximate width
```

CSS is normally used to control size in real applications.

---

# Complete Form Example

## 67. Form Example

```html
<form action="/server">

    <div>

        <label for="username">
            Username:
        </label>

        <input
            type="text"
            id="username"
            name="username"
            placeholder="Enter username"
        >

    </div>

    <div>

        <label for="password">
            Password:
        </label>

        <input
            type="password"
            id="password"
            name="password"
            placeholder="Enter password"
        >

    </div>

    <div>

        <label for="age">
            Age:
        </label>

        <input
            type="number"
            id="age"
            name="age"
        >

    </div>

    <div>

        <p>Choose a language:</p>

        <input
            type="radio"
            id="python"
            name="language"
            value="python"
        >
        <label for="python">
            Python
        </label>

        <input
            type="radio"
            id="cpp"
            name="language"
            value="cpp"
        >
        <label for="cpp">
            C++
        </label>

    </div>

    <div>

        <label for="profession">
            Profession:
        </label>

        <select
            id="profession"
            name="profession"
        >

            <option value="">
                Select
            </option>

            <option value="student">
                Student
            </option>

            <option value="developer">
                Developer
            </option>

        </select>

    </div>

    <div>

        <label for="experience">
            Experience:
        </label>

        <input
            type="range"
            id="experience"
            name="experience"
            min="0"
            max="10"
            step="1"
            value="0"
        >

    </div>

    <div>

        <label for="feedback">
            Feedback:
        </label>

        <textarea
            id="feedback"
            name="feedback"
            rows="5"
            cols="40"
        ></textarea>

    </div>

    <button type="submit">
        Submit
    </button>

</form>
```

---

# Form Attributes Summary

## 68. Important Form Attributes

```text
type
→ type of input/control

id
→ uniquely identifies an element on the page

for
→ connects a label to an input's id

name
→ key sent when form is submitted

value
→ value sent when form is submitted

placeholder
→ hint shown inside an input

checked
→ checkbox/radio selected by default

selected
→ dropdown option selected by default

min
→ minimum allowed value

max
→ maximum allowed value

step
→ increment amount

action
→ destination where form data is sent
```

---

## 69. Input Mental Model

For:

```html
<input
    type="text"
    id="username"
    name="user"
    placeholder="Enter username"
>
```

Think:

```text
type="text"
→ what input should browser display?

id="username"
→ how is this element identified on the page?

name="user"
→ what key gets submitted?

placeholder="Enter username"
→ what hint should the user see?
```

If the user enters:

```text
riya
```

then:

```text
user=riya
```

can be submitted.

---

# Temporary Styling in HTML

## 70. Inline Style / Background Colour

You may temporarily style an element directly in HTML.

Example:

```html
<div style="background-color: red;">
    Hello
</div>
```

Another example:

```html
<p style="color: blue;">
    Hello
</p>
```

This is called **inline CSS**.

It is useful while experimenting, but normally CSS should be placed in a stylesheet.

Instead of:

```html
<div style="background-color: red;">
    Links
</div>
```

later prefer:

```html
<div class="links">
    Links
</div>
```

with CSS:

```css
.links {
    background-color: red;
}
```

---

# Inspecting HTML

## 71. Inspect / DevTools

You can inspect the HTML of a webpage using browser Developer Tools.

```text
Right Click → Inspect
```

On Mac:

```text
Cmd + Option + I
```

The **Elements** tab displays the HTML structure.

Example:

```html
<html>

    <body>

        <div>

            <h1>Heading</h1>

            <p>Paragraph</p>

        </div>

    </body>

</html>
```

You can temporarily change HTML/CSS inside DevTools.

These changes only affect your local browser and do **not** modify the real website.

---

# Final HTML Structure Example

## 72. Simple Complete Webpage

```html
<!DOCTYPE html>
<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta
        name="viewport"
        content="width=device-width, initial-scale=1.0"
    >

    <title>
        Quant Dashboard
    </title>

</head>

<body>

    <header>

        <h1>
            Quant Dashboard
        </h1>

        <nav>

            <a href="#">
                Home
            </a>

            <a href="#">
                Research
            </a>

            <a href="#">
                Portfolio
            </a>

        </nav>

    </header>

    <main>

        <section>

            <h2>
                Market Overview
            </h2>

            <p>
                Current market information.
            </p>

        </section>

        <section>

            <h2>
                Portfolio
            </h2>

            <table>

                <thead>

                    <tr>
                        <th>Asset</th>
                        <th>Return</th>
                    </tr>

                </thead>

                <tbody>

                    <tr>
                        <td>BTC</td>
                        <td>8%</td>
                    </tr>

                    <tr>
                        <td>ETH</td>
                        <td>5%</td>
                    </tr>

                </tbody>

            </table>

        </section>

        <section>

            <h2>
                Contact
            </h2>

            <form action="/contact">

                <label for="name">
                    Name:
                </label>

                <input
                    type="text"
                    id="name"
                    name="name"
                    placeholder="Enter your name"
                >

                <label for="message">
                    Message:
                </label>

                <textarea
                    id="message"
                    name="message"
                    rows="5"
                ></textarea>

                <button type="submit">
                    Submit
                </button>

            </form>

        </section>

    </main>

    <footer>

        <p>
            Quant Dashboard
        </p>

    </footer>

</body>

</html>
```
````
