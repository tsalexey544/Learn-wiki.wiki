# Functions 
* percentage( 1 / 2); // 50%

# @mixin
A mixin allows you to create reusable chunks of CSS. Being able to do this will help you to avoid writing repetitive code. For example:

```
@mixin linx ($link, $visit, $hover, $active) {
  a {
    color: $link;
    &:visited {
      color: $visit;
    }
    &:hover {
      color: $hover;   
    }
    &:active {
      color: $active;
    }
  }
}

@include linx(white, blue, green, red);
```

or inside:

```
$font-base: 12px;

@mixin sample {
  font-size: $font-base;
}

p {
  @include sample;
}
```

# =
# Lists
http://clubmate.fi/lists-in-sass-syntax-and-use-cases-with-examples/

# @extend

The @extend directive allows one selector to inherit the styles of another selector. It prevents code bloat by grouping selectors that share the same styles into one rule.

```
.icon {
  transition: background-color ease .2s;
  margin: 0 .5em;
}

.error-icon {
  @extend .icon;
  /* error specific styles... */
}

.info-icon {
  @extend .icon;
  /* info specific styles... */
}
```

Which will generate the following output:

```
.icon, .error-icon, .info-icon {
  transition: background-color ease .2s;
  margin: 0 .5em;
}

.error-icon {
  /* error specific styles... */
}

.info-icon {
  /* info specific styles... */
}
```

# Placeholder
They’re also referred to as “silent classes” because they won’t appear in our CSS output unless we @extend them.

```
%icon {
  transition: background-color ease .2s;
  margin: 0 .5em;
}

.error-icon {
  @extend %icon;
  /* error specific styles... */
}

.info-icon {
  @extend %icon;
  /* info specific styles... */
}
```

The following CSS will be generated:

```
.error-icon, .info-icon {
  transition: background-color ease .2s;
  margin: 0 .5em;
}

.error-icon {
  /* error specific styles... */
}

.info-icon {
  /* info specific styles... */
}
```

## Sources
http://thesassway.com/intermediate/understanding-placeholder-selectors
http://blog.teamtreehouse.com/extending-placeholder-selectors-with-sass


# @if, @for, @each and @while

**@for**
```
@for $i from 1 through 8 {
  $width: percentage(1 / $i);
    
  .col-#{$i} {
    width: $width;
  }
}
```

**@while**
```
$num: 4;

@while $num > 0 {
    .module-#{$num} {
        content: "#{$num}";
    }

    $num: $num - 1;
}
```

**@each**
```
$list: arnold sylvester dolf jean chuck;

@mixin author-imgs {
  @each $manly-man in $list {
    .photo-#{$manly-man} {
        background: image-url("avatars/#{$manly-man}.png") no-repeat;
    }
  }
}

.author-bio {
    @include author-imgs();
}
```

## Sources
http://clubmate.fi/for-while-and-each-loops-in-sass/


# Map

Basic map:
```
$primary-colors: (
    "red":   "#ff0000",
    "green": "#00ff00",
    "blue":  "#0000ff"
);
```

```
@each $color in $primary-colors {
    .thing {
        content: "#{$color}";
    }
}
```

```
@each $color-name, $color-code in $primary-colors {
  .color-#{$color-name} {
    background: $color-code;
  }
}
```

* **map-get ($map, $key)** - Returns the value in a map associated with a given key.
* **map-merge($map1, $map2)** - Merges two maps together into a new map.
* **map-remove($map, $keys…)** - Returns a new map with keys removed.
* **map-keys($map)** - Returns a list of all keys in a map.
* **map-values($map)** - Returns a list of all values in a map.
* **map-has-key($map, $key)** - Returns whether a map has a value associated with a given key.
* **keywords($args)** - Returns the keywords passed to a function that takes variable arguments.

## Sources
http://clubmate.fi/sass-maps-syntax-examples-and-good-things/#header


# @at-roots

By default @at-root will move nested styles out from within a parent selector but it’s also possible to use it to move outside of nested directives such as @media as well. You can pass an argument of (without: media) to keep the nesting but jump out of the directive or you can use (with: media) to keep the directive but lose the nesting.

```
@media print {
  .page {
    width: 8in;
    @at-root (without: media) {
      color: red;
    }
  }
}
```

```
@media print {
  .page {
    width: 8in;
  }
}
.page {
  color: red;
}

```

## Sources
http://sassbreak.com/getting-back-to-our-roots/

# !default
```
$background: tomato;
$background: green !default;

.block {
  width: 100%;
  height: 100vh;
  background: $background;
}
```
.block is `Tomato`
https://codepen.io/tsalexey544/pen/vdJZxB


# Read later
http://sassbreak.com/intro-to-react-router/