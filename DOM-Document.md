# Introduction

> The Document interface represents any web page loaded in the browser and serves as an entry point into the web page's content, which is the [DOM tree](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model#what_is_a_dom_tree).
> 
> The DOM tree includes elements such as [&lt;body&gt;](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/body) and [&lt;table&gt;](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/table), among [many others](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements). It provides functionality globally to the document, like how to obtain the page's URL and create new elements in the document.The Document interface represents any web page loaded in the browser and serves as an entry point into the web page's content, which is the [DOM tree](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model#what_is_a_dom_tree).
>
> The DOM tree includes elements such as [&lt;body&gt;](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/body) and [&lt;table&gt;](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/table), among [many others](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements). It provides functionality globally to the document, like how to obtain the page's URL and create new elements in the document.

(https://developer.mozilla.org/en-US/docs/Web/API/Document, 2026-02-20)


# Examples

While it might not be good style, simply from the `Document`, using `document.getElementById(id)`, you can get an element, if it has its unique id, the first if the id isn't unique (bad design, id is supposed to be unique, `crypto.randomUUID()` provides unique ids), or via `document.querySelector(selectors)`.

# Sources
- https://developer.mozilla.org/en-US/docs/Web/API/Document