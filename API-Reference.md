api reference

# 基本规则

## API规则

* 采用 RestFul 风格 API
* 使用四种 http 动作方法：GET，POST，PUT，DELETE。PUT不用于创建资源，并且可以局部更新资源
* 对于 POST/PUT，request 使用的格式为：`application/x-www-form-urlencoded`
* response 的格式均为 `application/json`
* 使用 HTTP status code 表示结果是否成功。若成功返回，body中即为内容，不包含其他信息。若错误，则返回 `{"error": "error message"}`。
* api 版本位于 url 之中，当前所有 url 均为 v1 版本，url 应该为：`https://<domain>/<prefix>/v1/<define-in-this-doc>`
* 若 API 提供参数错误，返回 `400 Bad Request`

## Session

* 客户端需要接受 Cookie，交互中会添加 Cookie `session=<session-id>`
* GET 请求中若不含 session 的 Cookie, 将通过 Set-Cookie 设置。其他动作则返回 `401 Unauthorized`

# 用户

## 注册用户

### request

`POST /user/`

|name|location|required|description|
|----|----|----|----|

### response

* OK

```
{
  "user": {
    "token": "1234abcd"
  }
}
```

* 如果当前已有用户登陆 `400 Bad Request.`

### 用户登陆/注销

* request

`PUT /user/auth`

|name|location|required|description|
|----|----|----|----|
|signin|form|yes|字符串，'true' 登陆，'false' 注销|
|token|form|signin='true'时必需|用户 token|

# thread

## thread 列表

### request

`GET /thread/`

|name|location|required|description|
|----|----|----|----|
|tags|query|no|tag列表，以','隔开|
|page_size|query|no|分页大小，默认20|
|page_no|query|no|分页页码，默认0|

### response

* OK
```
{
  "threads": [
    <threads>
  ]
}
```
