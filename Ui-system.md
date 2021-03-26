Ui is an important part of any game. I dare say that mlok takes ui development to a higher level, though still keeps it lightweight and simple. Let's start with minimal game loop. 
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

# Scene and processor

As everything in mlok, ui system is also modular. `ui.Scene` consists of elements. Every scene has the root element. Each element has its children and so on. Object that handles the scene rendering is a `ui.Processor`. Simply put, processor stores some reusable slices needed when rendering and resizing ui elements. You can set scene, processor is using, and transition will be instant. Let’s demonstrate. 

```go
package main

import (
	"github.com/jakubDoka/mlok/ggl"
	"github.com/jakubDoka/mlok/ggl/ui"
	"github.com/jakubDoka/mlok/logic/frame"
	"github.com/jakubDoka/mlok/mat/rgba"
)

func main() {
	win, err := ggl.NWindow(nil)
	if err != nil {
		panic(err)
	}

	// using this scene constructor does the font initialization for us
	scene := ui.NScene()
	// one way to add some elements to the scene, we are actually adding goml script here
	err = scene.Root.AddGoml([]byte(`
		Hello ui!
	`))
	if err != nil {
		panic(err)
	}

	// processor does not need any initialization we just have to set scene
	processor := ui.Processor{}
	processor.SetScene(scene)
	ticker := frame.Delta{}
	for !win.ShouldClose() {
		win.Clear(rgba.AirForceBlueRaf)

		processor.SetFrame(win.Frame())      // first we set ui frame to whole window
		processor.Update(win, ticker.Tick()) // then we perform update on all elements
		processor.Render(win)                // last step is to render all elements

		win.Update()
	}
}
```
If you run this, small characters stating `Hello ui!` at the bottom left corner will appear. Though that’s little boring and hard to read, we can add style and elements though but first we will extract our scene (goml) script to separate file and load it instead. This way we can use a goml [extension](https://marketplace.visualstudio.com/items?itemName=jakubDoka.goml-lang) for vscode. Create the `scene.goml` in same directory as main and change 
```go
err = scene.Root.AddGoml([]byte(`
	Hello ui!
`))
```
to 
```go
err = scene.Root.LoadGoml("scene.goml")
```
You can also write lot of text into scene and run it. You should end up with something like this.

![lot of text](https://user-images.githubusercontent.com/60517552/112606861-d2af5f80-8e18-11eb-8a5f-e6aee10c29ce.png)

You can also mesure framerate with and see how well the ui performs. Selecting and copying text is supported out of the box. Now that we have our loop setup, lets write some interesting script. Copy this to `scene.goml` 
```
<div style="
    text_scale: 10;
    margin: fill;
    text_color: red;
"> 
Big as hell
</>
```
And rerun. 

![Big as hell](https://user-images.githubusercontent.com/60517552/112608729-f5db0e80-8e1a-11eb-8d0e-baaa022b76cb.png)

This indeed resembles the html and css, with the difference that this is goml and goss, interpreted by pure go. You can check out this [README](https://github.com/jakubDoka/goml#goml) for more info about the "languages". 

As you can see div is an element, each element can have properties and the content. In this case content is the text and property is the style. Setting style property is one of the ways how to change the appearance of element. `text_scale` applies on text as every text element inherits `text_scale` from parent element. Margin applies on `div` directly, it makes our text centred as fill will take all free space available. There is also multiple ways how you can define margin property.  

```go
margin: 10;
// is same as 
margin: 10 10 10 10;
// or
margin: 10 10;
// then
margin: 20 30;
// is same as
margin: 20 30 20 30;
```

Bad news are that huge portion of ui features is not documented well. There is lot of parsing details on engine side that probably only I know. Anyway, I’ll show as many features as I can. Best thing we can do is give our self some goal to achieve. We will make a server connection dialog where you can enter your name and server ip address. Next property we can use is background colour and padding. 

```
<div style="
    text_scale: 2;
    margin: fill;
    padding: 20;
    background: 0.3 0.3 0.3;
"> 
       Choose your name and ip adress you want to connect to.
</>
```

![step one](https://user-images.githubusercontent.com/60517552/112615486-d647e400-8e22-11eb-836b-6b32471f5e1d.png)

Nice start we have some text in a frame, colours also play together well. Notice that we defined custom colour, you can also specify alpha channel or only alpha channel. Previously we used predefined colour, ui uses colours from rgba package so you can check that out when looking for some colours. Now let’s dal with the user input, we have predefined elements for that, button and area. (we will get really fency now)

```
<#> 
    this is a prefab, you define it by pitting ! before name and slash, 
    you can then also add template arguments between {} that can be then 
    substituted by prefab atributes upon declaration
<#>
<!field>
    <div style="
        composition: horizontal;
        size: fill 0;
        margin: 0 0 0 20;
        text_scale: inherit;
        text_margin: fill;
    "> 
        {name}: <area id={id} text={text} style="
            background: .5;
            text_color: black;
            size: fill 0;
            padding: 5;
        "/>
    </>
<!/>

<div style="
    text_scale: 2;
    margin: fill;
    size: 500 0;
    resizing_x: shrink;
    padding: 20;
    background: 0.3 0.3 0.3;
    text_align: middle;
"> 
    Choose your name and ip adress you want to connect to.

    <#> we can now use new type of element <#>
    <field name="name" id="name" text="noname"/>
    <field name="IP" id="ip" text="127.0.0.1:8000"/>
    
    <button id="connect" style="
        all_masks: 0 0 .5;
        hover_mask: green;
        text_scale: inherit;
        margin: fill 0 fill 20;
        padding: 20;
    ">connect</>
</>
```

Here you can see one nice feature of goml.  I called them prefabs and they work like a template. This saves some repetitive “code” and also looks nice. Good thing about prefabs it that parser will remember them so you can use them anywhere if you previously parsed them. Now to the styling, there is new `composition` property that is vertical by default, but we want the field label to display before the field so elements have to be next to each other rather than on top of each other. Size defines the element size, again we can use `fill` so element will take as match space as possible. Another new thing is `inherit` witch just copies property from parent if it has one. As we are moving down, we find new element `area`, this is extension of normal text element that allows editing of the text. We use alpha colour syntax and set text colour to black. Another new thing here is `resizing_x: shrink;`(can be also `expand` `exact` `ignore`). This property tells element to only shrink if children is smaller so it will not expand and text will be wrapped in nice box. Then we have a `text_align: middle;` which makes the text aligned to middle, you can also use left or right, these are constants though, you can also use any floating point between 0 and 1 (0 is left, .5 is middle, 1 is right). Last element is button. Button is little bit different. It knows 4 states and that are `idle hovered pressed disabled` and each one of them can be customized. This time we are changing just an `mask`, but you can also set texture, try howering ower the button. (about textures in later tutorial) 

Wuff... that was a lot of staff to cover, and just in case you were wondering how result looks like...

![final product](https://user-images.githubusercontent.com/60517552/112650131-60a43e00-8e4b-11eb-80c9-b59ef4ad035b.png)

# UI <=> Game 

You probably noticed that I added the `id` attribute to some elements. That’s because we can then access elements by that id in our code. 

```go
package main

import (
	"fmt"

	"github.com/jakubDoka/mlok/ggl"
	"github.com/jakubDoka/mlok/ggl/ui"
	"github.com/jakubDoka/mlok/logic/frame"
	"github.com/jakubDoka/mlok/mat/rgba"
)

func main() {
	win, err := ggl.NWindow(nil)
	if err != nil {
		panic(err)
	}

	// using this scene constructor does the font initialization for us
	scene := ui.NScene()
	// one way to add some elements to the scene, we are actually adding goml script here
	err = scene.Root.LoadGoml("scene.goml")
	if err != nil {
		panic(err)
	}

	// new stuff
	name := scene.ID("name").Module.(*ui.Area)
	ip := scene.ID("ip").Module.(*ui.Area)
	connect := scene.ID("connect")

	// listening to event
	connect.Listen(ui.Click, func(i interface{}) {
		fmt.Println(string(name.Content))
		fmt.Println(string(ip.Content))
	})

	// processor does not need any initialization we just have to set scene
	processor := ui.Processor{}
	processor.SetScene(scene)
	ticker := frame.Delta{}
	for !win.ShouldClose() {
		win.Clear(rgba.AirForceBlueRaf)

		processor.SetFrame(win.Frame())      // first we set ui frame to whole window
		processor.Update(win, ticker.Tick()) // then we perform update on all elements
		processor.Render(win)                // last step is to render all elements

		win.Update()
	}
}
```

Try pressing a button, content of fields should get logged into console.

There is a LOT more we can do and a recommend you to explore the source code of ui package, as i did not mention a lot of features. 