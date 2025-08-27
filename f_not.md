lecture 1, page 18

```
/* A function that results in true when a is false. */
f_not = (a) => {
  if (a == true) {
    return false;
  }
  return true;
}

assert(f_not(true) === false);
assert(f_not(false) === true);
```
