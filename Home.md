# Welcome to the goshortcute wiki!
## Usage & Example
### goshortcute.StringSliceContains
Checking value is available on slice (commonly in php we call it as in_array function)
```
package main

import (
	"fmt"
	"github.com/pobyzaarif/goshortcute"
)

func main() {	
	var slicetest []string
	slicetest = append(slicetest, "stringone", "stringtwo")
	output := goshortcute.StringSliceContains(slicetest, "stringone")
	fmt.Print(output)
}
```
[goplayground](https://play.golang.org/p/hTKbz1Yp6zp)