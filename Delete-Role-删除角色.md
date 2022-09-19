# 功能介绍
删除角色，不存在则返回失败

# Method & Url
DELETE  http://localhost:8080/role

# 参数 
| 参数       | 说明  | 位置                    |
|----------|-----|-----------------------|
| roleName| 角色名 | x-www-form-urlencoded |

# 响应示例
## 正常 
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
    "message": "Role does not exist."
}
```