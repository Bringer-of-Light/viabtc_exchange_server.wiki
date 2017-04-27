## 接口约定

接口使用基于Websocket协议的[JSON RPC](http://json-rpc.org/wiki/specification) 方案.

**Request**
* method: 方法，String
* params: 参数，Array
* id: Request id, Integer

**Response**
* result: Json 对象，null 表示失败
* error: Json 对象，null 表示成功，非 null 表示失败
1. code: error code
2. message: error message
* id: Request id, Integer

**Notify**
* method: 方法，String
* params: 参数，Array
* id: Null

通用 error code:
* 1: invalid argument
* 2: internal error
* 3: service unavailable
* 4: method not found
* 5: service timeout
* 6: require authentication

## 系统接口

**系统时间**
* method: `server.time`
* params: 无
* result: 时间戳，Integer
* example: `{"error": null, "result": 1493285895, "id": 1000}`

**身份认证**
* method: `server.auth`
* params:
1. token: 认证信息

## 行情接口

**行情查询**
* method: `kline.query`

**行情订阅**
* method: `kline.subscribe`

**行情推送**
* method: `kline.update`

## 深度接口

**深度查询**
* method: `depth.query`

**深度订阅**
* method: `depth.subscribe`

**深度推送**
* method: `depth.update`

## 订单接口 （连接需认证）

**下限价单**
* method: `order.put_limit`

**下市价单**
* method: `order_put_market`

**订单查询**
* method: `order.query`

**订单订阅**
* method: `order.subscribe`

**订单推送**
* method: `order.update`

## 资产接口 （连接需认证）

**资产查询**
* method: `asset.query`

**资产订阅**
* method: `asset.subscribe`

**资产推送**
* method: `asset.update`
