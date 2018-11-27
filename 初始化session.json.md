接口详情json版 > 应用初始化session

***

### 应用初始化session
应用通过该接口进行初始化设置，初始化完成后应用相关信息被保存到当前session。

* 服务: 应用初始化session

* 接口名: https://open-gateway.akeywallet.com/v1/developer/init_session

* 请求方式: POST

* header字段

| 名称 | 类型 | 必填 | 限制 | 描述 |
| ---- | ---- | ---- | ---- | ---- |
| Grpc-Metadata-sign | string | 是 | 无 | 对请求body进行protobuf序列化后签名 |

* 请求字段

| 名称 | 类型 | 必填 | 限制 | 描述 |
| ---- | ---- | ---- | ---- | ---- |
| access_key | string | yes | length >=1 length <=64 | 应用的访问token，代表唯一 |
| crypto_type | string | yes | RSA, CURVE | 加密类型 |


* 请求示例

```javascript
{
  "access_key": "string",
  "crypto_type": "string"
}
```

* 应答

| 名称 | 类型 | 必填 | 限制 | 描述 |
| ---- | ---- | ---- | ---- | ---- |
| app_id | string | yes | length >=1 length <=64 | 应用唯一id |
| developer_id | string | yes | length >=1 length <=64 | 开发者唯一id |
| secret_key | string | yes | length >=1 length <=255 | 对称加密用的密钥，需要使用非对称私钥进行解密后使用。 |
| session_id | string | yes | length >=1 length <=64 | session唯一id |
| crypto_type | string | yes | RSA, CURVE | 加密类型 |

* 应答示例

```javascript
{
  "app_id": "string",
  "developer_id": "string",
  "secret_key": "string",
  "session_id": "string",
  "crypto_type": "string"
}
```
