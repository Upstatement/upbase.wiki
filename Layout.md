
### Columns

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

