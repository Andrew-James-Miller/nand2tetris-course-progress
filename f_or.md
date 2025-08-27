lecture 1, page 17

```
/* A function that results in true when either a or b are true. */
f_or = (a,b) => {
  if (a == true || b == true) {
    return true;
  }
  return false;
}

assert(f_or(true, true) === true);
assert(f_or(true, false) === true);
assert(f_or(false, true) === true);
assert(f_or(false, false) === false);
```
