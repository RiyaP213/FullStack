# Internet & Web Development — Quick Revision Notes

## 1. What is the Internet?

The **Internet** is a worldwide network of interconnected computers and devices.

Computers communicate with each other over networks using agreed rules called **protocols**.

### Basic idea

```text
Computer A  <---- network ---->  Computer B
```

Each device connected to a network is identified using an **IP address**.

Example:

```text
142.250.191.78
```

An IP address is like the address of a computer/server on a network.

---

## 2. Client and Server

Most websites work using a **client-server model**.

### Client

The client is the device/application requesting information.

Examples:

* Chrome
* Safari
* Firefox
* Mobile apps

### Server

A server is a computer/program that stays available to receive requests and send responses.

```text
Client
   |
   | request
   v
Server
   |
   | response
   v
Client
```

Example:

```text
Browser → "Give me amazon.com"
Server  → sends website data
Browser → displays the website
```

---

## 3. ISP

**ISP = Internet Service Provider**

An ISP connects your device/network to the Internet.

Examples:

* Vodafone
* Virgin Media
* Eir

Simplified flow:

```text
Your computer
     ↓
ISP
     ↓
Internet
     ↓
Server
```

---

## 4. Domain Names

Humans do not want to remember IP addresses such as:

```text
142.250.191.78
```

Instead we use domain names:

```text
google.com
amazon.com
github.com
```

A domain name is a human-readable name associated with an IP address.

---

## 5. DNS

**DNS = Domain Name System**

DNS converts a domain name into the IP address needed to locate a server.

Think of DNS like the Internet's phonebook.

```text
google.com
     ↓
DNS lookup
     ↓
142.250.xxx.xxx
```

So when you type:

```text
google.com
```

the browser needs to discover:

```text
What IP address belongs to google.com?
```

DNS provides that information.

---

## 6. Simplified Flow When Visiting a Website

Suppose you type:

```text
amazon.com
```

The rough process is:

```text
1. User enters amazon.com
          ↓
2. Browser needs server IP
          ↓
3. DNS resolves amazon.com → IP address
          ↓
4. Browser connects to that server
          ↓
5. Browser sends a request
          ↓
6. Server processes the request
          ↓
7. Server sends a response
          ↓
8. Browser receives HTML/CSS/JS
          ↓
9. Browser renders the webpage
```

---

# Web Development

## 7. What is Web Development?

**Web development** means building websites and web applications that run through the web.

A web application generally has several layers:

```text
Frontend
Backend
Database
```

---

# Frontend

## 8. What is Frontend?

The **frontend** is the part of a website that the user sees and interacts with.

Examples:

* buttons
* menus
* forms
* charts
* images
* search boxes
* navigation bars
* dashboards

The main frontend technologies are:

```text
HTML
CSS
JavaScript
```

A useful analogy:

```text
HTML        → structure
CSS         → appearance/style
JavaScript  → behaviour/functionality
```

### HTML = Skeleton

HTML defines what exists on the page.

Example:

```html
<h1>Trading Dashboard</h1>
<button>Buy</button>
```

---

### CSS = Style

CSS controls how the page looks.

Example:

```css
button {
    background-color: blue;
    font-size: 18px;
}
```

CSS controls things such as:

* colours
* fonts
* layout
* spacing
* animations
* responsive design

---

### JavaScript = Functionality

JavaScript makes the webpage interactive.

Example:

```javascript
button.addEventListener("click", function () {
    alert("Order submitted");
});
```

JavaScript can:

* respond to clicks
* modify page content
* fetch data from APIs
* validate forms
* update charts
* create interactive applications

---

## 9. What Does the Browser Do?

A browser such as Chrome receives web files and turns them into the page we see.

Simplified:

```text
HTML
CSS
JavaScript
   ↓
Browser
   ↓
Rendered webpage
```

The browser:

1. reads HTML
2. builds the page structure
3. applies CSS styling
4. executes JavaScript
5. displays the final interactive webpage

---

# Backend

## 10. What is Backend?

The **backend** is the part of the application running on the server.

Users normally do not directly see it.

The backend handles things such as:

* business logic
* authentication
* user accounts
* database operations
* APIs
* payments
* permissions
* calculations

Example:

```text
User clicks "Login"
        ↓
Frontend sends username/password
        ↓
Backend checks credentials
        ↓
Database is queried
        ↓
Backend returns result
```

Technologies from this course include:

```text
Node.js
Express
```

---

# Database

## 11. What is a Database?

A database stores application data.

Examples:

```text
Users
Orders
Transactions
Products
Messages
Portfolio holdings
```

Technologies from the course:

```text
SQL
MongoDB
```

Example:

```text
Frontend
    ↓
Backend
    ↓
Database
```

The frontend normally should not directly access the production database.

---

# Request and Response

## 12. How a Website Communicates

When you visit a website, the browser sends a **request**.

The server sends back a **response**.

```text
Browser
   |
   | HTTP Request
   v
Server
   |
   | HTTP Response
   v
Browser
```

The response may contain:

* HTML
* CSS
* JavaScript
* JSON
* images
* other files/data

---

## Example

You request:

```text
amazon.com
```

Simplified:

```text
Browser
   ↓ request
Amazon server
   ↓ response
HTML + CSS + JavaScript
   ↓
Browser renders Amazon page
```

For modern websites, many additional requests happen after the initial page loads.

---

# Inspect / Developer Tools

## 13. Inspecting a Website

Browsers contain **Developer Tools (DevTools)**.

You can usually open them using:

```text
Right Click → Inspect
```

or:

```text
F12
```

DevTools lets developers inspect what is happening inside a webpage.

Important tabs include:

### Elements

Shows the page's HTML structure.

You can inspect:

```html
<div>
<button>
<p>
<img>
```

You can even temporarily modify HTML/CSS to see how the page changes.

These changes are local and temporary — they do not modify the actual website on the server.

---

### Styles

Shows the CSS rules affecting a selected HTML element.

Useful for understanding:

```text
color
margin
padding
font-size
display
width
height
```

---

### Console

Used mainly for JavaScript.

Example:

```javascript
console.log("Hello");
```

It is also useful for seeing JavaScript errors.

---

### Network

Shows requests made by the browser.

You can inspect:

```text
API calls
images
HTML
JavaScript
CSS
response times
HTTP status codes
```

This becomes very useful later when working with APIs.

---

# Full Web Application Picture

```text
USER
 ↓
BROWSER
 ↓
FRONTEND
HTML + CSS + JavaScript
 ↓
HTTP REQUEST
 ↓
BACKEND
Node.js / Express
 ↓
DATABASE
SQL / MongoDB
 ↓
BACKEND
 ↓
HTTP RESPONSE
 ↓
FRONTEND
 ↓
BROWSER
 ↓
USER SEES RESULT
```

---

# Course Technology Map

```text
Frontend
├── HTML
├── CSS
├── JavaScript
├── Bootstrap
├── Tailwind
└── React

Backend
├── Node.js
└── Express

Database
├── SQL
└── MongoDB
```
