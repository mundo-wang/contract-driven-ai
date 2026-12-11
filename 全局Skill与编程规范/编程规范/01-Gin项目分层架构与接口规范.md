# 编程规范整理

本规范适用于`Qoder`、`Cursor`等`AI`编程助手，作为代码生成与代码审查的统一约束准则。

`AI`在协助开发者完成编码任务时，必须严格遵循本规范中的各项约定。规范中的示例代码仅供参考，实际实现应结合具体业务场景灵活调整，但命名规则、分层结构、错误包装格式等强制性约束必须严格遵守，不得擅自偏离。

## 一、`Gin`项目分层架构与接口规范

### 1.1 路由组织规范

使用`r.Group`进行路由分组，分组下的接口注册代码块用`{}`包裹以提高可读性。路由注册函数统一放在`router`目录下，在`newServer`函数中创建`gin.Engine`实例并集中调用各路由注册函数。如无特殊业务需求，尽量避免使用嵌套路由。

```go
func newServer() *gin.Engine {
    r := gin.Default()
    router.SetRouter(r)
    return r
}
```

后端接口路径、`Query`参数、`Path`参数、表单参数统一使用小写中划线（`kebab-case`）命名。

```go
// URL路径与Query参数
// GET /user-info?user-id=123                 // Query参数命名示例
users.GET("/user-info", handler.GetUserInfo) // 路径

// Path参数
users.GET("/user-info/:user-id", handler.GetUserInfo)
```

项目接口统一仅使用`GET`和`POST`两种`HTTP`请求方法，不采用`RESTful`风格。其中，`GET`用于无副作用的读操作，`POST`用于可能产生副作用的写操作。项目内禁止使用`PUT`、`DELETE`、`PATCH`等其他`HTTP`请求方法。如果查询条件较为复杂，包含大量筛选条件、嵌套对象或较大的参数，也可以使用`POST`实现查询。

由于不采用`RESTful`风格，接口语义不能依赖`HTTP`方法进行区分，因此所有接口路径都必须包含明确的操作动词，确保仅通过路径即可判断接口行为。即使是资源唯一的查询接口，也必须在路径中体现具体操作，禁止使用仅凭路径无法判断行为的「裸路径」。例如，获取用户信息与创建用户应分别设计为`GET /user/get-info`和`POST /user/create`；订单列表查询应设计为`GET /orders/get-list`；获取订单详情应设计为`GET /orders/get-detail/:order-id`，而不是`GET /orders`或`GET /orders/:order-id`。

`GET`接口的请求参数允许使用`Path`和`Query`两种方式，其中，`Path`用于标识资源或业务对象，`Query`用于传递查询条件、筛选条件、分页及排序参数。`POST`接口的请求参数统一使用`JSON Body`，文件上传场景除外。

`GET`接口的`Query`参数必须定义对应的`Req`结构体，在`Handler`方法中使用`c.ShouldBindQuery`进行参数绑定。结构体字段需同时添加`form`标签，标签值统一使用小写驼峰（`camelCase`）命名，确保`Gin`能够正确解析`Query`参数。

```go
type GetUserListReq struct {
    Page     int    `json:"page" form:"page" example:"1"`
    PageSize int    `json:"pageSize" form:"pageSize" example:"10"`
    UserName string `json:"userName" form:"userName" example:"zhangsan"`
}

func (h *UserHandler) GetUserList(c *gin.Context) (*GetUserListResp, error) {
    var req GetUserListReq
    if err := c.ShouldBindQuery(&req); err != nil {
        return nil, wresp.InvalidInput
    }
    // 调用Service层...
}
```

`POST`接口若存在少量`Query`参数（如用于路由分发、版本控制或简单标识），无需单独定义`req`结构体，可直接通过`c.Query`或`c.DefaultQuery`读取。

对于具有重要业务影响的`POST`操作，应考虑引入幂等机制，避免重复请求导致业务数据异常。此外，禁止将密码、令牌等敏感信息放入`GET Path`或`GET Query`，避免相关信息出现在浏览器历史记录、代理日志等位置。

### 1.2 分层与命名规范

`Handler`层结构体统一命名为`XxxHandler`，方法接收器变量名统一为`h`。`Service`层结构体统一命名为`XxxService`，接收器命名统一使用具体结构体名称的首字母，例如`UserService`使用`u`，`OrderService`使用`o`。

```go
func (u *UserService) GetUser() {}

func (o *OrderService) GetOrder() {}
```

`Facade`层结构体统一命名为`XxxFacade`，接收器命名统一使用`f`。

`Handler`层接口的请求参数结构体统一命名为`XxxReq`，响应参数结构体统一命名为`XxxResp`。`Service`层和`Facade`层方法的入参结构体统一命名为`XxxInput`，出参结构体统一命名为`XxxOutput`。

各层文件分别存放在对应的目录中，`router`目录存放`Router`文件，`handler`目录存放`Handler`文件，`service`目录存放`Service`文件，`facade`目录存放`Facade`文件。`handler`、`service`、`facade`层的每个结构体对应一个独立文件；`router`层没有结构体，存放路由注册函数。目录名统一采用全小写形式，文件名统一采用结构体名称或路由文件名称的小写下划线形式。例如，`UserHandler`对应`user_handler.go`，`UserRouter`对应`user_router.go`。

请求参数和响应参数结构体的字段必须同时添加`json`标签，对于`Handler`层还需要额外添加`example`标签。`json`标签值统一使用小写驼峰（`camelCase`）命名，`example`标签用于`Swagger`文档生成时展示字段示例值，如下所示：

```go
type GetUserReq struct {
    UserId   int64  `json:"userId" example:"10001"`
    UserName string `json:"userName" example:"zhangsan"`
}

type GetUserResp struct {
    UserId   int64  `json:"userId" example:"10001"`
    UserName string `json:"userName" example:"zhangsan"`
}
```

请求参数与响应参数的文件不按单个结构体拆分，而是按关联的`Handler`、`Service`或`Facade`文件分组存放。

`handler`目录下创建`req`和`resp`子目录，`req`目录中存放各`Handler`文件对应的请求参数文件（如`user_handler.go`对应`req/user_req.go`），`resp`目录中存放对应的响应参数文件（如`resp/user_resp.go`）。`service`和`facade`目录下分别创建`input`和`output`子目录，按同样的对齐规则存放各层对应的`XxxInput`和`XxxOutput`文件。

完整的目录结构示例如下：

```scss
<root>/
├── router/
├── handler/
│   ├── req/
│   └── resp/
├── facade/
│   ├── input/
│   └── output/
├── service/
│   ├── input/
│   └── output/
├── dao/
│   ├── query/
│   └── model/
└── cmd/server/main.go     # 项目入口
```

`Handler`按照`API`功能进行分组，每个路由组对应一个`Handler`文件，同时`router`目录下创建同名的`Router`文件负责注册该组路由。`Handler`通过工厂函数`GetXxxHandler()`创建实例，并在结构体中嵌套对应的`Service`或`Facade`，以调用其业务方法。

```go
type UserHandler struct {
    // 使用匿名嵌套，使用直接嵌套而不是指针嵌套，下同
    service.UserService
}

func GetUserHandler() *UserHandler {
    return &UserHandler{}
}
```

结构体嵌套的完整示例：

```go
// Handler可同时嵌套Service和Facade，均使用匿名嵌套
type OrderHandler struct {
    BaseHandler
    service.OrderService
    facade.UserOrderFacade
}

func GetOrderHandler() *OrderHandler {
    return &OrderHandler{}
}

// Facade嵌套多个Service，用于协调跨聚合业务，均使用匿名嵌套
type UserOrderFacade struct {
    service.UserService
    service.OrderService
}
```

这里只需提供`Handler`层的构造函数，供`Router`层调用即可。`Service`层和`Facade`层禁止定义构造函数，二者在上层均采用匿名嵌套的方式直接访问其方法，外部依赖不通过构造函数传递。

### 1.3 各层协作规范

`Service`应按照数据表所属的业务聚合进行划分。一个`Service`内部可以操作多张业务关联密切的数据表，并自行保证事务与数据一致性。同属于一个业务聚合的数据表，由对应的`Service`直接调用相关`DAO`对象进行操作。

同一张数据表只能由一个主`Service`独占管理，其所有操作均由对应的`Service`负责，避免出现归属冲突。其他`Service`禁止直接跨聚合操作数据，必须通过`Facade`层协调目标`Service`完成。不同`Service`之间禁止相互调用或依赖，以避免产生循环依赖。涉及跨聚合业务协作及写操作时，统一由`Facade`层负责协调，必要时开启事务，以保证数据一致性。

字典、配置等弱业务关联表，由于业务规则相对简单，可适当放宽限制，允许多个`Service`直接通过`DAO`进行操作。

`Handler`与`Router`文件一一对应且命名一致，可按需嵌套一个或多个`Service`及`Facade`，与`Service`、`Facade`不要求一一对应，后两者根据实际业务场景灵活命名。`Handler`作为对外提供`API`的业务入口，其同名`Router`文件只负责该`Handler`的路由注册。`Handler`层的职责仅限于接收和解析请求参数、执行基础数据校验，以及调用直接下游的`Service`或`Facade`方法。

### 1.4 错误码与接口返回规范

错误码统一在`wresp/codes.go`中定义，使用`wresp.NewErrorCode`创建。每个错误类型分配独立的错误码，按业务模块用纯数字分组。错误信息面向前端用户展示，应简洁明了，避免使用过于技术化的术语。

```go
var (
    InvalidInput = wresp.NewErrorCode(10001, "提交的数据格式无效，请检查输入的内容")
    Unauthorized = wresp.NewErrorCode(10002, "未登录或权限不足，无法访问此资源")
    Forbidden    = wresp.NewErrorCode(10003, "访问被拒绝，您没有权限操作此资源，请联系管理员")
    NotFound     = wresp.NewErrorCode(10004, "请求的资源未找到，请确认URL是否正确")
    Timeout      = wresp.NewErrorCode(10005, "请求超时，请稍后重试")
)
```

默认情况下，使用`NewErrorCode`创建的错误码`HTTP`状态码为`500`。对于需要返回特定`HTTP`状态码的场景，例如未登录返回`401`，应使用`NewErrorCodeWithStatus`：

```go
var (
    Unauthorized = wresp.NewErrorCodeWithStatus(
        10002,
        "未登录或权限不足，无法访问此资源",
        http.StatusUnauthorized,
    )
)
```

`Handler`层接口方法使用`wresp.WrapHandler`进行封装，使方法能够直接返回`(T, error)`，由工具统一处理`HTTP`状态码和响应数据结构。中间件使用`wresp.WrapMiddleware`封装，使其能够直接返回`error`而无需手动调用`c.Abort()`。

```go
users.GET("/get", wresp.WrapHandler(handler.GetUserHandler().GetUserInfo))
```

`Handler`层的接口应明确写明返回值的类型，以形成约束。如果无需返回值，可以将其设置为`any`并返回`nil`。

```go
func (h *UserHandler) GetUserInfo(c *gin.Context) (*GetUserResp, error) {
    // 明确返回值类型
}

func (h *UserHandler) DeleteUser(c *gin.Context) (any, error) {
    // 无需返回值时使用any
    return nil, nil
}
```

### 1.5 `BaseHandler`设计

在`handler/base_handler.go`中定义`BaseHandler`，用于封装`Handler`层内多组`API`共同依赖的业务上下文提取方法（如从`gin.Context`中获取当前用户`ID`、租户`ID`、角色等），属于`Handler`层内部复用，不对外暴露。业务`Handler`通过结构体嵌套的方式组合`BaseHandler`，从而复用其中定义的方法。

```go
type BaseHandler struct{}

func (h *BaseHandler) GetUserID(c *gin.Context) int {
    return c.GetInt(utils.ContextUserIDKey)
}

type UserHandler struct {
    BaseHandler
    service.UserService
}
```

上述代码中的`GetUserID`仅作为示例，`BaseHandler`具体封装哪些方法应根据实际业务需求灵活决定。常见的封装方向包括：从`gin.Context`中提取用户上下文信息，如用户名、租户`ID`、角色等；解析通用请求参数，如分页信息、时间范围等；以及执行请求参数绑定与校验等操作。核心原则是：`BaseHandler`中的方法仅供`Handler`层内部复用，应与业务逻辑紧密相关，不对外暴露。

### 1.6 `Swagger`接口文档规范

所有`Gin Handler`接口方法必须添加`swaggo/swag`格式的注释，确保后续使用`swag init`命令能够完整生成接口文档。注释语法遵循标准`Swagger`规范，各字段用法及详细说明可参考`swaggo/swag`官方文档。

```go
// GetUserInfo godoc
// @Summary 获取用户信息
// @Description 根据用户ID查询用户基本信息并校验状态合法性
// @Tags user
// @Accept json
// @Produce json
// @Param user-id path int true "用户ID"
// @Success 200 {object} resp.GetUserResp
// @Failure 400 {object} wresp.ErrorResponse
// @Router /user/get-info [get]
func (h *UserHandler) GetUserInfo(c *gin.Context) (*resp.GetUserResp, error) {
```

若接口涉及多个请求参数或多种错误响应，应逐项列出，不得遗漏。修改接口后必须同步更新注释，并重新生成接口文档。