Mlok offers some collision detection optimizations and in this page, we will talk about Spatial Hasher. 

# MiniHash 

Now I cannot lie to you `spatial.MiniHash` is not truly a spatial hasher as it uses 2D projection, thus the size of the world is limited. This little disadvantage is a big trade off though. We don’t have to use hashmap, instead we use slice which is faster.  

To shortly explain a hasher, it takes a position and divides it by tile size, then it casts the float into int and gets a tile coordinates. Now that we have coordinates, normal hasher would use the pair as map key. In our case we just project coordinates in equation: `stride * y + x` and get tile by resulting index. Then if we want to detect collisions with some object, we will just check neighbouring tiles. This works assuming no object is bigger then tile size.

Let’s put this into a practise. We will implement naive boids and then optimize them with hasher. As a bonus we will also make them multithreaded to show off `gate` package.  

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
	Sight              = 20
)

var Scale = mat.V(3, 3)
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
		b.Bs[i].Position = mat.V(
			mat.Range(bounds.Min.X, bounds.Max.X),
			mat.Range(bounds.Min.X, bounds.Max.X),
		)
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

		// tree rules
		var repel mat.Vec
		count := 1.0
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

	e.Spawn(500, win.Rect())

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

If you are confused about the `Draw`, `LoadTexture` or `Batch` pleas use this [page](https://github.com/jakubDoka/mlok/wiki/)