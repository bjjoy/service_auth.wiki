### 新建用户接口

#### 1 功能说明
    
系统设置新建用户

#### 2 调用地址：
```
/api/users/insert
```

#### 3 HTTP请求方式
```
POST
```

#### 4 请求参数说明

1. 请求公共参数

|  参数名    |  是否必须  |  类型   |   描述   |
| :-----:   | :-----:  | :----:  | :----:  |

2. 请求业务参数

|  参数名    |  是否必须  |  类型   |   描述   |
| :-----:   | :-----:  | :----:  | :----:  |
| loginName | 是 | String | 登录名 |
| password | 是 | String | 密码 |
| name | 是 | String | 姓名 |
| no | 否 | String | 工号 |
| email | 否 | String | 邮箱 |
| phone | 否 | String | 电话 |
| mobile | 否 | String | 手机 |
| state | 否 | Integer | 是否可用(0否，1可) |
| roleIds | 否 | Integer | 多个角色id(1$$2$$3) |
| remarks | 否 | String | 备注 |

#### 5 请求示例:
```
/user/insert
```
#### 6 响应数据说明
1. 格式: `json`
2. 返回: 

```
code：200表示调用成功，其余失败
msg：调用说明，出错时的错误信息
data：返回数据
```
data格式说明

|  参数名    |  是否必须  |  类型   |   描述   |
| :-----:   | :-----:  | :----:  | :----:  |

#### 7 响应示例
``` json
{
    "code": 200,
    "msg": "成功",
    "traceID": "",
    "data": "e170921d5e4f4d52bde5ffdb6ef08d33"
}
```
---