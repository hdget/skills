---
name: hd-app
description: hd应用开发规范 - 代码风格、环境配置、库使用、API设计
version: 1.0.0
---

## 代码风格

- 变量命名：camelCase (`userId`, `createdAt`)
- 注释语言：中文
- 错误处理：显式处理，不使用 panic
- Repository 返回值命名：`mXXX`（如 `mLead`, `mCustomer`, `mContact`）

## 环境配置

### Go 代理
```bash
export GOPROXY=https://goproxy.cn,direct
```

### Proto 文件

**关键标识**：目录含 `.HD_PROTO_REPO` = 源 proto 目录

| 目录 | 权限 |
|------|------|
| 源 proto 目录（含 `.HD_PROTO_REPO`） | ✅ 可修改 |
| `autogen/` | ❌ 禁止修改 |

**修改流程**：编辑源 proto → `hd gen pb` → autogen 自动更新

### Python
```bash
uv pip install <package>    # ✅
uv run python main.py       # ✅
pip install                 # ❌
python main.py              # ❌
```

### 数据库

| 事项 | 规则 |
|------|------|
| sqlc ANY | 必须显式指定参数名：`ANY(sqlc.arg('user_ids')::int8[])` |
| schema 修改后 | sqlboiler: `sqlboiler psql`；sqlc: `sqlc generate -f assets/sqlc.yml` |
| 代码检查 | `golangci-lint run` 无错误警告才可继续 |

## 库使用优先级

| 顺序 | 库 | 用途 |
|------|-----|------|
| 1 | `github.com/hdget/utils` | 首先检查，有则使用 |
| 2 | `github.com/spf13/cast` | 类型转换 |
| 3 | `github.com/elliotchance/pie/v2` | slice/map（标准库无法实现时） |

## Proto 定义

### XXXObject 必须字段
```protobuf
message XXXObject {
  int64 id = 1;      // 主键
  int64 created = 2; // created_at unix 时间戳
  int64 updated = 3; // updated_at unix 时间戳
  int32 version = 4; // 版本号
}
```

## Controller API

优先复用 `github.com/hdget/sdk/common/types`：

| 接口 | 请求 | 响应 |
|------|------|------|
| 查询 | `types.QueryObjectRequest` | `types.QueryObjectResponse[T]` |
| 创建 | `pb.XXXObject` | `pb.XXXObject` |
| 编辑 | `pb.XXXObject` | `pb.XXXObject` |
| 删除 | `types.OperateObjectRequest[T]` | 空 |

## Service 层

**命名**：`XXXService`（操作的模型 + Service）

**接口复用**：优先使用 `types.ServiceOperation[K, T]` 等泛型接口

```go
type XXXService interface {
    types.ServiceOperation[int64, *pb.XXXObject]  // 完整 CRUD
}
```

## Repository 三层架构

```
internal/repository/
├── database/    # 纯 DB 操作（支持事务）
├── cache/       # 纯缓存存取
└── *.go         # 接口定义 + 编排
```

| 层 | 职责 | 禁止 |
|---|------|------|
| database | `getDb(ctx)` 纯 DB 操作 | 调用缓存、业务逻辑 |
| cache | Get/Set/Delete | 调用数据库、业务逻辑 |
| repository | 组合 database + cache | 直接写 SQL |

### 核心规则

1. **单例**：`sync.OnceValue` 确保全局唯一
2. **tid 隐藏**：接口不含 tid，从 `bizctx.GetTid(ctx)` 获取
3. **透传优先**：无缓存需求直接透传
4. **错误包装**：`errors.Wrap(err, "context")`

### database 模板
```go
var getDbQueries = sync.OnceValue(func() *db.Queries {
    return db.New(sdk.Db().Default())
})

func getDb(ctx context.Context) *db.Queries {
    if tx, ok := ctx.Value(provider.TxCtxKey{}).(*sql.Tx); ok {
        return db.New(tx)
    }
    return getDbQueries()
}
```

### Cache-Aside 模式
```go
func (r *impl) GetX(ctx context.Context, key string) (int64, error) {
    if v, ok := r.cache.Get(key); ok { return v, nil }
    v, err := r.dbRepo.GetX(ctx, key)
    if err != nil { return 0, err }
    r.cache.Set(key, v)
    return v, nil
}
```

### 何时缓存

| 场景 | 缓存 |
|------|------|
| 高频读取、低频写入 | ✅ |
| 实时性要求高 | ❌ |
| 创建/删除 | ❌ |

### sqlutil 工具

`import sqlutil "github.com/hdget/utils/sql"`

| 函数 | 场景 |
|------|------|
| `GetNull*(filters, key)` | List/Count 过滤参数 |
| `ToNull*(value)` | Create/Edit 可选字段 |

```go
// 过滤参数
Status: sqlutil.GetNullInt32(filters, "status")
// 可选字段
Name:   sqlutil.ToNullString(item.Name)
Status: sqlutil.ToNullInt32(int32(item.Status))  // 枚举需强转
```

**枚举注意**：必须 `int32()` 强转

## 数据库设计

### tid 租户隔离

| tid | 含义 |
|-----|------|
| `0` | 系统级数据，全局共享 |
| `!= 0` | 租户数据 |

**唯一键必须包含 tid**：`UNIQUE ("tid", "code")`

### SQL 查询模式

| 类型 | 条件 |
|------|------|
| 系统级 | `WHERE tid = 0` |
| 租户级 | `WHERE tid = $1` |
| 混合 | `WHERE tid = 0 OR tid = $1` |

### 简化原则

```go
// ❌ 冗余
tid := bizctx.GetTid(ctx)
param := &db.Params{Tid: tid}

// ✅ 内联
param := &db.Params{Tid: bizctx.GetTid(ctx)}
```

## 检查清单

修改完成后：
- [ ] 注释中文、命名 camelCase
- [ ] Proto 修改位置正确（含 `.HD_PROTO_REPO`）
- [ ] Python 用 `uv`
- [ ] Controller/Service 复用通用类型
- [ ] `golangci-lint run` 通过

新增 Controller：
- [ ] `@hd.auth` 注解正确
- [ ] `@hd.route` 的 methods/is_public 正确