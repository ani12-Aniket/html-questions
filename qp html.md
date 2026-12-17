# Important HTML Questions and Answers

## HTML fundamentals

### 1. What is HTML?
HTML (HyperText Markup Language) is the standard markup language used to structure content on web pages. It describes elements such as headings, paragraphs, links, images, forms, and sections.

### 2. What is an HTML element?
An element is a piece of a document, usually made up of a start tag, content, and an end tag. For example, `<p>Hello</p>` is a paragraph element. Some elements, such as `<img>`, are void elements and do not have closing tags.

### 3. What is the difference between a tag and an element?
A tag is the markup inside angle brackets, such as `<h1>` or `</h1>`. An element includes the tags and the content between them, such as `<h1>Welcome</h1>`.

### 4. What does `<!DOCTYPE html>` do?
It declares that the document uses modern HTML (HTML5) and helps browsers render the page in standards mode.

### 5. What are HTML attributes?
Attributes provide additional information or configuration for an element. They are usually written in the opening tag, such as `href` in `<a href="https://example.com">Visit</a>`.

### 6. What is the difference between `id` and `class`?
An `id` identifies one unique element in a document. A `class` can be shared by multiple elements. Both can be used by CSS and JavaScript.

### 7. What are block and inline elements?
Traditionally, block elements start on a new line and take up the available width, while inline elements flow within a line of text. Examples include `<div>` (block) and `<span>` (inline). CSS can change how elements are displayed.

### 8. What are void elements?
Void elements cannot contain child content and do not have end tags. Examples include `<img>`, `<br>`, `<hr>`, `<input>`, and `<meta>`.

### 9. What is the difference between `<head>` and `<body>`?
`<head>` contains document metadata and linked resources, such as the page title, character encoding, stylesheets, and scripts. `<body>` contains the page content displayed to users.

### 10. Why is the `alt` attribute important on images?
It provides a text alternative when an image cannot be seen or loaded. Screen readers use it to convey the image's meaning. Decorative images should generally use `alt=""`.

## Semantic HTML and page structure

### 11. What is semantic HTML?
Semantic HTML uses elements whose names describe the meaning and role of their content, such as `<nav>`, `<main>`, `<article>`, and `<footer>`. It helps browsers, assistive technologies, and developers understand the page structure.

### 12. What is the difference between `<div>` and semantic elements?
`<div>` is a generic container with no inherent meaning. Semantic elements such as `<header>`, `<nav>`, and `<section>` communicate the purpose of their content. Use a semantic element when it accurately describes the content; use `<div>` for generic grouping.

### 13. What is the difference between `<section>` and `<article>`?
`<section>` groups related content, usually with a heading. `<article>` represents self-contained content that could make sense on its own, such as a news story or blog post.

### 14. What are `<header>`, `<nav>`, `<main>`, and `<footer>` used for?
- `<header>` contains introductory content for a page or section.
- `<nav>` contains a major set of navigation links.
- `<main>` contains the page's primary content; there should generally be one visible `<main>` per page.
- `<footer>` contains footer information for a page or section.

### 15. How should heading elements be used?
Use headings from `<h1>` through `<h6>` to represent the document's content hierarchy. Choose a heading level based on its place in the outline, not its default visual size; use CSS to style it.

### 16. What is the difference between `<strong>` and `<b>`?
`<strong>` indicates that its content has strong importance. `<b>` draws attention to text without adding that same importance. Their visual appearance can be styled independently with CSS.

### 17. What is the difference between `<em>` and `<i>`?
`<em>` marks stress emphasis that can affect the meaning of a sentence. `<i>` marks text set apart from the surrounding text, such as a technical term or a phrase in another language, without implying emphasis.

## Links, media, and embedded content

### 18. How do you create a hyperlink?
Use the `<a>` element with an `href` attribute: `<a href="/about">About us</a>`. The link text should clearly describe its destination or purpose.

### 19. How do you open a link in a new tab safely?
Use `target="_blank"` and include `rel="noopener"`: `<a href="https://example.com" target="_blank" rel="noopener">Example</a>`. Avoid opening new tabs unnecessarily, since it can surprise users.

### 20. What is the difference between an absolute URL and a relative URL?
An absolute URL includes the full address, such as `https://example.com/images/logo.png`. A relative URL is resolved from the current page or site, such as `/images/logo.png`.

### 21. How do you make an image responsive?
Use CSS, commonly `max-width: 100%; height: auto;`, so the image can shrink within its container while preserving its proportions. The `<picture>` element can provide alternative image sources for different conditions.

### 22. What is the purpose of the `<picture>` element?
It lets the browser choose among multiple image sources, for example to provide different formats or art-directed images at different viewport sizes. An `<img>` fallback should be included inside `<picture>`.

### 23. What is the difference between `<audio>` and `<video>`?
Both embed media and can provide browser playback controls with the `controls` attribute. `<audio>` is for sound; `<video>` is for moving images and can also include captions using `<track>`.

## Forms and input

### 24. How do you associate a label with a form control?
Give the control an `id` and set the label's `for` attribute to the same value:

```html
<label for="email">Email address</label>
<input id="email" name="email" type="email">
```

This makes the control easier to identify and gives users a larger clickable target.

### 25. What is the purpose of the `name` attribute in a form control?
The `name` identifies a control's value when the browser submits the form. A control without a `name` is generally not included in the submitted form data.

### 26. What is the difference between GET and POST in a form?
`GET` appends form data to the URL and is appropriate for retrieval or searches when the data is safe to appear in the URL. `POST` sends data in the request body and is commonly used when submitting or changing data. Neither replaces server-side validation or security.

### 27. What is HTML form validation?
HTML provides built-in constraints such as `required`, `min`, `max`, `minlength`, and input types such as `email`. These improve user feedback, but servers must validate submitted data too because browser-side checks can be bypassed.

### 28. What is the difference between `disabled` and `readonly`?
A disabled control cannot usually be focused or edited and is not submitted with the form. A read-only control cannot be edited but can generally be focused and is submitted.

### 29. What is the purpose of the `placeholder` attribute?
It provides a short hint inside an empty input. It is not a replacement for a visible `<label>`, because placeholder text disappears when users enter a value.

## Accessibility and browser behavior

### 30. What is accessibility in HTML?
Accessible HTML allows people with different abilities and assistive technologies to use web content. Good foundations include semantic elements, keyboard-operable controls, associated form labels, meaningful link text, and text alternatives for meaningful images.

### 31. What is ARIA, and when should it be used?
ARIA attributes add accessibility information when native HTML cannot express a widget's role, name, or state. Prefer native HTML elements first; ARIA does not add behavior, so custom controls still need correct keyboard and interaction support.

### 32. Why should buttons be real `<button>` elements?
Native buttons support keyboard interaction, focus, and accessibility semantics by default. A clickable `<div>` does not provide these behaviors automatically.

### 33. What is the purpose of the `lang` attribute?
It identifies the primary language of a document or element, for example `<html lang="en">`. Browsers and assistive technologies can use it for pronunciation and language-specific processing.

### 34. What does the viewport meta tag do?
It helps mobile browsers size and scale the page to the device's viewport. A common setting is:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

### 35. What is the difference between `async` and `defer` on a script?
Both allow an external script to download without blocking HTML parsing. `defer` runs after parsing and preserves order among deferred scripts. `async` runs as soon as it is downloaded, so execution order is not guaranteed.

### 36. What are `data-*` attributes?
They store custom data on an HTML element, for example `<button data-action="save">Save</button>`. JavaScript can read them through the element's `dataset` property. They should not be used as a substitute for meaningful HTML attributes.

## Quick best practices

- Use a clear document structure and semantic elements where appropriate.
- Include a page-specific `<title>`, a character encoding declaration, and a viewport setting.
- Give meaningful images useful `alt` text; use empty alt text for decorative images.
- Associate every form control with a label and give submitted controls a `name`.
- Use native buttons and links for their intended actions.
- Keep headings in a logical hierarchy and link text descriptive.
- Validate user-submitted data on the server, even when HTML validation is present.