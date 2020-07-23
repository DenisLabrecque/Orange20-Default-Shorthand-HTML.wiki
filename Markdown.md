Represents contents that need to be expanded from markdown syntax to HTML. Uses the [Showdown](https://github.com/showdownjs/showdown) converter. Content within the tags will be rendered as markdown. *Careful: if your code editor automatically formats text inside elements, the extra spacing will cause the markdown to display as plain text.* This tag can be combined inside other tags.

Something written like this:
```
<mark-down>
This is a paragraph!

* Bulleted item 1
* Bulleted item 2
</mark-down>
```

Expands to the following:
```
<p>This is a paragraph!</p>
<ul>
   <li>Bulleted item 1</li>
   <li>Bulleted item 2</li>
</ul>
```

# Content
Any valid markdown is accepted. It must conform with [Showdown's markdown syntax](https://github.com/showdownjs/showdown/wiki/Showdown's-Markdown-syntax).