# init server
```go
import "github.com/gojuukaze/YTask/v2"

ser := ytask.Server.NewServer(
		ytask.Config.Broker(&broker),
		ytask.Config.Backend(&backend),
		...
)
```

# server config
| Config        | require | default | code                         | other                                            |
|---------------|---------|---------|------------------------------|--------------------------------------------------|
| Broker        | \*      |         | ytask\.Config\.Broker        |                                                  |
| Backend       |         | nil     | ytask\.Config\.Backend       |                                                  |
| Debug         |         | FALSE   | ytask\.Config\.Debug         |                                                  |
| StatusExpires |         | 1day    | ytask\.Config\.StatusExpires | "task status expires in ex seconds, \-1:forever" |
| ResultExpires |         | 1day    | ytask\.Config\.ResultExpires | "task result expires in ex seconds, \-1:forever" |

* StatusExpires, ResultExpires is not valid for Mongo backend, 0 means no storage, > 0 means permanent storage
  

# add worker func

```go
func addFunc(a,b int) (int, bool){
    return a+b, true
}

// group1 : group name is also the query name
// add : worker name 
// addFunc : worker func
ser.Add("group1","add",addFunc)
```

# callback

v2.4+

```go
func addFunc(a,b int) (int, bool){
    return a+b, true
}

func callbackFunc(a,b int, result *message.Result) {
    if result.IsSuccess(){
          // do ...
    }else {
         // do ...
    }
}
ser.Add("group1", "add", addFunc, callbackFunc)
```

# run and shutdown
```go
// group1 : run group name
// 3 : number of worker goroutine
// false: enableDelayServer
ser.Run("group1",3, false)

quit := make(chan os.Signal, 1)
signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
<-quit
ser.Shutdown(context.Background())
```


  


# run multi group

* requirement: V2.2.0+ 

```go
ser:=ytask.Server.NewServer(...)

ser.Run("g1", 5)
ser.Run("g2", 5)
```
