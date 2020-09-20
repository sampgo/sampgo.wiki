### Description
> This callback is triggered when a player enters a command.

### Parameters
| Parameter | Description |
| --- | --- |
| sampgo.Player | player struct |
| cmdtext | the command executed, followed by its parameters |

### Example Usage
```go
package main

import "fmt"

func init() {
    sampgo.On("playerCommandText", func(p sampgo.Player, cmdtext string) bool {
        p.SendMessage(fmt.Sprintf("You executed %s.", cmdtext))
        return true
    }
}

func main() {}
```

### Notes
> 💡 **Tip!**
>
> This callback can also be called by NPC's.

> 💡 **Tip!**
>
> Use the [sampgo/command](https://github.com/sampgo/command) command handler to handle commands.