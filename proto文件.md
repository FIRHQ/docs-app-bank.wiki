SDK > proto文件

***

### proto文件

| 文件名 | 接口 | 描述 |
| ---- | ---- | ---- |
| [developer.proto](https://github.com/FIRHQ/akey-app-bank-examples/blob/master/proto/developer.proto) | initSession | 初始化session，获取app基础信息 |
| | getBalance | 获取账户余额 |
| | sendTxFromBank | 发送银行对个人的转账交易 |
| | createBank | 开通银行 |
| | createBankAddress | 银行开通主网地址 |
| | createBankCurrency | 银行开通资金池 |
| [user.proto](https://github.com/FIRHQ/akey-app-bank-examples/blob/master/proto/user.proto) | signInAppUser | 登记app用户 |
| | createTx | 创建用户间转账交易 |
| | sendTx | 发送用户间转账交易 |
| | getBalance | 获取用户资金池余额 |
| | createUserAddress | 开通个人主网地址 |
| [tsv.proto](https://github.com/FIRHQ/akey-app-bank-examples/blob/master/proto/tsv.proto) | getProvider | 获取服务商详情 |
| | generateKey | 为用户生成绑定密钥 |
| | bindKey | 绑定用户 |
| | verifyCode | 确认两步验证验证码 |