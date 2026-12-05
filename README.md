# implicit 4D grapher

live: https://4dgrapher.bykira.me/
writeup: https://www.bykira.me/posts/4dgrapher/

graphs implicit functions f(x,y,z,w) in 4D. we only get to see a 3D projection of it, so it uses a one point projection along the w axis, and what you see is one "slice" of the full 4D object. there are sliders to move through w and to rotate in the xw/yw/zw planes.

the math (projection, 4D rotations, marching cubes) is all in the blog post, i didn't want to copy it all here.

## how it works

1. define f(x,y,z,w)
2. pick a w value as the slice (slider)
3. rotate the coordinates using the sliders
4. make a 3D grid for (x,y,z) and evaluate f at each point
5. run marching cubes to get a triangle mesh
6. show it with three.js

changing w or any rotation reruns the whole thing.

## dev log

took about 10 days

- day 1: rotating cube in 2D just to check my projection math was right. it worked YAYYYY
- day 2: tesseract, points and edges defined by hand. first time going 4D -> 3D -> 2D
- day 3: textbox for any function. sampled random points and graphed them, sort of looked like the function if you squinted
- day 4: tried connecting neighboring points with lines. did not work at all, points only connected within the same x value
- day 5: started rewriting in three.js. was supposed to take a day (it did not). tried triangulating neighbors directly and ended up with ~1.5 million triangles which my gpu did not like
- day 6: went back to just points but in three.js so i had something working
- day 7: learned marching cubes
- day 8: wrote marching cubes from scratch in python. super slow and the triangles faded in and out when you rotated
- day 9: switched to three.js' built in MarchingCubes and it finally worked
- day 10: UI stuff + the box around the graph (way harder than it should have been)

old code from each day is in [`archive/`](archive/) if you want to see the broken versions

## running locally

```bash
git clone https://github.com/kpwdv0/4d-grapher.git
cd 4d-grapher/4dgrapher
npm install
npm run dev
```

opens at localhost:5173. type an equation or pick a preset. scroll to zoom (changes the view range, not the camera), drag to orbit.

## equation syntax

variables are x, y, z, w (case insensitive)

- `x^2` for powers
- `|x|` for abs
- `sin`, `cos`, `sqrt`, `log`, `exp`, `min`, `max` etc
- `pi` / `π` and `e`

basically anything in js's Math object works (atan2, hypot, cbrt, sinh...)

## known issues

- sliders are kind of janky sometimes
- half the graph disappears when you zoom in a lot, still don't know why

## license

MIT
