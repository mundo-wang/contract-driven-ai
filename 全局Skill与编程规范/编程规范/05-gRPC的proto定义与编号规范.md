# 编程规范整理

本规范适用于`Qoder`、`Cursor`等`AI`编程助手，作为代码生成与代码审查的统一约束准则。

`AI`在协助开发者完成编码任务时，必须严格遵循本规范中的各项约定。规范中的示例代码仅供参考，实际实现应结合具体业务场景灵活调整，但命名规则、分层结构、错误包装格式等强制性约束必须严格遵守，不得擅自偏离。

## 五、`gRPC`的`proto`定义与编号规范

### 5.1 命名规范

`message`消息结构中的字段使用小写加下划线（`snake_case`）命名。

```protobuf
message User {
    int32  user_id   = 1;
    string user_name = 2;
    string email     = 3;
}
```

接口名为`Xxxx`时，对应的请求消息命名为`XxxxRequest`，响应消息命名为`XxxxResponse`，也可使用简写形式`XxxxReq`和`XxxxResp`。

```protobuf
message GetUsersRequest  {}
message GetUsersResponse {}

service UserService {
    rpc GetUsers(GetUsersRequest) returns (GetUsersResponse);
}
```

接口不需要请求消息或响应消息时，优先使用`google.protobuf.Empty`（需`import "google/protobuf/empty.proto"`），仅在需要为`Empty`扩展自定义字段时才自行定义。

```protobuf
import "google/protobuf/empty.proto";

rpc Ping(google.protobuf.Empty) returns (google.protobuf.Empty);
```

`gRPC`传递`metadata`时，参数名采用`snake_case`规范。

```go
md := metadata.Pairs(
    "user_name", "zhangsan",
    "trace_id",  "xxx",
)
```

### 5.2 字段编号规范

在同一个`message`中，字段编号必须唯一，不能重复。删除字段后，应使用`reserved`标记保留编号和字段名，避免旧数据解析出错。

```protobuf
message User {
    int32  id        = 1;
    string user_name = 2;
    reserved 3, 4;
    reserved "nick_name", "age";
}
```

字段编号可以跳跃使用，以留出空位给将来可能增加的新字段，或将不同字段类型划分到不同编号段。

字段编号`1-15`占`1`个字节，`16-2047`占`2`个字节。高频传输的字段应优先使用`1-15`的编号，以减小序列化后体积。

```protobuf
message User {
    int32  id        = 1;
    string user_name = 2;
    string email     = 5;
    string phone     = 7;
}
```