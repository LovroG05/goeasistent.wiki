Here are some examples:

```go
package main

import (
	"fmt"

	goea "github.com/LovroG05/goeasistent"
)

func main() {
	// Create a new easistent instance
	var goeasistent goea.Instance

	// Login to easistent
	err := goeasistent.Login("username", "password")
	if err != nil {
		panic(err)
	}

	// refresh the token
	// i dont know where youre supposed to get the session token from
	// err := goeasistent.RefreshToken(session_token)

	// Get Child data
	childData, err := goeasistent.GetChild()
	if err != nil {
		panic(err)
	}

	fmt.Println(childData.Age)

	// Get User's timetable
	// dates must be monday and sunday in format YYYY-MM-DD
	timetable, err := goeasistent.GetTimetable("2022-4-4", "2022-4-10")
	if err != nil {
		panic(err)
	}

	OTTFtimetable := goea.ComposeOTTF(timetable)

	fmt.Println(OTTFtimetable)

	// Get JSON string of the timetable
	timetableJSON := goea.ComposeOTTFJsonString(timetable)

	fmt.Println(timetableJSON)
}
```
