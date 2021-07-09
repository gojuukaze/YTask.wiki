# Delay
Run server with enableDelayServer=true

```go
ser := ytask.Server.NewServer(...)

ser.Run("group", 10, true)
```

or use config (v2.4+)

```go
config:=config.NewConfig(
    config.EnableDelayServer(true),
    config.delayServerQueueSize(50), // 本地队列大小
)
```

# RunAfter

```go
client.SetTaskCtl(client.RunAfter, 1*time.Second).Send("group2", "add_sub", 123, 44)
```

# RunAt

```go
runTime := time.Now().Add(1 * time.Second)
client.SetTaskCtl(client.RunAt, runTime).Send("group2", "add_sub", 123, 44)
```