- **账号**： 
- [创建账号](#创建账号)  
- [更新账号](#更新账号)  
- [更新私钥](#更新私钥)  
- **资产**： 
- [创建资产](#创建资产)  
- [增发资产](#增发资产)  
- [更改owner](#更改owner)  
- [更新资产](#更新资产)  
- [销毁资产](#销毁资产)  
- **转账**： 
- [转账](#转账)  
- **dpos**： 
- [注册候选者](#注册候选者)  
- [更新候选者](#更新候选者)  
- [注销候选者](#注销候选者)  
- [投票](#投票)  
- [投票者更改投票](#投票者更改投票)  
- [候选者取消投票](#候选者取消投票)  
- [投票者取消投票](#投票者取消投票)  
- [将候选者加入黑名单](#将候选者加入黑名单)  
- [退出系统接管](#退出系统接管)  
- **合约**： 
- [部署合约](#部署合约)  
- [合约方法调用](#合约方法调用)  


## 模块：账号  
功能：  
#### 创建账号  
payload：
```
type AccountAction struct {
 AccountName common.Name   `json:"accountName,omitempty"`  //必填项 账户名首字符为字母开头a-z0-9.  8-16位/二级名称8位
 Founder     common.Name   `json:"founder,omitempty"` //可填空 填空默认为账号本身
 PublicKey   common.PubKey `json:"publicKey,omitempty"` //账号公钥 填空为废账号
}
```

action：
```
AType:    actionType,  //必填项 CreateAccount 256 
  Nonce:    nonce,  //必填项
  AssetID:  assetID, //必填项 转账资产ID
  From:     from,  //必填项
  To:       to,   //必填项，必为系统账号fractal.account
  GasLimit: gasLimit,  //必填项 
  Amount:   new(big.Int), //转账时>0 不转账=0
  Payload:  payload,  //必填项
  Remark:   remark,   // 备注信息
```

功能：  
#### 更新账号  
payload：
```
type AccountAction struct {
 AccountName common.Name   `json:"accountName,omitempty"` //无效字段 可为空
 Founder     common.Name   `json:"founder,omitempty"` //必填项 可为空 为空默认为账号本身
 ChargeRatio uint64        `json:"chargeRatio,omitempty"` //暂无实际意义
 PublicKey   common.PubKey `json:"publicKey,omitempty"` //此处无效字段
}
```

action：
```
AType:    actionType, //必填项 UpdateAccount 257
  Nonce:    nonce, //必填项
  AssetID:  assetID, //必填项 有效资产ID
  From:     from, //必填项 更新账号本身
  To:       to,   //必填项，必为系统账号fractal.account
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int), //必填项 0
  Payload:  payload,
  Remark:   remark,   // 备注信息
```

功能：  
#### 更新私钥  
payload：
```

type AuthorAction struct {
 ActionType AuthorActionType //必填项 0添加 1更新 2删除
 Author     *common.Author //必填项
}     
type AccountAuthorAction struct {
 Threshold             uint64          `json:"threshold,omitempty"`
 UpdateAuthorThreshold uint64          `json:"updateAuthorThreshold,omitempty"`
 AuthorActions         []*AuthorAction `json:"authorActions,omitempty"`
}
```

action：
```
AType:    actionType, //必填项 UpdateAccountAuthor 259
  Nonce:    nonce, //必填项
  AssetID:  assetID, //必填项 有效资产ID
  From:     from, //必填项 更新账号本身
  To:       to, //必填项，必为系统账号fractal.account
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int), //必填项 0
  Payload:  payload,
  Remark:   remark,   // 备注信息
```



## 模块：资产  
功能：  
#### 创建资产  
payload：
```
type AssetObject struct {
 AssetId    uint64      `json:"assetId"`  //此处无效字段
 Number     uint64      `json:"Number"` //此处无效字段 创建资产所在块
 AssetName  string      `json:"assetName,omitempty"` //必填项 a-z0-9.  2-16位/二级名称8位
 Symbol     string      `json:"symbol,omitempty"`//必填项 a-z0-9  2-16位 可重复
 Amount     *big.Int    `json:"amount"` //必填项 可为0
 Decimals   uint64      `json:"decimals"` //必填项 
 Founder    common.Name `json:"founder,omitempty"` //必填项 可为空 为空默认为from
 Owner      common.Name `json:"owner,omitempty"` //必填项 不可为空 有效账号
 AddIssue   *big.Int    `json:"addIssue"`  //此处无效字段
 UpperLimit *big.Int    `json:"upperLimit"` //必填项  0为不设上限
}
```

action：
```
AType:    actionType, // 必填项 IssueAsset 513
  Nonce:    nonce, //必填项
  AssetID:  assetID, //必填项 有效资产ID
  From:     from, //必填项
  To:       to, //必填项，必为系统账号fractal.asset
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int), //必填项 0
  Payload:  payload,
  Remark:   remark,   // 备注信息
```

功能：  
#### 增发资产  
payload：
```
type IncAsset struct {
 AssetId uint64      `json:"assetId,omitempty"` //必填项 增发资产ID
 Amount  *big.Int    `json:"amount,omitempty"`  //增发数量 不可为0
 To      common.Name `json:"account,omitempty"` //增发账号
}
```

action：
```
AType:    actionType, //必填项 IncreaseAsset 512
  Nonce:    nonce, //必填项
  AssetID:  assetID, //必填项 有效资产ID
  From:     from, //必填项 资产owner
  To:       to, //必填项，必为系统账号fractal.asset
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int), //必填项 0
  Payload:  payload,
  Remark:   remark,   // 备注信息
```

功能：  
#### 更改owner  
payload：
```
type AssetObject struct {
 AssetId    uint64      `json:"assetId"`  //必填项 更改owner资产ID
 Number     uint64      `json:"Number"`//此处无效字段
 AssetName  string      `json:"assetName,omitempty"` //此处无效字段
 Symbol     string      `json:"symbol,omitempty"`//此处无效字段
 Amount     *big.Int    `json:"amount"` //此处无效字段
 Decimals   uint64      `json:"decimals"` //此处无效字段
 Founder    common.Name `json:"founder,omitempty"` //此处无效字段
 Owner      common.Name `json:"owner,omitempty"`//必填项 有效账号 不可为空
 AddIssue   *big.Int    `json:"addIssue"` //此处无效字段
 UpperLimit *big.Int    `json:"upperLimit"` //此处无效字段
}
```

action：
```
AType:    actionType，//必填项 SetAssetOwner 515
    Nonce:    nonce, //必填项
  AssetID:  assetID, //必填项 有效资产ID
  From:     from, //必填项 资产owner
  To:       to, //必填项，必为系统账号fractal.asset
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int), //必填项 0
  Payload:  payload,
  Remark:   remark,   // 备注信息
```

功能：  
#### 更新资产  
payload：
```
type AssetObject struct {
 AssetId    uint64      `json:"assetId"`  //必填项 更改owner资产ID
 Number     uint64      `json:"Number"`//此处无效字段
 AssetName  string      `json:"assetName,omitempty"` //此处无效字段
 Symbol     string      `json:"symbol,omitempty"`//此处无效字段
 Amount     *big.Int    `json:"amount"` //此处无效字段
 Decimals   uint64      `json:"decimals"` //此处无效字段
 Founder    common.Name `json:"founder,omitempty"` //必填项 有效账号 
 Owner      common.Name `json:"owner,omitempty"`//必填项 有效账号 不可为空
 AddIssue   *big.Int    `json:"addIssue"` //此处无效字段
 UpperLimit *big.Int    `json:"upperLimit"` //此处无效字段
}
```

action：
```
AType:    actionType,//必填项 UpdateAsset 516
  Nonce:    nonce, //必填项
  AssetID:  assetID, //必填项 有效资产ID
  From:     from, //必填项 资产owner
  To:       to, //必填项，必为系统账号fractal.asset
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int), //必填项 0
  Payload:  payload,
  Remark:   remark,   // 备注信息
```

功能：  
#### 销毁资产  
payload：
```
   nil
```

action：
```
AType:    actionType,//必填项 DestroyAsset 514
  Nonce:    nonce,//必填项
  AssetID:  assetID, //必填项 销毁资产ID
  From:     from, //销毁资产账号
  To:       to,//必填项，必为系统账号fractal.asset
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int),//必填项 销毁资产数量
  Payload:  payload,
  Remark:   remark,   // 备注信息
```



## 模块：转账  
功能：  
#### 转账  
payload：
```
nil
```

action：
```
AType:    actionType, //必填项 Transfer 517
  Nonce:    nonce, //必填项
  AssetID:  assetID, //必填项 转账资产ID
  From:     from, //必填项
  To:       to, //必填项
  GasLimit: gasLimit,//必填项
  Amount:   new(big.Int), //转账金额
  Payload:  payload,
  Remark:   remark,   // 备注信息
```



## 模块：dpos  
功能：  
#### 注册候选者  
payload：
```
RegisterCadidate{
  Url:   url,  //必填项 可为空
  Stake: state, //必填项 候选者抵押数量
 }
```

action：
```
AType:    actionType, //必填项 RegCadidate 768
  Nonce:    nonce, //必填项 
  AssetID:  assetID, //必填项 有效资产ID
  From:     from, //必填项 注册候选者
  To:       to, //必填项 fractal.dpos
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int), //必填项 不能为0
  Payload:  payload,
  Remark:   remark,   // 备注信息
```

功能：  
#### 更新候选者  
payload：
```
UpdateCadidate{
  Url:   url,  //必填项 可为空
  Stake: state, //必填项 候选者抵押数量
 }
```

action：
```
AType:    actionType, //必填项 UpdateCadidate 769
  Nonce:    nonce, //必填项 
  AssetID:  assetID, //必填项 有效资产ID
  From:     from, //必填项 注册候选者
  To:       to, //必填项 fractal.dpos
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int), //必填项 0
  Payload:  payload,
  Remark:   remark,   // 备注信息
```

功能：  
#### 注销候选者  
payload：
```
nil
```

action：
```
AType:    actionType, //必填项 UnregCadidate 770
  Nonce:    nonce, //必填项 
  AssetID:  assetID, //必填项 有效资产ID
  From:     from, //必填项 注册候选者
  To:       to, //必填项 fractal.dpos
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int), //必填项 0
  Payload:  payload,
  Remark:   remark,   // 备注信息
```

功能：  
#### 投票  
payload：
```
VoteCadidate{
  Cadidate: Cadidate, //必填项 有效已注册候选者
  Stake:    state, //必填项 投票抵押量
 }
```

action：
```
AType:    actionType, //必填项 VoteCadidate 772
  Nonce:    nonce, //必填项 
  AssetID:  assetID, //必填项 有效资产ID
  From:     from, //必填项 投票人
  To:       to, //必填项 fractal.dpos
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int), //必填项 0
  Payload:  payload,
  Remark:   remark,   // 备注信息
```

功能：  
#### 投票者更改投票  
payload：
```
ChangeCadidate{
  Cadidate: Cadidate, //必填项 有效已注册候选者
 }
```

action：
```
AType:    actionType, //必填项 ChangeCadidate 773
 Nonce:    nonce, //必填项 
  AssetID:  assetID, //必填项 有效资产ID
  From:     from, //必填项 投票人
  To:       to, //必填项 fractal.dpos
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int), //必填项 0
  Payload:  payload,
  Remark:   remark,   // 备注信息
```

功能：  
#### 候选者取消投票  
payload：
```
RemoveVoter{
  Voters: voter, //必填项 投票人列表
 }
```

action：
```
AType:    actionType, //必填项 RemoveVoter 771
  Nonce:    nonce, //必填项 
  AssetID:  assetID, //必填项 有效资产ID
  From:     from, //必填项 注册候选者
  To:       to, //必填项 fractal.dpos
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int), //必填项 0
  Payload:  payload,
  Remark:   remark,   // 备注信息
```

功能：  
#### 投票者取消投票  
payload：
```
nil
```

action：
```
AType:    actionType, //必填项 UnvoteCadidate 774
 Nonce:    nonce, //必填项 
  AssetID:  assetID, //必填项 有效资产ID
  From:     from, //必填项 投票人
  To:       to, //必填项 fractal.dpos
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int), //必填项 0
  Payload:  payload,
  Remark:   remark,   // 备注信息
```

功能：  
#### 将候选者加入黑名单  
payload：
```
KickedCadidate{
  Cadidates: cadidate, //必填项 已注册候选人列表
 }
```

action：
```
AType:    actionType,//必填项 KickedCadidate 1024
 Nonce:    nonce, //必填项 
  AssetID:  assetID, //必填项 有效资产ID
  From:     from, //必填项 系统账号
  To:       to, //必填项 fractal.dpos
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int), //必填项 0
  Payload:  payload,
  Remark:   remark,   // 备注信息
```

功能：  
#### 退出系统接管  
payload：
```
nil
```

action：
```
AType:    actionType, //必填项 ExitTakeOver 1025
  Nonce:    nonce, //必填项 
  AssetID:  assetID, //必填项 有效资产ID
  From:     from, //必填项 系统账号
  To:       to, //必填项 fractal.dpos
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int), //必填项 0
  Payload:  payload,
  Remark:   remark,   // 备注信息
```



## 模块：合约  
功能：  
#### 部署合约  
payload：
```
abifile, binfile
```

action：
```
AType:    actionType,//必填项 CreateContract 1
  Nonce:    nonce, //必填项
  AssetID:  assetID, //必填项 转账资产ID
  From:     from, //必填项
  To:       to, //必填项 合约账号
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int), //转账数量
  Payload:  payload,
  Remark:   remark,   // 备注信息
```

功能：  
#### 合约方法调用  
payload：
```
abifile, 合约方法名，方法参数
```

action：
```
AType:    actionType, //必填项 CallContract 0
  Nonce:    nonce, //必填项
  AssetID:  assetID, //转账资产ID
  From:     from, //必填项
  To:       to, //必填项 合约账号
  GasLimit: gasLimit, //必填项
  Amount:   new(big.Int),//转账数量
  Payload:  payload,
  Remark:   remark,   // 备注信息
```

