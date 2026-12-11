# 编程规范整理

本规范适用于`Qoder`、`Cursor`等`AI`编程助手，作为代码生成与代码审查的统一约束准则。

`AI`在协助开发者完成编码任务时，必须严格遵循本规范中的各项约定。规范中的示例代码仅供参考，实际实现应结合具体业务场景灵活调整，但命名规则、分层结构、错误包装格式等强制性约束必须严格遵守，不得擅自偏离。

## 十、`HTTP`接口测试组织与编写规范

### 10.1 测试文件位置与命名

`HTTP`接口自动化测试代码统一存放在`handler/tests/`目录下。一个`Handler`文件对应一个测试文件，命名规则为将`handler`替换为`test`，例如`user_handler.go`对应`user_test.go`。

测试文件包与被测`handler`包相互隔离。测试代码只能通过`whttp`发送`HTTP`请求来调用接口，禁止直接调用`Handler`层的内部方法。请求/响应结构体通过`import`引入，数据库验证通过`import`引入`query`对象完成。

```scss
handler/
├── user_handler.go
├── req/
│   └── user_req.go
├── resp/
│   └── user_resp.go
└── tests/
    ├── base_test.go
    └── user_test.go
```

### 10.2 测试框架与依赖

| 用途 | 库/工具 |
|---|---|
| 测试框架 | 标准库`testing` |
| 断言 | `github.com/stretchr/testify/assert`、`require` |
| `HTTP`调用 | 项目封装的`whttp`库 |
| 数据库验证 | `gorm-gen`生成的`query`对象 |

### 10.3 测试代码结构

每个测试文件按以下结构组织：

1. 基础配置：统一在`base_test.go`中定义`baseURL`、接口路径、超时时间等常量，所有测试文件共用，禁止在测试函数中写死路径或超时信息。
2. 认证初始化：在`base_test.go`的`TestMain`中统一获取或配置认证`token`，避免每个用例重复登录。
3. 测试用例：每个测试用例对应一个`TestXxx`函数，每个测试函数上方必须添加注释，标注对应的需求名称及测试契约中的用例编号/名称，便于追溯，例如：「消息通知模块」- 测试用例`3` - 用户发送消息成功。
4. 数据库验证：必要时使用`gorm-gen`的`query`对象查询数据库，验证数据持久化结果。

`base_test.go`示例：

```go
package tests

import (
    "os"
    "testing"
    "time"
)

const (
    baseURL        = "http://localhost:8080"
    timeout        = 30 * time.Second
    createUserPath = "/user/create"
    getUserPath    = "/user/get-info"
)

var token string

func TestMain(m *testing.M) {
    // 统一获取认证token，或从环境变量读取
    os.Exit(m.Run())
}
```

### 10.4 请求构造与调用规范

使用`whttp`库以链式调用方式构造并发送请求。`GET`请求使用`WithQueryParam`或者`WithQueryParamByStruct`传递参数，`POST`请求使用`WithJsonBody`传递`JSON`请求体。

```go
// 「用户管理需求」- 用例2 - 获取用户信息成功
func TestGetUserInfo(t *testing.T) {
    r := &req.GetUserInfoReq{
        UserId: 10001,
    }
    wrapper, err := whttp.NewGet[resp.GetUserInfoResp]().
        WithTimeout(timeout).
        WithBaseURL(baseURL + getUserPath).
        WithHeader("Authorization", token).
        WithQueryParamByStruct(r).
        Send()
    require.NoError(t, err)
    // 断言...
}

// 「用户管理需求」- 用例1 - 创建用户成功
func TestCreateUser(t *testing.T) {
    r := &req.CreateUserReq{
        UserName: "test_user",
        Password: "123456",
    }
    wrapper, err := whttp.NewPost[resp.CreateUserResp]().
        WithTimeout(timeout).
        WithBaseURL(baseURL + createUserPath).
        WithHeader("Authorization", token).
        WithJsonBody(r).
        Send()
    require.NoError(t, err)
    // 断言...
}
```

### 10.5 断言规范

使用`testify`进行断言，优先使用`require`终止当前用例（如请求发送失败），使用`assert`继续检查其余条件（如多字段校验）。

断言分为两个层次：

1. 响应断言：验证`HTTP`调用是否成功、响应结构体字段是否符合预期。
2. 数据库断言：验证数据是否正确写入或更新。

```go
// 「用户管理需求」- 用例1 - 创建用户成功
func TestCreateUser(t *testing.T) {
    // ... 发送请求

    require.NoError(t, err)
    data := wrapper.GetRespData()
    assert.Equal(t, 0, data.Code)
    assert.Equal(t, "success", data.Message)
    assert.NotEmpty(t, data.Data.UserId)

    // 数据库验证
    userQ := query.User
    user, err := userQ.Where(userQ.UserName.Eq("test_user")).First()
    require.NoError(t, err)
    assert.Equal(t, "test_user", user.UserName)
}
```

### 10.6 测试数据与认证

认证信息：统一在`TestMain`中获取`token`，通过包级变量或环境变量传递给各测试用例。禁止在每个`Test`函数中重复编写登录逻辑。

测试数据准备应遵循以下优先级：首先检查`sql/data/mock/`目录下是否存在满足当前测试用例前置条件的已有`mock`数据，若满足则直接复用，避免重复插入；若已有数据无法满足测试需求，则使用`gorm-gen`的`query`对象插入本次测试所需的专用数据；测试结束后，仅清理本次测试自行插入的数据，严禁删除`sql/data/mock/`目录下的已有假数据。

### 10.7 与后端测试契约的对齐

测试代码必须与后端测试契约逐项对应：

- 测试函数数量与契约用例数量一致。
- 每个`Test`函数覆盖契约中定义的：前置条件、测试输入、预期结果。
- 异常场景和边界条件不得遗漏。
- 测试用例按契约中约定的执行顺序排列。

### 10.8 `AI`生成约束

`AI`在生成测试代码时，必须遵循以下约束：

1. 文件位置：生成的测试文件必须放在`handler/tests/`目录下，命名符合`xxx_test.go`规则。
2. 结构体引用：必须使用`handler/req`和`handler/resp`包中已定义的结构体，不得重新定义请求/响应结构体。
3. `HTTP`调用：必须使用`whttp`库完成接口调用，不得使用标准库`net/http`或其他`HTTP`客户端。
4. 断言库：必须使用`testify`的`assert`和`require`，不得使用其他断言库。
5. 用例对应：每个测试函数必须能在指定的后端测试契约中找到对应的用例编号和名称。
6. 数据库验证：若契约中包含数据库验证要求，必须使用`gorm-gen`的`query`对象进行验证。