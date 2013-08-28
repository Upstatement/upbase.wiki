### Responsive Calculator
To help you calculate percentages based on pixels and a standard web width of 960px (though you can set your own)

##### Usage
```
.ear-left {
	width:resp(300);
	// outputs 31.25%;
}
.footer-copyright {
	width:resp(605, 1200);
	// outputs 50.4166%
}
```
##### Defaults
```
resp($target, $context)
$target: User supplied, mandatory;
$context: 960
```


### Ems Calculator
Automatically converts pixel values to ems. Since ems are relative units, we must know the base value. This mixin assumes a base unit size of 13; override by providing optional second value.  

We had our own calculator but recently adapted it based on [Bourbon.io's slightly smarter style](http://bourbon.io/docs/#px-to-em).

##### Usage
```
.section-h2 {
	font-size:em(20);
	// outputs 1.538em
}
```

##### Defaults
```
em($pxval, $base)
$pxval: Desired size in pixels. User supplied, mandatory;
$base: 13
```

### Strip Units
Remove the unit from a number and return the raw value. Particularly helpful when writing mixins and dealing with unpredictable user inputs.   

Reference: Checkout this [GitHub issue](https://github.com/nex3/sass/issues/533) and [Stack Overflow discussion](http://stackoverflow.com/questions/12328259/how-do-you-strip-the-unit-from-any-number-in-sass/12335841#12335841) for more about the usage and implementation.

##### Usage:   
```
strip-units(21em)
// outputs 21
```

There's also great example in our very own em calculator. You enter a value in pixels, it outputs an em. But what happens if the user actually writes the px unit in the function like this: `em(18px)`? We don't want it to fail. Strip-units to the rescue!  
```
@function em($pxval, $base: 13) {
	$pxval: strip-units($pxval);
	$base: strip-units($base);
	@return #{($pxval/$base)}em;
}
```