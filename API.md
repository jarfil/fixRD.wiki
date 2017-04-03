https://www.redditstatic.com/place-base.mXVVD6IVa9c.js

```javascript
t.ajax({url:r("/api/place/draw.json"),type:"POST",headers:i,data:{x:e,y:n,color:s}})
fetch(n("/api/place/board-bitmap"),{credentials:"include"})
open("GET",n("/api/place/board-bitmap"),!0)
t.ajax({url:r("/api/place/time.json"),headers:i,type:"GET"})
t.ajax({url:r("/api/place/pixel.json"),headers:i,type:"GET",data:{x:e,y:n}})
```

* https://www.reddit.com/api/place/board-bitmap
* https://www.reddit.com/api/place/time.json
* https://www.reddit.com/api/place/pixel.json?x=10&y=10
* https://www.reddit.com/api/place/draw.json?x=10&y=10,color=
