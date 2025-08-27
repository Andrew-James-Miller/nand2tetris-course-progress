lecture 1, page 20

```
/* A function that results in true only when a or b are true but not both or neither. */
f_xor = (a,b) => {
  if (a == true && b == true) {
    return false;
  }
  if (a == true && b == false) {
    return true;
  }
  if (a == false && b == true) {
    return true;
  }
  return false;
}

assert(f_xor(true, true) === false);
assert(f_xor(true, false) === true);
assert(f_xor(false, true) === true);
assert(f_xor(false, false) === false);
```
