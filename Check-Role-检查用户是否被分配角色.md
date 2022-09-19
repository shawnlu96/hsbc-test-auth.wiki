# 功能介绍
根据token判断当前用户是否为某角色；token失效或角色不存在返回错误

# Method & Url
**GET**  http://localhost:8080/user/role
# 参数 

| 参数       | 说明  | 位置                    |
|----------|-----|-----------------------|
| Authorization| token|Headers |
| roleName| 角色名  | Query Params |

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
    "message": "Unauthorized."
}
```