# Introduction

> The Document interface represents any web page loaded in the browser and serves as an entry point into the web page's content, which is the [DOM tree](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model#what_is_a_dom_tree).
> 
> The DOM tree includes elements such as [&lt;body&gt;](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/body) and [&lt;table&gt;](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/table), among [many others](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements). It provides functionality globally to the document, like how to obtain the page's URL and create new elements in the document.The Document interface represents any web page loaded in the browser and serves as an entry point into the web page's content, which is the [DOM tree](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model#what_is_a_dom_tree).
>
> The DOM tree includes elements such as [&lt;body&gt;](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/body) and [&lt;table&gt;](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/table), among [many others](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements). It provides functionality globally to the document, like how to obtain the page's URL and create new elements in the document.

(https://developer.mozilla.org/en-US/docs/Web/API/Document, 2026-02-20)


# Examples

While it might not be good style, simply from the `Document`, using `document.getElementById(id)`, you can get an element, if it has its unique id, the first if the id isn't unique (bad design, id is supposed to be unique, `crypto.randomUUID()` provides unique ids), or via `document.querySelectorAll(selectors)`. So let assume we use `class="myMessage"` in creating `ChatMessage`, and are setting unique IDs using

```js
<div class="myMessage" id="${crypto.randomUUID()}" style="color: white; font-size: large; font-weight: bold;">${keys.get(response.choice)}</div>
```
we can then select all `ChatMessage`s created by the `Macro` by `document.querySelectorAll('.myMessage')` which gives us the messages with unique IDs for further processing with direct access:
<img width="511" height="151" alt="image" src="https://github.com/user-attachments/assets/ef881d70-4c16-4d22-946d-e88d276a1ffa" />


# Sources
- https://developer.mozilla.org/en-US/docs/Web/API/Document