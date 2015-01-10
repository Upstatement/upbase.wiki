## Helpers

### Responsive Images  
Sets default properties of a responsive image, which are repetitive to write every time. Saves re-writing of multiple rules.

##### SASS
```scss
.hero-image {
	@include resp-img;
}
```

##### CSS Output
```css
.hero-image {
	width: 100%;
	max-width: 100%; 
}
```


### Content 

Fills a CSS element with blank content, though you can override with whatever you like. Mixin is optimized for filling the psuedo-clases :before, :after with blank content because they won't appear otherwise and the cross-browser character code for "blank" is tough to remember. 

##### SASS
```scss
.element:after {
	@include content;
}

.element {
	@include content(test);
}
```

##### CSS Output
```css
.element:after {
	content: '\0020';
}

.element {
	content: 'test';
}
```

### Transitions  
Our custom shorthand for quick-application of transition properties. Mixin is preloaded with common defaults, which can be tweaked on a per-project basis. Every value is optional. Output is cross-browser compatible.  

This mixin can't send multiple transitions at once. For multiple transitions and individual transition properties (just duration, property, delay, etc.) use [Compass defaults](http://compass-style.org/reference/compass/css3/transition/).


##### SASS
```scss
.example-loaded {
	@include trans(.5s, opacity, linear);
}
.example-time-only {
	@include trans(.1s);
}
.example-default {
	@include trans;
}
```

##### CSS Output
```css
.example-loaded {
	-webkit-transition-property: opacity .5s linear;
	-moz-transition-property: opacity .5s linear;
	-o-transition-property: opacity .5s linear;
	transition-property: opacity .5s linear;
}
.example-time-only {
	-webkit-transition-property: all .1s ease-in;
	-moz-transition-property: all .1s ease-in;
	-o-transition-property: all .1s ease-in;
	transition-property: all .1s ease-in;
}
.example-default {
	-webkit-transition-property: all .2s ease-in;
	-moz-transition-property: all .2s ease-in;
	-o-transition-property: all .2s ease-in;
	transition-property: all .2s ease-in;
}
```

##### Variables & Defaults
```scss
@include trans($time, $properties, $timing-function);
$time: .2s;
$property: all;  
$timing-property: ease-in;
```




### User-Select 
Cross-browser mixin that makes text unselectable. Useful on button elements, particularly on touch devices where the user wants to click the button, not select the button text. 

Accepts all [valid user-select values](https://developer.mozilla.org/en-US/docs/Web/CSS/user-select): all | text | element | none (mixin default) 

##### SASS
```scss
.example {
	@include user-select;
}
.example-element {
	@include user-select(element);
}
```

##### CSS Output
```css
.example {
	-webkit-user-select: none;
	-khtml-user-select: none;
	-moz-user-select: none;
	-ms-user-select: none;
	-o-user-select: none;
	user-select: none;
}
.example-element {
	-webkit-user-select: element;
	-khtml-user-select: element;
	-moz-user-select: element;
	-ms-user-select: element;
	-o-user-select: element;
	user-select: element;
}
```

### Reset Clearfix
* FOR: Removing pie-clearfix from an element after it's been applied    
* WHY: Hard to remember attribute combo. Helpful in responsive layouts.    

**Sass**
```scss
@include reset-clearfix;
```

**Source**
```scss
@mixin reset-clearfix {
	&:after {
		display: initial;
		clear: none;
	}
}
```

### Size    
* FOR: Applying width & height in a single declaration    
* WHY: Faster. Less typing. Easier to deal with squares    
* NOTE: If you supply a single value, the result is a square    
* REF: http://bourbon.io/docs/#size    

**Sass**
```scss
@include size(50px 100px);
```

**Source**
```scss 
@mixin size($size) {
  @if length($size) == 1 {
    @if $size == auto {
      width:  $size;
      height: $size;
    }
 
    @else if unitless($size) {
      width:  $size + px;
      height: $size + px;
    }
 
    @else if not(unitless($size)) {
      width:  $size;
      height: $size;
    }
  }
 
  // Width x Height
  @if length($size) == 2 {
    $width:  nth($size, 1);
    $height: nth($size, 2);
 
    @if $width == auto {
      width: $width;
    }
    @else if not(unitless($width)) {
      width: $width;
    }
    @else if unitless($width) {
      width: $width + px;
    }
 
    @if $height == auto {
      height: $height;
    }
    @else if not(unitless($height)) {
      height: $height;
    }
    @else if unitless($height) {
      height: $height + px;
    }
  }
}
```

### Colors

#### Tint & Shade    
* FOR: More reliable color manipulation    
* WHY: Built-in SASS color functions can be limited and unpredictable. This functions more like swatch tints in Adobe programs    
* HOW: Adds a percentage of black or white to the base color    
* REF: http://bourbon.io/docs/#tint-shade    

**Sass**
```scss
@include tint(red, 40%);    
```

**Source**
```scss
// Add percentage of white to a color
@function tint($color, $percent){
  @return mix(white, $color, $percent);
}

// Add percentage of black to a color
@function shade($color, $percent){
  @return mix(black, $color, $percent);
}
```


#### Black & White    
* FOR: Making blacks and whites when you need em    
* JARED PLEASE ELABORATE. What does it do, exactly? Makes a white with 60% opacity?
```scss
.background {
	color:white(60);
}
.body-text {
	color:black(90);
}
```

### Input Defaults    
* FOR: Zero'ing out the style on an input field (text input, radio button, etc)    
* WHY: It's a lot to write and remember all these characteristics    

**Sass**
```scss
@include input-default;    
```

**Source**
```scss
@mixin input-default {
	border: 0;
	background-color: transparent;
	@include box-shadow(none);
	@include border-radius(0);
	-webkit-appearance: none;
	&:focus {
		outline: 0;
	}
}
```


### Triangles    
* FOR: Quickly making CSS triangles    
* WHY: It's annoying to remember how these attribute work    
* Plus CSS triangles are really flexible and awesome    

**Sass**
```scss
@include triangle(right, 6px, #000, .68);    
```

**Source**
```scss
@mixin triangle($tri-orientation: down, $tri-width: 3px, $tri-color: #666, $mult:1) {
	@include rotate(.1deg);
	
	@if $tri-orientation == "up" or $tri-orientation == "top" {
		border-left: $tri-width*$mult solid transparent;
		border-right: $tri-width*$mult solid transparent;
		border-bottom: $tri-width solid $tri-color;
	}

	@if $tri-orientation == "down" or $tri-orientation == "bottom" {
		border-left: $tri-width*$mult solid transparent;
		border-right: $tri-width*$mult solid transparent;
		border-top: $tri-width solid $tri-color;
	}

	@if $tri-orientation == "left" {
		border-top: $tri-width*$mult solid transparent;
		border-bottom: $tri-width*$mult solid transparent;
		border-right: $tri-width solid $tri-color;
		border-left:0px solid transparent;
	}

	@if $tri-orientation == "right" {
		border-top: $tri-width*$mult solid transparent;
		border-bottom: $tri-width*$mult solid transparent;
		border-left: $tri-width solid $tri-color;
		border-right:0px solid transparent;
	}
}
```

### Absolute Positioning    
* FOR: Quickly setting the top, right, left, and bottom positions of an absolutely positioned element    
* WHY: It's verbose to write everytime in CSS    

**Sass**
```scss
.absolute-example {
   @include absolute(n 0 10px 0);
}
```

**CSS Output**
```css
.absolute-example {
   position: absolute;
   left: 0;
   bottom: 10px;
   right: 0;
}
```

**Source**
```scss
@mixin absolute($coordinates: n n n n) {

  $top: nth($coordinates, 1);
  $right: nth($coordinates, 2);
  $bottom: nth($coordinates, 3);
  $left: nth($coordinates, 4);

  position: absolute;

  @if $top == auto or $top == a {
    top: auto;
  }
  // Print nothing if we write an "n" or "none"
  @else if $top == n or $top == none {
  }
  @else {
    top: $top;
  }

  @if $right == auto or $right == a {
    right: auto;
  }
  // Print nothing if we write an "n" or "none"
  @else if $right == n or $right == none {
  }
  @else {
    right: $right;
  }

  @if $bottom == auto or $bottom == a {
    bottom: auto;
  }
  // Print nothing if we write an "n" or "none"
  @else if $bottom == n or $bottom == none{
  }
  @else {
    bottom: $bottom;
  }

  @if $left == auto or $left == a {
    left: auto;
  }
  // Print nothing if we write an "n" or "none"
  @else if $left == n or $left == none {
  }
  @else {
    left: $left;
  }
}

@mixin unabsolute {
	position: static;
	top: auto;
	right: auto;
	bottom: auto;
	left: auto;
}
```

### Absolute Centering
Centers absolutely positioned items horizontally, vertically, or both at once. Enter the dimensions of the object and this mixin center it by outputting the correct mix of height, width, positioning, and margin properties.  

**Sass**
```scss
.center-example {
   @include absolute-center(50px 50px);
}

.vertical-center-example {
   @include absolute-center(n 22px);
}
```

**CSS Output***
```css
.center-example {
   position: absolute;
   width: 50px;
   height: 50px;
   top: 50%;
   left: 50%;
   margin-left: -25px;
   margin-top: -25px;
}

.vertical-center-example {
   position: absolute;
   height: 22px;
   top: 50%;
   margin-top: -11px;
}
```

**Variables & Defaults
```scss
@include absolute-center($width $height);
```

### Ellipsis    
* FOR: Truncating text with an ellipsis the CSS way    
* WHY: It's hard to recall using this combination of attributes    

**Sass**
```scss
@include ellipsis;     
```

**Source**
```scss
@mixin ellipsis {
	overflow: hidden;
	text-overflow: ellipsis;
	white-space: nowrap;
}
```


### Placeholder Text    
* FOR: Styling placeholder text color states (default, hover, focus)    
* WHY: Provides a shortcut for writing the code, which is necessarily long because selectors cannot be combined. Also a cross-browser solution.    

**Sass**
```scss
@include placeholder(#999, #999, #222);    
```

**Source**
```scss
@mixin placeholder($default: inherit, $hover: $default, $focus: $default){
	// You have to declare these separately in order to work
	&::-webkit-input-placeholder {
	    color: $default;
	}
	&:-moz-placeholder {
	    color: $default;
	}
	&:hover::-webkit-input-placeholder {
	    color: $hover;
	}
	&:hover:-moz-placeholder {
	    color: $hover;
	}
	&:focus::-webkit-input-placeholder {
	    color: $focus;
	}
	&:focus:-moz-placeholder {
	    color: $focus;
	}
}
```

	

### SVG Fallback Pattern    
* FOR: Setting PNG fallbacks for SVG background images    
* WHY: Saves time and typing and is guaranteed to work across devices    
* NOTE 1: You still need to set the display (inline-block or block) and a height/width for the container    
* NOTE 2: "image-url" is a helper that automatically creates a relative link to the _img folder from wherever it's called. This function is built-in to Compass. It's rare that you'll need change the base folder (_img) but it can be done in the config.rb file in the root    
* REF: http://compass-style.org/reference/compass/helpers/urls    

**Sass**
```scss
@include svg(imageName);    
```

**Source**
```scss
@mixin svg($image) {
	// Variables
	$path: "_icons/";
	$svg: $path + $image + ".svg";
	$png: $path + $image + ".png";
	$ms-filter: "progid:DXImageTransform.Microsoft.AlphaImageLoader(src='"+ image-url($png) +"', sizingMethod='scale')";

	// Universal properties
	background-position: 50% 50%;
	background-repeat: no-repeat;

	// Fallback pattern
	.no-svg & {
		background-image: image-url($png);
		// Makes sure that image scales if necessary, works for IE9
		@include background-size(cover);
		filter: $ms-filter;
		-ms-filter: $ms-filter;
	}
	.svg & {
		background-image: image-url($svg);
	}
} // svg
```



### FOUT: Flash of Unstyled Type    
* FOR: Making text appear on the page only after webfonts have loaded. Doesn't work without the hooks provided by using Google Webfont Loader (see: snips.html).    
* WHY: Who wants to write this same six lines of code over and over?    

**Sass**
```scss
@include fout;
```

**Source**
```scss
@mixin fout {
	.wf-loading & {
		visibility: hidden;
	}
	.wf-active &,
	.wf-inactive & {
		visibility: visible;
	}	
}
```

### Retina Background Images    
* FOR: Serving larger background images when the user agent has a retina display    
* WHY: Because it's a long list of hard-to-remember proprietary code    
* REF: Idea originates here: http://37signals.com/svn/posts/3271-easy-retina-ready-images-using-scss    

**Sass**
```scss
@include retina(image.png, 8px, 10px);    
```

**Source**
```scss
@mixin retina($image, $width, $height) {
  @media (min--moz-device-pixel-ratio: 1.1),
         (-o-min-device-pixel-ratio: 2.1/2),
         (-webkit-min-device-pixel-ratio: 1.1),
         (min-device-pixel-ratio: 1.1),
         (min-resolution: 96dpi) {
    // on retina, use image that's scaled by 2
	background-image: $image;
	@include background-size($width $height);
  }
}
```


### Responsive Video    
* FOR: Giving yourself a responsive video that maintains its aspect ratio    
* WHY: Annoying to remember/lookup    
* REF: http://webdesignerwall.com/tutorials/css-elastic-videos    

**Sass**
```scss
@include video;    
```

**Source**
```scss
@mixin video($aspect: wide) {

	@if $aspect == wide or $aspect == cinema or $aspect == 16/9 {
		$aspect: 56.25%;
	}
	@else if $aspect == tv or $aspect == 4/3 {
		$aspect: 75%;
	}

    position: relative;
    padding-bottom: $aspect;
    padding-top: 30px;
    height: 0;
    iframe,  
    object,  
    embed {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
  }
}
```


// ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~
//
// Sprites	
//
// ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~


// Let Compass make Sprites for us
// http://compass-style.org/help/tutorials/spriting/
//@import "compass/utilities/sprites/base";

// Make a sprite from all the images in the "_img > sprite" folder
//$sprite-layout:horizontal;
//$sprite-sprite-dimensions:true;
//@import "sprite/*.png";
//@include all-sprite-sprites;

//
// Retina Sprites 
//

// UNCOMMENT TO ENABLE RETINA SPRITES
// Place all your retina images in retina folder

// Make a sprite from all the images in the "_img > retina" folder
// $retina-layout:horizontal;
// @import "retina/*.png";
// @include all-retina-sprites; 

// .sprite-sprite {
// 	@include retina($retina-sprites, 8px, 10px);		
// }



## Paul Irish HTML5 Helpers	

// Image replacement
@mixin ir { 
	display: block; 
	text-indent: -999em; 
	overflow: hidden; 
	background-repeat: no-repeat; 
	text-align: left; 
	direction: ltr; 
}

// Hide for both screenreaders and browsers
//   css-discuss.incutio.com/wiki/Screenreader_Visibility
@mixin hidden { 
	display: none; 
	visibility: hidden; 
} 

// Hide only visually, but have it available for screenreaders 
//   www.webaim.org/techniques/css/invisiblecontent/  &  j.mp/visuallyhidden
@mixin visuallyhidden { 
	position: absolute !important;
	clip: rect(1px 1px 1px 1px); /* IE6, IE7 */
	clip: rect(1px, 1px, 1px, 1px); 
}

// Extends the .visuallyhidden class to allow the element to be focusable when navigated to via the keyboard: drupal.org/node/897638
.visuallyhidden.focusable:active,
.visuallyhidden.focusable:focus { clip: auto; height: auto; margin: 0; overflow: visible; position: static; width: auto; }

// Hide visually and from screenreaders, but maintain layout
@mixin invisible { 
	visibility: hidden; 
}