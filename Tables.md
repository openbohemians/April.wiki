In April a matrix can be assigned a set of column labels.

```apl
t = a b c :| 1 2 3 | 4 5 6 | 7 8 9
```

```apl
t @ 2 a
= 4
```

```apl
t @ 2
= 4 5 6

t @: 2
= a: 4 b: 5 c: 6

json <~ t @: 2
= "{ a: 4, b: 5, c: 6 }"
```
