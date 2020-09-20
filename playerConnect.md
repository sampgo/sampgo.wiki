### Description
> This callback is triggered when the gamemode exits.

### Parameters
| Parameter | Description |
| --- | --- |
| sampgo.Player | player struct |

### Example Usage
```go
package main

import "fmt"

func init() {
    sampgo.On("playerConnect", func(p sampgo.Player) bool {
        p.SendMessage(fmt.Sprintf("Welcome to my server, %s! Your ID is %d!", p.GetName(), p.ID))
        return true
    }
}

func main() {}
```

### Notes
> 💡 **Tip!**
>
> This callback can also be called by NPC's.