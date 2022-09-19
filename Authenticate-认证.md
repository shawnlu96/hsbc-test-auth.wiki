# 功能介绍
验证用户提交的用户名和密码，如果正确则返回一个2小时可用的token，若不正确则返回错误
# Method & Url
**GET**  http://localhost:8080/user/auth

# 参数 
| 参数       | 说明  | 位置                    |
|----------|-----|-----------------------|
| username | 用户名 | Query Params |
| password | 密码  | Query Params |

# 响应示例
## 正确 
```json
{
    "code": 0,
    "type": "success",
    "payload": {
        "access_token": "e3NoYXduMDE6MTY2MzYyOTMyMTgyOX0=.1f61f3a4369187010942aa0410ad21db121effc14a6ddbc8ad17261493a1a702",
        "expire_at": 1663629321829
    }
}
```
## 异常
```json
{
    "code": 1,
    "type": "error",
    "message": "Invalid username or password."
}
```