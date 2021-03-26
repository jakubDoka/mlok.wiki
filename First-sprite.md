Previously we created the window so you should know how to do it by now, we will build on top of it. Thus, let’s start with following code. 

```go
package main

import (
	"github.com/jakubDoka/mlok/ggl"
	"github.com/jakubDoka/mlok/mat/rgba"
)

func main() {
	win, err := ggl.NWindow(nil)
	if err != nil {
		panic(err)
	}

	for !win.ShouldClose() {
		win.Clear(rgba.BabyBlue) // rgba is generated package
		win.Update()
	}
}
```
Code just sets up the window, i also highlighted where we will insert new code. Let’s dive right in. 

# Batching

Batching is lightweight and efficient way of drawing huge amounts of objects. Why is so slow without it? Well, communication between GPU and CPU is not the fastest one. GPU is optimized to work with great amounts of data in big chunks thus first collecting data and then rendering is worthwhile method. Mlok offers simple and fast batching that keeps allocations and copying at minimum when correctly used. So, let’s create a batch, or more precisely declare it as no initialization is needed for batch to work. We will make a classic opengl triangle.

```go
package main

import (
	"github.com/jakubDoka/mlok/ggl"
	"github.com/jakubDoka/mlok/mat"
	"github.com/jakubDoka/mlok/mat/rgba"
)

func main() {
	win, err := ggl.NWindow(nil)
	if err != nil {
		panic(err)
	}

	var batch ggl.Batch

        // appending vertex data manually
	batch.Vertexes = append(batch.Vertexes,
		[]ggl.Vertex{
			{Pos: mat.V(0, 200), Color: rgba.Green},
			{Pos: mat.V(300, -200), Color: rgba.Red},
			{Pos: mat.V(-300, -200), Color: rgba.Blue},
		}...,
	)

	for !win.ShouldClose() {
		batch.Draw(win)

		win.Update()
	}
}
```
![triangle](https://user-images.githubusercontent.com/60517552/112522686-38aad100-8d9e-11eb-9bfb-94805a903dcf.png)

What a lovely triangle and it wasn’t even that hard, was it. Though hardcoding things like this is not practical, that’s not even how you should use the batch but you can. We are better of using drawing tools offered to us by mlok.

# Sprite <=> Batch

We have a batch, and we have a sprite, they were made for each other. Yes, the sprite is one of drawing tools. The simplest one I dare say. 

```go
package main

import (
	"github.com/jakubDoka/mlok/ggl"
	"github.com/jakubDoka/mlok/mat"
	"github.com/jakubDoka/mlok/mat/rgba"
)

func main() {
	win, err := ggl.NWindow(nil)
	if err != nil {
		panic(err)
	}

	var batch ggl.Batch

        
	sprite := ggl.NSprite(mat.A(0, 0, 100, 100))
	sprite.SetIntensity(0)
        sprite.Update(mat.IM, rgba.AirForceBlueRaf)

	for !win.ShouldClose() {
		sprite.Fetch(&batch)

		batch.Draw(win)

		win.Update()
	}
}
```

Now we are doing lot more stuff so let's go over it.

First, we create the sprite. We pass the AABB (Axis Aligned Bounding Box) that determinates sprite frame. Secondly, we set the intensity to 0. if we don’t do so, sprite will get displayed as black square, and we want to see it on screen. Lastly, we set the colour of sprite, by which texture will get pre-multiplied. Then in loop we draw sprite to batch and then batch to window. I will talk about first argument later.

![square](https://user-images.githubusercontent.com/60517552/112526684-80cbf280-8da2-11eb-980b-66751b83fc6a.png)

Very well, now we have boring square instead of colorfull triangle, we also have bug though. Can you find it? Lets do some "profilling" and change the code a little.

```go
package main

import (
	"github.com/jakubDoka/mlok/ggl"
	"github.com/jakubDoka/mlok/logic/frame"
	"github.com/jakubDoka/mlok/mat"
	"github.com/jakubDoka/mlok/mat/rgba"
)

func main() {
	win, err := ggl.NWindow(nil)
	if err != nil {
		panic(err)
	}

	var batch ggl.Batch

	sprite := ggl.NSprite(mat.A(0, 0, 100, 100))
	sprite.SetIntensity(0)
	sprite.Update(mat.IM, rgba.AirForceBlueRaf)

	ticker := frame.Delta{}

	for !win.ShouldClose() {
		ticker.Tick()
		ticker.Log(1)

		sprite.Fetch(&batch)
		batch.Draw(win)

		win.Update()
	}
}
```

the `ticler.Log(1)` line prints fps in one second interval.

```
fps: 243
fps: 207
fps: 172
fps: 151
fps: 136
fps: 129
fps: 119
fps: 107
fps: 105
fps: 100
fps: 97
fps: 93
fps: 83
fps: 83
```
Seems like fps is decreasing over time. Why is that? Well that’s simple. We are leaking a memory in a way. Drawing to batch but not clearing it at any point makes vertex slice increases to infinity (not really). Let’s fix this, our app cannot crash after few minutes of running, not mentioning what will have happened before that. Try to add `batch.Clear()` on place where you think it will fix the issue and we will move on to textures.

# Textures

Sprites are just rectangles without the texture so let`s add it. Pick some picture you like a lot and add it to directory next to `main.go`.

```go
package main

import (
	"math"

	_ "image/png"

	"github.com/jakubDoka/mlok/ggl"
	"github.com/jakubDoka/mlok/logic/frame"
	"github.com/jakubDoka/mlok/mat"
	"github.com/jakubDoka/mlok/mat/rgba"
)

func main() {
	win, err := ggl.NWindow(nil)
	if err != nil {
		panic(err)
	}

	texture, err := ggl.LoadTexture("square.png")
	if err != nil {
		panic(err)
	}

	// batch uses texture to render
	batch := ggl.Batch{
		Texture: texture,
	}

	sprite := ggl.NSprite(texture.Frame()) // sprite uses texture metrics to calculate vertexes

	ticker := frame.Delta{}

	var time float64
	for !win.ShouldClose() {
		time += ticker.Tick()
		ticker.Log(1)

		// i love math
		sprite.Draw(
			&batch,
			mat.M( // transformation encoded in matrix
				mat.V(100, 100),
				mat.V(math.Sin(time), math.Cos(time)),
				time/2,
			),
			mat.Alpha(math.Abs(math.Cos(time))),
		)

		win.Clear(rgba.AirForceBlueRaf)

		batch.Draw(win)
		batch.Clear() // ype clear goes here

		win.Update()
	}
}
```

That’s a lot of new code, but if you look at it closely, its reasonable (or maybe it isn't). 

First, we load texture from disk and send it to opengl in one step. Next, we pass the texture pointer to batch. Then we create sprite that fits texture frame exactly. In the game loop we use draw method that glues Update of triangles and fetching together. Library uses matrix for transformation, but you don’t have to know how matrix works as all you have to pass is position, scale and rotation. Simple enough. Last thing is colour where only alpha channel changes. Then we clear the window, and draw the batch, clear, update, done. 

Next lesson can be found [here](https://github.com/jakubDoka/mlok/wiki/Ui-system). 