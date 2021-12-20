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




```go

package main

import "fmt"

type A struct {
	M1 map[int]string
}

// 错误方式
func (m A) test() map[int]string {
	return m.M1
}

// 正确方式
// 切片 map都可能被用户修改
func (m A) test1() map[int]string {
	res := make(map[int]string, len(m.M1))
	for k, v := range m.M1 {
		res[k] = v
	}
	return res
}

func main() {
	var a A = A{
		M1: map[int]string{
			1: "aaa",
		},
	}
	tempMap := a.test()
	tempMap[1] = "mmm"
	// mmmm
	fmt.Print(a.M1[1])

}

```










### 变量声明

```go
i := 0
str := "aabbcc"
```



**例外**

```go
var s1 []int
```

### nil 

#### nil 可表示空切片

```go
func test() []int {
  return nil
}
```

#### 判断是否为空 len(s1) 不可以为 s1 == nil



#### 不需要make在初始化

```go
var s1 []int
s1 = append(s1, 1)
```


