Creating strong website sections and subsections creates a good user experience for ALL users. 

# Best Accessibility Practices for Webpage Structure

## Headers

As shown in this [WebAIM study on screen reader information](https://webaim.org/projects/screenreadersurvey7/#finding), over 60% of respondents try using headers first to navigate through a lengthy website. Less than 8% listened through the entire website as-is to find specific information. As you can imagine, having effective headers grouped with relevant information makes this process much smoother for screen reader users. 

### To make effective and relevant headers think...
* Am I using headers simply for visual effects? 
  * If so, use CSS instead of a header tag
* Does this header make sense without surrounding context? 
  * Can you add more context to the header itself? 
* Is this header directly grouped with the relevant text? 
  * Try surrounding the combined header + text with a single div tag
* Does the heading have the proper level? 
  * There should only be one h1 on a page 
  * While you can skip a header level (ex. a page can have a h1 and two h3 but no h2), heading level should correspond with the real importance of the header 

## ARIA (and Semantic HTML)

The most important rule of ARIA: 
**No ARIA is Better Than Bad ARIA!**

If you are going to add ARIA, make sure it is appropriate. 

### But what is ARIA? 
ARIA (Accessible Rich Internet Applications) is extra information given to screen readers about content and interactive components. This is primarily used when [HTML semantic elements](https://www.w3schools.com/html/html5_semantic_elements.asp) do not apply or cannot be used. For example, role="banner" is equivalent to `<header>`. Whenever possible, use native HTML semantics instead of ARIA. 

Some HTML semantics include: 
* `<header>`
* `<footer>`
* `<main>`
* `<nav>`
* `<search>`

With both semantic HTML and ARIA roles should be used sparingly. There should be a **maximum** of one of each for the semantic tags listed above. That being said, for `<header>`, `<footer>`, and `<nav>` there should always be one, assuming that type of content exists. Always make sure to use ARIA and HTML semantics properly, as it can be very disorienting when used incorrectly. That being said, when used properly, it creates a significantly better screen reader user experience. 

For content that automatically updates, use the [aria-live attribute](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-live). (This will be discussed more later!) 

### To make effective and relevant ARIA think...
* Will the screen reader need additional information to understand this? 
  * Keep in mind, screen readers do not inherently know what a JavaScript function does 
* Can semantic HTML be used instead?
  * Using the `<button>` tag is much more effective than using a `<div>` that you label as a button using ARIA
* Do you have a `<header>`, `<footer>`, and `<nav>`?
  * If that type of content does not exist on the page, ignore the question above
 
### Learning more about ARIA
* [ARIA Best Practices](https://www.csun.edu/universal-design-center/aria-best-practices)
* [List of ARIA Roles](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles)