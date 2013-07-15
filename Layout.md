### Layouts

#### Columns

###### HTML:

```html
<section class="whatever">
	<div class="col-1">
		Hey everyone!!!
	</div>
	<div class="col-2">
		Here's some stuff about me
	</div>
</section>
```

###### SCSS:

```scss
.whatever {
	@include cols(2, 30, 70);
}
```
