### 应用初始化session
应用通过该接口进行初始化设置，初始化完成后应用相关信息被保存到当前session。

* 服务:DeveloperService

* 接口名:initSession

* header字段
<table>
  <thead>
    <tr>
      <td>名称</td>
      <td>类型</td>
      <td>必填</td>
      <td>限制</td>
      <td>描述</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>sign</td>
      <td>string</td>
      <td>是</td>
      <td>无</td>
      <td>对请求body进行protobuf序列化后签名</td>
    </tr>
  </tbody>
</table>

* 请求字段

<table>
  <thead>
    <tr>
      <td>名称</td>
      <td>类型</td>
      <td>必填</td>
      <td>限制</td>
      <td>描述</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>access_key</td>
      <td>string</td>
      <td>是</td>
      <td>length >=1 length <=64</td>
      <td>应用的访问token，代表唯一</td>
    </tr>
  </tbody>
</table>

* 请求示例

```javascript
{
  "access_key": "string"
}
```

* 应答

<table>
  <thead>
    <tr>
      <td>名称</td>
      <td>类型</td>
      <td>必填</td>
      <td>限制</td>
      <td>描述</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>app_id</td>
      <td>string</td>
      <td>是</td>
      <td>length >=1 length <=64</td>
      <td>应用唯一id</td>
    </tr>
    <tr>
      <td>developer_id</td>
      <td>string</td>
      <td>是</td>
      <td>length >=1 length <=64</td>
      <td>开发者唯一id</td>
    </tr>
    <tr>
      <td>secret_key</td>
      <td>string</td>
      <td>是</td>
      <td>length >=1 length <=255</td>
      <td>对称加密用的密钥，需要使用非对称私钥进行解密后使用。</td>
    </tr>
    <tr>
      <td>secret_key</td>
      <td>string</td>
      <td>是</td>
      <td>length >=1 length <=255</td>
      <td>对称加密用的密钥，需要使用非对称私钥进行解密后使用。</td>
    </tr>
    <tr>
      <td>session_id</td>
      <td>string</td>
      <td>是</td>
      <td>length >=1 length <=64</td>
      <td>session唯一id</td>
    </tr>
  </tbody>
</table>

* 应答示例

```javascript
{
  "app_id": "string",
  "developer_id": "string",
  "secret_key": "string",
  "session_id": "string"
}
```
