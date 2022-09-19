# 功能介绍
创建新用户，若用户存在则返回错误

# Method & Url
POST  http://localhost:8080/user

# 参数 
| 参数       | 说明  | 位置                    |
|----------|-----|-----------------------|
| username | 用户名 | x-www-form-urlencoded |
| password | 密码  | x-www-form-urlencoded |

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
    "message": "User already exists."
}
```