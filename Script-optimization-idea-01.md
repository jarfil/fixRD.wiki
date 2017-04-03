Pseudo-code structure

```
get api/place/board-bitmap
compare with target pixels
sort diff pixels into priority groups
foreach group, from higher to lower priority
 while there are diff pixels left
  choose a random pixel
   get api/place/pixel
   if pixel is still different
    post api/place/draw
```

TODO

* optimize for multi-account
