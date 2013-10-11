### Columns
This mixin helps to quickly write cross-browser layouts using our common naming convention. Most commonly used for large layouts, creating columns that structure an entire page. While it's possible to use in smaller situations, such usage is discouraged. There's usually a better way (see: [Pairs](#pairs) or [Media Grid](#media-grid).

#### Standard

###### SCSS:

```scss
.whatever {
	@include cols(2, 30, 70);
}
```

###### HTML:

```html
<section class="whatever">
	<div class="col-1">
		<!-- Column 1 Content Goes Here -->
	</div>
	<div class="col-2">
		<!-- Column 2 Content Goes Here -->
	</div>
</section>
```

#### Liquid & Fixed Width Column  

###### HTML:

```html
<div class="l-static">
	<section class="ui-block-1">
		<div class="ui-block-inner">

			<!-- Block 1 Content Goes Here -->

		</div> <!-- /ui-block-inner -->
	</section> <!-- /ui-block-1 -->
	<section class="ui-block-2">
		<div class="ui-block-inner">

			<!-- Block 2 Content Goes Here -->

		</div> <!-- /ui-block-inner -->
	</section> <!-- /ui-block-2 --> 
</article> <!-- /l-static -->
```

### Media Grid
Used to create a grid of items with equal widths. Great for grids that may have an unknown number of items. Space between objects can be precisely controlled with a percentage OR pixel value. to create a

### Art & Text Pairs
Used for large layout situations

* FOR: Harmoniously placing art and text next to each other. Good for thumbnails/text and many other art/text situations. Mixin is applied to the parent. CSS affects parent & children. See HTML for proper pattern.
* WHY: It's a common pattern. It's easier to write this way.

###### HTML:

```html
<article class="l-pair">
	<div class="art-bd">
		<img class="art" src="#" />
	</div> <!-- /art-bd -->
	<div class="txt-bd">
		<h1>Headline</h1>
		<p>Paragraph paragraph paragraph paragraph</p>
	</div> <!-- /txt-bd -->
</article> <!-- /l-pair -->
```

###### SCSS:

```scss
.parent {
	@include pair(100px, 30px);
}
```