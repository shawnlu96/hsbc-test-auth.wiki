# 功能介绍
根据token 列出当前用户属于的所有角色；若token无效则返回错误

# Method & Url
**GET**  http://localhost:8080/user/allRoles
# 参数 

| 参数       | 说明  | 位置                    |
|----------|-----|-----------------------|
| Authorization| token|Headers |

# 响应示例
## 正确 
```json
{
    "code": 0,
    "type": "success",
    "payload": [
        "admin",
        "student",
        "guest"
    ]
}
```
## 异常
```json
{
    "code": 1,
    "type": "error",
    "message": "Unauthorized."
}
```