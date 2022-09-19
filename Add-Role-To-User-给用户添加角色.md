# 功能介绍
给指定用户添加角色，若用户或角色不存在则返回异常，若该用户已被分配此角色则维持不变。

# Method & Url
**PUT**   http://localhost:8080/user/role

# 参数 
| 参数       | 说明  | 位置                    |
|----------|-----|-----------------------|
| username | 用户名 | x-www-form-urlencoded |
| roleName | 角色名 | x-www-form-urlencoded |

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