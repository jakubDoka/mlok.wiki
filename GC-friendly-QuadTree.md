In this page we will talk more about collision detection, in case you do not need so flexible solution as quadtree (it is overkill for same sized shapes), you might make better use of [Hasher](https://github.com/jakubDoka/mlok/wiki/Hasher-and-Boids). Let’s first explain what quadtree is all about. 

# Space Partitioning 

Quadtree divides the plane to quadrants based of entities. It always splits into four same sized nodes as long as it’s needed. For example, every quadrant has its Capacity, if this capacity is exceeded, quadrant will split and entities will be assigned to new quadrants. We can then check collisions only with entities that intersect common quadrants. This greatly reduces the number of iterations we have to perform, thus, it yields better performance with huge amounts of entities. 

# Our Quadtree

The implementation of quadtree provided by Mlok is slightly different though. Normally you would implement quadtree as recursive data structure. It’s a simplest approach though it isn’t very friendly to go, as it puts presure on garbage collection. For the same reason, quadtree does not store Entities as interfaces but just as ids(int). Less pointers we use, happier the gc will be, not to mention recursion. Our Quadtree is simply a slice of quadrats where each reference’s child nodes by index. Of course, ensuring that you can access your game objects by id is rather difficult to be honest. That’s why Mlok also provides Tools specialized for this in `memory` package. Its little unusual but we will be using [genny](https://github.com/cheekybits/genny#genny---generics-for-go) to generate the templates. Just follow the installation instructions in `README`. You also have to have `$GOPATH/bin` added to your `PATH` environment variable. If you are done, we can start coding. 

# Storage 

First, we need our container to store game objects under ids. All we have to do is use this rather large line of comment and use ˙go generate˙ command inside the directory where file is located: 

```go 
//go:generate genny -pkg=main -in=$GOPATH\pkg\mod\github.com\jakub!doka\mlok@v0.4.0\logic\memory\storage.go -out=gen-storage.go gen "Element=Entity" 
```  

Following path will work as long as you are using `go mod`. Obviously, version number can be different and you should use version you have in `go.mod`. Before we use `go generate` let’s first define the `Entity`: 

```go 
type Entity struct { 
    vel, pos     mat.Vec 
    size         float64 
} 
``` 

It has a position and velocity as we want it to exist in space and move, then there is size so we can detect collisions. Now that we have entity defined, lets generate the code. (I will not show the generated code, it’s too long). Next step is to create small collision simulation. We will need lot of staff, so let’s first setup the storage.  

 ```go 
    rect := win.Rect() // viewport bounds 
    rnd := rnd.Time()  // random source seeded on time 
    storage := EntityStorage{} 
    for i := 0; i < 100; i++ { 
        e, _ := storage.Allocate() 
        e.pos = rnd.AABB(rect)                           // random point within bounds 
        e.vel = mat.Rad(rnd.Angle(), rnd.Range(50, 300)) // velocity in random direction with random length 
        e.size = rnd.Range(5, 30)                        // random size 
    } 
``` 

This will generate 100 entities on random positions with random sizes and random heading. One more thing we need outside a main loop is drawing tools and delta measuring. 

```go 
    drawer := drw.Geom{} 
    drawer.Restart() 
    batch := ggl.Batch{} 
    ticker := frame.Delta{} 
    ticker.Tick() // get rid of zero value time information witch would make first delta time too long 
``` 

With all this we can move into main loop and make the simulation. (lot of code but very simple) 

```go 
        delta := ticker.Tick() 
        ticker.Log(1) 

        occupied := storage.Occupied() 
        for _, id := range occupied { 
            e := storage.Item(id) // accessing the entity by id in O(1) time (no hashing)
            area := mat.Square(e.pos, e.size) 
 
            // finding intersection 
            intersection := false 
            for _, oid := range occupied { 
                if id == oid { 
                    continue 
                } 
                o := storage.Item(oid) 
                if mat.Square(o.pos, o.size).Intersects(area) { 
                    intersection = true 
                    break 
                } 
            } 

            // drawing 
            if intersection { 
                drawer.Color(rgba.Red) 
            } else { 
                drawer.Color(rgba.Green) 
            } 
            drawer.AABB(area) 

            // moving 
            e.pos.AddE(e.vel.Scaled(delta)) 

            // keeping on screen 
            if e.pos.X > rect.Max.X { 
                e.pos.X = rect.Min.X 
            } 
            if e.pos.X < rect.Min.X { 
                e.pos.X = rect.Max.X 
            } 
            if e.pos.Y > rect.Max.Y { 
                e.pos.Y = rect.Min.Y 
            } 
            if e.pos.Y < rect.Min.Y { 
                e.pos.Y = rect.Max.Y 
            } 
        } 

        // final draw 
        drawer.Fetch(&batch) 
        drawer.Clear() 
        batch.Draw(win) 
        batch.Clear() 

        win.Update() 
        win.Clear(rgba.Black) 
``` 

Assuming you added code blocks to correct places, `go run .` should work just fine.

![squares](https://user-images.githubusercontent.com/60517552/113512440-eb302000-9564-11eb-9052-29acc332ec63.png)

If we look at a console output, our framerate looks fine (seemingly). To showof where the problem is we have to do little bigger numbers on bigger plane. To do this we can just zoom out and increase loop number. So insert and change lines as follows:

```go
func main() {
	win, err := ggl.NWindow(nil)
	if err != nil {
		panic(err)
	}
	win.SetCamera(mat.IM.Scaled(mat.ZV, .1))

	rect := win.Rect() // viewport bounds
	rnd := rnd.Time()  // random source seeded on time
	storage := EntityStorage{}
	for i := 0; i < 10000; i++ {
        // continues
```

![lot of sqares](https://user-images.githubusercontent.com/60517552/113512722-3991ee80-9566-11eb-994a-65c37485bf49.png)

Hmmmmm. 3 fps isn't too hot, is it. We can optimize this though.

# Optimizations

Now we will modify our code and i decided to write article inside a codeblock for improved readability so this will be final code.

```go
package main

import (
	"github.com/jakubDoka/mlok/ggl"
	"github.com/jakubDoka/mlok/ggl/drw"
	"github.com/jakubDoka/mlok/logic/frame"
	"github.com/jakubDoka/mlok/logic/spatial"
	"github.com/jakubDoka/mlok/mat"
	"github.com/jakubDoka/mlok/mat/rgba"
	"github.com/jakubDoka/mlok/mat/rnd"
)

//go:generate genny -pkg=main -in=$GOPATH\pkg\mod\github.com\jakub!doka\mlok@v0.4.0\logic\memory\storage.go -out=gen-storage.go gen "Element=Entity"

// i also ganges some values to fit quadtree better, if you think that is cheating, try using same values
// for naive approach, results will be even worse
func main() {
	win, err := ggl.NWindow(nil)
	if err != nil {
		panic(err)
	}
	// bit more space as even quadtree is ineffective with grouped up entities
	win.SetCamera(mat.IM.Scaled(mat.ZV, .01))

	rect := win.Rect() // viewport bounds

	// Three does not need any initialization, here we are just defining where it will be,
	// how match entities we allow per node and how deep it can be
	tree := spatial.QuadTree{
		Bounds:   rect,
		NodeCap:  20,
		DepthCap: 20,
	}

	const group = 0
	rnd := rnd.Time() // random source seeded on time
	storage := EntityStorage{}
	for i := 0; i < 10000; i++ {
		e, id := storage.Allocate()
		e.pos = rnd.AABB(rect)                           // random point within bounds
		e.vel = mat.Rad(rnd.Angle(), rnd.Range(50, 300)) // velocity in random direction with random length
		e.size = rnd.Range(10, 100)                      // random size
		if i%100 == 0 {
			e.size *= 10 * rnd.Float64()
			e.vel.Scaled(100 * rnd.Float64())
		}
		// Now we are inserting into tree. Notice the address we added to entity. With this very little
		// modification, quadtree can easily locate the entity next time we update it. Next are bounds that
		// will determinate where shape will be inserted. Last two values are identifiers. Tree is
		// sorting ids into groups so you can withdraw only ids that you are interested in, and this is not
		// just convenience. Tree is structuring ids in a way that loop over all ids aren't needed to get
		// ids from one group.
		tree.Insert(&e.address, mat.Square(e.pos, e.size), id, group)
	}

	drawer := drw.Geom{}
	drawer.Restart()
	batch := ggl.Batch{}
	ticker := frame.Delta{}
	ticker.Tick() // get rid of zero value time information witch would make first delta time too long

	// some reusable slices that tree will use to store queries, these are optional, though query will produce
	// lot of allocations othervise. On the other hand these slices cannot be stored in tree ans you may perform
	// querying from multiple threads. Ths makes it safe.
	var buffer, frontier, temp []int
	for !win.ShouldClose() {
		delta := ticker.Tick()
		ticker.Log(1)

		occupied := storage.Occupied()
		for _, id := range occupied {
			e := storage.Item(id)
			area := mat.Square(e.pos, e.size)

			// finding intersection
			intersection := false
			// There we are performing query witch almost newer yields all entities. First we specify filtering
			// (witch group and whether we need it or everithing else), if you need all groups, just specify group
			// that does not exist and pass false. Nest we are passing area with witch ids should intersect, but as
			// they are just ids, intersection check have to be performed by us.
			buffer, frontier, temp = tree.Query(group, true, area, buffer, frontier, temp)
			for _, oid := range buffer {
				if id == oid {
					continue
				}
				o := storage.Item(oid)
				if mat.Square(o.pos, o.size).Intersects(area) {
					intersection = true
					break
				}
			}

			// drawing
			if intersection {
				drawer.Color(rgba.Red)
			} else {
				drawer.Color(rgba.Green)
			}
			drawer.AABB(area)

			// moving
			e.pos.AddE(e.vel.Scaled(delta))
			// Update moves ids between quadrants as needed to keep tree up to date, if entity does not move
			// there is no need to update it though. Though update is mostly noop as entities does not change
			// quadrants every frame, unless they are moving with great speed, with also means it is hard to
			// detect collisions.
			tree.Update(&e.address, area, id, group)

			// keeping on screen
			if e.pos.X > rect.Max.X {
				e.pos.X = rect.Min.X
			}
			if e.pos.X < rect.Min.X {
				e.pos.X = rect.Max.X
			}
			if e.pos.Y > rect.Max.Y {
				e.pos.Y = rect.Min.Y
			}
			if e.pos.Y < rect.Min.Y {
				e.pos.Y = rect.Max.Y
			}
		}

		// final draw
		drawer.Fetch(&batch)
		drawer.Clear()
		batch.Draw(win)
		batch.Clear()

		win.Update()
		win.Clear(rgba.Black)
	}
}

type Entity struct {
	vel, pos mat.Vec
	size     float64
	address  int
}
```
![lot of fast squares](https://user-images.githubusercontent.com/60517552/113514553-904ff600-956f-11eb-9467-108c3c7a2001.png)

And look at that we have 60 fps. That 20 times better then naive implementation


