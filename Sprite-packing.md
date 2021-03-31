Batching is only way of drawing sprites to screen. Because of this Mlok offers a sprite packing for convenient batching.  

# Sheet 

As always, we will start with minimal setup: 

```go
package main

import "github.com/jakubDoka/mlok/ggl"

func main() {
	win, err := ggl.NWindow(nil)
	if err != nil {
		panic(err)
	}

	for !win.ShouldClose() {
		win.Update()
	}
}
```

We will now use `guthub.com/jakubDoka/ggl/pck`, package made for single purpose. Let’s create a sheet. 

```go
// before main loop

img, err := ggl.LoadImage("fish.png")
if err != nil {
	panic(err)
}
ggl.FlipNRGBA(img) // image would be upside down

sheet := pck.Sheet{}
sheet.Data = append(sheet.Data, pck.PicData{
	Img:  img,
	Name: "fish",
})

sheet.Pack()
```

Here you can see the most useless thing we can do, pack one texture. This though beautifully shows how to setup the sheet, you load your textures, wrap them in `pck.PicData` where you supply the image and Name, store the data in sheet and call the `Pack`. After we call pack, sheet generates one big sprite and new regions mapped to names we supplied. 

For the sake of it we will test if our texture gets rendered correctly. Sheet also has utility methods for setting up batch and sprites. IF you don’t know how batch and sprite work, look at this [page](https://github.com/jakubDoka/mlok/wiki/First-sprite). 

```go
// after sheet initialization

batch := sheet.Batch()
sprite, ok := sheet.Sprite("fish")
if !ok {
	panic("sprite not found")
}

// We draw sprite before main loop and dont clear the window.
// This is minimum we need to do to see our sprite
sprite.Draw(&batch, mat.IM.Scaled(mat.ZV, 5), rgba.White)
batch.Draw(win)
```

So to verify everithing works.

![fish in darkness](https://user-images.githubusercontent.com/60517552/113133005-7d5fbd80-921f-11eb-8a9a-b9b04136c480.png)

As I mentioned earlier, this is useless. We need more images, don’t we? Give me a second, I’ll sketch some random stuff real quick... So, it would be really annoying to load each sprite and flip it and so on, luckily, we have utility for this. Let’s refactor the sheet code. 

```go
package main

import (
	"github.com/jakubDoka/mlok/ggl"
	"github.com/jakubDoka/mlok/ggl/pck"
	"github.com/jakubDoka/mlok/mat"
	"github.com/jakubDoka/mlok/mat/rgba"

	_ "image/png"
)

func main() {
	win, err := ggl.NWindow(nil)
	if err != nil {
		panic(err)
	}

	sheet := pck.Sheet{}

        // loads testures from disk
	sheet.AddImages("fish.png", "face_32_32.png", "something.png")

	sheet.Pack()

	batch := sheet.Batch()
	sprite, _ := sheet.Sprite("All")
	face1, _ := sheet.Sprite("face1")
	something, _ := sheet.Sprite("something")

	win.Clear(mat.White)

	sprite.Draw(&batch, mat.IM.Scaled(mat.ZV, 2), rgba.White)
	face1.Draw(&batch, mat.IM.Scaled(mat.ZV, 5).Move(mat.V(300, 200)), rgba.White)
	something.Draw(&batch, mat.IM.Scaled(mat.ZV, 3).Move(mat.V(-300, 200)), rgba.White)
	batch.Draw(win)

	for !win.ShouldClose() {
		win.Update()
	}
}
```
![ugly piece of...](https://user-images.githubusercontent.com/60517552/113136108-3d023e80-9223-11eb-8190-e0235ec242d6.png)

This looks lot nicer (not the textures but code). You can see that sheet also supports nested sheets that are composed of frames with same size. All you have to do is append  `_width_height` to the name of texture, you can then access each frame by nameN where N is number from 1 to infinity. `All` is a region that every sheet has and it captures the sheet texture. The sprites were packed optimally (fish got placed on top to keep the ratio between width and height). 
