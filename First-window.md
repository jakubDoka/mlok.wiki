In this footer we I will walk you through creating and maintaining the window, first we will just create the window and then discuss all options it offers. So, let’s get right into it. 

# Creation

```go
package main

import "github.com/jakubDoka/gobatch/ggl"

func main() {
	ggl.NWindow(nil)
}
```
There you can see minimal example of creating a window. This by itself does nothing interesting. Window will appear for a moment and disappear, though two other things can happen. In first case nothing happens and program terminates (I will explain later). Second option is that program will not even compile, that means you failed to setup your environment correctly so go [here](https://github.com/jakubDoka/mlok/wiki/Set-up-the-environment) first or if that does not help, open the issue. 

# Use 

Let’s actually do something useful with window instance, lets first store window in a variable. 

```go

// --snip--

win, err := ggl.NWindow(nil)
if err != nil {
	panic(err)
}

// will continue

```
This may explain why nothing happened when you ran the program. Window creation can fail, and it will if your machine is too deprecated to run opengl3.3. At this point your choices are very narrow as you can only buy a new computer (or graphic card). Hopefully, no error happened and we can move on.  

```go

// --snip--

for !win.ShouldClose() {

}
```

There it is window showed up and stayed however, it’s not responding so let’s fix that. 

```go
//(change the code)

// --snip--

for !win.ShouldClose() {
    win.Update()
}
```
Window now even turned black and closed as it should when we clicked the X button. So, what actually happened here? We made the loop that updates window on each iteration and because we also need to be able to close it, we added the condition. `win.ShouldClose` is false until you click red button, though clicking red button has no effect if we don’t update the window. 

Now black background is little boring so let’s change it, and not just to one colour, but to whole spectrum. 

```go
//(change the code)

import (
	"math"

	"github.com/jakubDoka/mlok/ggl"
	"github.com/jakubDoka/mlok/logic/frame"
	"github.com/jakubDoka/mlok/mat"
)

// --snip--

        ticker := frame.Delta{} // mesures delta time between frames
	var time float64
	for !win.ShouldClose() {
		time += ticker.Tick()

		win.Clear(mat.RGB(
			math.Abs(math.Sin(time/2)),
			math.Abs(math.Sin(time/3)),
			math.Abs(math.Sin(time/5)),
		))

		win.Update()
	}
```

Hope you stared enough at seemingly random colours. Window now looks beautiful and all but we have to be able to do more with it, so let’s use the `WindowConfig`. We previously passed the nil to window constructor, that means it will use default config but now we want more customization. 

```go
package main

import (
	"math"

	"github.com/jakubDoka/mlok/ggl"
	"github.com/jakubDoka/mlok/logic/frame"
	"github.com/jakubDoka/mlok/mat"
)

func main() {
	win, err := ggl.NWindow(&ggl.WindowConfig{
		Width:                  1000,
		Height:                 600,
		Resizable:              true,
		TransparentFramebuffer: true,
	})
	if err != nil {
		panic(err)
	}

	ticker := frame.Delta{}
	var time float64
	for !win.ShouldClose() {
		time += ticker.Tick()

		win.Clear(mat.RGBA{
			R: math.Abs(math.Sin(time / 2)),
			G: math.Abs(math.Sin(time / 3)),
			B: math.Abs(math.Sin(time / 5)),
			A: math.Abs(math.Sin(time / 2)),
		})

		win.Update()
	}
}
```
And that about it, I don’t have more in store for you for now, you can move on to next [one](https://github.com/jakubDoka/mlok/wiki/First-sprite). 
