# 功能介绍
创建新角色，若存在则返回异常

# Method & Url
POST  http://localhost:8080/role

# 参数 
| 参数       | 说明  | 位置                    |
|----------|-----|-----------------------|
| roleName | 角色名 | x-www-form-urlencoded |


# 响应示例
## 正确 
```json
{
    "code": 0,
    "type": "success",
    "payload": "OK"
}
```
## 异常
```json
{
    "code": 1,
    "type": "error",
    "message": "Role already exists."
}
```