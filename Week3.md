# Week3 Notes

## Contents

- [Module descriptor and assessment brief](#module-descriptor-and-assessment-brief)

## Reduce

```
const single_digits = R.range(1, 10);
```

Outputs: `[1, 2, 3, 4, 5, 6, 7, 8, 9]'

```
const plus = function(a, x){
    return a + x;
};
```

instead can use an arrow function:

```
const plus = (a, x) => a + x;
```

accumulator function which is why it is conventional to use 'a' as the varaible.

```
const suduku_secret = single_digits.reduce(plus)
```

instead can use an arrow function:

```
const suduko_secret = single_digits.reduce((a, x) => a + x);
```
