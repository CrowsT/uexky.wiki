api reference

# 基本规则

## API规则

* 采用 RestFul 风格 API
* 使用四种 http 动作方法：GET，POST，PUT，DELETE。
PUT不用于创建资源，并且可以局部更新资源
* 对于 POST/PUT，request 使用的格式为：`application/x-www-form-urlencoded`,
如果对应字段是数组，用 `,` 隔开
* response 的格式均为 `application/json`
* 使用 HTTP status code 表示结果是否成功。若成功返回，body中即为内容，
不包含其他信息。若错误，则返回 `{"error": "error message"}`。
* api 版本位于 url 之中，当前所有 url 均为 v1 版本，url 应该为：
`https://<domain>/<prefix>/v1/<define-in-this-doc>`
* 若 API 提供参数错误，返回 `400 Bad Request`

## 身份验证

* api 均为无状态 api，用户身份由客户端管理。
* 部分 api 调用时需表明用户身份，客户端应当在请求里添加 Header:
 `User-Token: <user token>`, 否则将返回错误 `401 Unauthorized`
* 部分 api 需要相应权限，如果用户不满足条件，将返回错误 `403 Forbidden`

# 用户

用户身份由客户端管理，服务端不储存任何状态信息，用户身份完全由请求头 `User-Token`
表征。因此，没有登入和注销的API，而且也可以客户端管理多个用户。

## 注册新用户

客户端必须在本地保存收到的token, 并提供界面供用户查看

### request

* Auth: Public
* `POST /user/`

|name|location|required|description|
|----|----|----|----|

### response

* OK

```json
{
  "user": {
    "token": "1234abcd"
  }
}
```

* 如果当前已有用户登陆 `400 Bad Request.`

## 验证token是否存在

### request

* Auth: User
* `GET /user/0/`

|name|location|required|description|
|----|----|----|----|

### response

* OK

```json
{
  "user": {
    "token": "<user-token>"
  }
}
```

* 如果没有此用户: `404 Not Found`

# Thread

Thread 数据结构：

```json
{
  "id": ":string, required",
  "anonymous": ":bool, required, 是否匿名",
  "author": ":string, required, 发帖用户名",
  "content": ":string/markdown, required",
  "created_at": ":string/datetime, required",
  "main_tag": ":string, required",
  "sub_tags": ":[]string, option",
  "title": ":string, option",
  "replies": "[]Post, option",
}
```

POST 数据结构

```json
{
  "id": ":string, required",
  "thread_id": ":string, required",
  "anonymous": ":bool, required, 是否匿名",
  "author": ":string, required, 发帖用户名",
  "content": ":string/markdown, required",
  "created_at": ":string/datetime, required",
  "refers": ":string[], option, 引用的 POST id",
}
```

## thread 列表

### request

* Auth: Public
* `GET /thread/`

|name|location|required|description|
|----|----|----|----|
|tags|query|no|tag列表，以','隔开|
|page_size|query|no|分页大小，默认20|
|page_no|query|no|分页页码，默认0|
|reply_count|query|no|每个Thread显示回复的数量，默认5|

### response

* OK, 根据请求条件，threads 可能为空

```json
{
  "threads": ":[]Threads, option",
  "page_size": ":int, required",
  "page_no": ":int, required"
}
```

## 用户订阅 thread 列表

### request

* Auth: User
* `GET /thread/subscription/`

|name|location|required|description|
|----|----|----|----|
|page_size|query|no|分页大小，默认20|
|page_no|query|no|分页页码，默认0|
|reply_count|query|no|每个Thread显示回复的数量，默认5|

### response

* OK, 根据请求条件，threads 可能为空

```json
{
  "threads": ":[]Threads, option",
  "page_size": ":int, required",
  "page_no": ":int, required"
}
```

## thread 详细

### request

* Auth: Public
* `GET /thread/<thread id>/`

|name|location|required|description|
|----|----|----|----|
|page_size|query|no|分页大小，默认20|
|page_no|query|no|分页页码，默认0|

### response

* OK

```json
{
  "thread": ":Thread, required",
  "page_size": ":int, required",
  "page_no": ":int, required"
}
```

## 发表Thread

### request

* Auth: User
* `POST /thread/`
* 没有 id 和 replies 字段，剩余参数与 Thread 数据结构要求相同

### response

* OK: `{"thread": ":Thread, required"}`
* 用户被封禁：`403 Forbidden`
