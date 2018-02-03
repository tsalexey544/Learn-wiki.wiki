# @mixin
# =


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