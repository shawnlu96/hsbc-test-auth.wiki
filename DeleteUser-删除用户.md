# 功能介绍
删除用户，不存在则返回失败

# Method & Url
DELETE  http://localhost:8080/user

# 参数 
| 参数       | 说明  | 位置                    |
|----------|-----|-----------------------|
| username | 用户名 | x-www-form-urlencoded |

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
    "message": "User does not exist."
}
```