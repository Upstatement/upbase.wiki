### Columns
This mixin helps to quickly write cross-browser column layouts using our `.col` naming convention. Supports up to six columns of varying widths. 

**Usage** Designed for large layout situations, like when you're coding the columns that will structure an entire page. While it's possible to use for micro-layouts, you're usually a better off with [Pairs](Layout#pairs) or [Media Grid](Layout#media-grid) — see below.

**Notes** This method uses right margin to set the space between columns. Margin gets set to zero on the the final column. Units must be used consistently across the mixin. You can't set a width in percentages and a gutter in pixels. 

#### Standard

###### SCSS:

```scss
.l-leftbar {
	@include cols(2, 30%, 70%);
}
```

###### HTML:

```html
<section class="l-leftbar">
	<div class="col-1">
		<!-- Column 1 Content Goes Here -->
	</div>
	<div class="col-2">
		<!-- Column 2 Content Goes Here -->
	</div>
</section>
```


#### Liquid & Fixed Width Column  

<img src="http://i.imgur.com/MeQLKmP.png" alt="Liquid/Fixed Width Visual Example" style="display: block;" />      

Create a layout with one static-width column and one that flexes to fill the remaining space. Doing this requires a specific HTML structure because of the CSS trickery involved.

###### SCSS:

```scss
// Creates a 320px right-hand column with a 40px gutter
.l-homepage {
	@include static-grid(320px, 40px);
}

// Creates a 320px left-hand column with an 80px gutter
.l-archive {
	@include static-grid(220px, 80px, left);
}

```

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

###### Defaults:
```
grid-static($width, $margin, $static-col)
$width: Width of static column. Defaults to 300px;
$margin: Gutter width. Defaults to 40px;
$static-col: Set the static column. Defaults to right.
```

### Media Grid
<img src="http://i.imgur.com/rPznMJF.png" alt="Media Grid Visual Example" style="display: block; margin-bottom: 20px;" />      

Used to create a grid of items with equal widths using our `.media-block` naming convention (though this can be configured). Great for simple 50/50, 33/33/33, etc. grids. Particularly useful when designing for an unknown or varying number of items. 

**Usage** Designed for smaller layout situations, such as a grid of photos or three side-by-side teases.

**Notes** 
* This method uses padding and negative margin to set the space between each column. Unlike columns mixin, the gutter between objects can be precisely controlled with a percentage OR pixel value.
* The third argument in the mixin lets you override the default `.media-block` naming convention with your own custom class name. See example below.

###### SCSS:

```scss
// Creates 3-across grid with 30px gutter between each item 
.grid-3 {
	@include media-grid(3, 30px);
}

// Creates 5-across grid with a 40px gutter between each item, applied to class named .grid-item
//  
.grid-5 {
	@include media-grid(5, 40px, '.grid-item');
}
```

###### HTML:

```html
<div class="grid-3">
	<section class="media-block">
		<!-- Media Block Content Goes Here -->
	</section> <!-- /media-block -->
	<section class="media-block">
		<!-- Media Block Content Goes Here -->
	</section> <!-- /media-block -->
	<section class="media-block">
		<!-- Media Block Content Goes Here -->
	</section> <!-- /media-block -->
</article> <!-- /three-up -->

<div class="grid-5">
	<section class="grid-item">
		<!-- Media Block Content Goes Here -->
	</section> <!-- /media-block -->
	<section class="grid-item">
		<!-- Media Block Content Goes Here -->
	</section> <!-- /grid-item -->
	<section class="media-block">
		<!-- Media Block Content Goes Here -->
	</section> <!-- /grid-item -->
</article> <!-- /three-up -->
```

###### Defaults:
```
media-grid($num, $pad, $target)

$num: Number of columns. Defaults to 2;
$pad: Space between each item. AKA: The Gutter. Defaults to 20px;
$target: The class-name of the target children. Defaults to '.media-block'.
```



### Art & Text Pairs
<img src="http://i.imgur.com/Ays6UAc.png" alt="Art/Text Pair Visual Example" style="display: block; margin-bottom: 20px;" />      
 
Harmoniously places art and text next to each other. Good for thumbnails/text and many other art/text situations. A common scenario is a comment block with the avatar on the left.

**Notes** 
* Mixin is applied to the parent. CSS affects parent & children. See HTML for proper pattern.
* By default, the text is vertically aligned to center. That means if the image is taller than the text, text will be vertically aligned. This is configurable.
* Default alignment is with art on the left, though this can be flipped.

###### SCSS:

```scss
// Art is 100px wide. 30px gutter between art & text. Text fills remaining space.
.l-pair {
	@include pair(100px, 30px);
}
// Art is 10% wide. 4% gutter between art & text. 
// Vertically aligned to top. Art on the right.
.art-right {
	@include pair(10%, 4%, top, right);
}
```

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

###### Defaults:
```
pair($art-width: 50px, $art-margin: 20px, $v-align: middle, $direction: left)

$art-width: Width of the art. Defaults to 50px;
$art-margin: Gutter between art & text. Defaults to 20px; 
$v-align: Vertical alignment. Defaults to middle;
$direction: Determines art placement (left or right). Defaults to left;
```
