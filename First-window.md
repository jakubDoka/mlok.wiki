In this footer we I will walk you through creating and maintaining the window, first we will just create the window and then discuss all options it offers. So, let’s get right into it. 

# Creation

```go
package main

import "github.com/jakubDoka/gobatch/ggl"

func main() {
	ggl.NWindow(nil)
}
```
There you can see minimal example of creating a window. This by itself does nothing interesting window will appear for a moment and disappear, though two other things can happen. In first case nothing happens and program terminates (I will explain later). Second option is that program will not even compile, that means you failed to setup your environment correctly so go [here]() first or if that does not help, open the issue.  



