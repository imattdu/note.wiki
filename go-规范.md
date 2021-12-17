```go
package main

import "sync"

func main() {
	// 正确方式
	// 零值也是有效的 没必要使用指针
	var lock sync.Mutex

	// 错误方式
	//mu := new(sync.Mutex)
	lock.Lock()
	defer lock.Unlock()

}

```