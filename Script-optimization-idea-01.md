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

# Code

## fetch and manage board-bitmap

* https://www.reddit.com/r/SaveDashie/comments/630jsj/python_script_to_protect_dashie_from_vandalism/dfqoo76/

```python
def fetch_canvas():
    width = 1000
    pixels = [list() for _ in range(width)]

    response = s.get('https://www.reddit.com/api/place/board-bitmap')
    response.raise_for_status()
    content = response.content[4:]

    for i, b in enumerate(content):
        x = (i * 2) % width
        pixels[x].append(b >> 4)
        pixels[x+1].append(b & 0x0F)

    return pixels

canvas = fetch_canvas()
pixel = canvas[x][y]
```

* Implemented: https://github.com/ReneZeidler/fixRD