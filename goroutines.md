package main

import (
	"errors"
	"fmt"
	"net/http"
	"time"
)


```
func main() {

	c := make(chan string)
	greetings := [5]string{"hello", "bye", "ccc", "ddd", "eee"}
	for _, greeting := range greetings {
		go isGreeting(greeting, c)
	}

	for i := 0; i < len(greetings); i++ {
		fmt.Println("Waiting for ", i)
		// 메세지를 받는 건 = blocking operation
		fmt.Println(<-c)
	}
}

func isGreeting(person string, ch chan string) {
	time.Sleep(time.Second * 5)
	// fmt.Println(person, ch)
	ch <- person + " is greeting"
}

```