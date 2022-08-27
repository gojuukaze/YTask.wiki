# YTask
YTask is an asynchronous task queue for handling distributed jobs in golang  


# Install

```bash
# install core
go get -u github.com/gojuukaze/YTask/v3

#install broker and backend
go get -u github.com/gojuukaze/YTask/drives/redis/v3
go get -u github.com/gojuukaze/YTask/drives/rabbitmq/v3
go get -u github.com/gojuukaze/YTask/drives/mongo2/v3
go get -u github.com/gojuukaze/YTask/drives/memcache/v3

```

# Feature
* Support all types what can be serialized to JSON
* Support retry , delay task
