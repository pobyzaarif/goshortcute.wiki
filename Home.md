# Welcome to the goshortcute wiki!
## Usage & Example
### StringSliceContains
Checking string value is available on slice (commonly in php we call it as in_array function)
<details>
  <summary>Click to expand!</summary>
  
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
</details>
[goplayground](https://play.golang.org/p/hTKbz1Yp6zp)