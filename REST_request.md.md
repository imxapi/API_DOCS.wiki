# **REST_request**

>
请求说明
>

- 1.访问地址

行情和交易:`https://api.imx.com/`

- 2.头部信息

| 请求方式	| 头部信息|
| -------- | -------- |
| GET  |  `Content-Type:application/x-www-form-urlencoded`    |
| POST |  `Content-Type:application/json`   |
| PATCH |  `Content-Type:application/json`   |
| PUT |  `Content-Type:application/json`   |
- 3.所有请求参数请按照 API 说明进行参数封装.
- 4.将封装好参数的 API 请求通过 `POST` 或 `GET` 或 `PUT` 或 `PATCH` 的方式提交到服务器.
- 5.`https://imx.com` 处理请求，并返回相应的 `JSON` 格式结果.
- 6.请使用 `https` 请求.
- 7.支持所有交易中的交易对，上新币保持与网站`https://imx.com`同步.