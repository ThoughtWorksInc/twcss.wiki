Best practices for writing CSS and Sass

Bits stolen from better guides: [AirBnb](https://github.com/airbnb/css), [Github](http://primercss.io/guidelines/) and [Google](https://google.github.io/styleguide/htmlcssguide.xml)

# CSS Formatting

## Rule declaration
A "rule declaration" is a selector and its accompanying properties. 
* Indent using soft tabs (2 spaces)
  * Spaces are the only way to guarantee code renders the same in any environment
* One space before `{`
* One space after, but not before `:`
* Closing `}` on a new line
* Line breaks between rule declarations
* Be consistent with quotes, naming conventions, etc. 

### Example
```
.one {
  border: 1px solid #fff;
  width: 100px;
}

.two {
  border: 2px solid #fff;
  width: 200px;
}
```

## Selectors
Selectors indicate which elements in the DOM tree will be styled by the defined properties. Selectors can match HTML elements, or an element's class, ID or attributes. 
* Follow [BEM patterns](http://getbem.com/introduction/) for naming to keep your CSS modular and reusable
* If there are multiple selectors, each selector should be on its own line
* Avoid ID selectors, which have unnecessarily high specificity

### Example
```
.block__element--modifier,
.container__title--white {
  color: #fff;
}
```

## Properties
Properties are key-value pairs that give the selected elements of a rule declaration their style. Some recommendations:

Omit units after "0" values and omit leading "0"s in values
```
// Not recommended
margin: 0px;
font-size: 0.8em;

// Recommended
margin: 0;
font-size: .8em;
```

Use shorthand properties where possible
```
// Not recommended
padding-bottom: 2em;
padding-left: 1em;
padding-right: 1em;
padding-top: 0;

// Recommended
padding: 0 1em 2em;
```

Use `0` instead of `none` if a style has no border
```
// Not recommended
border: none;

// Recommended
border: 0;
```

For colors, use lowercase, 3-character hex codes where possible. Use `rgba()` only when transparency is required. 
```
// Not recommended
color: #FFFFFF;
color: rgb(255,255,255);

// Recommended
color: #fff;
```
Note: In SCSS, `rgba()` can accept hex colors like so `rgba(#000, .5)`

# Sass Formatting
* Use the newer `.scss` syntax and file extension, not the original `.sass`
* Use dash-cased variable names, e.g. `$my-variable-name`
* Avoid nesting where possible, and never nest more than 3 levels deep

When selectors are heavily nested, you're probably writing CSS that is: 
* Strongly coupled to HTML
* Too specific
* Not reusable

## Property declaration ordering
* @extend first, or [avoid @extend](https://www.sitepoint.com/avoid-sass-extend/) altogether 
* @include second
* properties third
* Nested selectors, if absolutely necessary, go last with line breaks in between

# Other tips
## Javascript hooks
## Comments
## Methodologies
