# RPC interface
- **RPC HTTP endpoint**: http://localhost:8545
- **RPC interface list**：
  - [account_accountIsExist](#account_accountIsExist)
  - [account_getAccountByName](#account_getAccountByName)
  - [account_getAccountByID](#account_getAccountByID)
  - [account_getCode](#account_getCode)
  - [account_getNonce](#account_getNonce)
  - [account_getAssetInfoByName](#account_getAssetInfoByName)
  - [account_getAssetInfoByID](#account_getAssetInfoByID)
  - [account_getAccountBalanceByAssetID](#account_getAccountBalanceByAssetID)
  - [account_getAccountBalanceByTime](#account_getAccountBalanceByTime)
  - [account_getAssetAmountByTime](#account_getAssetAmountByTime)
  - [account_getSnapshotTime](#account_getSnapshotTime)
  - [ft_sendRawTransaction](#ft_sendrawtransaction)
  - [ft_sendTransaction](#ft_sendTransaction)
  - [ft_getBlockByHash](#ft_getblockbyhash)
  - [ft_getBlockByNumber](#ft_getblockbynumber)
  - [ft_getCurrentBlock](#ft_getCurrentBlock)
  - [ft_getTransactionByHash](#ft_gettransactionbyhash)
  - [ft_getTransactionReceipt](#ft_gettransactionreceipt)
  - [ft_getBlockAndResultByNumber](#ft_getBlockAndResultByNumber)
  - [ft_getTxsByAccount](#ft_getTxsByAccount)
  - [ft_getTxsByBloom](#ft_getTxsByBloom)
  - [ft_getInternalTxByAccount](#ft_getInternalTxByAccount)
  - [ft_getInternalTxByBloom](#ft_getInternalTxByBloom)
  - [ft_getInternalTxByHash](#ft_getInternalTxByHash)
  - [ft_gasPrice](#ft_gasprice)
  - [ft_call](#ft_call)
  - [ft_estimateGas](#ft_estimateGas)
  - [ft_getGenesis](#ft_getGenesis)
  - [ft_getChainConfig](#ft_getChainConfig)
  - [dpos_info](#dpos_info)
  - [dpos_irreversible](#dpos_irreversible)
  - [dpos_votersByCandidate](#dpos_votersByCandidate)
  - [dpos_votersByCandidateByNumber](#dpos_votersByCandidateByNumber)
  - [dpos_votersByVoter](#dpos_votersByVoter)
  - [dpos_votersByVoterByNumber](#dpos_votersByVoterByNumber)
  - [dpos_candidates](#dpos_candidates)
  - [dpos_candidate](#dpos_candidate)
  - [dpos_availableStake](#dpos_availableStake)
  - [dpos_availableStakeByNumber](#dpos_availableStakeByNumber)
  - [dpos_validCandidates](#dpos_validCandidates)
  - [dpos_validCandidatesByHeight](#dpos_validCandidatesByHeight)
  - [dpos_nextValidCandidates](#dpos_nextValidCandidates)
  - [dpos_nextValidCandidatesByNumber](#dpos_nextValidCandidatesByNumber)
  - [dpos_snapShotTime](#dpos_snapShotTime)
  - [dpos_snapShotTimeByNumber](#dpos_snapShotTimeByNumber)
  - [fee_getObjectFeeByName](#fee_getObjectFeeByName)
  - [fee_getObjectFeeResult](#fee_getObjectFeeResult)
  - [fee_getObjectFeeResultByTime](#fee_getObjectFeeResultByTime)

***

#### account_accountIsExist
Function:whether an account is exist

Argments:
1. accountName - Name of the account
>params: ['ftsystemio']


Response:
true/false

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"account_accountIsExist","params":["ftsystemio"],"id":1}' http://localhost:8545
```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result": true  
}
```

***

#### account_getAccountByName
Function:get information of the account by name

Argments:
1. accountName - Name of the account
>params: ['ftsystemio']

Response:
Object - object represents account,null if not found

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"account_getAccountByName","params":["ftsystemio"],"id":1}' http://localhost:8545

```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result": {  
		"AcctName": "ftsystemio",  
		"Nonce": 0,  
		"PublicKey": "0x047db227d7094ce215c3a0f57e1bcc732551fe351f94249471934567e0f5dc1bf795962b8cccb87a2eb56b29fbe37d614e2f4c3c45b789ae4f1f51f4cb21972ffd",  
		"Code": "",  
		"CodeHash": "0xc5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470",  
		"CodeSize": 0,  
		"Balances": [{  
			"AssetID": 1,  
			"Balance": 200000000000100000000  
		}],  
		"Suicide": false,  
		"Destroy": false  
	}  
}  
```

***

#### account_getAccountByID
Function:get information of the account by ID

Argments:
1. accountID - ID of the account
>params: [45000]

Response:
Object - object represents account,null if not found

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"account_getAccountByID","params":[45000],"id":1}' http://localhost:8545

```

// Result
> Ref [account_getAccountByName](#account_getAccountByName)

***
#### account_getCode
Function:get contract code by account name

Argments:
1. accountName - Name of the account
>params: ['ftsystemio']

Response:
Contract code

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"account_getCode","params":["ftsystemio"],"id":1}' http://localhost:8545
```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result": "0x900463ffff......"  
}  
```

***

#### account_getNonce
Function:get nonce of the account

Argments:
1. accountName - Name of the account
>params: ['ftsystemio']

Response:
the value of nonce

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"account_getNonce","params":["ftsystemio"],"id":1}' http://localhost:8545
```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result": 2  
}  
```

***

#### account_getAssetInfoByName
Function: get information of the asset by its name

Argments:
1. assetName - Name of the asset
>params: ['ftper foundation']

Response:
Object - object represents asset,null if not found

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"account_getAssetInfoByName","params":["ftper foundation"],"id":1}' http://localhost:8545
```

// Result

```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": {
		"assetid": 1,
		"assetname": "ftper foundation",
		"symbol": "ft",
		"amount": 100000000,
		"decimals": 18,
		"owner": "ftsystemio"
	}
}
```

***

#### account_getAssetInfoByID
Function: get information of the asset by its id

Argments:
1. assetID - id of the asset
>params: [1]

Response:
Object - object represents asset,null if not found

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"account_getAssetInfoByID","params":[1],"id":1}' http://localhost:8545
```

// Result
>Ref [account_getAssetInfoByName](#account_getAssetInfoByName)

***

#### account_getAccountBalanceByAssetID
Function: get account balance by accountName and assetID

Argments:
1. accountName - Name of the account
2. assetID - id of the asset
>params: [
   'ftsystemio',
   1,
]

Response:
QUANTITY - current balance(unit:wei).

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"account_getAccountBalanceByAssetID","params":["ftsystemio", 1],"id":1}' http://localhost:8545
```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result": 200000010000  
}
```

***

#### account_getAccountBalanceByTime
Function: get account balance by accountName and snapshot time

Argments:
1. accountName - Name of the account
2. assetID - id of the asset
3. time - snapshot time
>params: [
   'ftsystemio',
   1,
   1546054908000000000
]

Response:
QUANTITY - current balance(unit:wei).

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"account_getAccountBalanceByTime","params":["ftsystemio", 1, 1546054908000000000],"id":1}' http://localhost:8545
```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result": 200000010000  
}
```

***

#### account_getAssetAmountByTime
Function: query the total amount of a specific asset 

Argments:
1. assetID - id of the asset
2. time - snapshot time

Response:
Object - #td

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"account_getAssetAmountByTime","params":[1,1552977600000000000],"id":1}' http://localhost:8545
```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result": 2000010000  
}
```

***

#### account_getSnapshotTime
Function: get adjacent snapshot time

Argments:
1. typeID - 0: current time,and 2nd arg must be set to 0; 1: preview time; 2: next time
2. time - snapshot time

>params: [
   1，
   1546054910000000000
]

Response:
data - snapshot time

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"account_getSnapshotTime","params":[1,1546054910000000000],"id":1}' http://localhost:8545
```

// Result

```
{  
  "id":1,  
  "jsonrpc": "2.0",  
  "result": 1546054908000000000
}  
```

***

#### ft_sendRawTransaction
Function:send raw transaction data to node

Argments:
1. data - signed transaction data
>params: [
   "0xd46e8dd67c5d32be8d46e8dd67c5d32be8058bb8eb970870f072445675058bb8eb970870f072445675"
]

Response:
data - hash value of the transaction, 0 if the transaction is invalid

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_sendRawTransaction","params":["0xd46e8dd67c5d32be8d46e8dd67c5d32be8058bb8eb970870f072445675058bb8eb970870f072445675"],"id":1}' http://localhost:8545
```

// Result

```
{  
  "id":1,  
  "jsonrpc": "2.0",  
  "result": "0xe670ec64341771606e55d6b4ca35a1a6b75ee3d5145a99d05921026d1527331"  
}  
```

***

#### ft_sendTransaction
Function:send transaction to node

Argments:
Object - the object represents a transaction

Response:
data - hash value of the transaction, 0 if the transaction is invalid

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_sendTransaction","params":[{"chainID":1,"actionType":256,"gasAssetId":1,"from":"ftsystemio","to":"ftsystemio","nonce":3659,"assetId":1,"gas":200000,"gasPrice":1,"value":0,"data":"0xf8508a746573747465737431318050b841047db227d7094ce215c3a0f57e1bcc732551fe351f94249471934567e0f5dc1bf795962b8cccb87a2eb56b29fbe37d614e2f4c3c45b789ae4f1f51f4cb21972ffd","password":"ftsystem"}],"id":1}' http://localhost:8545
```

// Result

```
{  
  "id":1,  
  "jsonrpc": "2.0",  
  "result": "0xe670ec64341771606e55d6b4ca35a1a6b75ee3d5145a99d05921026d1527331"  
}  
```

***

#### ft_getBlockByHash
Function:get information of the block by its hash value

Argments:
1. data - the hash value of the block
2. Boolean - true when returned the entire block information,otherwise only hash of the transactions will be returned

Response:
Object - object represents block,null if not found

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_getBlockByHash","params":["0xe670ec64341771606e55d6b4ca35a1a6b75ee3d5145a99d05921026d1527331", true],"id":1}' http://localhost:8545
```

// Result

```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": {
		"difficulty": 132864,
		"extraData": "0x302e312e302d756e737461626c65",
		"gasLimit": 100000000,
		"gasUsed": 23520,
		"hash": "0x99a7eeda1b44e716344a2f7fb57193443cfb8553956b2cb98343510a11785893",
		"logsBloom": "0x0......0",
		"miner": "ftsystemio",
		"mixHash": "0x4dd7358f5c38cf3f88fff2806347d1f1bf06f4fb7886fc017848797d1ec752d8",
		"number": 29,
		"parentHash": "0xde283ba05f581237d303e253bac982e6e9a799f607d2027ed9bf8396aa2107df",
		"receiptsRoot": "0x8505338e394c4e84247daea29174d24d8f2c1ac75b8d5ab6d4088aaf96d10af2",
		"size": 618,
		"stateRoot": "0x9aa45c02e2631efc768811d103c2cc41aa3b5e6d300b888cdf6c3aae35315486",
		"timestamp": 1545796886,
		"totalDifficulty": 3958144,
		"transactions": [{...}],
		"transactionsRoot": "0xb0488864ff51869dc65c8e4adfd28db290c3bce15c0fa717ec834e963792e635"
	}
}
```

***

#### ft_getBlockByNumber
Function:get information of the block by its height

Argments:
1. QUANTITY|TAG - number of the block
2. Boolean - true when returned the entire block information,otherwise only hash of the transactions will be returned

Response:
Ref [ft_getBlockByHash](#ft_getblockbyhash)

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_getBlockByNumber","params":[10, true],"id":1}' http://localhost:8545
```

// Result
> Ref [ft_getBlockByHash](#ft_getblockbyhash)

***

#### ft_getCurrentBlock
Function:get information of current block  

Argments:
1. Boolean - true when returned the entire block information,otherwise only hash of the transactions will be returned

Response:
Ref [ft_getBlockByHash](#ft_getblockbyhash)

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_getCurrentBlock","params":[true],"id":1}' http://localhost:8545
```

// Result
> Ref [ft_getBlockByHash](#ft_getblockbyhash)

***

#### ft_getTransactionByHash
Function:get information of transaction by its hash value

Argments:
1. data - the hash value of the transaction

Response:
Object - object represents transaction,null if not found

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_getTransactionByHash","params":["0x70833157d68177fbd8aede0099a56f9888420852d1449d101d5db8be05fdfece"],"id":1}' http://localhost:8545
```

// Result

```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": {
		"blockHash": "0x99a7eeda1b44e716344a2f7fb57193443cfb8553956b2cb98343510a11785893",
		"blockNumber": 29,
		"txHash": "0x70833157d68177fbd8aede0099a56f9888420852d1449d101d5db8be05fdfece",
		"transactionIndex": 0,
		"actions": [{
            "type": 6,
            "nonce": 1,
            "from": "testname",
            "to": "",
            "assetID": 0,
            "gas": 200000,
            "value": 0,
            "payload": "0xe5808a41737365746e616d65318753796d626f6c31865af3107a40000288746573746e616d65",
            "actionHash": "0x1a3bd6ee054ca68df24d62f37c98f29bcec7df147b6638b988cb529cee36e980",
            "actionIndex": 0
		}],
		"gasAssetID": 1,
		"gasPrice": 2,
		"gasCost": 400000
	}
}
```

***

#### ft_getTransactionReceipt
Function:get receipt of transaction by hash value

Argments:
1. data - the hash value of the transaction

Response:
Object - object represents receipt,null if not found

Example:
// Request
```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_getTransactionReceipt","params":["0x70833157d68177fbd8aede0099a56f9888420852d1449d101d5db8be05fdfece"],"id":1}' http://localhost:8545
```

// Result

```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": {
		"blockHash": "0xe6a73eea5f21f0c045b3de6f21c728492c91e7f7634d079bd59e324b9964c06c",
		"blockNumber": 16,
		"txHash": "0xcf2ebeccce958496c39b59adf106a7568143f41f72c845dd258c8719d3c15abd",
		"transactionIndex": 0,
		"postState": "0xda5b23e14f3d637b3c92762241d3f48d61a404764c897d6a598d261a11ac5c70",
		"actionResults": [{
			"actionType": 11,
			"status": 1,
			"index": 0,
			"gasUsed": 21000,
			"error": ""
		}],
		"cumulativeGasUsed": 21000,
		"totalGasUsed": 21000,
		"logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
		"logs": []
	}
}
```

***

#### ft_getBlockAndResultByNumber
Function: get block info and receipts with interal transcation logs at a specific number of block

Argments:
1. number - number of the block

Response:
Object - #td

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_getBlockAndResultByNumber","params":["109222"],"id":1}' http://localhost:8545
```

// Result
#td

***

#### ft_getTxsByAccount
Function: get all transcations sent from or to an account by a range of blocks

Argments:
1. accountName - Name of the account
2. blockNr - number of the block to start search
3. lookbackNum - indicates how many blocks to search backwards

Response:
list of transcations hash

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_getTxsByAccount","params":["ftsystemio",10,5],"id":1}' http://localhost:8545
```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result": ["0xcf2ebeccce958496c39b59adf106a7568143f41f72c845dd258c8719d3c15abd",...]
}
```

***

#### ft_getTxsByBloom
Function: get all transcations filtered by a bloombyte by a range of blocks

Argments:
1. bloomByte - the bloombyte constructed by a list of account names
2. blockNr - number of the block to start search
3. lookbackNum - indicates how many blocks to search backwards

Response:
list of transcations hash

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_getTxsByBloom","params":["0x013...",10,5],"id":1}' http://localhost:8545
```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result": ["0xcf2ebeccce958496c39b59adf106a7568143f41f72c845dd258c8719d3c15abd",...]
}
```

***

#### ft_getInternalTxByAccount
Function: get all internal transcation logs sent from or to an account by a range of blocks

Argments:
1. accountName - Name of the account
2. blockNr - number of the block to start search
3. lookbackNum - indicates how many blocks to search backwards

Response:
list of internal transcations logs

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_getInternalTxByAccount","params":["ftsystemio",10,5],"id":1}' http://localhost:8545
```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result": [{
        "txhash":"0xcf2ebeccce958496c39b59adf106a7568143f41f72c845dd258c8719d3c15abd",
        "actions"[{
            "internalActions":[{
                "action":{
                    "type": 6,
                    "nonce": 1,
                    "from": "testname",
                    "to": "",
                    "assetID": 0,
                    "gas": 200000,
                    "value": 0,
                    "payload": "0xe5808a41737365746e616d65318753796d626f6c31865af3107a40000288746573746e616d65",
                    "actionHash": "0x1a3bd6ee054ca68df24d62f37c98f29bcec7df147b6638b988cb529cee36e980",
                    "actionIndex": 0
                }
                "actionType":""
                "gasUsed":1000,
                "gasLimit": 50000,
                "depth": 1
                "error":"",
            },...]
        },...]
    },...]  
}
```

***

#### ft_getInternalTxByBloom
Function: get all internal transcation logs filtered by a bloombyte by a range of blocks

Argments:
1. bloomByte - the bloombyte constructed by a list of account names
2. blockNr - number of the block to start search
3. lookbackNum - indicates how many blocks to search backwards

Response:
list of internal transcations logs

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_getInternalTxByBloom","params":["0x013...",10,5],"id":1}' http://localhost:8545
```

// Result
> Ref [ft_getInternalTxByAccount](#ft_getInternalTxByAccount)

***

#### ft_getInternalTxByHash
Function: get internal transcation logs of a specific transcation

Argments:
1. data - the hash value of the transaction

Response:
Object - object represent interal transcation

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_getInternalTxByHash","params":["0x94c7941205ce8c3ea053fe84d18892d20ea25b69852252b1e6db25a0cc49cc9c"],"id":1}' http://localhost:8545
```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result":{
        "txhash":"0xcf2ebeccce958496c39b59adf106a7568143f41f72c845dd258c8719d3c15abd",
        "actions"[{
            "internalActions":[{
                "action":{
                    "type": 6,
                    "nonce": 1,
                    "from": "testname",
                    "to": "",
                    "assetID": 0,
                    "gas": 200000,
                    "value": 0,
                    "payload": "0xe5808a41737365746e616d65318753796d626f6c31865af3107a40000288746573746e616d65",
                    "actionHash": "0x1a3bd6ee054ca68df24d62f37c98f29bcec7df147b6638b988cb529cee36e980",
                    "actionIndex": 0
                }
                "actionType":""
                "gasUsed":1000,
                "gasLimit": 50000,
                "depth": 1
                "error":"",
            },...]
        },...]
    }
}
```

***

#### ft_gasPrice
Function:get adviced gas price

Argments: None

Response:
adviced gas price

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_gasPrice","params":[],"id":1}' http://localhost:8545
```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result": 1800  
}
```

***

#### ft_call
Function:execute a message call,this will not create a transaction on chain

Argments:
1. from - 20 bytes long user's address
2. to - 20 bytes long user's address
3. data - payload of the transaction
4. assetId - id of the asset
5. actionType - type of transaction(0:issue asset, 1:further issue asset, 2:set the owner of the asset,3:transfer asset)
6. gas - gas limit for this transaction
7. gasPrice - gas price for this transaction
8. value - transfered value for this transaction
9. QUANTITY|TAG - height of the block, or string value "latest", "earliest" or "pending"

>params:
[{"from":"testtest7","to":"testcontract5","data":"0xef9ba08c00000000000000000000000000000000000000000000007465737474657374370000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000000000000a","assetId":1,"actionType":2,"gas":200000,"gasPrice":3,"value":1},"latest"]

Response:
null

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_call","params":[{"from":"testtest7","to":"testcontract5","data":"0xef9ba08c00000000000000000000000000000000000000000000007465737474657374370000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000000000000a","assetId":1,"actionType":2,"gas":200000,"gasPrice":3,"value":1},"latest"],"id":1}' http://localhost:8545
```

// Result
null

***

#### ft_estimateGas
Function:estimate the gas needed for a transaction

Argments: same as ft_call


Response:
gas needed for a transaction

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_estimateGas","params":[{"from":"testtest7","to":"testcontract5","data":"0xef9ba08c00000000000000000000000000000000000000000000007465737474657374370000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000000000000a","assetId":1,"actionType":2,"gas":200000,"gasPrice":3,"value":1},"latest"],"id":1}' http://localhost:8545
```

// Result

```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": 21000
}
```

***

#### ft_getGenesis
Function: get genesis settings

Argments: None

Response:
Object - the object represents all genesis settings

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_getGenesis","params":[],"id":1}' http://localhost:8545
```

// Result

```
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "allocAccounts": [
            {
                "name": "fractal.admin",
                "pubKey": "0x047db227d7094ce215c3a0f57e1bcc732551fe351f94249471934567e0f5dc1bf795962b8cccb87a2eb56b29fbe37d614e2f4c3c45b789ae4f1f51f4cb21972ffd"
            },
            {
                "name": "fractal.account",
                "pubKey": "0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
            },
            {
                "name": "fractal.asset",
                "pubKey": "0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
            },
            {
                "name": "fractal.dpos",
                "pubKey": "0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
            },
            {
                "name": "fractal.fee",
                "pubKey": "0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
            }
        ],
        "allocAssets": [
            {
                "amount": 1e+29,
                "decimals": 18,
                "founder": "fractal.admin",
                "name": "ftoken",
                "owner": "fractal.admin",
                "symbol": "ft",
                "upperLimit": 1e+29
            }
        ],
        "config": {
            "accountName": "fractal.account",
            "accountParams": {
                "length": 16,
                "level": 1,
                "subLength": 8
            },
            "assetName": "fractal.asset",
            "assetParams": {
                "length": 16,
                "level": 1,
                "subLength": 8
            },
            "chainId": 1,
            "chainName": "fractal",
            "chainUrl": "https://fractalproject.com",
            "chargeParams": {
                "assetRatio": 80,
                "contractRatio": 80
            },
            "dposName": "fractal.dpos",
            "dposParams": {
                "activatedMinQuantity": 100,
                "blockFrequency": 6,
                "blockInterval": 3000,
                "blockReward": 5,
                "candidateMinQuantity": 10,
                "candidateScheduleSize": 3,
                "epchoInterval": 10800000,
                "extraBlockReward": 1,
                "freezeEpchoSize": 3,
                "maxURLLen": 512,
                "unitStake": 1000,
                "voterMinQuantity": 1
            },
            "feeName": "fractal.fee",
            "referenceTime": 1555776000000000000,
            "snapshotInterval": 3600000,
            "sysTokenDecimal": 18,
            "systemName": "fractal.admin",
            "systemToken": "ftoken",
            "upgradeParams": {
                "blockCnt": 10000,
                "upgradeRatio": 80
            }
        },
        "difficulty": 131072,
        "gasLimit": 100000000,
        "timestamp": 1555776000000
    }
}
```

***

#### ft_getChainConfig
Function: get the chain configs

Argments: None

Response:
Object - the object represents chain configs

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"ft_getChainConfig","params":[],"id":1}' http://localhost:8545
```

// Result

```
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "accountName": "fractal.account",
        "accountParams": {
            "length": 16,
            "level": 1,
            "subLength": 8
        },
        "assetName": "fractal.asset",
        "assetParams": {
            "length": 16,
            "level": 1,
            "subLength": 8
        },
        "chainId": 1,
        "chainName": "fractal",
        "chainUrl": "https://fractalproject.com",
        "chargeParams": {
            "assetRatio": 80,
            "contractRatio": 80
        },
        "dposName": "fractal.dpos",
        "dposParams": {
            "activatedMinQuantity": 100,
            "blockFrequency": 6,
            "blockInterval": 3000,
            "blockReward": 5,
            "candidateMinQuantity": 10,
            "candidateScheduleSize": 3,
            "epchoInterval": 10800000,
            "extraBlockReward": 1,
            "freezeEpchoSize": 3,
            "maxURLLen": 512,
            "unitStake": 1000,
            "voterMinQuantity": 1
        },
        "feeName": "fractal.fee",
        "referenceTime": 1555776000000000000,
        "snapshotInterval": 3600000,
        "sysTokenDecimal": 18,
        "systemName": "fractal.admin",
        "systemToken": "ftoken",
        "upgradeParams": {
            "blockCnt": 10000,
            "upgradeRatio": 80
        }
    }
}
```

***

#### dpos_info
Function:query dpos configuration

Argments: None

Response:
data - configuration of dpos

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"dpos_info","params":[],"id":1}' http://localhost:8545
```

// Result

```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": {
		"AccountName": "ftsystemdpos",
		"ActivatedMinQuantity": 100,
		"BlockFrequency": 6,
		"BlockInterval": 3000,
		"BlockReward": 1,
		"Decimals": 18,
		"DelayEcho": 18,
		"ExtraBlockReward": 5,
		"MaxURLLen": 512,
		"ProducerMinQuantity": 10,
		"ProducerScheduleSize": 3,
		"SystemName": "ftsystemio",
		"SystemURL": "www.ftper.io",
		"UnitStake": 1000,
		"VoterMinQuantity": 1
	}
}
```

***

#### dpos_irreversible
Function:query irreversible height

Argments: None

Response:
data - the irreversible height

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"dpos_irreversible","params":[],"id":1}' http://localhost:8545
```

// Result

```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": {
		"bftIrreversible": 0,
		"lastIrreversible": 0,
		"proposedIrreversible": 0
	}
}
```

***

#### dpos_votersByCandidate
Function: get voters info of candidate

Argments:
1. candidate - the name of the candidate
2. detail - if false only the name of the voter is returned

Response:
list of voter info

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"dpos_votersByCandidate","params":["testtest13",true],"id":1}' http://localhost:8545
```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result": [{
        "epcho": 1001
        "name":"testtest1",
        "candidate":"testtest2",
        "quantity":10,
        "number":1557725729
    },...]
}
```

***

#### dpos_votersByCandidateByNumber
Function: get voters info of candidate at a specific block number

Argments:
1. number - block number
2. candidate - the name of the candidate
3. detail - if false only the name of the voter is returned

Response:
list of voter info

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"dpos_votersByCandidateByNumber","params":[1000,"testtest13",true],"id":1}' http://localhost:8545
```

// Result
> Ref [dpos_votersByCandidate](#dpos_votersByCandidate)

***

#### dpos_votersByVoter
Function: get voters info of voter

Argments:
1. voter - the name of the voter 
2. detail - if false only the name of the candidate is returned

Response:
list of vote info

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"dpos_votersByVoter","params":["testtest2",true],"id":1}' http://localhost:8545
```

// Result
> Ref [dpos_votersByCandidate](#dpos_votersByCandidate)


***

#### dpos_votersByVoterByNumber
Function: get voters info of voter at a specific block number

Argments:
1. number - block number
2. candidate - the name of the candidate
3. detail - if false only the name of the candidate is returned

Response:
list of vote info

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"dpos_votersByVoterByNumber","params":[10000,"testtest2",true],"id":1}' http://localhost:8545
```

// Result
> Ref [dpos_votersByCandidate](#dpos_votersByCandidate)


***

#### dpos_candidates
Function: get all candidates info

Argments:
1. detail - if false only the name of the candidate is returned

Response:
list of candidate info

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"dpos_candidates","params":[true],"id":1}' http://localhost:8545
```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result":[{
        "name":"testtest1",
        "url":"www.testurl.com",
        "quantity":100, 
        "totalQuantity":500,
        "number":10,
        "counter":1,
        "actualCounter":1,
        "type":0
    },...]
}
```


***

#### dpos_candidate
Function: get candidate info by name

Argments:
1. name - the name of the candidate

Response:
Object - object represent the candidate

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"dpos_candidate","params":["testtest1"],"id":1}' http://localhost:8545
```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result":{
        "name":"testtest1",
        "url":"www.testurl.com",
        "quantity":100, 
        "totalQuantity":500,
        "number":10,
        "counter":1,
        "actualCounter":1,
        "type":0
    }
}
```

***

#### dpos_availableStake
Function: get current available stake of a voter

Argments:
1. voter - the name of the voter

Response:
the number of the available stake

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"dpos_availableStake","params":["testtest1"],"id":1}' http://localhost:8545
```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result": 10  
}
```


***

#### dpos_availableStakeByNumber
Function: get available stake of a voter at a specific block number

Argments:
1. number - block number
2. voter - the name of the voter

Response:
the number of the available stake

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"dpos_availableStakeByNumber","params":[1000,"testtest1"],"id":1}' http://localhost:8545
```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result": 10  
}
```


***

#### dpos_validCandidates
Function: current valid candidates

Argments: None

Response:
Object - object represent the validate candidates

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"dpos_validCandidates","params":[],"id":1}' http://localhost:8545
```

// Result

```
{  
	"jsonrpc": "2.0",  
	"id": 1,  
	"result": {
        "epcho":50,
        "preEpcho":49,
        "activatedCandidateSchedule":[
            "testtest1",
            "testtest2",
            "testtest3"
        ]
        "activatedTotalQuantity":100000,
        "offCandidateSchedule":[],
        "offCandidateNumber":[],
        "totalQuantity":100010,
        "takeOver":false,
        "dpos":true,
        "number":1557726302,
    }
}
```


***

#### dpos_validCandidatesByNumber
Function: current valid candidates at a specific number

Argments:
1. number - block number

Response:
Object - object represent the validate candidates

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"dpos_validCandidatesByNumber","params":[1000],"id":1}' http://localhost:8545
```

// Result

> Ref [dpos_validCandidates](#dpos_validCandidates)

***

#### dpos_nextValidCandidates
Function: valid candidates of next epoch

Argments: None

Response:
Object - object represent the validate candidates

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"dpos_nextValidCandidates","params":[],"id":1}' http://localhost:8545
```

// Result

> Ref [dpos_validCandidates](#dpos_validCandidates)


***

#### dpos_nextValidCandidatesByNumber
Function: valid candidates of next epoch at a specific block number

Argments:
1. number - block number

Response:
Object - #td

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"dpos_nextValidCandidatesByNumber","params":[10000],"id":1}' http://localhost:8545
```

// Result

> Ref [dpos_validCandidates](#dpos_validCandidates)

***

#### dpos_snapShotTime
Function: get snapshort time and timestamp

Argments: None

Response:
Object - object cotains time and timestamp

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"dpos_snapShotTime","params":[],"id":1}' http://localhost:8545
```

// Result

```
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "time": "2019-04-21T00:00:00+08:00",
        "timestamp": 1555776000000000000
    }
}
```


***

#### dpos_snapShotTimeByNumber
Function: get snapshort time and timestamp at a specific block number

Argments:
1. number - block number

Response:
Object - object cotains time and timestamp

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"dpos_snapShotTimeByNumber","params":[10],"id":1}' http://localhost:8545
```

// Result

> Ref [dpos_snapShotTime](#dpos_snapShotTime)

***

#### fee_getObjectFeeByName
Function: get fee detail by object's name

Argments:
1. name - name of the object(asset name, contract name or miner's name)
2. objectType - type of the object(Asset Type(0),Contract Type(1),Coinbase Type(2))

Response:
Object - object represents the details of fee

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"fee_getObjectFeeByName","params":["testtest11",2],"id":1}' http://localhost:8545
```

// Result

```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": {
		"objectFeeID": 874,
		"objectType": 2,
		"objectName": "testtest11",
		"assetFees":[{
			"assetID": 0,
			"totalFee": 100,
			"remainFee": 100,
		}]
	}
}
```

***

#### fee_getObjectFeeResult
Function: get fee result from a specific id within count number at a given timestamp

Argments: None
1. startFeeID - the start id(start from 1)
2. count - the count of results(max 1000)
3. time - timestamp, pass 0 means current

Response:
Object - the object represents the fee result

Example:

// Request

```
curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"dpos_producers","params":[],"id":1}' http://localhost:8545
```

// Result

```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": {
		"continue": false
		"objectFees":[{
			"objectFeeID": 874,
			"objectType": 2,
			"objectName": "testtest11",
			"assetFees":[{
				"assetID": 0,
				"totalFee": 100,
				"remainFee": 100,
			}...]
		}...]
	}
}
```
