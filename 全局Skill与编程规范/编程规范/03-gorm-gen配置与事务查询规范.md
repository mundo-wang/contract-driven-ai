# 编程规范整理

本规范适用于`Qoder`、`Cursor`等`AI`编程助手，作为代码生成与代码审查的统一约束准则。

`AI`在协助开发者完成编码任务时，必须严格遵循本规范中的各项约定。规范中的示例代码仅供参考，实际实现应结合具体业务场景灵活调整，但命名规则、分层结构、错误包装格式等强制性约束必须严格遵守，不得擅自偏离。

## 三、`gorm-gen`配置与事务查询规范

### 3.1 版本要求

推荐的兼容版本组合如下（优先使用）：

| 库 | 版本 |
|---|---|
| `gorm.io/driver/mysql` | `v1.5.7` |
| `gorm.io/gen` | `v0.3.26` |
| `gorm.io/gorm` | `v1.26.0` |
| `gorm.io/plugin/dbresolver` | `v1.6.0` |

或以下组合（备用）：

| 库 | 版本 |
|---|---|
| `gorm.io/driver/mysql` | `v1.5.6` |
| `gorm.io/gen` | `v0.3.27` |
| `gorm.io/gorm` | `v1.25.11` |
| `gorm.io/plugin/dbresolver` | `v1.5.0` |

### 3.2 数据库连接对象

数据库连接对象统一在`pkg/db/config.go`文件中创建，并对外提供`GetDB()`函数，示例代码如下：

```go
func GetDB() *gorm.DB {
    userName := conf.Config.MySQL.UserName
    password := conf.Config.MySQL.Password
    ip := conf.Config.MySQL.IP
    port := conf.Config.MySQL.Port
    dbName := conf.Config.MySQL.DBName
    dsnFmt := "%v:%v@tcp(%v:%v)/%v?charset=utf8mb4&parseTime=True&loc=Local"
    dsn := fmt.Sprintf(dsnFmt, userName, password, ip, port, dbName)
    db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{
        Logger:                                   logger.Default.LogMode(logger.Info),
        NamingStrategy:                           schema.NamingStrategy{SingularTable: true},
        DisableForeignKeyConstraintWhenMigrating: true,
    })
    if err != nil {
        wlog.Msg("failed to init db").Err(err).LevelFatal()
    }
    return db
}
```

后续新增的配置文件、`Redis`连接等相关内容，统一放置在`pkg/`目录下。

### 3.3 生成器配置

生成器代码统一放在`cmd/ormgen/main.go`文件中，在主函数中完成配置初始化、`Generator`实例创建及代码生成任务的执行。

生成器的`OutPath`指定查询代码输出到`dao/query`目录，`ModelPkgPath`指定实体类输出到`dao/model`目录。使用`g.ApplyBasic`生成基础增删改查代码。推荐优先使用`GenerateAllTable`方法，一步到位为数据库中所有表生成实体类。该方法返回一个切片，需使用`...`打散后传给`ApplyBasic`方法：

```go
g := gen.NewGenerator(gen.Config{
    OutPath:      "dao/query",
    ModelPkgPath: "dao/model",
    Mode:         gen.WithoutContext | gen.WithDefaultQuery | gen.WithQueryInterface,
})
g.UseDB(db.GetDB())
g.ApplyBasic(
    g.GenerateAllTable()...
)
g.Execute()
```

如果只想生成部分表而非全部，可使用`GenerateModel`逐个指定表名：

```go
g.ApplyBasic(
    g.GenerateModel("user"),
    g.GenerateModel("product"),
    g.GenerateModel("order"),
)
```

对于`MySQL`的`DATETIME`类型，需在`g.ApplyBasic`前自定义类型映射规则。当字段允许为`NULL`且默认值为空时，应映射为`*time.Time`，避免插入时间零值导致`MySQL`报错。

```go
customTypeMap := map[string]func(columnType gorm.ColumnType) (dataType string){
    "datetime": func(columnType gorm.ColumnType) string {
        if columnType.Name() == "deleted_at" {
            return "gorm.DeletedAt"
        }
        nullable, _ := columnType.Nullable()
        defaultValue, _ := columnType.DefaultValue()
        if nullable && defaultValue == "" {
            return "*time.Time"
        }
        return "time.Time"
    },
}
g.WithDataTypeMap(customTypeMap)
```

### 3.4 初始化与命名

在项目入口`cmd/server/main.go`的`main`函数中调用`query.SetDefault(db.GetDB())`完成全局查询对象初始化。表操作对象命名采用「表名+`Q`」的形式，如`userQ`；事务内操作对象命名采用「表名+`TX`」的形式，如`userTX`。

```go
userQ := query.User
user, err := userQ.Where(userQ.Name.Eq("Bob")).First()
if err != nil {
    return err
}
```

### 3.5 事务规范

优先使用`query.Q.Transaction`方法处理事务，在内部函数中返回`error`即可自动回滚，避免手动调用`Rollback`导致的遗漏风险。事务内应使用`tx`创建的操作对象替代全局`query`对象。

```go
err := query.Q.Transaction(func(tx *query.Query) error {
    userTX := tx.User
    // 事务操作
    return nil
})
if err != nil {
    return err
}
```

### 3.6 查询规范

分页查询必须伴随排序操作，以确保结果顺序稳定可预测。多字段可选筛选时，建议使用条件切片方式构建`Where`条件。

```go
conds := make([]gen.Condition, 0)
if name != "" {
    conds = append(conds, userQ.Name.Eq(name))
}
if email != "" {
    conds = append(conds, userQ.Email.Eq(email))
}
users, err := userQ.Where(conds...).Find()
if err != nil {
    return err
}
```

关于多表`Join`：同一个业务聚合（即同一个`Service`）内，允许对关联密切的多张表使用`Join`进行查询，但仅限于该`Service`职责范围内的表，同时需确保关联字段已建立索引。`Facade`层禁止直接操作`DAO`，跨聚合的数据关联应由`Facade`协调多个`Service`分别查询，并在应用层对查询结果进行二次聚合。

从后续分库分表的扩展性考虑，同一聚合内的表通常会被划分到同一个分片，因此聚合内的`Join`不受影响；而跨聚合的`Join`一旦涉及分布在不同数据库中的表，就无法直接使用，需要通过应用层聚合查询结果实现数据关联。