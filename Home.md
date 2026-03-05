# JavaScript, Programming Language

In order to understand, or navigate safely, the *programming* space called **JaveScript**, or **Web Development** (Frontend), or just **Frontend** increasingly, as other frontend technologies are replaced more and more by web technology, except in high end visualization needs (which include gaming), we need to look at how it came into being and took over the world.

I'll lazily quote Wikipedia:
> The first popular web browser with a graphical user interface, Mosaic, was released in 1993. The lead developers of Mosaic then founded the Netscape corporation, which released a more polished browser, Netscape Navigator, in 1994. This quickly became the most-used.[13]
> 
> During these formative years of the Web, web pages could only be static, lacking the capability for dynamic behavior after the page was loaded in the browser. There was a desire in the flourishing web development scene to remove this limitation, so in 1995, Netscape decided to add a programming language to Navigator. They pursued two routes to achieve this: collaborating with Sun Microsystems to embed the Java language, while also hiring Brendan Eich to embed the Scheme language.[6]
> 
> The goal was a "language for the masses",[14] "to help nonprogrammers create dynamic, interactive Web sites".[15] Netscape management soon decided that the best option was for Eich to devise a new language, with syntax similar to Java and less like Scheme or other extant scripting languages.[5][6] Although the new language and its interpreter implementation were called LiveScript when first shipped as part of a Navigator beta in September 1995, the name was changed to JavaScript for the official release in December.[6][1][16][17]
> 
> The choice of the JavaScript name has caused confusion, implying that it is directly related to Java. At the time, the dot-com boom had begun and Java was a popular new language, so Eich considered the JavaScript name a marketing ploy by Netscape.[14]

(https://en.wikipedia.org/wiki/JavaScript, 2026-02-20)


I'll be a bit more blunt in my commentary. JavaScript was rushed out to be the first to market with a minimum viable product, and very much driven by marketing and sales needs, giving the world a deeply flawed basic design. When it did however succeed, in my opinion because of a combination of first mover advantage and a really bad product strategy at Microsoft at the time, the world had to deal with what they had, and they did an amazing job with that. Once standardization was accepted by the previous IP holder, giving up all associated control/ rights, the community (in this case all interacting with the web) created many possible avenues forward, and the [ECMAScript Standardization](https://en.wikipedia.org/wiki/ECMAScript) made JavaScript first a viable, then the only, solution for web based frontend development.

After Google prevented the performance collapse with [V8](https://en.wikipedia.org/wiki/V8_(JavaScript_engine)) JavaScript is the accepted, and only remaining, language on the web frontend (which increasingly almost everything except gaming GUIs become).

This history means that there is a lot of legacy bad code based on early language features and design paradigms out there, and new code keeps being written in those bad (usually deprecated features based) ways, as old programmers keep doing what they know, and new badly taught ones find bad code online or in old books (there is an annoying lack of modern books) and never learn how to use the current version of the language as intended. After thirty years of learning and standardization, and adoption by all big players, and them engaging and advancing that standardization, including new features, JavaScript still has its annoying oddities, but most tasks can be done in acceptable ways with it -- as arguably its adoption in itself proves.

One should be aware of [TypeScript](https://en.wikipedia.org/wiki/TypeScript), which does not replace JavaScript, but is increasingly being used for development to produce JavaScript. There is lively debate who should use TypeScript for what, and for what one should stick to doing JavaScript directly. Foundry-wise, the Core developers stick to JavaScript, and only use TypeScript documentation tools for API documentation. There are however Systems that are written in TypeScript.


# HTML

## Basics
## CSS

## DOM Model

> The Document Object Model (DOM) connects web pages to scripts or programming languages by representing the structure of a document—such as the HTML representing a web page—in memory. Usually it refers to JavaScript, even though modeling HTML, SVG, or XML documents as objects are not part of the core JavaScript language.
>
> The DOM represents a document with a logical tree. Each branch of the tree ends in a node, and each node contains objects. DOM methods allow programmatic access to the tree. With them, you can change the document's structure, style, or content.
>
> Nodes can also have event handlers attached to them. Once an event is triggered, the event handlers get executed.

(https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model, 2026-02-20)


### Sources
- https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model


# FVTT

## API
## Examples
