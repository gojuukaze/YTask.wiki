# redisBroker

```go
import "github.com/gojuukaze/YTask/drives/redis/v3"

// 127.0.0.1 : host
// 6379 : port
// "" : password
// 0 : db
// 10 : Maximum number of idle connections in the client pool.
redis.NewRedisBroker("127.0.0.1", "6379", "", 0, 10)
```

# rabbitMqBroker

```go
import "github.com/gojuukaze/YTask/drives/rabbitmq/v3"
// 127.0.0.1 : host
// 5672 : port
// guest : username
// guest : password

rabbitmq.NewRabbitMqBroker("127.0.0.1", "5672", "guest", "guest", "")
```

# rocketMqBroker (no longer supported)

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
