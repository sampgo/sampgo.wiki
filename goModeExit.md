## goModeExit

### Description
> This callback is triggered when the gamemode exits.

### Parameters
| Parameter | Description |
| --- | --- |
| None | None |

### Example Usage
```go
package main

func init() {
    sampgo.On("goModeExit", func() bool {
        return true
    }
}

func main() {}
```