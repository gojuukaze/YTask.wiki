# 内置的错误类型
```go
const (
	ErrTypeEmptyQuery      = 1
	ErrTypeUnsupportedType = 2
	ErrTypeOutOfRange      = 3
	ErrTypeNilResult       = 4
	ErrTypeTimeOut         = 5
)
```

# 比较错误
```go
import 	"github.com/gojuukaze/YTask/v3/yerrors"
yerrors.IsEqual(err, yerrors.ErrTypeNilResult)

```
