## goModeInit

### Description
> This callback is triggered when the gamemode starts.

### Parameters
| Parameter | Description |
| --- | --- |
| None | None |

### Example Usage
```go
package main

func init() {
    sampgo.On("goModeInit", func() bool {
        return true
    }
}

func main() {}
```