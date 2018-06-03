# auto-global
## $GLOBALS
Generally, use the $GLOBALS array to access global variables inside functions instead of the global keyword. Using $GLOBALS provides a reminder on every variable access that you’re dealing with a global variable. Unless you’re writing a very short function, it’s easy to forget that you’re dealing with a global variable with global and become confused as to why your code is misbehaving. Relying on the $GLOBALS array requires a tiny bit of extra typing, but it does wonders for your code’s intelligibility.

# Enforcing Rules on Arguments and Return Values
* array
* bool
* callable
* float
* int 
* string

_Declaring an argument type_
```
function countdown(int $top) { 
  while ($top > 0) {
    print "$top..";
    $top--; 
  }
    print "boom!\n"; 
}
```
_Declaring a return type_
```
function restaurant_check($meal, $tax, $tip): float { 
  $tax_amount = $meal * ($tax / 100);
  $tip_amount = $meal * ($tip / 100);
  $total_amount = $meal + $tax_amount + $tip_amount;
  return $total_amount; 
}
```