# redisBroker

```go
import "github.com/gojuukaze/YTask/v2"

// 127.0.0.1 : host
// 6379 : port
// "" : password
// 0 : db
// 10 : Maximum number of idle connections in the client pool.
//      If clientPoolSize<=0, clientPoolSize=10
ytask.Broker.NewRedisBroker("127.0.0.1", "6379", "", 0, 10)
```

# rabbitMqBroker

```go
import "github.com/gojuukaze/YTask/v2"
// 127.0.0.1 : host
// 5672 : port
// guest : username
// guest : password

ytask.Broker.NewRabbitMqBroker("127.0.0.1", "5672", "guest", "guest", "")
```

# rocketMqBroker(immature)

see : [#17](https://github.com/gojuukaze/YTask/pull/17)

```go
import "github.com/gojuukaze/YTask/v2"

ytask.Broker.NewRocketMqBroker("127.0.0.1", "9876")
```

# custom broker
```go
type BrokerInterface interface {
    // get task
	Next(queryName string) (message.Message, error)
    // send task
	Send(queryName string, msg message.Message) error
    // left send task
	LSend(queryName string, msg message.Message) error
	// Activate connection
	Activate()
	SetPoolSize(int)
	GetPoolSize()int
    // clone config
    Clone() BrokerInterface
}
```
