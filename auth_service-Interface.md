_**说明: 给出部分接口，其余可查看代码**_

1. [用户新建](#用户新建)
2. [用户详情](#用户详情)
3. [用户列表](#用户列表)
4. [用户更新](#用户更新)
5. [用户删除](#用户删除)

### 用户新建

#### 1 功能说明
    
系统设置新建用户

#### 2 调用地址：
```
/user/insert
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

### 用户详情

#### 1 功能说明
    
获取用户详情信息

#### 2 调用地址：
```
/user/getUser
```

#### 3 HTTP请求方式
```
GET
```

#### 4 请求参数说明

1. 请求公共参数

|  参数名    |  是否必须  |  类型   |   描述   |
| :-----:   | :-----:  | :----:  | :----:  |

2. 请求业务参数

|  参数名    |  是否必须  |  类型   |   描述   |
| :-----:   | :-----:  | :----:  | :----:  |
| uuid | 是 | String | 用户uuid |

#### 5 请求示例:
```
/user/getUser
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
| uuid | 是 | String | 用户uuid |
| name | 是 | String | 用户名称 |
| state | 是 | Integer | 是否可用 |
| password | 是 | String | 密码 |
| loginName | 是 | String | 登录名 |
| updateDate | 是 | Date | 更新时间 |
| createDate | 是 | Date | 创建时间 |
| roleList | 是 | list | 所有角色列表 |

roleList格式说明

|  参数名    |  是否必须  |  类型   |   描述   |
| :-----:   | :-----:  | :----:  | :----:  |
| id | 是 | Integer | 角色id |
| name | 是 | String | 角色名称 |
| isSelect | 是 | Integer | 是否是当前用户角色(0否，1是) |

#### 7 响应示例
``` json
{
  "code": 200,
  "data": {
    "createDate": 1505959733000,
    "delFlag": "0",
    "loginName": "gxmtest",
    "name": "test",
    "roleList": [
      {
        "enname": "admin",
        "id": 1,
        "isSelect": 0,
        "name": "系统管理员"
      },
      {
        "enname": "operator",
        "id": 2,
        "isSelect": 0,
        "name": "运营"
      },
      {
        "enname": "hr",
        "id": 3,
        "isSelect": 1,
        "name": "人力"
      }
    ],
    "state": 1,
    "updateDate": 1505959733000,
    "uuid": "f74b42c850a14dac8c149f2fe0000000"
  },
  "msg": "成功",
  "successful": true
}
```
---

### 用户列表

#### 1 功能说明
    
获取用户列表信息

#### 2 调用地址：
```
/user/getList
```

#### 3 HTTP请求方式
```
GET
```

#### 4 请求参数说明

1. 请求公共参数

|  参数名    |  是否必须  |  类型   |   描述   |
| :-----:   | :-----:  | :----:  | :----:  |

2. 请求业务参数

|  参数名    |  是否必须  |  类型   |   描述   |
| :-----:   | :-----:  | :----:  | :----:  |
| loginName | 否 | String | 登录名 |
| name | 否 | String | 姓名 |
| state | 否 | Integer | 允许登录(0不可，1可) |
| pageNo | 否 | Integer | 页号 |
| pageSize | 否 | Integer | 每页数量 |

#### 5 请求示例:
```
/user/getList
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
| count | 是 | Integer | 用户总数 |
| userList | 是 | list | 用户列表 |

userList格式说明

|  参数名    |  是否必须  |  类型   |   描述   |
| :-----:   | :-----:  | :----:  | :----:  |
| uuid | 是 | String | 用户uuid |
| name | 是 | String | 用户名称 |
| state | 是 | Integer | 是否可用(0不可，1可) |
| loginName | 是 | String | 登录名 |
| updateDate | 是 | Date | 更新时间 |
| createDate | 是 | Date | 创建时间 |
| roleList | 是 | list | 用户对应角色list |

roleList格式说明

|  参数名    |  是否必须  |  类型   |   描述   |
| :-----:   | :-----:  | :----:  | :----:  |
| name | 是 | String | 角色名称 |
| roleId | 是 | Integer | 角色id |
| userUuid | 是 | String | 对应用户uuid |

#### 7 响应示例
``` json
{
  "code": 200,
  "data": {
    "userList": [
      {
        "createDate": 1505959733000,
        "delFlag": "0",
        "loginName": "gxmtest",
        "name": "test",
        "roleList": [
          {
            "name": "运营",
            "roleId": 2,
            "userUuid": "e170921d5e4f4d52bde5ffdb6ef08d33"
          },
          {
            "name": "人力",
            "roleId": 3,
            "userUuid": "e170921d5e4f4d52bde5ffdb6ef08d33"
          }
        ],
        "state": 1,
        "updateDate": 1505959733000,
        "uuid": "e170921d5e4f4d52bde5ffdb6ef08d33"
      }
    ],
    "count": 1
  },
  "msg": "成功",
  "successful": true
}
```
---

### 用户更新

#### 1 功能说明
    
系统设置修改用户

#### 2 调用地址：
```
/user/update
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
| uuid | 是 | String | 用户uuid |
| loginName | 否 | String | 登录名 |
| password | 否 | String | 密码 |
| name | 否 | String | 姓名 |
| no | 否 | String | 工号 |
| email | 否 | String | 邮箱 |
| phone | 否 | String | 电话 |
| mobile | 否 | String | 手机 |
| state | 否 | Integer | 是否可用(0否，1可) |
| roleIds | 否 | Integer | 多个角色id(1$$2$$3) |
| remarks | 否 | String | 备注 |


#### 5 请求示例:
```
/user/update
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
    "data": ""
}
```
---

### 用户删除

#### 1 功能说明
    
删除用户

#### 2 调用地址：
```
/user/delete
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
| uuid | 是 | String | 用户uuid |

#### 5 请求示例:
```
/user/delete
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
    "data": ""
}
```
---