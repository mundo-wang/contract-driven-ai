# 编程规范整理

本规范适用于`Qoder`、`Cursor`等`AI`编程助手，作为代码生成与代码审查的统一约束准则。

`AI`在协助开发者完成编码任务时，必须严格遵循本规范中的各项约定。规范中的示例代码仅供参考，实际实现应结合具体业务场景灵活调整，但命名规则、分层结构、错误包装格式等强制性约束必须严格遵守，不得擅自偏离。

## 九、`viper`配置管理与多环境加载规范

### 9.1 目录与文件组织

配置文件相关代码统一放置在项目根目录的`pkg/conf/`目录下，配置文件相关文件按以下规则组织：

| 文件/目录 | 说明 |
|---|---|
| `conf/init.go` | 定义全局配置变量`Config`及初始化函数`InitConfig` |
| `conf/struct.go` | 定义配置结构体`YamlConfig`及其嵌套子结构体，字段统一使用`mapstructure`标签 |
| `conf/config/` | 存放所有`.yaml`格式的环境配置文件 |

完整的目录结构示例如下：

```scss
conf/
├── init.go                    # 全局变量与初始化函数
├── struct.go                  # 配置结构体定义
└── config/                    # 配置文件目录
    ├── config-dev.yaml
    ├── config-test.yaml
    └── config-prod.yaml
```

### 9.2 命名规范

配置结构体统一命名为`YamlConfig`，全局配置变量统一命名为`Config`，类型为`YamlConfig`，初始化函数统一命名为`InitConfig`，返回`error`。

```go
var Config YamlConfig

func InitConfig() error {
    // ...
}
```

`YamlConfig`及其嵌套子结构体的字段必须添加`mapstructure`标签，标签值与配置文件中的字段名保持一致，小写驼峰。

```go
type YamlConfig struct {
    MySQL MySQLConfig `mapstructure:"mysql"`
    Redis RedisConfig `mapstructure:"redis"`
}

type MySQLConfig struct {
    Host     string `mapstructure:"host"`
    Port     int    `mapstructure:"port"`
    UserName string `mapstructure:"userName"`
    Password string `mapstructure:"password"`
    DBName   string `mapstructure:"dbName"`
}
```

环境配置文件统一采用`config-{env}.yaml`的命名格式，其中`{env}`为环境标识，如`dev`、`test`、`prod`。

### 9.3 初始化规范

`InitConfig`函数中必须使用`viper.New()`创建独立的`viper`实例，禁止使用包级全局变量。通过`os.Getenv("env")`获取环境标识，若未设置则默认使用`"dev"`。

统一使用`go:embed`将`conf/config/`目录下的所有配置文件打包进二进制文件，通过嵌入的文件系统读取目标环境配置文件，再调用`viper.Unmarshal`反序列化到`Config`变量中。

```go
//go:embed config/*.yaml
var configsFS embed.FS

func InitConfig() error {
    env := os.Getenv("env")
    if env == "" {
        env = "dev"
    }
    configFile := fmt.Sprintf("config/config-%s.yaml", env)
    data, err := configsFS.ReadFile(configFile)
    if err != nil {
        return fmt.Errorf("InitConfig: %w", err)
    }
    v := viper.New()
    v.SetConfigType("yaml")
    if err := v.ReadConfig(bytes.NewReader(data)); err != nil {
        return fmt.Errorf("InitConfig: %w", err)
    }
    if err := v.Unmarshal(&Config); err != nil {
        return fmt.Errorf("InitConfig: %w", err)
    }
    return nil
}
```

### 9.4 多环境切换

统一通过环境变量切换配置文件。运行程序时，在命令前指定`env`变量即可：

```sh
env=prod ./imchat
```

`Docker`场景下通过`-e`传递环境变量：

```sh
docker run -e env=prod <image-name>
```

### 9.5 手动修改场景的例外

如果业务场景需要在服务器上频繁手动修改配置文件，可选择在`InitConfig`中不使用`embed`打包，直接通过`viper.SetConfigFile`读取外部配置文件。该决策应在项目初始化阶段确定，并在项目文档中明确说明，同一项目内不允许两种方式混用。

### 9.6 禁止事项

禁止在`InitConfig`执行完成前，将`Config`的字段值提前赋值给其他全局变量。由于全局变量的初始化时机早于`InitConfig`的调用时机，提前赋值会导致在配置文件尚未反序列化到结构体之前，目标全局变量已被赋予字段的零值，从而引发数据不一致的问题。