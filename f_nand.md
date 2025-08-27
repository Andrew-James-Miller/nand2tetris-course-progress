lecture 1, page 19

```
/* A function that results in true when NOT (x AND y.). */
f_nand = (a,b) => {
  if (a == true && b == true) {
    return false;
  }
  return true;
}

assert(f_nand(true, true) === false);
assert(f_nand(true, false) === true);
assert(f_nand(false, true) === true);
assert(f_nand(false, false) === true);
```
