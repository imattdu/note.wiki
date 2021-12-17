```go
package main

import "fmt"

type People interface {
	fun()
	add(i int, j int) int
}


type Student struct {
	Name string
}

func (s Student) fun()  {
	fmt.Println("student")
}

func (s *Student) add(i int, j int) int {
	return i + j
}

func main() {
	var _ People = &Student{}
	p1 := &Student{}
	p1.fun()
}

```
