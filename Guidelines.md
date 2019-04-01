## Table of contents
- [Tooltip](#Tooltip)
***

In this section you will find more and more components that should be used as a standard to create a consistent visual appearance on the lab-site. If you need a default styling for a new component you want to use in your project just write an issue!

## Tooltip

The tooltip component is a ```div``` classed ```tooltip```. Within a ```tooltip--title``` and/or ```subtitle``` can be displayed. Data is wrapped in a ```div``` classed ```tooltip--datawrapper```. Each displayed data value is wrapped inside a ```div``` classed ```tooltip--datawrapper--row```. It has an attribute name classed ```attr``` and a value classed ```value```.

Use the defined CSS classes and HTML structure to setup a consistent styling for tooltips through various projects. The values should be coloured with the same color which is used in the visualisation for the displayed category.

```html
<div class="tooltip">
	
	<h3 class="tooltip--title">Tooltip Title</h3>
	<h3 class="tooltip--subtitle">Subtitle</h3>

	<div class="tooltip--datawrapper">
		<div class="tooltip--datawrapper--row">
			<p class="attr">Data attribute</p>
			<p class="value">25%</p>
		</div>
		<div class="tooltip--datawrapper--row">
			<p class="attr">Data attribute</p>
			<p class="value">25%</p>
		</div>
		<div class="tooltip--datawrapper--row">
			<p class="attr">Data attribute</p>
			<p class="value">25%</p>
		</div>
	</div>

</div>
```
