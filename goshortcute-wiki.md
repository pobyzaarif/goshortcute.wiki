## Usage & Example
### StringSliceContains
Check whether string slice contains a certain string value in Go (commonly in php we call this as in_array function)
<details>
  <summary>Show code</summary>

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

[go playground](https://play.golang.org/p/hTKbz1Yp6zp)


### StringtoMD5Hash
Get MD5 hash from string in Golang (easily in php we can do like `print_r(md5("hello"));`)
<details>
  <summary>Show code</summary>

```
package main

import (
  "fmt"
  "github.com/pobyzaarif/goshortcute"
)

func main() { 
  output := goshortcute.StringtoMD5Hash("hello")
  fmt.Print(output)
}
```
</details>

[go playground](https://play.golang.org/p/GsPpfW01bcT)


### StringtoBase64Encode
Get Base64 encode from string in Golang (easily in php we can do like `print_r(base64_encode("hello"));`)
<details>
  <summary>Show code</summary>

```
package main

import (
  "fmt"
  "github.com/pobyzaarif/goshortcute"
)

func main() { 
  output := goshortcute.StringtoBase64Encode("hello")
  fmt.Print(output)
}
```
</details>

[go playground](https://play.golang.org/p/HSGgN3ucnPu)


### StringtoBase64Decode
Get Base64 decode from string in Golang (easily in php we can do like `print_r(base64_decode("aGVsbG8="));`)
<details>
  <summary>Show code</summary>

```
package main

import (
  "fmt"
  "github.com/pobyzaarif/goshortcute"
)

func main() { 
  output := goshortcute.StringtoBase64Decode("aGVsbG8=")
  fmt.Print(output)
}
```
</details>

[go playground](https://play.golang.org/p/8fEzofVOKFO)