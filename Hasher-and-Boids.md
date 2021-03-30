Mlok offers some collision detection optimizations. Today we will talk about MinHash. 

# MinHash 

Now I cannot lie to you `spatial.MinHash` is not truly a spatial hasher as it uses 2D projection, thus the size of the world is limited. This little disadvantage is a big trade off though. We don’t have to use hashmap, instead we use slice which is faster.  

To shortly explain a hasher, it takes a position and divides it by tile size, then it casts result into int and there we have a tile coordinates. Now that it have the coordinates, normal hasher would use the pair as map key. In our case we just project coordinates in equation: `stride * y + x` and get tile by resulting index. Then if we want to detect collisions with some object, we will just check neighbouring tiles. This works assuming no object is bigger then tile size.

Let’s put this into a practise. We will implement naive boids and then optimize them with hasher. 

# Boids 

If you do not know what boids are then I recommend you to enter this word into browser of your liking and start the research. We will go through the boid code quickly and will focus more on optimizations. 

Start with a minimal setup: 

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

Let’s define our boid struct:

```go
// import "github.com/jakubDoka/mlok/mat"

type Boid struct {
	Position, Velocity mat.Vec
}
```

We also need some constant to make boids behave nicely:

```go
// copied from some boid project, i did not come up with these values
const (
	RepelCof           = 7.5
	AlignCof           = 0.045
	CohesionCof        = 0.03
	MaxSpeed, MinSpeed = 25.0, 150.0
	Sight              = 10
)

var Scale = mat.V(.5, .5)
```

Next up is BoidEngine (yes it's a lot of code bit if you know how boids work, it's simple):

```go

//import "github.com/jakubDoka/mlok/mat/rgba"

type BoidEngine struct {
	Bs []Boid
	Sp ggl.Sprite
}

// Spawn boids on random positions
func (b *BoidEngine) Spawn(amount int, bounds mat.AABB) {
	b.Bs = make([]Boid, amount)
	for i := range b.Bs {
		boid := &b.Bs[i]
		boid.Position = mat.V(
			mat.Range(bounds.Min.X, bounds.Max.X),
			mat.Range(bounds.Min.Y, bounds.Max.Y),
		)
		boid.Velocity = mat.Rad(angle.Random(), 100)
	}
}

// Draw all boids
func (b *BoidEngine) Draw(t ggl.Target) {
	for _, boid := range b.Bs {
		b.Sp.Draw(t, mat.M(boid.Position, Scale, boid.Velocity.Angle()), rgba.White)
	}
}

// Update velocity and position, it also retruns amount of useles iterations
func (b *BoidEngine) Update(delta float64, bounds mat.AABB) int {
	var useless int
	for i := range b.Bs {
		boid := &b.Bs[i]

                count := 1.0

		// tree rules
		var repel mat.Vec
		cohesion := boid.Position
		alignmant := boid.Velocity

		// this loop makes it very expensive O(n*n)
		for j := range b.Bs {
			if i == j {
				continue
			}
			other := &b.Bs[j]
			dif := other.Position.To(boid.Position)

			len2 := dif.Len2()

			if math.Sqrt(len2) > Sight {
				useless++
				continue
			}

			count++
			repel.AddE(dif.Divided(len2))
			alignmant.AddE(other.Velocity)
			cohesion.AddE(other.Position)
		}

		cohesion = boid.Position.To(cohesion.Divided(count)).Scaled(CohesionCof)
		alignmant = alignmant.Scaled(AlignCof / count)
		if !bounds.Contains(boid.Position) { // so that boids will come back
			repel.AddE(boid.Position.To(bounds.Center()).Normalized())
		}
		repel = repel.Scaled(RepelCof)

		boid.Velocity.AddE(cohesion.Add(alignmant).Add(repel))
		boid.Velocity = mat.Rad(boid.Velocity.Angle(), mat.Clamp(boid.Velocity.Len(), 0, MaxSpeed))

		boid.Position.AddE(boid.Velocity.Scaled(delta))
	}
	return useless
}
``` 

Whuff, we have our boids setup so let's use our simple engine in main loop:

```go
func main() {
	win, err := ggl.NWindow(nil)
	if err != nil {
		panic(err)
	}

	t, err := ggl.LoadTexture("fish.png")
	if err != nil {
		panic(err)
	}

	b := ggl.Batch{
		Texture: t,
	}

	e := BoidEngine{
		Sp: ggl.NSprite(t.Frame()),
	}

	d := frame.Delta{}.Init()

	e.Spawn(5000, win.Rect())  // rect returns viewport rect in world coordinates

	useless := 0

	for !win.ShouldClose() {

		useless += e.Update(d.Tick(), win.Rect())
                // logging useles frames
		d.CustomLog(1, func() {
			fmt.Println("we made", useless, "iterations in last second")
			useless = 0
		})

		win.Clear(rgba.DarkBlue)
		e.Draw(&b)
		b.Draw(win)
		b.Clear()

		win.Update()
	}
}
```

If you are confused about the `Draw`, `LoadTexture` or `Batch` please visit this [page](https://github.com/jakubDoka/mlok/wiki/First-sprite) as reference. I of course used quickdrawn texture but you can use anything that fits and alter `Scale`. Result should look something like this:

![few boids](https://user-images.githubusercontent.com/60517552/113012253-e2ada300-917a-11eb-91d5-5cfc4941b1ed.png)

What mostly interests us is this detail:

```go
fps: 213
we made 53040180 iterations in last second
fps: 280
we made 69715249 iterations in last second
fps: 245
we made 61000406 iterations in last second
fps: 233
we made 58041129 iterations in last second
fps: 244
we made 60801658 iterations in last second
```
Thats quite a bit of useless operations. Remember that they happen anytime we lookup boid that is not in range and is ignored. Now our Hasher comes to play. As boid has to look up only others that are in sight, we can make a hasher that has tile size equal sight to mitigate useless iterations. First we need to modify our Boid:

```go
type Boid struct {
	Position, Velocity mat.Vec
	Adders             mat.Point
}
```

Adress is what hasher uses to store the tile coordinates. You are the maintainer of address as it is simplest design I could come up with. This way we don’t have to loop trough all tiles but update just ones that are occupied, this means that Size of Hasher does not matter. 

Best place to add hasher is probably to engine so we can access it easily: 

```go
// import "github.com/jakubDoka/mlok/logic/spatial"

type BoidEngine struct {
	Bs []Boid
	Sp ggl.Sprite
        Buff []int
	Mh spatial.MinHash
}
```

And modify the Update and Spawn methods: (Most important)
```go
// Spawn boids on random positions
func (b *BoidEngine) Spawn(amount int, bounds mat.AABB) {
	 // This just showcases how to remove objects
         for i, boid := range b.Bs {
		// Removing of object assumes addres is correct and object with id i and group 0 do exist
		if !b.Mh.Remove(boid.Adders, i, 0) {
			panic("removal of object with incorrect addres or removal of nonexistant object")
		}
	}

	b.Bs = make([]Boid, amount)
	for i := range b.Bs {
		boid := &b.Bs[i]
		boid.Position = mat.V(
			mat.Range(bounds.Min.X, bounds.Max.X),
			mat.Range(bounds.Min.Y, bounds.Max.Y),
		)
		boid.Velocity = mat.Rad(angle.Random(), 100)
		// We are inserting new object to hasher. All that really gets stored is id though.
		// Addres will be modified, last argument is group, in case you need to detect collisions
		// between multiple groups, hasher has optimized solution for this.
		b.Mh.Insert(&boid.Adders, boid.Position, i, 0)
	}
}
```
and
```go
// Update velocity and position, it also retruns amount of useles iterations
func (b *BoidEngine) Update(delta float64, bounds mat.AABB) int {
	var useless int
	for i := range b.Bs {
		boid := &b.Bs[i]

                count := 1.0

		// tree rules
		var repel mat.Vec
		cohesion := boid.Position
		alignmant := boid.Velocity

		// Now we are querying for ids that are nearby the boid (all tiles that intersect rectangle)
		b.Buff = b.Mh.Query(mat.Square(boid.Position, Sight), b.Buff[:0], 0, true)
		for _, id := range b.Buff {
			if i == id {
				continue
			}
			other := &b.Bs[id]
			dif := other.Position.To(boid.Position)

			len2 := dif.Len2()

			if math.Sqrt(len2) > Sight {
				useless++
				continue
			}

			count++
			repel.AddE(dif.Divided(len2))
			alignmant.AddE(other.Velocity)
			cohesion.AddE(other.Position)
		}

		cohesion = boid.Position.To(cohesion.Divided(count)).Scaled(CohesionCof)
		alignmant = alignmant.Scaled(AlignCof / count)
		if !bounds.Contains(boid.Position) { // so that boids will come back
			repel.AddE(boid.Position.To(bounds.Center()).Normalized().Scaled(.1))
		}
		repel = repel.Scaled(RepelCof)

		boid.Velocity.AddE(cohesion.Add(alignmant).Add(repel))
		boid.Velocity = mat.Rad(boid.Velocity.Angle(), mat.Clamp(boid.Velocity.Len(), 0, MaxSpeed))

		boid.Position.AddE(boid.Velocity.Scaled(delta))

		// Lastly we are updating the boid addres, this is no-op if addres does not change, 
                // group and id has to be provided
		b.Mh.Update(&boid.Adders, boid.Position, i, 0)
	}
	return useless
}
```

As you can see, we did not change that match in our logic, though we got rid of 100% O(n*n), last thing we have to do is some work in main loop.

```go
func main() {
	win, err := ggl.NWindow(nil)
	if err != nil {
		panic(err)
	}

	t, err := ggl.LoadTexture("fish.png")
	if err != nil {
		panic(err)
	}

	b := ggl.Batch{
		Texture: t,
	}

	// calculating how many tiles MinHash needs to spam whole screen
	size := win.Frame().Size().Divided(Sight).Point()

	e := BoidEngine{
		Sp: ggl.NSprite(t.Frame()),
		Mh: spatial.NMinHash(size.X+1, size.Y+1, mat.V(Sight, Sight)),
	}

	d := frame.Delta{}.Init()

        // We have to shift the camera as hasher has origin in V(0 0) and grows positively.
        // Thats just how hashing is designed.
	win.SetCamera(mat.IM.Move(mat.V(-500, -300))) // everithing about camera is inverted

	e.Spawn(10000, win.Rect()) // rect returns viewport rect in world coordinates

	useless := 0

	for !win.ShouldClose() {
		useless += e.Update(d.Tick(), win.Rect())
		d.CustomLog(1, func() {
			fmt.Println("we made", useless, "iterations in last second")
			useless = 0
		})

		win.Clear(rgba.DarkBlue)
		e.Draw(&b)
		b.Draw(win)
		b.Clear()

		win.Update()
	}
}
```

Not a lot changed, we just created a hasher and moved camera so boids are forced to be only on hasher. Let's test our optimization on these 10000 fishes.

![lot of fishes](https://user-images.githubusercontent.com/60517552/113015294-b0517500-917d-11eb-8361-46f7a5131b99.png)

And for comparison:

```go
fps: 51
we made 22442668 iterations in last second
fps: 50
we made 22185340 iterations in last second
fps: 51
we made 22835014 iterations in last second
fps: 51
we made 22921659 iterations in last second
fps: 50
we made 22266705 iterations in last second
```

Number of useless iterations decreased considering how many boids we have. Fps is not that great but that will be addressed by parallelizing the process. For now, this is more than enough though.    
