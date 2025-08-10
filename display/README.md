### Display Property
`display` property is used to specify how an element is shown on a web page. Every HTML element has a default display value, depending on what type of element it is. The default display value for most elements is `block` or `inline`. The `display` property is used to change the default display behavior of HTML elements. 

### Block-level Elements
A block-level element ALWAYS starts on a new line and takes up the full width available (stretches out to the left and right as far as it can).
#### Examples of block elements
`<div>`\
`<h1> - <h6>`\
`<p>`\
`<form>`\
`<header>`\
`<footer>`\
`<section>`
### Inline Elements
An inline element DOES NOT start on a new line and only takes up as much width as necessary.
#### Examples of Inline elements
`<span>`\
`<a>`\
`<img>`
### display Property Values
`inline` 	Displays an element as an inline element\
`block` 	Displays an element as a block element\
`contents` 	Makes the container disappear, making the child elements\ `children` of the element the next level up in the DOM\
`flex` 	Displays an element as a block-level flex container\
`grid` 	Displays an element as a block-level grid container\
`inline-block` 	Displays an element as an inline-level block container. The element itself is formatted as an inline element, but you can apply height and width values\
`inline-flex` 	Displays an element as an inline-level flex container\
`inline-grid`	Displays an element as an inline-level grid container\
`inline-table` 	The element is displayed as an inline-level table\
`list-item` 	Let the element behave like a `<li>` element
run-in 	Displays an element as either block or inline, depending on context\
`table` 	Let the element behave like a `<table>` element\
`table-caption` 	Let the element behave like a `<caption>` element\
`table-column-group` 	Let the element behave like a `<colgroup>` element\
`table-header-group` 	Let the element behave like a `<thead>` element\
`table-footer-group` 	Let the element behave like a `<tfoot>` element\
`table-row-group` 	Let the element behave like a `<tbody>` element\
`table-cell` 	Let the element behave like a `<td>` element\
`table-column` 	Let the element behave like a `<col>` element\
`table-row` 	Let the element behave like a `<tr>` element\
`none` 	The element is completely removed\
`initial` 	Sets this property to its default value\
`inherit` 	Inherits this property from its parent element
`display` 	Specifies how an element should be displayed
`visibility` 	Specifies whether or not an element should be visible
### Display:none;
`display: none;` is commonly used with JavaScript to hide and show elements without deleting and recreating them. The `<script>` element uses `display: none;` as default.
### Override The Default Display Value
Changing an inline element to a block element, or vice versa, can be useful for making the page look a specific way, and still follow the web standards.
### Example:
li {
  display: inline;
}
### Example:
span {
  display: block;
}
### Example:
a {
  display: block;
}
### Hide an Element - `display:none` or `visibility:hidden`
Hiding an element can be done by setting the `display` property to `none`. The element will be hidden, and the page will be displayed as if the element is not there:
### Example:
h1.hidden {
  display: none;
}
`visibility:hidden;` also hides an element.
However, the element will still take up the same space as before. The element will be hidden, but still affect the layout
### Example:
h1.hidden {
  visibility: hidden;
}

